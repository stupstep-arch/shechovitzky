# ארכיטקטורה: אפליקציה #3 (שיבוץ לצוותים), `6ae8d02ccaa974d3d5988566`

## מבנה תיקיות

```
base44/
  config.jsonc                 # site: install/build/serve commands, outputDirectory ./dist
  entities/*.jsonc             # סכמות נתונים (ראו למטה)
  functions/<name>/entry.ts    # פונקציות Deno, export default async function(req)
  shared/teamRegistration.ts   # קטלוג צוותים לשרת + loadTeamCounts()
  workflows/*.jsonc            # אוטומציות (trigger → invoke_backend_function)
src/
  App.jsx                      # כל הנתיבים (React Router)
  api/base44Client.js          # createClient() של ה-SDK
  lib/
    AuthContext.jsx            # מצב התחברות, isLoadingPublicSettings, authError
    SiteSettingsContext.jsx    # טקסטים וצבעים הניתנים לעריכה + override לקטגוריות
    teamsData.js               # TEAMS לתצוגה (שם, מוביל, תיאור, שכבות, צבע, אייקון)
    categoriesData.js          # קטגוריות ופרויקטים לטופס שיבוץ הסגל
  pages/                       # Home, AdminTeams, Admin, StaffPlacement, StaffSurvey, Login…
  components/
    teams/                     # TeamsIntro, TeamCard, TeamRegistrationDialog
    staff/                     # StaffPlacementForm, StaffSurveyForm
    landing/                   # Hero, Header, Footer, RegistrationForm (ישן) וכו׳
    admin/CategoriesEditor.jsx
    ui/                        # shadcn/ui (לא עורכים אלא אם צריך)
```

## נתיבים (`src/App.jsx`)

| נתיב | דף | גישה |
|---|---|---|
| `/` | `Home`: כרטיסי 10 הצוותים, סינון לפי שכבה, דיאלוג הרשמה ומונה תפוסה | ציבורי |
| `/staff` | `StaffSurvey`: סקר סגל (6 שאלות רב-ברירה) | ציבורי |
| `/staff-placement` | `StaffPlacement`: תיקוף תכנים ושיבוץ סגל | ציבורי |
| `/admin` | `Admin`: עריכת טקסטים, צבעים וקטגוריות (`SiteSettings`) | `ProtectedRoute` (מחובר) |
| `/admin/teams` | `AdminTeams`: טבלת הרשמות, סינון לפי צוות ויצוא CSV | `ProtectedRoute` + בדיקת `role === 'admin'` |
| `/login`, `/register`, `/forgot-password`, `/reset-password` | אימות | ציבורי |

## ישויות

| ישות | שדות עיקריים | RLS |
|---|---|---|
| `TeamRegistration` | `first_name`, `last_name`, `grade`, `role_type` (`cadet`/`staff`), `team_id`, `team_name` | create לכולם; read/update/delete ל-admin בלבד |
| `StaffPlacement` | `full_name`, `phone`, `project_responses[]` (project_id, feedback, wants_to_lead), `new_project_proposals[]`, `help_methods[]`, `help_lecture_topic`, `help_other_text` | create לכולם; השאר ל-admin |
| `StaffSurvey` | `is_anonymous`, `identifier_name`, `q1_skills[]`…`q6_involvement[]` + `qN_other` | לא מוגדר בקובץ |
| `Registration` (ישן, מאפליקציה #1) | `full_name`, `grade`, `phone`, `is_anonymous`, `q1_tools`…`q6_activities[]` | לא מוגדר בקובץ |
| `SiteSettings` | רשומה יחידה: כל מפתחות `DEFAULTS` ב-`SiteSettingsContext.jsx` + `categories_data` (JSON) + 6 צבעים | לא מוגדר בקובץ |
| `User` | `role`: `admin` / `user` | ברירת מחדל של Base44 |

## פונקציות backend

| פונקציה | נקראת מ- | מה עושה |
|---|---|---|
| `getTeamCounts` | `Home` | `aggregate` לפי `team_id`, מחזירה `{counts, total}` |
| `submitTeamRegistration` | `TeamRegistrationDialog` | מוודאת שם, צוות ושכבה מול `TEAM_CATALOG`, יוצרת רשומה, מחזירה ספירות מעודכנות ושולחת מייל HTML גיבוי לכל admin |
| `submitStaffPlacement` | `StaffPlacementForm` | יוצרת `StaffPlacement` ושולחת מייל גיבוי ל-admins |
| `submitStaffSurvey` | `StaffSurveyForm` | יוצרת `StaffSurvey` ומייל |
| `submitRegistration` | `RegistrationForm` (ישן) | יוצרת `Registration` ומייל |
| `getRegistrationCount` | `Header` (ישן) | ספירת `Registration` ייחודיים (dedupe לפי טלפון ושם) |
| `sendResultsSummary` | workflow | מייל סיכום של כל `Registration` |

גרסאות ה-SDK בפונקציות לא אחידות (`npm:@base44/sdk@0.8.44` / `0.8.54`) לעומת `^0.8.59` ב-frontend. כשנוגעים בפונקציה כדאי לשקול יישור, אבל לא כחלק משינוי אחר.

## זרימת הרשמה לצוות

```
Home ──getTeamCounts──▶ counts
TeamCard (סינון לפי isGradeEligible) ──click──▶ TeamRegistrationDialog
  └─ functions.invoke('submitTeamRegistration', {first_name,last_name,grade,role_type,team_id})
       ├─ ולידציה מול shared/teamRegistration.ts
       ├─ TeamRegistration.create (asServiceRole)
       ├─ loadTeamCounts → {counts,total}
       └─ Core.SendEmail לכל admin (best-effort, כשל לא חוסם)
  ◀─ {success,id,counts,total} → עדכון המונים + prefill לפרטים להרשמה נוספת
```

## צוותי המשימה (`id` הוא מפתח קבוע!)

| id | שם | שכבות |
|---|---|---|
| `mamriim_carmiel` | ממריאים לכרמיאל | כל השכבות |
| `core_setup` | גרעין ההקמה | י״א, י״ד |
| `cadet_motivation` | מוטיבציית שוחרים | י״ב, י״ג |
| `right_marker` | סמן ימני | כל השכבות |
| `safety` | בטיחות | כל השכבות |
| `instruction_innovation` | חדשנות בהדרכה | י״ג, י״ד |
| `budget` | ניהול תקציבים | כל השכבות |
| `command_skills` | מיומנויות בפיקוד והדרכה | כל השכבות |
| `pitching` | פיץ׳ יזמים להתייעלות | י״ב, י״ג, י״ד |
| `newsletter` | נויזלטר ועיתון בית הספר בדיגיטל | י׳, י״א |

אנשי סגל (`role_type: 'staff'`) זכאים לכל צוות, והשכבה שלהם נשמרת כ-`'סגל'`.
