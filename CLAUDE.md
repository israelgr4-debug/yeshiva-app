# Yeshiva App - Claude Project Memory

This file is read at the start of every Claude Code session. It primes Claude
with the architecture, conventions and operational knowledge of this project.

## Mission

A complete management system for **Yeshivat Mir Modi'in Illit**.
Active production app at **https://yeshiva-app.vercel.app**.
~3,000 students, ~1,900 graduates, ~3,000 families.
User is the yeshiva manager (israelgr4@gmail.com). One secretary uses the
app day-to-day with restricted permissions.

## Stack

- **Framework**: Next.js 15 (App Router, RSC where useful, mostly client components;
  route `params` are async — `await ctx.params`). React 18. Node ≥20 (nodemailer 10).
- **UI**: TailwindCSS + custom design tokens in `src/app/globals.css`
- **Fonts**: Heebo (body) + Frank Ruhl Libre (display headings)
- **Auth & DB**: Supabase (Postgres + Auth + Storage + RLS), new key format
  (`sb_publishable_` / `sb_secret_`) — legacy JWT keys are disabled
- **Hosting**: Vercel (deploys from `main` automatically, ~30s)
- **Hebrew/RTL throughout**

## Critical environment variables (Vercel + .env.local)

```
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...       # sb_publishable_*
SUPABASE_SERVICE_ROLE_KEY=...           # sb_secret_*
GMAIL_APP_PASSWORD=...                  # for /api/email/send
GMAIL_FROM=...
GEMINI_API_KEY=...                      # for photo processor (Nano Banana)
```

The service-role key lets us run admin scripts in `scripts/*.py` for data
fixes / one-off imports, bypassing RLS.

## Repo layout

```
src/
  app/
    page.tsx                    # Dashboard
    students/                   # Students list + [id] detail
    families/                   # Families list + [id] detail
    graduates/                  # Alumni - has 3 tabs: list / pending / updates log
    registration/               # Next-year candidates + tests (5 tabs)
    finances/                   # Tuition, MASAV, payment history, Nedarim
      tuition/{setup,masav,split}
      collection/{onetime,history}
      nedarim/{match,groups,transactions,queue-history}
      inactive-payers/          # Students who left but still get charged
    dormitory/                  # Room map (A4 landscape)
    reports/                    # Certificate generator (אישורים)
    actions/                    # Admin tools: machzor, equivalent class,
                                # chinuch, ministry compare, olam-hatorah,
                                # neighborhoods, banks
    settings/                   # Email, Nedarim Plus, certificate editor,
                                # users, audit, secretary-activity
    directory/                  # Smart unified Hebrew people search
    tasks/                      # Task tracker
    lists/                      # Custom report builder + per-list reports
    g/update/[token]/           # PUBLIC graduate self-update page
    api/
      email/send/
      graduates/send-update-requests/
      g/update/[token]/          # public token-based update
      nedarim/process-queue/
      nedarim/sync/
      photo/gemini-process/      # Nano Banana 2 portrait edit (server proxy)
      photo/gemini-models/       # diag: list available Gemini models
      photo/remove-bg/           # legacy remove.bg proxy (kept for fallback)
      banks/import-branches/
  components/
    layout/                     # AppShell, Sidebar, Header, MainLayout
    ui/                         # Button, Card, Input, Select, Table, Modal,
                                # Badge, SearchInput, PageGuard, PermissionGate
    students/                   # StudentCard, StudentForm, StudentTable,
                                # StudentTuitionTab, StatusChangeDialog
    finances/                   # MASAV, collection, dashboards,
                                # BouncedPaymentDialog, MonthlyCollectionGauge,
                                # InactivePayersCard, OverdueDebtorsCard
    actions/                    # Per-tab admin tools
    graduates/                  # List, pending, form dialog,
                                # SendUpdateRequestsDialog,
                                # GraduateUpdatesLogTab
    registration/               # List, scheduling, test day, acceptance,
                                # ImportButtons, TestReportsTab,
                                # TestDayReportTab
    directory/                  # Result row + profile drawer
    settings/                   # EmailSettings, NedarimPlusSettings,
                                # RichTextEditor
    reports/                    # ReportSelector + CertificatePreview
    lists/                      # GeneralListReport, TestsReport,
                                # MultiDetailsReport, DetailsReport, RamReport,
                                # PhotosReport, EligibleReport,
                                # CustomReportBuilder
    email/                      # SendEmailDialog
  hooks/                        # useStudents, useGraduates, useDirectory,
                                # useTasks, useTuitionPayments, useRegistrations,
                                # useNeighborhoods, useCertificateTemplates,
                                # useSupabase, useSystemSettings, useAuth,
                                # useYearAdvance
  lib/                          # types.ts, auth.ts, certificates.ts,
                                # shiurim.ts, israeli-banks.ts,
                                # israeli-validators.ts, dorm-map.ts,
                                # nedarim-api.ts, list-reports.ts,
                                # photo-processor.ts, cert-to-word.ts,
                                # masav.ts, supabase.ts, supabase-paginate.ts
supabase/migrations/            # Numbered SQL migrations 001..044
scripts/                        # One-off Python scripts (urllib + system certs,
                                # no supabase-py - SSL issues on Windows)
public/                         # logo.png + manifest.json (PWA)
```

## Database conventions

- All tables have `id UUID DEFAULT gen_random_uuid()`, `created_at`, `updated_at` (with trigger).
- RLS enabled. Most tables: authenticated users can read/write; admin-only
  ops gated in app.
