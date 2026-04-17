# NestlyHomes

A full-stack apartment listing web application built as a semestral project for the *Web Application Development* (ZWA) course at CTU Prague (FEL).

Users can browse, search, and filter apartment listings across Prague districts, register accounts, publish their own listings with image uploads, and manage them through a personal dashboard. Administrators can moderate all content and manage user roles.

**Live demo:** https://zwa.toad.cz/~shcheiva/mainpage/

The project was built **without any third-party libraries or frameworks** (no jQuery, Bootstrap, Laravel, etc.) — everything is implemented from scratch using vanilla PHP, JavaScript, and CSS. This was a hard requirement of the course, aimed at understanding underlying web principles rather than relying on abstractions.

## Tech Stack

- **Backend:** PHP 8 (no framework), PDO with prepared statements
- **Database:** MySQL
- **Frontend:** Vanilla JavaScript, HTML5, CSS3 (no libraries)
- **Architecture:** MVC-inspired separation (`*_model.inc.php`, `*_view.inc.php`, `*_contr.inc.php`)
- **Docs:** PHPDoc → generated technical documentation

## Features

### For visitors
- Browse paginated apartment listings (server-side pagination)
- Filter by Prague district, price range, rooms, area, etc.
- Sort by price, date, area
- AJAX-powered filter/sort updates without full page reload
- Image slider on listing detail pages
- Print-friendly styling via `@media print`

### For registered users
- Registration with client- and server-side validation
- Profile management (edit profile, change password, delete account)
- Create, edit, and delete own listings
- Upload multiple images per listing
- View a personal dashboard of own listings

### For administrators
- Manage all listings (edit/delete any listing)
- Manage users (promote to admin, reset passwords, delete accounts)
- Dedicated admin panel

## Security

Security was explicitly graded in the course. This project implements:

- **Password hashing** with `password_hash()` / `password_verify()` (bcrypt)
- **SQL Injection protection** via PDO prepared statements with `ATTR_EMULATE_PREPARES = false` for true parameterized queries
- **XSS protection** via `htmlspecialchars()` on all user-generated output
- **CSRF protection** with per-session tokens on state-changing forms
- **POST-Redirect-GET** pattern to prevent duplicate submissions on page reload
- **Role-based access control** (Anonymous / User / Administrator)
- **File upload validation** (type, size, extension checks; files stored on filesystem, not in DB)
- **Server-side validation** on every form — client-side validation is treated as UX only, not a security boundary

## Project Structure

```
zwa_semestral_project/
├── admin/             # Admin panel (user & listing management)
├── deletelisting/     # Delete listing flow
├── editlisting/       # Edit listing flow
├── includes/          # Shared: DB handler, session config, CSRF, password validation
├── listing/           # Listing detail page
├── login/             # Login flow
├── mainpage/          # Main listings page with filter + AJAX pagination
├── myprofile/         # User dashboard (profile, own listings, password change)
├── newlisting/        # Create new listing (with image upload)
├── registration/      # Registration flow
├── uploads/           # Uploaded listing images
└── docs/              # Generated PHPDoc + PDF documentation (CZ)
```

Each feature folder follows the same pattern:
- `index.php` — entry point / view
- `style.css`, `*.js` — separated styles and scripts (no inline `style=` or `onclick`)
- `includes/` — model / controller / view logic

## Documentation

- **User documentation** (Czech): `docs/UŽIVATELSKÁ DOKUMENTACE.pdf`
- **Technical documentation** (Czech): `docs/TECHNICKÁ DOKUMENTACE.pdf`
- **Auto-generated PHPDoc:** `docs/phpdoc/`
- **Database schema docs:** `docs/dbdoc/`

## Notes

- The codebase is intentionally free of external dependencies to satisfy the course requirement of building from first principles.
- Validation is enforced on both the client (for UX) and server (for security) — the server side is authoritative.
- The project was developed and tested on a standard LAMP stack.
