# Hope ERP - PRACTICE copy (alag Firebase project)

Ye copy client ki asli site se bilkul alag hai. Is ka apna alag Firebase project hoga.

1. console.firebase.google.com > Add project > naam: hope-erp-practice (Analytics off).
2. Project Overview > Web (</>) > app register > config copy karein.
3. public/index.html mein `const cfg={...}` ki PASTE wali values apni nayi config se badal dein.
4. Authentication > Get started > Email/Password enable.
5. Firestore Database > Create database > asia-south1 > Production mode.
6. Authentication > Users > Add user (email + password) > UID copy.
7. Firestore > Start collection `users` > Document ID = UID > fields (string): name=Admin, email, role=admin
8. Terminal (is practice folder ke andar):
   firebase login
   firebase use --add      (hope-erp-practice chunein, alias: default)
   firebase deploy
9. Login karein > Users & backup > "Import backup (practice only)" > client ki backup JSON chunein.
