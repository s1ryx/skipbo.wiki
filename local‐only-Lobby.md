# LAN Play Scripts

These scripts were removed from the repository in v2.0.1. They automate LAN play setup for WSL2 environments. Docker deployment is now the recommended approach (see README).

## WSL2 Port Forwarding — `setup-wsl-portforward.ps1`

Run in PowerShell as Administrator on Windows. Forwards ports 3001 (server) and 3000 (client) from Windows to WSL2 and configures firewall rules.

```powershell
# WSL2 Port Forwarding Script for Skip-Bo Game
# Run this in PowerShell as Administrator on Windows

$wslIP = bash.exe -c "hostname -I | awk '{print `$1}'"
$wslIP = $wslIP.Trim()

Write-Host "WSL2 IP Address: $wslIP"
Write-Host "Windows Host IP: 192.168.1.184"
Write-Host ""

# Remove existing port forwarding rules if they exist
Write-Host "Removing existing port forwarding rules..."
netsh interface portproxy delete v4tov4 listenport=3001 listenaddress=0.0.0.0 | Out-Null
netsh interface portproxy delete v4tov4 listenport=3000 listenaddress=0.0.0.0 | Out-Null

# Add port forwarding rules
Write-Host "Adding port forwarding rules..."
netsh interface portproxy add v4tov4 listenport=3001 listenaddress=0.0.0.0 connectport=3001 connectaddress=$wslIP
netsh interface portproxy add v4tov4 listenport=3000 listenaddress=0.0.0.0 connectport=3000 connectaddress=$wslIP

# Configure Windows Firewall
Write-Host ""
Write-Host "Configuring Windows Firewall..."
netsh advfirewall firewall delete rule name="Skip-Bo Server" | Out-Null
netsh advfirewall firewall delete rule name="Skip-Bo Client" | Out-Null
netsh advfirewall firewall add rule name="Skip-Bo Server" dir=in action=allow protocol=TCP localport=3001
netsh advfirewall firewall add rule name="Skip-Bo Client" dir=in action=allow protocol=TCP localport=3000

# Display current port forwarding rules
Write-Host ""
Write-Host "Current Port Forwarding Rules:"
netsh interface portproxy show v4tov4

Write-Host ""
Write-Host "Setup complete!"
Write-Host ""
Write-Host "Your game will be accessible at:"
Write-Host "  http://192.168.1.184:3000"
Write-Host ""
Write-Host "To remove port forwarding later, run:"
Write-Host "  netsh interface portproxy reset"
```

## Network Game Startup — `start-network-game.sh`

Bash script that validates the environment, installs dependencies, builds the client, and prints next steps.

```bash
#!/bin/bash

# Skip-Bo Network Game Startup Script
# This script builds the client and starts the server

set -e

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"
cd "$PROJECT_ROOT"

echo "========================================="
echo "Skip-Bo Network Game Setup"
echo "========================================="
echo ""

WSL_IP=$(hostname -I | awk '{print $1}')
echo "WSL IP Address: $WSL_IP"
echo ""

# Check if .env files exist
if [ ! -f server/.env ]; then
    echo "ERROR: server/.env not found!"
    echo "Please create server/.env (see server/.env.example)"
    exit 1
fi

if [ ! -f client/.env ]; then
    echo "ERROR: client/.env not found!"
    echo "Please create client/.env (see client/.env.example)"
    exit 1
fi

echo "✓ Environment files configured"
echo ""

# Check if node_modules exist
if [ ! -d "server/node_modules" ]; then
    echo "Installing server dependencies..."
    cd server && npm install && cd ..
fi

if [ ! -d "client/node_modules" ]; then
    echo "Installing client dependencies..."
    cd client && npm install && cd ..
fi

echo "✓ Dependencies installed"
echo ""

# Build client
echo "Building client for production..."
cd client
npm run build
cd ..

echo "✓ Client built successfully"
echo ""

# Check if serve is installed
if ! command -v serve &> /dev/null; then
    echo "Installing serve globally..."
    npm install -g serve
fi

echo "========================================="
echo "Setup Complete!"
echo "========================================="
echo ""
echo "NEXT STEPS:"
echo ""
echo "1. On Windows (as Administrator), run the port forwarding script"
echo "2. Start the server: cd server && npm start"
echo "3. Serve the client: cd client && serve -s build -l 3000"
echo "4. Access the game at: http://<your-windows-ip>:3000"
echo ""
echo "========================================="
```
