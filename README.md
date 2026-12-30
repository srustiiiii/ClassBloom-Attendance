# ClassBloom — Personal Attendance
Independent recreation inspired by the public ClassBloom page, not an export of its original source.

## Run
Open index.html in a modern browser or use `python -m http.server 8000` and visit http://localhost:8000.

## Publish
Upload index.html, style.css, app.js and this README to a GitHub repository. Under Settings > Pages, choose Deploy from a branch, main, /(root), and Save.

## Features
Subject attendance, present/absent marking and undo, weekly schedule, manual holiday list, local timetable uploads, semester settings, JSON backup export. Attendance and attachments are stored in browser localStorage, not synchronized. Holidays and schedules do not automatically calculate attendance. No backend or login. No original timetable or subject records were available; enter them manually. Backup export is provided, but importing backups is not implemented. Do not commit personal attendance backups or private timetable files to a public repository.
