Kolo App Support setup

Files:
1. client.html - give this link to clients.
2. admin.html - private dashboard for you/support agents.

Setup:
1. Create a Firebase project.
2. Enable Realtime Database.
3. Paste the same Firebase config into client.html and admin.html.
4. Change SHARED_SECRET in both files to the same private key.
5. Upload both files to your hosting.
6. Do not publicly share admin.html.

Security note:
Messages are encrypted in the browser before entering Firebase. Hosting companies should not be able to read database chat contents. A malicious host that changes your JavaScript could still break privacy, so use HTTPS and protect your hosting account.
