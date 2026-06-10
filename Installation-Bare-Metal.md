# Installation — Bare metal

Pick this only if you need to modify CHUB's code or Docker isn't available on your host. Most users should stick with Docker.

---

## Prerequisites

- Python 3.9 or newer
- Node.js 24.16 or newer (the frontend build enforces this via `package.json` `engines`)
- Git
- A writable directory for config, database, and logs

---

## Install

```bash
git clone https://github.com/chodeus/chub.git
cd chub

# Backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Frontend (compiled into static files served by the backend)
cd frontend
npm install
npm run build
cd ..

# Point CHUB at a config directory and run it
export CONFIG_DIR="$(pwd)/config"
python3 main.py
```

Open **http://localhost:8000** and follow [First Run](First-Run).

---

## Hot-reload development

Run the frontend's Vite dev server in a second terminal:

```bash
cd frontend && npm run dev
# now open http://localhost:5174 — /api calls proxy to :8000
```

The backend still serves at `:8000`; Vite proxies all `/api/*` traffic to it so the two run side by side.

---

## Running as a systemd service

A simple unit file keeps CHUB up on reboot. Create `/etc/systemd/system/chub.service`:

```ini
[Unit]
Description=CHUB — Chodeus' Media Script Hub
After=network.target

[Service]
Type=simple
User=chub
Group=chub
WorkingDirectory=/opt/chub
Environment=CONFIG_DIR=/opt/chub/config
ExecStart=/opt/chub/.venv/bin/python3 /opt/chub/main.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now chub
sudo systemctl status chub
```

See [Installation](Installation) for the (recommended) Docker paths.
