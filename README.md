# Exam Seat Arrangement

**Smart • Simple • Efficient** — a free, offline exam seating planner for colleges.

![Exam Seat Arrangement](img/og-image.png)

**Open the tool:** https://examseatarrangement.github.io/

The tool seats every student in the exam halls by itself, so that students writing the same subject do not sit next to each other. It then gives you the hall seating charts, notice board lists, attendance sheets and question paper counts as Excel, PDF or a printout.

Everything runs inside one HTML file in your browser. Nothing is installed, nothing is uploaded, and it keeps working without internet.

---

## Features

- **Students, subjects and halls**
  - Add them one by one, or upload many at once from Excel / CSV.
  - Roll No Upload: one subject per sheet, or per Roll No heading.
  - Minor and Honour lists are read even when the subject is only a title line above the roll numbers.
- **Seating patterns**
  - ABCABC, ABAABA, ABAB, A0A (0 = seat left empty) and custom patterns.
  - No same subject side by side.
  - Pattern, direction and custom seats per hall, or for many ticked halls at once.
- **Batches**
  - Each subject can be split by batch for common papers.
  - Back-paper students are seated with their own branch.
  - Batch names are worked out from the roll numbers and can be corrected in Batch Manager.
- **Hall Layout**
  - See and change every seat, and block seats or whole rows / columns.
  - Seat many students at once.
  - One colour per batch.
  - **Absent marking**: tap a seat to mark the student ABSENT.
- **Reports (Excel, PDF, Print)**
  - Seating Arrangement (for the hall door) and Notice Board list.
  - Absent Marking Sheet and Attendance Sheet (name and signature).
  - Question Paper Summary and Question Paper Requirement List (one table on A2).
  - Certificate of Receipt of Answer Books and Answer Book Details. Permanent absentees are found automatically. Absentees marked in Hall Layout and the answer-book count (total − absent) are filled in.
  - Minor mode: reports grouped subject by subject.
- **Other**
  - Excel Backup and Restore.
  - Undo / Redo.
  - Optional institution logo on every report.
  - Built-in user manual with pictures, in Malayalam and English (PDF).

## How to use

1. Open https://examseatarrangement.github.io/ in Chrome, Edge, Firefox or Safari. A laptop or desktop is easiest.
2. **Setup:** exam details → subjects → students → halls → choose a pattern → **Assign ALL**.
3. **Hall Layout:** check the seats and change them if needed.
4. **Export / Reports:** download or print the reports.
5. Take an **Excel Backup** before closing the page.

For step-by-step help with pictures, open the **📖 User Manual** tab inside the tool (Malayalam / English).

### Use it offline

Save `index.html` to your computer and open it by double-clicking. It works the same way without internet.

## Privacy and security

- **Your data stays with you.** No data leaves your computer: there is no server, no account, no cookies and no tracking.
- **Nothing is kept in the browser.** Reloading the page clears everything, so use **Excel Backup** to keep an arrangement and **Restore** to bring it back.
- **Strict security settings.** A strict Content Security Policy blocks all network access, and every input is checked and cleaned.

## Files in this repository

| File | Purpose |
|---|---|
| `index.html` | The complete tool (app, libraries and user manuals in one file) |
| `img/og-image.png` | Picture shown when the link is shared (WhatsApp, Facebook, etc.) |
| `robots.txt`, `sitemap.xml` | For search engines |
| `LICENSE` | MIT License |

## Third-party libraries

These libraries are bundled inside `index.html`, each under its own license:

- [SheetJS Community Edition](https://sheetjs.com) 0.20.3 — Apache License 2.0
- [jsPDF](https://github.com/parallax/jsPDF) 4.2.1 — MIT License
- [html2canvas](https://html2canvas.hertzen.com) 1.4.1 — MIT License

## License

Released under the [MIT License](LICENSE). Copyright © 2024–2026 Machinist Hands.

Created by **Machinist Hands** — https://machinisthands.blogspot.com

---

### മലയാളം

പരീക്ഷാ ഹാളുകളിൽ വിദ്യാർത്ഥികളുടെ സീറ്റ് തനിയെ ക്രമീകരിക്കുന്ന സൗജന്യ ടൂളാണിത്. ഒരേ വിഷയം എഴുതുന്നവർ അടുത്തടുത്ത് ഇരിക്കില്ല. സീറ്റിംഗ് ചാർട്ട്, നോട്ടീസ് ബോർഡ് ലിസ്റ്റ്, ഹാജർ ഷീറ്റ്, ചോദ്യപേപ്പർ എണ്ണം, ഉത്തരക്കടലാസ് സർട്ടിഫിക്കറ്റ് എന്നിവ Excel, PDF, Print ആയി കിട്ടും.

ഇന്റർനെറ്റ് ഇല്ലാതെയും പ്രവർത്തിക്കും. വിവരങ്ങൾ ഒന്നും പുറത്തേക്ക് പോകില്ല. ചിത്രങ്ങൾ സഹിതമുള്ള മലയാളം മാനുവൽ ടൂളിനുള്ളിലെ **📖 User Manual** ടാബിൽ ഉണ്ട്.
