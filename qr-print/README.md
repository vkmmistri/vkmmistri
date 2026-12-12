# Vishvkarma QR Print MVP

This folder is separate from the existing Job Notification website. It adds customer upload, operator preview/page selection, and a Windows print agent.

## How it works
- Customers open the shop's HTTPS QR URL and upload a PDF, JPG or PNG.
- Operator opens /admin.html, previews the file and approves/rejects it.
- For PDFs, the operator enters pages such as 1,3. Only selected pages are sent to print.
- The Windows agent polls the shop server and prints approved jobs to the Windows default printer using SumatraPDF.

## Run on the shop Windows PC
1. Install Node.js 20+ and SumatraPDF.
2. Copy this folder to the PC and open PowerShell in this folder.
3. Run npm install.
4. Copy .env.example to .env and replace all three secrets with long unique random values.
5. Run npm start.
6. Open http://localhost:8787/admin.html and log in with ADMIN_PASSWORD.
7. Start agent: .\agent\windows-agent.ps1 -ServerUrl "https://YOUR-HTTPS-TUNNEL" -AgentToken "YOUR_AGENT_TOKEN"
8. Publish port 8787 only through a secure HTTPS tunnel such as Cloudflare Tunnel. Do not expose the PC directly or open router ports.
9. Make the customer QR code from the HTTPS tunnel URL only after deployment testing.

## Important
- GitHub hosts source code; it does not run this Node server or print jobs.
- This first version supports PDF/JPG/PNG. DOC/DOCX/Office conversion is not included yet.
- Set NODE_ENV=production behind HTTPS so the session cookie is Secure.
- Use a unique admin password, session secret and agent token. Never commit .env.
- Test locally with a sample file before customer use. Add persistent job storage, rate limiting, audit logs and disk monitoring before production deployment.
