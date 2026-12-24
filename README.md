# Hope Speech-Hearing Center ERP

## About
Hope ERP clinic management system hai **Hope Speech-Hearing & Autism Care Center, Sargodha** ke liye.

**Live site:** https://hope-speech-hearing-center.web.app

Is mein ye modules hain:
- Clients (patients) aur unka status (Active / Discharged / Child on leave)
- Appointments aur attendance
- Fees, invoices aur receipts (overdue / pending tracking)
- Income & expenses (accounts) aur monthly financial reports (CSV download)
- Staff & interns aur unki daily attendance
- Client progress reports (print bhi hoti hain)
- Users, roles aur full backup (JSON)

**Tech:** single-page app (`public/index.html`, koi build step nahi) + Google Firebase
(Hosting, Authentication, Firestore). Login ke baghair koi data nazar nahi aata.

> Ye repository **private** hai. Passwords ya credentials kabhi yahan commit na karein.

---

# Live karne ke steps (Google Firebase)

Ye system Google ke Firebase par chalta hai: Hosting (website), Authentication (login),
Firestore (database). Mobile aur computer dono par browser mein khulta hai.

## 1. Project banayen
1. https://console.firebase.google.com par jayen, "Add project" > naam: hope-erp
2. Project Settings > "Add app" > Web (</>) > config copy karein.
3. `public/index.html` kholen, `const cfg={...}` mein apna config paste karein.

## 2. Services on karein
- Build > Authentication > Get started > **Email/Password** enable.
- Build > Firestore Database > Create database > location: **asia-south1 (Mumbai)** (Pakistan ke qareeb) > Production mode.
- Billing plan **Blaze** (pay-as-you-go) select karein: scheduled backups ke liye zaroori hai.
  Choti clinic ke liye free quota aam tor par kaafi hota hai, lekin Google ka current pricing page zaroor check karein.

## 3. Pehla admin banayen
1. Authentication > Users > Add user (email + password).
2. Us user ka **UID** copy karein.
3. Firestore > Start collection `users` > Document ID = wo UID > fields:
   `name` (string) = "Admin", `email` (string), `role` (string) = `admin`
4. Baqi staff ko app ke andar "Users & backup" se add karein (roles: admin, reception, accounts, therapist, intern).

## 4. Deploy (live)
```
npm install -g firebase-tools
firebase login
firebase use --add        # apna project select karein
firebase deploy
```
Aap ko link milega: https://PROJECT-ID.web.app  (apna domain bhi baad mein jor sakte hain).

## 5. Automatic backups (zaroori)
Google Cloud Shell (console.cloud.google.com) mein:
```
gcloud config set project PROJECT-ID
gcloud firestore backups schedules create --database='(default)' --recurrence=daily --retention=14w
gcloud firestore databases update --database='(default)' --enable-pitr
```
- Daily backup 14 hafte tak mehfooz rahega.
- PITR se pichle 7 din ke kisi bhi lamhe par data restore ho sakta hai.
- App mein "Download full backup (JSON)" button se apne computer par bhi copy rakh sakte hain (mahine mein ek baar).

## Roles
| Role | Access |
|---|---|
| admin | sab kuch, users, backup |
| reception | patients, appointments, fees/receipts |
| accounts | fees, income/expenses, reports |
| therapist | patients (view), appointments, progress |
| intern | patients/appointments (view), progress reports likhna |

Permissions server (firestore.rules) par bhi lagi hain, sirf screen par nahi.