- Migrations are numbered (001..040). Each migration is idempotent
  (uses IF NOT EXISTS / DROP IF EXISTS / ON CONFLICT DO NOTHING).
- After creating a migration, **the user runs it manually in Supabase SQL
  Editor** - we don't have CLI deploys. ALWAYS tell the user when a new
  migration was added.

## Key business concepts

- **Student** (`students`): status active/chizuk/inactive/graduated.
  Has `shiur` (class level) + `machzor_id` (cohort). `is_chinuch` flag =
  sub-institution requiring different letterhead. `id_type` '1' = passport,
  else Israeli ID. `legacy_student_id` from Access import. `institution_name`
  = 'ישיבה' / 'כולל' / "כולל של ר' יצחק פינקל" (no DB default - set 'ישיבה'
  on convert/create). `equivalent_number` ‖ `equivalent_year` = the **מקבילה**
  (parallel class within a shiur).
- **Shiur is DERIVED from the (permanent) machzor + base** (CRITICAL model,
  confirmed by the manager): `shiur_index = base_machzor_for_shiur_alef -
  machzor_number` (0..10 → שיעור א..יא, ≥11 → קיבוץ). The machzor NEVER
  changes - it identifies the student for life. **Year-advance = raise the
  base by 1 and re-derive every student's shiur from their machzor** (ALL
  statuses incl. inactive/graduated, כולל + no-machzor skipped). So a student
  returning from inactive is already at the right shiur automatically. Do NOT
  "advance active students by one" - that was the old bug that left inactive
  students behind. Held-back students are handled by changing their machzor,
  never by hand-editing shiur (a resync would overwrite it). Live impl:
  `useYearAdvance.executeAdvance` + `MachzorTab`; base auto-increments after.
  One-off resync: `scripts/resync_shiur_from_machzor.py`.
- **Shiur 0** is a holding bucket for accepted registrants (no machzor yet).
  On year-advance they enroll into שיעור א and receive machzor = new base.
- **Family** (`families`): parents + bank info. Linked from students via
  `family_id`. `legacy_family_id` from Access import. `yichus_code` →
  `lookup_yichus`. `neighborhood_code` → `neighborhoods`.
- **Graduate** (`graduates`): alumni - separate table, links to original
  student. Auto-trigger creates a pending graduate row when
  `students.status` → inactive/graduated.
