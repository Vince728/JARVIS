JARVIS ADVANCED DESKTOP - WINDOWS INSTALLER SOURCE

This project builds a Windows desktop installer. The final installed app bundles its own Python backend, so the person installing/running JARVIS does NOT need Python installed separately.

IMPORTANT: This ZIP is the build project, not the finished .exe installer. A Windows build runner (GitHub Actions) creates the installer. No Python installation is needed on your laptop to run the finished installer.

HOW TO GET THE INSTALLER (beginner steps):
1. Sign in to GitHub and create a NEW repository. Set it to Private if you prefer.
2. Upload ALL files and folders from this ZIP into the repository. Keep the .github/workflows/build-windows.yml path exactly.
3. In the repository, click Actions.
4. Select "Build JARVIS Windows Installer" on the left.
5. Click "Run workflow" then the green Run workflow button.
6. Wait for the workflow to finish successfully.
7. Open the completed run and download the artifact named JARVIS-Windows-Installer.
8. Extract that artifact ZIP and run JARVIS-Advanced-Setup-1.0.0.exe.

FIRST RUN:
- JARVIS opens as a normal Windows desktop app.
- Its private settings file is stored in your Windows user AppData folder, under jarvis-desktop. Set JARVIS_PIN to a private PIN in the .env file there before connecting.
- Add your own OpenAI API key to OPENAI_API_KEY if you want online AI chat. Without it, approved local commands still work.
- Keep the app private. This desktop build binds its web backend to localhost only; phone/Wi-Fi access is not enabled in this desktop package.

SAFETY:
- The existing allowlist remains in place. It does not provide arbitrary shell execution, file deletion, registry changes, antivirus disabling, or disk formatting.
- Emergency Stop blocks new JARVIS commands. Closing the desktop app shuts down its backend.
- Do not share your PIN or API key.
