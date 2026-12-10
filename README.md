![Employee Time Tracker banner](assets/readme/banner.png)

# Employee Time Tracker

![Language: Python 3.8+](https://img.shields.io/badge/Language-Python_3.8+-3F3A7A?style=flat-square) ![Platform: Windows](https://img.shields.io/badge/Platform-Windows-3F3A7A?style=flat-square) ![Edition: Sample](https://img.shields.io/badge/Edition-Sample-3F3A7A?style=flat-square) ![Status: Complete](https://img.shields.io/badge/Status-Complete-3F3A7A?style=flat-square)

A desktop application that records when employees start and finish work. It displays live timers, stores every shift and prints a receipt when someone clocks out.

## Overview

Small businesses often record working hours on paper, which makes totals slow to calculate and easy to dispute. This application replaces the paper sheet with one window. An employee selects a name and clocks in, and the application handles the timing, storage and printed proof.

This is a sample edition. It runs entirely on one computer and does not require an internet connection, an account or a database server.

## Features

- **One-click clock in and clock out** for each employee.
- **Live timers** that update every second.
- **Automatic saving,** so running shifts continue correctly after the application is closed and reopened.
- **Printed receipts** sized for a narrow receipt printer.
- **Searchable history** by month or by exact date, with total hours.
- **Printed reports** for any employee and period.

## Screenshots

The main window, showing two employees at work:

![Employee list with status and live timers](assets/readme/main-window.png)

| Shift history with total hours | Printed receipt |
| --- | --- |
| ![History window listing seven shifts](assets/readme/history-window.png) | <img src="assets/readme/receipt.png" alt="Receipt showing clock-in time, clock-out time and hours worked" width="260"> |

*The shifts shown are sample data.*

## How it works

```mermaid
flowchart TD
    A[Select an employee] --> B{Choose an action}
    B -->|Clock In| C{Already clocked in?}
    C -->|Yes| D[Show a warning]
    C -->|No| E[Store the start time<br/>in timers.json]
    B -->|Clock Out| F{Timer running?}
    F -->|No| D
    F -->|Yes| G[Calculate the hours worked]
    G --> H[Save the shift in<br/>employee_data.json]
    H --> I[Create a PDF receipt]
    I --> J[Send it to the default printer]
    B -->|View History| K[Filter by month or date]
    K --> L[Show the shifts and total]
```

The application stores the **time at which a shift started**, not a running count. Hours are calculated from the start and end times, so closing the application does not affect the result.

## Code walkthrough

The program is contained in `app.py` and divided into labelled sections.

| Section | Main functions | Responsibility |
| --- | --- | --- |
| Save and load | `save_data`, `load_data`, `save_timers`, `load_timers` | Read and write the two JSON files |
| Timers | `start_timer`, `stop_timer` | Begin and complete a shift |
| Printing | `print_receipt`, `print_filtered_report`, `_send_to_printer` | Create a PDF in memory and print it |
| History | `show_history`, `search_records` | Search and total previous shifts |
| Main window | `main`, `update_treeview`, `on_select` | Build the window and refresh the list |

**Hours are calculated from two timestamps.** Subtracting them gives a duration in seconds, which is converted to hours and rounded to two decimal places:

```python
hours_worked = (end_time - start_time).total_seconds() / 3600

employee_data[employee].append({
    "start": start_time.strftime("%Y-%m-%d %H:%M:%S"),
    "end":   end_time.strftime("%Y-%m-%d %H:%M:%S"),
    "hours": round(hours_worked, 2)
})
```

**The list refreshes itself.** After redrawing the table, `update_treeview` asks the window to call it again in 1,000 milliseconds. The interface remains responsive because the program does not pause between updates.

**A date search accepts two formats.** `12` matches all of December, and `12-09` matches 9 December. Leaving the field empty shows every shift.

**Receipts are built in memory.** ReportLab draws the PDF, the program writes it to a temporary file, SumatraPDF prints it, and the temporary file is then removed.

| Data file | Contents | Location |
| --- | --- | --- |
| `employee_data.json` | Completed shifts | Beside `app.py`, or in the user's home folder when running the `.exe` |
| `timers.json` | Shifts in progress | Same location |

## Getting started

### Requirements

- Windows
- [Python 3.8 or later](https://www.python.org/downloads/), unless the packaged `.exe` is used
- [SumatraPDF](https://www.sumatrapdfreader.org/download-free-pdf-viewer), for printing only, installed at `C:\SumatraPDF\SumatraPDF.exe`

### Run from source

```bash
git clone https://github.com/Ibrahim-Amro/Hours-counting-Sample.git
cd Hours-counting-Sample
pip install reportlab
python app.py
```

### Run the packaged version

Download and open `Hours counting SAMPLE.exe`. Windows may display a warning because the file is not digitally signed.

### Change the employee list

Edit the `employee_names` list near the top of `app.py`:

```python
employee_names = ["First employee", "Second employee"]
```

## Testing

The repository does not include automated tests. To check the main functions manually:

1. Clock an employee in, then close and reopen the application. The timer should still be running.
2. Clock the employee out and confirm the recorded hours in **View History**.
3. Search by month and by date, and confirm that the total changes.

## Limitations

- **There are no passwords.** Any user can clock any employee in or out.
- **Printing is available on Windows only,** and the SumatraPDF path is fixed. Without SumatraPDF, shifts are still saved and an error message is shown.
- **The on-screen timer restarts after 24 hours.** The recorded hours remain correct.
- **The row highlight disappears at each refresh.** The buttons continue to act on the last employee selected.
- **`requirements.txt` is a written guide,** not a pip file. Install ReportLab with the command above.

## Credits and licence

Created by Ibrahim Amro. PDF generation by [ReportLab](https://www.reportlab.com/) and printing by [SumatraPDF](https://www.sumatrapdfreader.org/). This repository does not currently include an open-source licence.

## More projects

| Project | Summary | Technology |
| --- | --- | --- |
| [ArduLab 3D](https://ia582.brighton.domains/ardulab/) (live site) | Virtual Arduino laboratory that runs in the browser | JavaScript, three.js |
| [Observatory](https://github.com/Ibrahim-Amro/Observatory-Browser-Privacy-Lab) | Interactive lesson on what websites can observe | JavaScript, PHP |
| [Pre-Shipment](https://github.com/Ibrahim-Amro/pre-shipment-prototype) | Workspace for user acceptance testing | JavaScript, Node.js |
| [Auto Reject Cookies](https://github.com/Ibrahim-Amro/Additional-Cookies-Auto-Reject) | Browser extension that declines optional cookies | JavaScript |
| [Contactless ATM Simulator](https://github.com/Ibrahim-Amro/Contactless_ATM_Simulator_Group_project) | Desktop ATM with NFC card sign-in | Java, JavaFX, MySQL |
| [NFC Card Reader](https://github.com/Ibrahim-Amro/APK_NFC_Reader) | Android companion app for the ATM | Java, Android |
| [AI Gmail](https://github.com/Ibrahim-Amro/AI-Integrated-in-Gmail-Pfizer-Hackathon-2026) | Inbox triage and follow-up dashboard | Python, Streamlit |
| [Driving Test Slot Checker](https://github.com/Ibrahim-Amro/UK-Driving-Test-Finder) | Archived study in browser automation | JavaScript |
| [Employee Time Tracker](https://github.com/Ibrahim-Amro/Hours-counting-Sample) | Clock-in application with printed receipts | Python, Tkinter |
| [Store Inventory](https://github.com/Ibrahim-Amro/Store-Inventory) | Stock management application | Java, JavaFX, MySQL |

---

**Ibrahim Amro** · BSc (Hons) Computer Science with Artificial Intelligence, University of Brighton · [GitHub](https://github.com/Ibrahim-Amro) · [LinkedIn](https://www.linkedin.com/in/ibrahimamro/)
