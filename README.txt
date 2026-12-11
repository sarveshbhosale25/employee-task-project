PROJECTTRACK — EMPLOYEE TASK & PROJECT MANAGEMENT SYSTEM (REVIEW 4)
==================================================================

Standalone educational/internship demonstration prototype. This is not Petrofac internal software. Use dummy data only.

TECHNOLOGIES
- HTML5, CSS3, JavaScript
- Browser LocalStorage for demo data
- SessionStorage for demo login state
- Native .xlsx workbook export generated in-browser (no external library required)

HOW TO RUN
1. Extract this ZIP.
2. Open the extracted employee-task-project folder in Visual Studio Code.
3. Use Live Server on index.html, or open index.html directly in a browser.
4. Demo login: username admin | password 1234

FEATURES
- Login and logout
- Dashboard with project, employee and task statistics
- Project progress, overdue alerts and employee workload summaries
- Add, edit and delete projects
- Add, edit and delete employees, with duplicate-email validation
- Add, edit, delete, assign and filter tasks
- Task priority, due dates and overdue indicators
- Search and status/priority filters
- Recent activity log and dark mode preference
- Real .xlsx workbook export with Projects, Employees and Tasks worksheets
- Excel-friendly UTF-8 CSV export for tasks
- JSON data backup and restore from Reports & Backup
- Responsive layout for smaller screens
- Project date validation (end date cannot be before start date)

EXCEL EXPORT NOTE
The Excel report is a genuine .xlsx Open XML workbook. It contains three worksheets: Projects, Employees and Tasks, and opens directly in Microsoft Excel. The task CSV export is also retained and includes a UTF-8 BOM, explicit comma separator hint, quoted fields and safer spreadsheet cell handling. The task CSV export includes UTF-8 BOM, explicit comma separator hint, quoted fields and escaping for safer spreadsheet opening.

DEMO LOGIN
Username: admin
Password: 1234

IMPORTANT LIMITATIONS
- Front-end educational prototype; data is stored only in the current browser profile and is not shared across devices/users.
- Demo login is not production-grade authentication. Do not use real passwords or confidential company information.
- Sample names, clients and records are dummy data.
- JSON restore replaces current local project, employee and task records. Download a backup first.
- To reset demo data, open browser DevTools > Console and run: localStorage.clear(); sessionStorage.clear(); then refresh the page.
