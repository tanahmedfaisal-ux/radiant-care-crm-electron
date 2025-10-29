Radiant Care CRM - Electron App (Scaffold)

Steps to build a Windows .exe (on a Windows machine):

1) Install Node.js (v18+ recommended) from https://nodejs.org/
2) Unzip this project folder.
3) Open a terminal in the project folder and run:
   npm install
4) To run the app during development:
   npm start
5) To build a Windows installer (.exe) using electron-builder:
   npm run dist
   The produced installer will be in the 'dist' folder when finished.

Notes:
- electron and electron-builder are listed as devDependencies. Building on Windows is recommended for Windows target.
- If you want a portable exe without installer, adjust the "target" in package.json to include "portable".
- If you need me to build the .exe for you, I can guide you through options (CI build, GitHub Actions, or you can provide a runner).
