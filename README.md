# NEXUS – Industrial Signal Intelligence & Digital Twin

**Tagline:** *See the Signal. Understand the Network. Predict the Failure.*

NEXUS is a 100% software-based industrial communication simulation, digital twin, signal processing, and local AI fault intelligence platform designed for industrial communication analysis and engineering demonstrations.

> **Simulation Notice:** All device telemetry, RS-485/Modbus-inspired protocol frames, channel metrics, and diagnostic outputs are software-simulated. No physical sensors, Arduino, ESP32, or external hardware are required.

---

## Architecture

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Recharts, React Flow (`@xyflow/react`), Lucide Icons, Framer Motion
- **Backend:** Python 3.11, FastAPI, Uvicorn (REST + WebSocket `/ws/telemetry`), NumPy, Pandas, SciPy, Scikit-learn, ReportLab, SQLite (`backend/nexus.db`)
- **MATLAB Integration:** Includes 7 `.m` signal-processing scripts in `backend/matlab_scripts/`. At startup, `backend/engine/matlab_bridge.py` checks for `matlab.engine` and a licensed MATLAB runtime; when unavailable, it executes the verified Python/NumPy/SciPy equivalent and truthfully reports `Python NumPy/SciPy (MATLAB Fallback)` in the UI.

## Modules

1. **Command Center** — Live KPIs (Network Health %, Active Devices, Messages, PDR, Latency, SNR, BER, Anomalies), real-time trend charts, device status distribution, fault alerts, and live event feed.
2. **Digital Twin Network Studio** — Interactive React Flow industrial topology (`SCADA-01`, `GATEWAY-01`, `PLC-01`, `PLC-02`, `SENSOR-01`, `SENSOR-02`, `MOTOR-01`), animated Green/Amber/Red links, click-to-inspect device panel with simulated Modbus RTU-style hex frames, add/remove nodes, interactive edge linking, and network configuration controls.
3. **Signal Intelligence Lab** — Waveform synthesis (`RS-485 Differential`, `NRZ`, `ASK`, `FSK`, `Square`, `Sine`), AWGN + sinusoidal EMI + attenuation + impedance mismatch modeling, digital filters (`Butterworth Lowpass/Bandpass`, `Notch`, `Moving Average`, `Savitzky-Golay`), `.m` script inspector, and 7 dedicated charts (Original, Noisy, Filtered, FFT Spectrum, SNR Sweep, BER Analysis, Filter Benchmark).
4. **Communication Analytics** — Transmission rate, effective throughput, packet loss, latency, jitter, BER, SNR, channel utilization, time/device filtering, and simulation-based protocol comparison (`Modbus RTU`, `Modbus TCP`, `UART Serial`).
5. **Fault Injection Lab** — 9 fault scenarios (Gaussian Noise, Electrical Interference, Packet Loss, Increased Latency, Communication Timeout, Baud-Rate Mismatch, Signal Attenuation, Device Disconnection, Impedance Mismatch) with device targeting, severity slider, and Reset-to-Normal.
6. **AI Fault Intelligence** — Local Scikit-learn `IsolationForest` + Z-score anomaly detection distinguishing measured telemetry symptoms (`OBSERVATIONS`) from model-inferred `POSSIBLE CAUSE` and `RECOMMENDATION`.
7. **System Reports** — Live diagnostic preview, SQLite report archiving, and downloadable **CSV** and **PDF** engineering reports.
8. **Settings** — Computation engine diagnostics, deterministic seed control, JSON config export/import, demo scenario presets, SQLite management, and Dark/Light theme toggle.

---

## Quick Launch Instructions

### Option 1: One-Command PowerShell Launcher
```powershell
.\start_nexus.ps1
```
Then open **http://127.0.0.1:5173** in your browser (or **http://127.0.0.1:8000** for the built static UI served directly by FastAPI).

### Option 2: Manual Launch (Two Terminals)
**Terminal 1 — Backend (FastAPI + WebSocket):**
```powershell
C:\Users\shivu\AppData\Local\Programs\Python\Python311\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

**Terminal 2 — Frontend (Vite Dev Server):**
```powershell
cd frontend
npm run dev
```
Open **http://127.0.0.1:5173** in your browser.

### Running Tests
```powershell
C:\Users\shivu\AppData\Local\Programs\Python\Python311\python.exe -m pytest backend/tests/test_backend.py -v
cd frontend; npm run build
```
