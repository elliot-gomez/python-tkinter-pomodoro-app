# Pomodoro Timer App (Tkinter)

A simple, distraction-free Pomodoro timer built with Python and Tkinter. It automates 25-minute work sessions followed by 5-minute short breaks, with a 20-minute long break every 4 sessions. Clean UI, one-click start/reset, and visual progress marks for completed sessions.

## Features
- Auto-cycling Pomodoro sessions (25/5 with a 20-minute long break every 4th work session)
- One-click **Start** and **Reset**
- Large, readable countdown display
- Session progress indicators (check marks) for completed work intervals
- Easily configurable durations and theme colors via constants

## Tech
- **Python 3.9+**
- **Tkinter**

## Installation
### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/pomodoro-focus-timer-tkinter.git
cd pomodoro-focus-timer-tkinter
```

### 2. (Optional) Create a virtual environment
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```

### 3. Install Tkinter if needed
Most systems include Tkinter with Python. If you see an import error:
- **Ubuntu/Debian**
  ```bash
  sudo apt-get update && sudo apt-get install -y python3-tk
  ```
- **Fedora**
  ```bash
  sudo dnf install -y python3-tkinter
  ```
- **macOS/Windows**
  Usually no extra steps required if using the official Python installer from python.org.

## How to Run
```bash
python main.py
```

## Usage
1. Click **Start** to begin a 25-minute work session.
2. The app automatically transitions to a **5-minute short break**.
3. After four work sessions, it triggers a **20-minute long break**.
4. Click **Reset** at any time to stop the timer and clear progress marks.

## Configuration
Open `main.py` and adjust these constants to fit your workflow:
```python
WORK_MIN = 25         # minutes for work session
SHORT_BREAK_MIN = 5   # minutes for short break
LONG_BREAK_MIN = 20   # minutes for long break

# Optional: tweak theme
PINK   = "#e2979c"
RED    = "#e7305b"
GREEN  = "#9bdeac"
YELLOW = "#f7f5dd"
FONT_NAME = "Courier"
```

## Assets
The UI references a tomato image:
```
./bin/data/tomato.png
```
Make sure this file exists at that path. You can replace it with any 200x224-ish PNG if you’d like a different look.

## Notes
- The countdown uses `window.after(...)` so the UI remains responsive.
- Session progress marks appear beneath the timer after each completed work interval.
- If you prefer shorter practice rounds, set `WORK_MIN` to a smaller number (e.g., `1`) while testing.

## Troubleshooting
- **`_tkinter.TclError: couldn't open "./bin/data/tomato.png"`**
  Verify the image path exists relative to where you run the script.
- **`ModuleNotFoundError: No module named '_tkinter'`**
  Install the Tkinter package for your OS (see Installation).
- **Window not showing on macOS (rare)**
  Ensure you’re running with the official Python.framework build from python.org.

## License
MIT
