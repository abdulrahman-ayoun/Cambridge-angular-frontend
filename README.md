# Cambridge accreditation system • Task 3

Continue the Task 2 Angular project using Node.js 24 and npm.

```sh
npm ci
npm start
```

Open http://localhost:4200 and select Admin. Run `npm test -- --watch=false` and `npm run build` for verification.

| Route | Page |
| --- | --- |
| / | Home |
| /training-centers | Public centers |
| /trainers | Public trainers |
| /admin | Dashboard |
| /admin/centers | Manage training centers |
| /admin/trainers | Manage trainers |
| ** | Not Found |

## Parts 1–6 completed

- [x] Public and admin routing with active links and a shared outlet
- [x] Root services with shared in-memory signals
- [x] Dynamic dashboard
- [x] Center management with reactive forms
- [x] Trainer management with validated center IDs
- [x] Public listings with name search and accreditation filters

The dashboard counts individual accreditation statuses. Initially 6 of 8 centers and 7 of 9 trainers are active. Only 5 trainers have both an active status and an active center. Withdrawing a center preserves trainer records and their own statuses. Use Edit to restore accreditation. Reloading resets all changes. No login, route guards or server storage are included.

## Part 7 • Testing and validation

All 17 checklist items passed. Chromium checks covered public routes, direct admin URLs, unknown routes, dashboard counts before and after additions, creating and editing both record types, public visibility, withdrawal confirmation, retained inactive records, and hiding trainers when their center becomes inactive. Required fields produced validation messages. Mixed-case searches worked and navigation preserved in-memory changes without a reload. Pages were checked for horizontal overflow at 360, 768 and 1280 pixels. All 16 automated tests passed, including rejection of invalid center IDs. The production build succeeded.
