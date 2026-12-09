# BloodResponse - Real-Time Emergency Blood Response System (CAP205 CA-2)
A real PHP + MySQL website. Accounts, requests, donor matching, responses and notifications are stored in the database.

## Folder structure
```
blood-response/
├── index.html, register.html, login.html           public pages
├── dashboard.html  request.html  donors.html  tracking.html        requester pages
├── donor-dashboard.html  notifications.html  history.html          donor pages
├── hospital-dashboard.html   admin-dashboard.html                  hospital + admin pages
├── css/style.css          styles
├── js/app.js              frontend: shows pages and calls php/api.php
├── php/config.php         database login (CHANGE THIS ON HOSTING), helper functions, SMS placeholder
├── php/api.php            ALL backend actions (register, login, requests, matching, responses, admin ...)
└── database/
    ├── blood_response.sql  tables (import this first)
    └── sample_data.sql     OPTIONAL test accounts (password demo1234) - never on a real site
```

## Run it on your computer (XAMPP)
PHP does not run in VS Code Live Server. Use XAMPP:
1. Install XAMPP. Copy the `blood-response` folder to `C:\xampp\htdocs\`.
2. XAMPP Control Panel: start **Apache** and **MySQL**.
3. Open http://localhost/phpmyadmin > **Import** > choose `database/blood_response.sql` > Go.
   (For test accounts also import `database/sample_data.sql`.)
4. Open http://localhost/blood-response/index.html
5. Make your admin: register on the site, then in phpMyAdmin SQL tab run:
   `UPDATE users SET role='Admin' WHERE email='your@email.com';`
   (Sample data already has admin@demo.com / demo1234.)
Edit the code in VS Code, save, refresh the browser.

## Put it on the internet (any PHP + MySQL hosting)
1. Create a MySQL database + user in the hosting panel. Import `database/blood_response.sql` with phpMyAdmin.
2. Edit the `new mysqli("localhost","root","","blood_response")` line in `php/config.php` with the host, user, password and database name the hosting gives you.
3. Upload all files (except `sample_data.sql`) to the public folder (often `public_html` or `htdocs`) with the File Manager or FTP.
4. Turn on HTTPS/SSL in the hosting panel. Browsers allow GPS only on https or localhost.
5. Open your website address and register. Make your admin with the SQL line above.

## How the main flow works
1. Requester or hospital creates a request (blood group, units, urgency, hospital, GPS location). Duplicate requests are rejected.
2. The server finds donors with a compatible blood group who are available, are outside the 3-month cooldown, and are inside the urgency radius (Critical 25 km, Urgent 15 km, Normal 8 km), using the Haversine formula in SQL.
3. Matching donors get an in-app notification (and an SMS line in `php/sms_log.txt`). If nobody matches, the request is marked escalated for the hospital/admin.
4. Donors Accept or Reject. Accepting moves the request to Donors Responded and notifies the requester. The requester sees accepted donors and can call them (unless the donor hid their phone).
5. The requester or hospital updates the status: Contacting Donors, Blood Arranged, Completed or Cancelled.
6. Admin verifies hospitals and sees analytics.

## Not included yet
- Real SMS: write your gateway call inside `send_sms()` in `php/config.php`.
- Street map: the map is a simple radius drawing. A real map needs a service such as Leaflet + OpenStreetMap.
- Password reset, email verification, login attempt limits. Add these before real public use.
- Blood compatibility and eligibility are suggestions only. The hospital and medical staff must confirm them.
