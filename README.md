# Nexus VPN | Secure Global Relay

A premium, modern, and secure WireGuard VPN dashboard built with Flask and Tailwind CSS. Featuring a futuristic glassmorphic UI with real-time status monitoring and automated configuration generation.

## Features
- **Modern UI**: Futuristic glassmorphic design with neon accents and smooth animations.
- **WireGuard Integration**: Real-time server status and interface monitoring.
- **Auto-Config**: One-click WireGuard client configuration generation.
- **QR Code Support**: Scan-to-connect support for mobile devices.
- **Dark Mode**: Native dark-first aesthetic for professional use.

## Tech Stack
- **Backend**: Python / Flask
- **Frontend**: HTML5, Tailwind CSS, Vanilla JavaScript
- **VPN Core**: WireGuard
- **Icons**: FontAwesome 6

## Getting Started

### Prerequisites
- Python 3.8+
- WireGuard installed on the host system (Linux recommended for full functionality)

### Installation
1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   cd "New VPN"
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the application:
   ```bash
   python app.py
   ```
   The dashboard will be available at `http://127.0.0.1:5000`.

## Production Deployment
For production use on a Linux server:
1. Ensure `sudo` privileges for WireGuard interface management.
2. Use the included `setup_wireguard.sh` for initial VPN setup.
3. Use a production WSGI server like `gunicorn`:
   ```bash
   pip install gunicorn
   gunicorn --bind 0.0.0.0:5000 app:app
   ```

## License
© 2026 Nexus VPN Systems. Built for secure global communication.
