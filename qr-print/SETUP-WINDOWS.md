# Windows Setup — Vishvkarma QR Print

This guide is for the shop's Windows PC connected to the printer.

## 1. Download the project
1. Open https://github.com/vkmmistri/vkmmistri/tree/main/qr-print
2. Download the repository ZIP from the main repository page (Code → Download ZIP), then extract it.
3. Open the extracted `qr-print` folder. It must contain `server.js`, `package.json`, `public`, and `agent`.

## 2. Install the print dependency
Install SumatraPDF on the shop Windows PC. The Windows agent uses it to send approved PDFs to the default printer.

## 3. Configure secrets
In the `qr-print` folder, copy `.env.example` to a new file named `.env`.
Replace the three placeholder values with long, unique secrets:
- `ADMIN_PASSWORD`: a private admin login password.
- `SESSION_SECRET`: a random secret used to protect login sessions.
- `AGENT_TOKEN`: a separate random token used only by the Windows print agent.

Never upload `.env` to GitHub or share these values in chat. Keep `.env.example` as the safe template.

## 4. Install and start the Node server
Open PowerShell in the extracted `qr-print` folder and run:

```powershell
npm install
npm start
```

Keep this PowerShell window open while testing. The server listens on port 8787.

## 5. Test the local operator screen
On the same PC, open http://localhost:8787/admin.html and sign in using the `ADMIN_PASSWORD` value from `.env`.

The customer upload page is http://localhost:8787/ .

## 6. Start the Windows print agent
After the server is running and SumatraPDF is installed, open a second PowerShell window in the same folder and run (replace the two placeholders with your real HTTPS server URL and AGENT_TOKEN):

```powershell
.\agent\windows-agent.ps1 -ServerUrl "https://YOUR-HTTPS-URL" -AgentToken "YOUR_AGENT_TOKEN"
```

Do not use a public customer QR URL until HTTPS access, authentication, upload limits, and a real printer test have been verified. Do not expose port 8787 directly to the internet or open router ports.

## Important current limitations
- This MVP supports PDF, JPG, and PNG uploads only.
- Jobs are currently held in server memory; restarting the server clears pending jobs.
- GitHub stores the source code; it does not run the Node server or print to the shop printer.
- Test with non-sensitive sample documents before customer use.