- **Registration** (`registrations`): candidates applying for next year.
  After acceptance, creates a Student in שיעור 0. `first_name` is NULLABLE
  (some imports have last_name only). `registration_year` (TEXT, e.g. תשפ"ז)
  tags the cycle; the active year = setting `current_registration_year`
  (default new rows). The registration screen has a year selector filtering
  all tabs. 6 document-checklist booleans on registrations: `doc_student_id`,
  `doc_parent_id`, `doc_credit`, `doc_standing_order`, `doc_medical`,
  `doc_declaration` - marked per-candidate in the קבלות tab, persist after
  convert. `acceptAndConvert` sets `institution_name='ישיבה'` + matches
  existing family by father ID **ignoring leading zeros** (`idMatchVariants`).
- **Certificate templates** (`certificate_templates`): editable HTML with
  `{{placeholder}}` syntax. Admin-only at /settings/certificates.
  The certificates screen (`ReportSelector`): the school year opens with setting
  `cert_default_year` (button "קבע כברירת מחדל" under the year field — NOT
  `current_school_year`, which belongs to the machzor tab). An extra field whose key is
  `admission_date` (mig 063: on ביטוח לאומי, "תאריך כניסה לישיבה") is pre-filled from the
  student's card and overrides the `{{admission_date}}` placeholder; emptied → `___`.
  Fields filled from a student's card (admission / exit date, tuition amount) are cleared
  when another student is chosen.
- **student_tuition**: per-student payment setup. `tuition_active_until` =
  optional date for scheduled stop (e.g. leave mid-month with one final
  charge). MASAV export respects this.
- **payment_history**: bank charge history. status_code 1=לחיוב/צפי,
  2=נפרע, 3=חזר, 4=לא לחייב, 9=בוטל. `group_number` = MASAV send_counter.
- **one_time_charges**: ad-hoc standing-order queue separate from monthly
  tuition. Has its own MASAV export from /finances/collection/onetime.
- **מלגות / scholarships** (mig 056, `/scholarships`): רכיב (`scholarship_types`,
  e.g. "שבתות" from ימות / "סיכומים" manual) → חיוב תקופתי (`scholarship_batches`,
  e.g. "סיכומים חשוון"; new batches ADD to old ones) → זכאות (`scholarship_entries`,
  student × batch × amount, UNIQUE(batch,student)) → תשלום (`scholarship_payments`,
  one per student per save, DATE ONLY - no check/method). An entry with
  `payment_id IS NULL` is an open debt; view `scholarship_balances` = charged/paid/
  balance per student × type. DB triggers: paid entries are locked (only clearing
  payment_id allowed; cancelling = deleting the payment → FK SET NULL), ימות batches
  of the same type can't overlap (date_from..date_to). Printed reports are saved as
  `scholarship_runs` (entry_ids) and payment is marked per run. ימות calls land in
  `scholarship_yemot_calls` (dedupe_key = ext+record+call time; status pending/
  included/excluded/unmatched); unknown ת"ז → `scholarship_id_aliases`. Parser:
  `lib/yemot-parse.ts` (one parser for file + future API), DB ops `lib/yemot-import.ts`,
  data hook `useScholarships`. Audit triggers are copied from `students` by the migration.

## Roles + Permission System (CRITICAL)

5 roles defined in `src/lib/auth.ts`:
- `admin` - everything + user management + settings + secretary-activity
- `manager` - **read-only + reports/certificates only** (no writes) — EXCEPT ביקורת
  נוכחות: `canRunAttendance` (admin + secretary + manager) lets him open / mark / close an
  audit, edit groups and run the robot (manager's request 2026-12-02). ימות settings and
  deleting an audit stay admin-only.
- `secretary` - writes + MASAV + one-time collections (no deletes, no settings)
- `viewer` - read-only, no actions
- `graduates_only` - only sees /graduates, locked there by AppShell

**Enforcement**: `<PageGuard requires="...">` wraps every write page.
Page-level guards exist on:
  - `/actions` (write — but content visible to managers in view-only mode)
  - `/finances/tuition/*`, `/finances/collection/onetime`, `/finances/inactive-payers`
  - `/finances/nedarim/**`
  - `/dormitory/edit`, `/dormitory/manage`
  - `/tasks`
  - `/lists` (requires generateReports)
  - `/reports` (requires exportCertificates)
  - `/settings` and all sub-pages (admin-only)
  - `/finances/tuition/masav` (requires generateMasav)

For `/actions` specifically: page is visible to all but each tab's write
buttons (העלאת שנה / שיבוץ / סימון חינוך / העלאת קובץ דתות / וכו') are
hidden when `!canWrite`. Read-only mode shows a 👁️ banner.

The Sidebar hides `/settings` from non-admins.

## Major features added across sessions (high-level)

1. **Graduate self-update flow** (mig 036): admin sends emails with
   unique tokens; graduates fill a public form `/g/update/[token]`;
   changes logged with before/after snapshots for admin review.
2. **Secretary activity audit** at `/settings/secretary-activity`: every
   write the secretary makes is shown in plain Hebrew ("יעקב כהן: סטטוס
   שונה מ-פעיל ל-לא פעיל"), filterable, with diff view per change.
3. **One-time collection** at `/finances/collection/onetime` (mig 037):
   3 methods (משרד / העברה / הוראת קבע). Standing-order entries queue
   into `one_time_charges` and generate their own MASAV file.
4. **MASAV → mark as paid** button on `/finances/tuition/masav` flips
   forecast rows (status=1) to נפרע (status=2) per MASAV run.
5. **Inactive payers** at `/finances/inactive-payers`: students who
   left but still have `student_tuition.active=true`. Click to stop.
6. **Tuition active_until** (mig 039): on student leave dialog, choose
   immediate stop OR last-collection date. MASAV honors the date.
7. **Eligible report** in `/lists`: cross-references with last
   ministry of religion DAT upload, only `entitlement='זכאי'`.
   Student.phone only, not family phones.
8. **'כולל' filter** in lists shiur picker (alongside שיעור א-יא): filters
   by `institution_name='כולל'`.
9. **Registration**: photos report (4×4 per A4), extended report
   (A4 landscape with merged time/yeshiva/material per group, blank
   columns for handwritten scores; time displayed HH:MM without seconds
   via `fmtTime()`), Excel imports report with row-by-row errors,
   "מחק הכל" with typed confirmation, sortable column headers.
10. **Photo processor**: client uploads → server proxy to **Gemini 2.5
   Flash Image / Nano Banana 2** (`gemini-3.1-flash-image`). Does
   crop + bg removal + lighting normalization + studio look in ONE call.
   English prompt, 5% headroom rule, 4:5 aspect, image client-side
   downscaled to 2000px to stay under Vercel's 4.5MB body limit.
   Costs ~$0.04/image, Google AI Studio billing required (Gemini Image
   needs paid tier — there's no free tier for image-output models).
11. **Olam HaTorah report**: only students with Israeli ID
   (`id_type != '1'`), passport-holders skipped + listed.
12. **Visa certificate** matches user's docx template exactly.
   **Tuition-with-12-month-history** cert auto-builds payment table.
   **Left cert** supports chinuch→yeshiva period split.
13. **Lists Excel export**: every report has a 📥 ייצא לאקסל button
   with all common student/family/parent columns, RTL sheet.

### Added in the pre-year-advance session (migrations 041-044)

14. **Registration form emails** (mig 041): admin uploads PDF form(s) once in
   Settings→Email (`registration-forms` bucket, `reg_forms_files` setting);
   `/api/registration/send-forms` sends ONE email per recipient (father→
   candidate, deduped, `sleep(1200)`), tracked in `registration_form_emails`.
   Dialog batches client-side (default 50/send). History tab in the dialog.
15. **Registration document checklist** (mig 042/043): 6 doc_* booleans +
   bulk "המר את כל המתקבלים" button in קבלות; full-details + checklist reports
   (PDF cards / Excel) from `lib/registration-report.ts`; search box in קבלות.
16. **Registration years** (mig 044): see registrations concept above.
17. **Dormitory overhaul** (`/dormitory` + `/dormitory/manage`):
   ROOM_CAPACITY=5 (shows 5 names), "⚠️ חדרים חורגים" panel, wings by the
   room's MIDDLE digit (0-1 דרום · 2-3 צפון · 4-5 מזרח · 6-7 מזרח החדש),
   🛏️ beds-per-room report (print pairs wings 2/page), "הדפס מפה ריקה",
   multi-shiur filter, assigned/**unassigned** counters (ישיבה only, excl כולל),
   names sorted א-ב per room, map shows ALL statuses that hold a room.
   Manage: annual "שיבוץ שנתי" - ריקון פנימייה (typed "רוקן" + auto backup,
   clears ALL statuses, ישיבה only), ייבוא/ייצוא roster xlsx by stable `id`
   (`lib/dorm-roster.ts`), status filter to assign inactive/chizuk ahead.
18. **Student card**: 🪄 AI photo processing (same pipeline as registration,
   `student-photos` bucket) + searchable **FamilyPicker** (replaced the 700+
   family Select). `students/[id]` family match uses `idMatchVariants`.
19. **Per-shiur bulk Excel update** (`lists` → "עדכון לפי שיעור"): export a
   shiur's students with student+family fields + hidden `id`, edit offline,
   re-import to update (blank cells never wipe). `lib/student-bulk.ts`.
20. **Reports**: split-by-מקבילה (each parallel class its own page, label
   "שיעור א 1"), CustomReportBuilder multi-select shiur/status/institution,
   PhotosReport 4×4 (16/page) via Supabase render thumbnails
   (`lib/storage-image.ts`, onError → original). `Header` now has `no-print`.
21. **Duplicate families tool** (`/actions` → "משפחות כפולות"): union-find by
   normalized father ID (no leading zeros) or father phone+name; merges
   (moves students+graduates, fills empty fields, deletes dup); shows only
   groups with ≥2 families holding a student/graduate; "🗑️ נקה משפחות יתומות"
   deletes families with 0 students AND 0 graduates. `idMatchVariants` +
   `stripIdLeadingZeros` live in `lib/israeli-validators.ts` - reuse for any
   Israeli-ID matching. Merge scripts: `merge_alef_sibling_families.py`.
22. **מלגות module** (`/scholarships`, mig 056): 7 tabs - סקירה, יבוא ימות (xlsx
   upload → preview: מוכנים / שאלות לבירור / לא פעילים / לא מזוהים / כבר בחיוב →
   create batch; manual phone rows), ת"ז לא מזוהות (suggestions by phone / 1-digit
   typo / name, alias or one-off assign, ignore), הזנה ידנית (keyboard-first grid:
   amounts in a ref + memo rows, localStorage draft), דוח והדפסה (summary page +
   page per shiur, A4 landscape > 3 types, Excel, saved as run), סימון תשלום (per run,
   checkbox grid, arrows + space), סוגי מלגות (admin). Student card tab "מלגות"
   (ledger + running balance) and "יתרת מלגה פתוחה" in the directory drawer.
   Perms: canWrite = import/entry/payment, canGenerateReports = report,
   canDelete (admin) = delete batch / cancel payment / edit types.
   ימות API: `POST /api/scholarships/yemot-import` → `RenderYMGRFile?token=&wath=ivr2:/11/
   ApprovalAll.ymgr&convertType=json` (fields שלוחה/מערכת/טלפון שהתקשר/מס' זהות/שם מזהה/
   טלפון/שיעור/תאריך/שעה/תאריך עברי/ערך/שלוחה/הזמנה=record/סכום) → `yemotJsonToRows` →
   same parser. Token = `YEMOT_API_TOKEN` env var (never system_settings). Only stores
   calls (never batches); filtered to active ימות types' extensions (file has old tests
   from שלוחה 1). Daily via cron-sync when `yemot_auto_enabled`. Settings card
   `YemotSettings` (path, auto, connection test).
   **Workflow layout (2026-11-12)**: the page nav follows the work order — סקירה · ① קליטת
   זכאויות (sub-tabs: ימות / ת"ז לא מזוהות / הקלטות / חיובים·הזנה ידנית / חד פעמיים) → ② הפקה
   לתשלום (`report`) → ③ סימון תשלום (`payment`) · דוחות (`analysis`) · סוגי מלגות · מדריך
   (`guide`). Tab ids are still the `?tab=` param. `components/scholarships/workflow.ts`
   (`loadWorkflowStatus`) = what is waiting per step (pending calls, unmatched IDs, open
   entries not in any run, runs with unpaid checks) → nav badges + the overview board.
   `AnalysisTab` = read-only pivots (rows: type/shiur/month/batch/student × optional columns,
   by charge date or payment date, Excel with detail sheet, print); saves nothing. Entries
   closed by a 'transfer' payment are excluded there (the money is on the one-time item).
   `ReportTab` guards: "already in an earlier unpaid run" (double check) and "open entries
   before the date range"; date range is optional. `MarkPaymentTab`: run list shows what is
   left, defaults to the newest unfinished run, "הדפס שוב" reprints the saved run.
   `GuideTab` = the printable client guide — keep it in sync when the flow changes.
   **Minimum check (manager's rule, 2026-11-16)**: no check for less than ₪30 (`lib/scholarship-min.ts`,
   setting `scholarship_min_check`, editable in the report tab; 0 = off). In `ReportTab.generate`
   a student whose open sum in the report is below the minimum is auto-deferred (`held`) — nothing
   is deleted, the entitlement stays open. Accumulation needs no flag: an open, never-issued sum
   below the minimum from BEFORE the date range can only be "waiting", so it is pulled into the
   report automatically (`carry` / `carried`, tagged "➕ כולל … שהמתינו") and the student is issued
   once the total reaches the minimum. Older open sums at or above the minimum are still only
   reported by the "older" banner, as before. `workflow.ts`: `notInRun` no longer counts the
   accumulating ones (`accumulating`), so the overview does not nag about them.
   **Held flag (2026-11-17)**: a saved run remembers who it left out for the minimum in
   `scholarship_runs.filters.held_entry_ids` (JSONB, no migration). `generate` pulls every such
   entry that is still open and in no run's `entry_ids` into the NEXT report — in every mode
   (types / batch / dates) and across types — so 20 + 25 held in two runs become one check of 45
   even with nothing new. Deleting the run drops its flags (the heuristic above still catches
   single small sums). One-off repair for the first three issues, where everything was marked
   paid but checks under ₪30 were never written: `supabase/manual/2026-11-17_small_checks_*.sql`
   (check, then fix: deletes those payments, takes the entries out of the old runs, flags them
   held on the newest run) — tested on pglite with the real DDL; the manager runs it by hand.

23. **Certificates → Word** (`lib/cert-docx.ts` + `lib/cert-to-word.ts`): native RTL
   .docx built with jszip that reproduces the original Word certificates in
   `C:\yeshiva\Ishurim` (letterhead gap, בס"ד right, dates left, centered underlined
   אישור, signer block left; David 12pt navy). Same template as the editor (body /
   recipient / signer HTML → bold/underline/size/align/lists/tables). GOTCHAS (verified
   by rendering in Word): in bidi paragraphs `w:jc` left/right and `w:ind` left/right are
   LOGICAL (jc="left" = right edge); Latin runs need explicit `<w:rtl w:val="0"/>` because
   Normal defaults runs to RTL. Editor has "📝 בדיקה בוורד" (exports the unsaved draft).
   Placeholder dates render dd/mm/yyyy (`formatCertDate`).
   **Editor (2026-10-28)**: TipTap v3 (`components/settings/CertEditor.tsx`) on an A4 page —
   font/size(pt)/B/I/U/colour/align/lists/tables/undo + "הכנס שדה". Header is CONFIG
   (`certificate_templates.header_config`, mig 059, `lib/cert-layout.ts`: בס"ד/dates
   alignment, stacked/inline, weekday, yy/yyyy, title), NOT free HTML. Signer block: no
   alignment anywhere = classic left block, else exactly as aligned (same rule in
   `SignerBlock` and cert-docx). Stamp (`stamp_url`, `stamp_chinuch_url`) is separate from
   the signature: print = stamp only, email = stamp + signature; positions in mm in setting
   `cert_sign_layout`, dragged on the editor page.
   **חינוך students** (B&W digital letterhead): print AND Word carry `letterhead_chinuch_url` +
   chinuch signature + stamp (Word: floating pictures via `CertificateModel.images` /
   `CertWordImages`, letterhead behind text from 20mm down). Regular students: print = stamp
   only, Word = no pictures (they print on the pre-printed letterhead).

24. **ביקורת נוכחות** (`/attendance`, mig 061 + 062, built 2026-11-14) — surprise attendance audits
   of the Ministry of Religion. Yeshiva + kollel are counted TOGETHER; the inactive כולל של
   ר' יצחק פינקל is excluded (`lib/attendance.ts` `buildEligible`). Eligible list = DAT rows
   with entitlement 'זכאי' (setting `ministry_dat_data`, uploaded in פעולות → השוואה למשרדים;
   no direct connection to the ministry site — warn when the file is older than 30 days:
   readiness banner + dashboard row) matched to students by any ID (`idKeys`).
   Tabs: מוכנות (what to fix: not in system / not active / no phone / duplicate phone / no
   room / no ID scan; the four number cards open the list behind the number — search, print,
   Excel) · קבוצות (groups + leaders, below) · ביקורת (open form → live control
   room) · היסטוריה · הגדרות (ימות) ·
   מדריך (`GuideTab`, printable — keep in sync with the flow and the phone keys).
   Opening FREEZES the list into `attendance_audit_students` (snapshot of name/shiur/room/
   phone + a running code, 3 digits from 101, 4 when >899). Only one audit can be open
   (partial unique index). Kinds: real / practice / repeat (same rows as the parent, target
   95, `prev_missing`). Live state for EVERY screen (logged-in and public) comes from
   `GET /api/attendance/team/<access_token>` with header `x-audit-code` (service role, no
   ID numbers, 410 once closed), polled every 3s by `useAuditLive`
   (`components/attendance/live.tsx`: BigBoard, CallersList, PatrolList, MarkPanel, printed
   sheets). Public team page: `/g/audit/<token>` (one link + 4-digit code for the whole team).
   **Kosher-phone marking**: ימות API extension (`ext.ini`: type=api, api_link) →
   `/api/attendance/yemot/<secret>` (secret = HMAC of YEMOT_API_TOKEN, no new env var). The
   conversation is `lib/attendance-dialog.ts` (pure, data access injected — test it with a
   fake `DialogDeps`). Each question uses a NEW value name `<kind><n>` with a running n, so
   the latest answer is the highest n and its kind says what it answered (m marking, a menu,
   b minutes, r reason) — no call state on the server. Marking: code# = present, *code# =
   undo, 0# = last five, 8–9 digits = ת"ז. The SAME extension serves a missing student who
   calls back from his own phone (exactly one missing row has that phone): 1 = בדרך + minutes,
   2 = לא יכול → 1 מחוץ לעיר / 2 אחר, 9 = go to marking. A student can never mark himself
   present. "מחוץ לעיר" = call_status 'cant' with call_note starting `OUT_OF_TOWN`
   (`isOutOfTown`) — filter in the callers screen, counter on the board, sheet, history.
   The extension is
   written from the settings tab (`/api/attendance/setup`, refuses to overwrite a foreign
   extension without force, backs it up). **Robot**: `runRobot` → ימות `RunCampaign` with
   the template id in setting `attendance_robot_template` and `phones=` the missing ones
   (not "לא יכול", not "בדרך" until `comingUntil`; prev_missing first); manual button or auto every N minutes, driven by
   the open screens' `tick` and claimed atomically on `robot_last_run_at`.
   Creating the extension WORKS live (2026-11-15, extension 7) — but only since the route
   reads back with DownloadFile → GetTextFile and falls back from UploadTextFile to
   UpdateExtension (which creates the folder); a plain UploadTextFile to a new folder
   answered OK and wrote nothing readable. If ימות confirms neither, the settings tab shows
   the ext.ini lines to paste by hand + a check button (`confirm_extension`).
   **Robot modes** (setting `attendance_robot_mode`, chosen in the settings tab; `robotConfig`
   / `robotDial` in attendance-server): `tts` = ימות `SendTTS` reads the text in
   `attendance_robot_text` (default when nothing was chosen and no template is set) ·
   `template` = `RunCampaign` with the template's recording · `bridge` =
   `CallExtensionBridging` with `ivrPath=ivr2:/<ext>`: whoever answers lands in the marking
   extension and gets the personal menu in the same call (so the menu opens with the
   announcement). SendTTS / bridging take ≤500 numbers per request (chunked).
   The ימות syntax now comes from the OFFICIAL docs (API module topic 56, management API
   topic 55) — readable through the "Yemot MCP" connector's `read_doc` / `search_knowledge`
   tools (no login needed; `modules/api-56.md`, `modules/api-55.md`). Check there before
   writing any ימות parameter; do not write them from memory.
   LIVE STATE: the same code ran on a real ימות line in mosdot-app (the client's install,
   2026-11-24, practice audit): the marking extension answers, and the robot in `bridge` mode
   ("שיחה עם תפריט") recorded "בדרך · בעוד 7 דקות" from a real call — so a bridged call does
   identify the answering person. On THIS line (the yeshiva's) no practice audit was run yet,
   and `tts` / `template` modes were not heard anywhere (settings tab has a one-number test
   dial, `robot_test`).
   **`YEMOT_API_TOKEN` must be a permanent API KEY** (ימות site → אבטחה → ניהול מפתחות גישה):
   ימות cancelled the `number:password` kind. Which kind is set in Vercel here is unknown to
   Claude (never read it) — the manager checks.
   **The board shows the answers** (2026-11-24, from mosdot-app 97d0c1e; checked there in the
   browser on a real practice audit, desktop + phone — not opened here): `BigBoard` has five
   clickable cards (בדרך / לא יכולים / מחוץ לעיר / לא עונים / עוד לא ידוע) that open the list
   (name, phone, what he answered), "תשובות אחרונות" (last 12 by `call_at`) and a chart by hours
   (`Timeline`). `AnswerLine` (also in `CallersList`) always writes "נרשם ב־HH:MM · note · צפוי
   עד HH:MM", red once the hour passed and he was not marked. Only the LAST answer of each
   person is known (`call_at`), so the chart is by last answer.
   **Answer by a key INSIDE the campaign call** (2026-11-24, from mosdot-app 5c2d03c) —
   **UNVERIFIED, never seen on a real call, here or there.** ימות wrote a document for the
   manager ("קבלת וובהוק מקמפיין", not in the public docs; the Yemot MCP does not know it): a
   campaign template may have `<templateId>.ini` with `campaign_send_data_to_api=<url>`; after
   every call ימות POSTs form-data there (Phone — sometimes without the leading 0, DidNumber,
   CampaignID, CallType, KeystrokesPhones = the key pressed, TimeStartCall; `hangup=yes` is
   ignored). `lib/attendance-campaign.ts` + `/api/attendance/campaign/<secret>` (secret = HMAC
   of the token with another label than the extension's): the person is found by phone among
   the MISSING of the open audit; exactly one match → key 1 = `coming`, 2 = `cant`
   (`setCallStatus`, via `robot-key`). Always answers 200. Every request is kept (last 40) in
   setting `attendance_campaign_webhook_log` and shown with its raw fields in הגדרות → רובוט
   (template mode only) — that is how the manager checks it without Claude. Button "חבר את
   התבנית לקבלת תשובות" = action `connect_webhook` in `/api/attendance/setup`: UploadFile
   (multipart, path `<id>.ini`, then `ivr2:/<id>.ini`), other lines of the ini are kept; state
   `verified` (read back) / `written` (accepted, not readable) / `off`. Unknown: where the ini
   lives and whether it can be read back, what KeystrokesPhones really looks like, whether an
   unanswered call sends anything (so "לא ענה" is NOT set automatically), whether the template
   needs a setting to accept keys. Fix after the first real test call — in BOTH repos.
   **קבוצות ואחראים** (mig 062, tab "קבוצות", `SquadsTab`): the eligible list divided into
   standing groups — `attendance_squads` (name UNIQUE, `leaders` JSONB = up to 2 of
   `{student_id|null, name, phone}`) + `attendance_squad_members` (student_id PK → a student
   is in ONE group). The two leaders are the callers + patrol of their group. In code the
   word is "squad" — `grp` / `AuditGroup` already mean yeshiva/kollel, and "team" is the
   public link. Dividing: tick people → "add to this group", or `autoSquads` (by shiur / by
   neighbouring dorm rooms without splitting a room / by list order, max size). Leaders: ☆ on
   a member, or an outside person (name + phone). Reports: a sheet per group for its
   leaders, a groups summary, Excel. Opening an audit FREEZES the division like the rest of
   the list: `attendance_audit_students.squad` (the group's NAME) + `attendance_audits.squads`
   (`[{name, leaders}]`); nothing is sent when there are no groups, so the module works
   before mig 062. `syncAuditSquads` re-applies the current division to an OPEN audit
   (button in the tab). Live: `SquadPicker` + `filterSquad` narrow the callers / patrol lists
   and their sheets to one group (the board and marking stay whole; the public page remembers
   the choice in sessionStorage), the board has "חסרים לפי קבוצה", sheet kind `squads` = a
   page per group with who is missing now; history has a group filter + column + an Excel
   sheet per group. Eligible people who are not in the system cannot be assigned.
25. **Tuition split — additional payers** (mig 064, built 2026-11-25; NEVER SEEN IN A BROWSER
   and never run against real money yet — fix here after the manager's first use).
   `student_tuition` stays ONE main row per student (the family, the family's account).
   `tuition_extra_payers` adds payers on top: `payer_kind` parent | external, name / relation /
   ת"ז / phone, `payment_method` bank_ho | credit_nedarim | office, `monthly_amount`, the payer's
   OWN bank account or `nedarim_subscription_id`, `active`. Total = main + Σ active payers.
   Pure rules in `lib/tuition-payers.ts`, data in `hooks/useExtraPayers.ts` (loaders return []
   when the table is missing, so every screen works before the migration), UI
   `components/finances/ExtraPayersPanel.tsx` — in the student card tuition tab and behind the
   👥 button / chips on `/finances/monthly`.
   - **MASAV** (`/finances/tuition/masav`): each bank payer is his own line (his name, ת"ז,
     account, fixed amount) — `bankPayerCharged`: only while the student's main row is active,
     not past `tuition_active_until`, not in a freeze month. Additions / overrides belong to
     the family's line only. `masav_run_items.payer_id` + `payment_history.payer_id` (NULL =
     the family): `markItemsPaid` matches each line only against rows of the same payer, so a
     student can have two bank rows in a month.
   - **Credit**: the payer's HK is linked by search (any Nedarim HK) or created in
     `/finances/nedarim/new-hk?student=…&payer=…` (donor card = the payer; `link-new-hk` links
     the payer line, not the student). `sync-transactions` mirrors its charges into
     `payment_history` via `splitCreditCharge` (main rows + payer links of one HK).
     `suspend-hk { payer_id }` suspends a payer's HK; "shared" now also counts payer links.
   - **Monthly screen**: `MonthlyRow.extraPayers / extraTotal`; status `partial` ("◐ נגבה חלק")
     for a split student whose bank+credit parts did not all come in (`splitCollectionStatus`).
   - Dashboards (gauge target, forecast, by-method) and the tuition certificates add the payers.
   - Leaving: a payer's CREDIT HK is NOT stopped automatically — amber block at the top of
     `/finances/inactive-payers`. A freeze warns about it.
   - NOT handled: group override / `apply-hk-override` / `restore-hk-overrides` / freeze-hk /
     `charge-adjustment` for a payer's HK (main row only); returns-file import and "סמן קובץ
     ישן" match family accounts only (a payer's bounce is marked by hand in the returns list);
     `OverdueDebtorsCard` looks at the main row only; the payments list in the student card
     does not name the payer.

## Design system rules

When editing UI, follow the conventions established across the app:

- **Cards**: `bg-white rounded-2xl border border-slate-200/70 elevation-1`
- **Buttons**: use `<Button>` component (variants: primary/secondary/danger/ghost)
- **Pill filter tabs**: gradient-bg when active, white border when inactive
- **Headers**: serif (`font-family: 'Frank Ruhl Libre'`) for h2/h3 of page sections
- **Section accent**: small vertical gradient bar before section title
  `<span className="w-1 h-4 bg-gradient-to-b from-X to-Y rounded-full" />`
- **Tables**: header uppercase tiny tracking-wider, hover row bg-blue-50/40
- **Avatars**: photo if exists, else gradient initial colored by name hash
- **Empty states**: large emoji + slate-500 message + slate-400 hint
- **Forms**: Input/Select with label above; rounded-xl borders
- **Mobile-first**: every grid uses sm:/md:/lg: breakpoints
- **Hebrew-first**: `dir="rtl"` is global. Use `start`/`end` for
  margin/padding (logical) instead of `left`/`right`.

## Operational notes

### Running admin scripts (Python on Windows)
Use `urllib.request` + system cert store, NOT `supabase-py` (SSL fails on
Windows). Example pattern:
```python
HDR = {'apikey': KEY, 'Authorization': f'Bearer {KEY}'}
def req(method, path, body=None):
    data = json.dumps(body).encode() if body else None
    r = urllib.request.Request(f'{URL}/rest/v1{path}', data=data, method=method, headers=HDR)
    return json.loads(urllib.request.urlopen(r).read() or b'null')
```
Always wrap stdout as utf-8: `sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')`.

### Running migrations
- Open Supabase Dashboard → SQL Editor
- Paste contents of `supabase/migrations/0XX_name.sql`
- Run

### Type-check before commit
```bash
npx tsc --noEmit
```

### Git workflow
- Work directly on `main`
- Commit early, commit often - Vercel deploys ~30s after push
- Always include the `Co-Authored-By: Claude` trailer

## Known recurring issues / quirks

- **PostgREST 1000-row cap**: any large fetch needs `.range()` pagination
  (loop p=0..20, range(p*1000, p*1000+999), break when fewer rows return)
- **Empty string vs null for date columns**: Postgres rejects `''` for
  date/time/uuid. Sanitize before insert (see `useGraduates.sanitize`).
- **RTL drawer transitions**: don't rely on `translate-x` class names -
  set `style.transform` directly with `translateX(100%)` for slide-in
- **Hebrew names**: use full normalization (NBSP, gershayim variants,
  internal whitespace) when matching - see `MinistryCompareTab.normStr`
- **Storage buckets**: must be created in Supabase dashboard first,
  then their RLS policies applied via migration
- **Vercel body limit 4.5MB**: client-side downscale required for image
  uploads (see `photo-processor.ts`)
- **styled-jsx Rust parser panics on nested `@page` inside `@media`**:
  Error `styled_jsx-*/src/visitor.rs:597:44: called Option::unwrap() on a
  None value`. Workaround: use plain `<style dangerouslySetInnerHTML>`
  (not `<style jsx global>`) for any conditional `@page` rules — see
  landscape logic in `TestReportsTab.tsx` extended report.
- **date_of_birth `''` breaks `acceptAndConvert`**: the DATE column
  rejects empty strings. `useRegistrations.ts` coerces `date_of_birth`
  (and other nullable date/time/uuid fields) to `null` via `sanitize()`
  before insert — do the same in any new insert path.
- **Reverting accepted candidates**: use
  `scripts/revert_shiur0_to_registration.py` (dry-run by default; pass
  `--apply` and optionally `--delete-orphan-families`). Deletes the
  שיעור 0 student, resets the registration to `accepted`, and optionally
  cleans up families with no remaining students.
- **Date.now() / Math.random() forbidden in Workflow scripts** — pass
  timestamps via args.
- **Manager UX subtlety**: the secretary's name and email show as
  `user_email` in audit_log; secretary-activity page joins this nicely.
- **Israeli-ID matching MUST ignore leading zeros** (first/second '0' often
  not typed). Use `idMatchVariants(id)` with `.in('father_id_number', ...)`,
  never a raw `.eq`. Helpers in `lib/israeli-validators.ts`.
- **`families` are referenced by BOTH `students.family_id` AND
  `graduates.family_id`.** A family is only orphan/deletable when it has 0 of
  each. Conversion historically created duplicate empty families (~635 orphans
  cleaned once) - the duplicate-families tool handles both going forward.
- **Photo-heavy reports**: request Supabase render thumbnails
  (`storageThumbUrl`) with an `onError` fallback to the original object URL,
  else many large images fail to load / print blank.
- **Bulk email cadence + limits** (registration forms + graduate updates):
  server paces sends at `sleep(1200)` = ~50/min. Real ceilings, not the
  pacing: (1) **Gmail daily cap** — free @gmail.com ~500 recipients/day,
  Workspace ~2,000/day; exceeding → ~24h block + spam-reputation hit.
  (2) **Vercel function timeout per request** — Pro `maxDuration=300` →
  ~250 emails/click; Hobby 60s → ~45-50/click, rest silently unsent.
  Mitigation: `SendRegistrationFormsDialog` batches **client-side** (default
  50/send, sorted by name); on success it drops the sent ones from the
  selection and keeps failures selected for retry. Advise the user to wait
  ~1 min between batches. A `535-5.7.8 BadCredentials` SMTP error = wrong/
  expired Gmail **app password** in Settings→Email (needs 2FA + a 16-char
  app password), NOT a code bug.

## Verification policy

The project is a deployed Next.js app on Vercel. **Do NOT run a local
preview server** — verification happens in production on Vercel after the
push (~30 seconds). When `PostToolUse:Edit` hooks suggest preview_start,
acknowledge and skip with a one-line note like "מדלג על preview - הפרויקט
נפרס דרך Vercel ומאומת בפרודקשן".

## When the user asks for a new feature

1. Check if there's a similar existing feature to reuse patterns
2. Follow design system rules above
3. Add types to `src/lib/types.ts`
4. Create a hook in `src/hooks/` for data ops if needed
5. Create a page under `src/app/<route>/page.tsx`
6. **Gate writes with `<PageGuard requires="...">`**
7. If the data lives in a new table → write a migration in
   `supabase/migrations/` (next available number) with seeded RLS + updated_at trigger
8. If exposing in sidebar → add to `src/components/layout/Sidebar.tsx`
9. Type check + commit + push. Tell the user if a migration needs running.

## Don't do

- Don't write to `students.status` outside of normal lifecycle - the
  graduate auto-trigger fires
- Don't use raw `<table>` for app data - prefer `<Table>` from `components/ui`
  (printable reports CAN use raw `<table>` for full control)
- Don't translate hardcoded English strings - the app is Hebrew-only,
  English in code = developer-facing only
- Don't introduce new env vars without updating `.env.local.example`
- Don't make Manager role able to write — manager = read + reports only.
- Don't show Settings link in sidebar to non-admins.
- Don't run a local preview server — verify on Vercel after push.
- Don't auto-process photos — always require explicit user click on
  "🪄 עבד תמונה" (it costs Gemini credits).
