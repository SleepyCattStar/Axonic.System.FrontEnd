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

👉 https://github.com/SleepyCattStar/Axonic.System.Frontend/releases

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

# 🔌 Backend Source Code

The backend implementation is open-source here:

👉 https://github.com/SleepyCattStar/Axonic.System

---

