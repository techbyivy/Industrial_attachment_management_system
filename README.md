# Industrial Attachment Management System (IAMS)

Full-stack web app for Murang'a University industrial attachment: student registration, assumption of duty, e-logbook, reports, and grading by company and university supervisors.

## Demo accounts (for portfolio visitors)

Password for every demo role is `Demo@1234`.

| Role | Username |
| --- | --- |
| Student | `SC232/DEMO/2022` |
| Admin | `admin` (password only; username is fixed) |
| Company supervisor | `company.demo@iams.dev` |
| Visiting supervisor | `lecturer.demo@iams.dev` |

The sign-in page has **Use demo** buttons that fill these credentials. The demo student already has assumption-of-duty, week-1 logbook, supervisor assignment, and sample grades.

## Local development

1. Create the MySQL database, then copy `backend/.env.example` to `backend/.env` and set `MYSQL_*`.
2. Install and start the API:

```bash
cd backend
pip install -r requirements.txt
python init_db.py
python app.py
```

3. Start the React app:

```bash
cd frontend
npm install
npm start
```

The UI uses `http://http://localhost:3000` in development.


## Portfolio blurb

**IAMS** is a role-based industrial attachment portal (React + Flask + MySQL). Students submit assumption of duty and weekly logbooks; company and university supervisors grade performance; admins assign lecturers. Live demo accounts are on the login screen.

