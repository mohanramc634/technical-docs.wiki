# install kmcp cli
```
curl -fsSL https://raw.githubusercontent.com/kagent-dev/kmcp/refs/heads/main/scripts/get-kmcp.sh | bash
```

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install --lts
```

```
 kmcp init python my-mcp-server
 kmcp add-tool mytool --project-dir ./my-mcp-server/
 kmcp run --project-dir ./my-mcp-server/

kmcp build --project-dir ./my-mcp-server -t myregistry/mcp-server:v1
kmcp deploy --file my-mcp-server/kmcp.yaml --image myregistry/mcp-server:v1
```

### MCP Inspector is a debugging and testing tool that provides a visual interface to interact with MCP servers - think of it as Postman for MCP servers!

```
#!/bin/bash

# Update package lists
echo "Updating package lists..."
apt-get update

# Install nginx web server
#check if nginx is already installed
if command -v nginx >/dev/null 2>&1; then
    echo "nginx is already installed."
else
    echo "Installing nginx..."
    apt-get install -y nginx lsof
fi

#Clear all the ports in use 
echo "Freeing up ports 9090, 6277, and 6274..."
kill -9 $(lsof -t -i:9090) 2>/dev/null || true
kill -9 $(lsof -t -i:6277) 2>/dev/null || true
kill -9 $(lsof -t -i:6274) 2>/dev/null || true

# Configure nginx as a reverse proxy for MCP Inspector
echo "Configuring nginx reverse proxy for MCP Inspector on port 9090..."
sudo tee /etc/nginx/conf.d/mcp-inspector-proxy.conf >/dev/null << 'EOF'
server {
    listen 9090;
    listen [::]:9090;

    server_name _;

    location / {
        proxy_pass http://127.0.0.1:6277;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
EOF

# Restart nginx to apply the new configuration
echo "Restarting nginx to apply configuration..."
systemctl restart nginx

# Extract LABS_MANAGER_URL and LAB_SESSION_ID from environment
URL_ENV=$(cat /proc/1/environ | tr '\0' '\n' | grep LABS_MANAGER_URL | cut -d '.' -f2-4)
LAB_ID=$(cat /proc/1/environ | tr '\0' '\n' | grep LAB_SESSION_ID | cut -d= -f2)
URL="https://6274-port-${LAB_ID}.${URL_ENV}"
PROXY_URL="https://9090-port-${LAB_ID}.${URL_ENV}"
echo "Constructed MCP Inspector URL: $URL"

# Install MCP Inspector globally using npm
# Check if inspector is already installed
if npm list -g @modelcontextprotocol/inspector >/dev/null 2>&1; then
    echo "MCP Inspector is already installed."
else
    echo "Installing MCP Inspector npm package..."
    npm install -g @modelcontextprotocol/inspector
fi

# Start MCP Inspector with allowed origins
cd /root/crypto-price-mcp
echo "Starting MCP Inspector with allowed origins: $URL, http://localhost:6274, http://127.0.0.1:6274"
echo ""
echo -e "\e[32m========================================\e[0m"
echo -e "\e[32mMCP Inspector Connection Details:\e[0m"
echo -e "\e[32m========================================\e[0m"
echo -e "\e[32mInspector Proxy Address: \e[33m$PROXY_URL\e[0m"
echo -e "\e[32m========================================\e[0m"
echo ""

# Save connection details to file for persistence
MCP_INFO_FILE="/root/mcp-inspector-info.txt"

# Start MCP Inspector in background, capture output to get token
ALLOWED_ORIGINS="${URL},http://localhost:6274,http://127.0.0.1:6274" \
npx @modelcontextprotocol/inspector 2>&1 | tee /tmp/mcp-inspector-output.log &
MCP_PID=$!

# Wait a moment for the inspector to start and output its token
sleep 3

# Extract the token from the output (MCP Inspector uses MCP_PROXY_AUTH_TOKEN or Session token)
TOKEN=$(grep -oP 'Session token: \K[a-zA-Z0-9]+' /tmp/mcp-inspector-output.log 2>/dev/null | head -1)

# Save all connection details to file
cat > "$MCP_INFO_FILE" << INFOEOF
========================================
MCP Inspector Connection Details
========================================
Inspector Proxy Address: $PROXY_URL
Session Token: ${TOKEN:-"Check /tmp/mcp-inspector-output.log for token"}
========================================
INFOEOF

# Display the saved details
echo ""
echo -e "\e[32m========================================\e[0m"
echo -e "\e[32mMCP Inspector Connection Details:\e[0m"
echo -e "\e[32m========================================\e[0m"
echo -e "\e[32mInspector Proxy Address: \e[33m$PROXY_URL\e[0m"
echo -e "\e[32mSession Token: \e[33m${TOKEN:-"See output below"}\e[0m"
echo -e "\e[32m========================================\e[0m"
echo -e "\e[32mConnection details saved to: \e[33m$MCP_INFO_FILE\e[0m"
echo -e "\e[32m========================================\e[0m"
echo ""

# Bring the inspector back to foreground
wait $MCP_PID
```