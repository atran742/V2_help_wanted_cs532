# SignMeUp

An application which will help students and staff nagivate course registration, student records, class information, faculty information, and student grades

## Developed by the 'Help Wanted Team'

```
Project Manager: Isha Shekhar

Configuration Manager: Elijah Uy

Software Manager: Amy Tran

Database Manager: Natalie Petersen

Test Manager: Justin Ogden

Software Developer: Anirudh Jha
```

## File Structure

```
SignMeUp/
├── index.html
├── src/
│   ├── app.js
│   ├── data.js
│   ├── index.css
│   └── utils.js
├── backend/
│   ├── server.js
│   └── config/db.js
└── database/
    └── cs532_databasescript.sql
```

## Systems Architecture

![alt text](docs/Systems_architecture/Sw_arch_532.png)

## Quick start

The browser app loads records from the PostgreSQL API. Start the API and serve the project root over HTTP (for example, with the VS Code Live Server extension).

Create a repository-root `.env` file containing your PostgreSQL connection string:

```text
DATABASE_URL=your_postgresql_connection_string
```

```powershell
cd .\backend
npm install
npm start
```

Open the served `index.html` in a browser and sign in with an authorized database account. The frontend defaults to `http://localhost:3000` for the API. To use another API address, set `window.SIGNMEUP_API_BASE_URL` before `src/api.js` is loaded. Legacy database roles such as `Administrator` and `Professor` are normalized to the application’s `admin` and `faculty` roles. API sessions use bearer tokens and expire after eight hours or when the server restarts.

The app loads data using authenticated GET requests and persists supported changes through the write endpoints below. Login (`POST /api/authorizedusers/login`) and the health checks (`GET /health`, `GET /health/database`) do not require authentication. `GET /api/authorizedusers` is admin-only. Other API operations require a bearer token; writes also enforce role and record-level checks.

- Students: `/api/students` (`/students` remains as an alias), `/api/student-notes`, `/api/transcripts`, `/api/transfer-courses`
- Registration: `/api/departments`, `/api/courses`, `/api/prerequisites`, `/api/classes`, `/api/enrollments`
- Majors and minors: `/api/majors`, `/api/major-courses`, `/api/minors`, `/api/minor-courses`, `/api/major-advisors`, `/api/department-advisors`, `/api/approved-outlines`, `/api/outline-entries`, `/api/outline-history`, `/api/approved-minor-outlines`, `/api/minor-outline-entries`, `/api/minor-outline-history`
- Faculty: `/api/faculty`, `/api/faculty-teaching-departments`, `/api/qualified-faculty`
- Grades: `/api/grades`, `/api/course-comments`
- System: `/api/audit`

Letter-grade GPA points use A+/A/A- = 4.0, B+ = 3.7, B = 3.5, B- = 3.2, C+ = 2.7, C = 2.5, C- = 2.2, D+ = 1.7, D = 1.5, D- = 1.2, and F = 0. GPA is weighted by course units; credit/no credit and audit grades are excluded.

Supported writes:

- Admin-only `POST /api/courses` adds a catalog course; `POST /api/classes` adds a scheduled offering for an existing course. Schedule numbers are assigned automatically by a database sequence.
- Admin-only `POST /api/faculty` creates a faculty directory profile, and `PUT /api/faculty/:facultyId` updates an existing profile.
- Admin-only `POST /api/departments`, `/api/prerequisites`, `/api/majors`, `/api/major-courses`, `/api/minors`, `/api/minor-courses`, `/api/major-advisors`, `/api/department-advisors`, `/api/faculty`, `/api/faculty-teaching-departments`, `/api/qualified-faculty`, `/api/transcripts`, and `/api/transfer-courses` power the Academic Setup screen.
- Admin-only `DELETE /api/admin-records/:recordType` removes supported catalog, relationship, transcript, transfer-credit, course-offering, and account rows. Deletions are blocked when dependent records exist; supported types include `department`, `prerequisite`, `major`, `major-course`, `minor`, `minor-course`, `major-advisor`, `department-advisor`, `faculty`, `faculty-teaching-department`, `qualified-faculty`, `transcript`, `transfer-credit`, `course`, `class`, and `authorized-user`.
- `PUT /api/students/:studentId` updates student name parts (first and last required, middle optional) and record details; only admins and advisors may edit student records. `POST /api/students/:studentId/notes`
- `POST /api/enrollments`; `DELETE /api/enrollments/:studentId/:classId`
- `POST /api/approved-outlines`; `PUT /api/approved-outlines/:outlineId/approve`
- `POST /api/outline-entries`; `PUT` and `DELETE /api/outline-entries/:outlineId/:courseId` (deletion is recorded in outline history)
- `GET /api/approved-outlines` includes the approver's display name as `ApprovedByName`, falling back to the username when name parts are unavailable.
- Minor outlines use `POST /api/approved-minor-outlines`, `POST /api/minor-outline-entries`, `PUT` and `DELETE /api/minor-outline-entries/:outlineId/:courseId`, and `PUT /api/approved-minor-outlines/:outlineId/approve`. Advisors can manage only minors in their assigned departments and only for students declared in that minor; students can read only their own minor outline. Department assignments are administered through Academic Setup.
- `PUT /api/grades/:classId/:studentId`; `PUT /api/course-comments/:classId`
- `DELETE /api/grades/:classId/:studentId` clears a saved grade without dropping the student's enrollment.
- `POST /api/authorizedusers/create`; `PUT /api/authorizedusers/:accountNumber/password`; `DELETE /api/authorizedusers/:accountNumber`

New course IDs use the selected department code and a manually entered 3-digit number, separated by a space (for example, `CS 532`).

The database script in `database/cs532_databasescript.sql` creates the subsystem schemas and tables for a new PostgreSQL database.

See `docs/requirements/Implementation status.md` for the requirement-to-feature mapping and the remaining deployment boundaries.