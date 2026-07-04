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
```