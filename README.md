# Authentication, Authorization and Accounting (AAA) System

Demonstrates AAA security: users log in, get role-based access and have their activity logged.

## Features

- Registration and login
- Separate admin and user areas
- Audit log with message, computer name, IP address and time

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Authentication_Authorization_Auditing_Security_System.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_assets_folder.zip`, `extract_login_folder.zip`, `extract_registration_folder.zip`, `admin/extract_assets_folder.zip`, `admin/extract_dist_folder.zip`, `user/extract_assets_folder.zip`, `user/extract_dist_folder.zip`.
4. Create a MySQL database named `aaa` and import `sql/aaa.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Authentication_Authorization_Auditing_Security_System/`.

## Database tables

`login`, `session_log`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
| `user/` | User pages |
