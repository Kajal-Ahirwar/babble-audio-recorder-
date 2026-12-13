# Babble

Babble is a personal voice diary built with React. Record voice notes of any length, give them a title, play them back later, search by title, mark favorites, and browse all, favorite, or recently added recordings.

Recordings are saved in the browser's IndexedDB storage and remain available on the same browser and device after refreshing or signing out and back in. The display-name login is a local profile selector, not password-protected authentication; voice recordings do not sync or back up to the cloud. Available recording space depends on the browser and device. Clearing site data or using a different browser/device can remove or hide recordings.

## Google Sheets setup (step by step)

Login names are sent only after the visitor checks the consent box. Each login adds a row containing the name and time. Voice recordings stay in browser storage.

### A. Create the Google Sheet

1. Sign in to the Google account where you want the sheet saved.
2. Open [script.google.com](https://script.google.com/) and click **New project**.
3. In the project editor, remove the sample code.
4. Open [`google-apps-script/Code.gs`](./google-apps-script/Code.gs) from this project, copy all of its code, and paste it into the Apps Script editor. Save the project.
5. At the top of the editor, choose **setup** from the function list and click **Run**.
6. Google will ask you to authorize access. Choose your account and allow the requested permissions.
7. The script creates a spreadsheet called **Babble Login Names** in your Google Drive. To find its link, open **Execution log** in Apps Script; you can also search for that name in Google Drive.

### B. Let Babble send names to the sheet

1. In Apps Script, click **Deploy** → **New deployment**.
2. Click the gear icon and choose **Web app**.
3. Set **Execute as** to **Me** and **Who has access** to **Anyone**, then click **Deploy**.
4. Copy the web app URL. It should end in `/exec`.
5. In this project's root folder (the folder containing `package.json`), create a file named `.env.local`. You can use [`.env.example`](./.env.example) as a template.
6. Put this line in `.env.local`, replacing the example URL with the URL you copied. Do not add quotes:

   ```text
   REACT_APP_GOOGLE_SHEETS_ENDPOINT=https://script.google.com/macros/s/PASTE_YOUR_DEPLOYMENT_ID/exec
   ```

7. Save the file. If `npm start` is already running, stop it with **Ctrl+C** and run `npm start` again. For a hosted version, run `npm run build` again and publish the new build.

### C. Check that it works

1. Open Babble, enter a display name, and check the consent box.
2. Click **Start chatting**.
3. Open **Babble Login Names** in Google Drive. You should see the name and login time in the **Login Names** tab.

**Privacy and security:** The deployed web app is publicly callable; someone with its URL could add rows. Keep Babble private and do not use this setup for sensitive or public-facing login data. The browser cannot read Apps Script's response, so it cannot confirm that a row was written—check the spreadsheet. Use an authenticated backend if you need stronger access control or confirmed writes.

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

### `npm test`

Launches the test runner in the interactive watch mode.

### `npm run build`

Builds the app for production in the `build` folder.
