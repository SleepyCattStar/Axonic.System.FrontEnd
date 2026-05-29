# ⚡ Axonic Frontend

This is the **frontend dashboard** for Axonic — a real-time system monitoring and process management tool built with React + Vite.

It displays:
- CPU / RAM / Disk usage
- Network throughput
- GPU stats
- Process monitoring
- Performance analytics
- Thermal data (CPU / SSD)
- System alerts

---

# 🧠 IMPORTANT: How This App Works

This frontend **DOES NOT include a backend server.**

Instead, it connects to a **local backend agent (EXE)** running on the user's machine.

---

# 🔗 Backend Requirement

To make this frontend work, you MUST run the Axonic backend agent.

### 👉 Download Backend (Required)

Go to the GitHub Releases page:

👉 https://github.com/SleepyCattStar/Axonic.System.FrontEnd/releases

Download and run the latest `.exe`.

This EXE:
- collects system metrics using `psutil`
- runs a local FastAPI server
- exposes endpoints like:
  - `/api/system-stats`
  - `/api/processes`
  - `/api/history`
  - `/api/gpu`
  - `/api/temperature`

---

# 🔌 Backend Setup (Required)

Backend source:
https://github.com/SleepyCattStar/Axonic.System

---

## ⚙️ Option 1 — Use Prebuilt EXE (Recommended)

Download from Releases and run:
Axonic.Engine.exe
This starts backend at: <href> http://127.0.0.1:8000 </href>

Then open the Vercel frontend.

---

## ⚙️ Option 2 — Run from Source

[Source here](https://github.com/SleepyCattStar/Axonic.System/tree/main/backend)

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Create `run.py`
```python
import uvicorn
import webbrowser
import threading
from app.main import app

FRONTEND_URL = "https://axonic-system-front-end.vercel.app/"

def open_frontend():
    webbrowser.open(FRONTEND_URL)

if __name__ == "__main__":
    threading.Timer(1.5, open_frontend).start()

    uvicorn.run(
        app,
        host="127.0.0.1",
        port=8000,
        reload=False
    )
```
### 3. Choose Your Execution Path

Once your dependencies are installed and `run.py` is ready, choose one of the options below depending on how you want to run the backend:

#### 📂 Option A — Run for the time being (Development/Testing)
Use this option if you just want to spin up the server quickly without compiling anything. This requires Python to be active in your terminal.

```bash
python run.py
```
*This will start the Uvicorn server on `127.0.0.1:8000` and automatically open your hosted frontend dashboard in your default browser after a brief delay.*

---

#### 📦 Option B — Build a standalone executable (Keep it permanently)
Use this option to package the entire FastAPI backend into a single, standalone binary (`.exe` on Windows or native executable on Linux). Once built, you can run it instantly without needing Python or your virtual environment.

1. Install PyInstaller inside your virtual environment:
   ```bash
   pip install pyinstaller
   ```

2. Run the compiler command (includes hidden imports required by Uvicorn):
   ```bash
   pyinstaller --onefile --name Axonic.Engine.Backend --hidden-import=uvicorn --hidden-import=uvicorn.logging --hidden-import=uvicorn.protocols.http.httptools_impl run.py
   ```

3. Locate your executable inside the newly generated `dist/` directory:
   ```bash
   cd dist/
   ```
   *Now you just need to double-click it to start the background engine, then navigate to your online dashboard URL.*

---

## ⚠️ Troubleshooting: "Windows protected your PC"

If you are running the pre-compiled `.exe` version of the backend on Windows, you may see a blue screen from Microsoft Defender SmartScreen saying **"Windows protected your PC"** when you double-click the file.

### Why does this happen?
The backend engine is compiled into a standalone executable using a tool called `PyInstaller`. Because this is an independent, open-source project, the `.exe` does not carry an expensive enterprise code-signing certificate. By default, Windows flags any newly downloaded, unsigned executable as an "unrecognized app" as a safety precaution. 

### How to allow the app to run:
1. On the blue SmartScreen popup, click the **More info** text link just below the warning paragraph.
2. A new button will appear at the bottom right. Click **Run anyway**.
3. *(Note: If the Windows Firewall asks for network access when the terminal opens, click **Allow access** so the backend can successfully communicate with your local dashboard).*



---






