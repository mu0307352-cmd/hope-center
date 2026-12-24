# Hope Speech-Hearing Center ERP — Steps to go live (Google Firebase)

This system runs on Google Firebase: Hosting (website), Authentication (login),
Firestore (database). It opens in a browser on both mobile and computer.

## 1. Create the project
1. Go to https://console.firebase.google.com, click "Add project" > name: hope-erp
2. Project Settings > "Add app" > Web (</>) > copy the config.
3. Open `public/index.html` and paste your config into `const cfg={...}`.

## 2. Turn on the services
- Build > Authentication > Get started > enable **Email/Password**.
- Build > Firestore Database > Create database > location: **asia-south1 (Mumbai)** (closest to Pakistan) > Production mode.
- Select the **Blaze** billing plan (pay-as-you-go): it is required for scheduled backups.
  For a small clinic the free quota is usually enough, but do check Google's current pricing page.

## 3. Create the first admin
1. Authentication > Users > Add user (email + password).
2. Copy that user's **UID**.
3. Firestore > Start collection `users` > Document ID = that UID > fields:
   `name` (string) = "Admin", `email` (string), `role` (string) = `admin`
4. Add the rest of the staff from inside the app, under "Users & backup" (roles: admin, reception, accounts, therapist, intern).

## 4. Deploy (go live)
```
npm install -g firebase-tools
firebase login
firebase use --add        # select your project
firebase deploy
```
You will get a link: https://PROJECT-ID.web.app  (you can connect your own domain later).

## 5. Automatic backups (important)
In Google Cloud Shell (console.cloud.google.com):
```
gcloud config set project PROJECT-ID
gcloud firestore backups schedules create --database='(default)' --recurrence=daily --retention=14w
gcloud firestore databases update --database='(default)' --enable-pitr
```
- Daily backups are kept for 14 weeks.
- With PITR you can restore the data to any moment in the last 7 days.
- You can also keep a copy on your own computer with the "Download full backup (JSON)" button in the app (once a month).

## Roles
| Role | Access |
|---|---|
| admin | everything, users, backup |
| reception | patients, appointments, fees/receipts |
| accounts | fees, income/expenses, reports |
| therapist | patients (view), appointments, progress |
| intern | patients/appointments (view), write progress reports |

Permissions are also enforced on the server (firestore.rules), not just on screen.
