# DFP40443 Lab 1 – Konsep Full Stack (API Test)

Reference code for **MK01 Konsep Full Stack**, Part 2 and Part 4.

## Files

- `api_test.php` – back-end REST-style JSON response.
- `index.html` – front-end page that calls `api_test.php` asynchronously with `fetch()`.
- `composer.json` / `composer.lock` – declare and lock `vlucas/phpdotenv` (`^5.8`).
- `.gitignore` – excludes `vendor/` from Git; run `composer install` to recreate it.

## Run

```bash
composer install
php -S 127.0.0.1:8000 -t .
```

Open `http://127.0.0.1:8000/` and click **Semak Pelayan**.
Alternatively, copy this folder into XAMPP `htdocs` or Laragon `www` and open
`http://localhost/dfp40443_lab1/`.

## Lab results (verified 1 January 2027)

- **Tools:** PHP 8.4.28, Composer 2.11.4, Git 2.53.0, GitHub CLI authenticated as `SilanM87`.
- **Git identity:** `user.name = SilanM87`, `user.email = 256260954+SilanM87@users.noreply.github.com`.
- **Local server:** XAMPP Apache/MySQL were not running, so verification used PHP's built-in
  development server (`PHP/8.4.28 (Development Server)`).
- **First code:** `GET /` and `GET /index.html` returned `200 OK` (`text/html; charset=UTF-8`);
  the page contains the **Semak Pelayan** button and the async `fetch('api_test.php')` handler.
- **Request observed for `api_test.php`:**
  - Method: `GET`
  - Status: `200 OK`
  - Content-Type: `application/json; charset=utf-8`
  - Response body includes `"method": "GET"`, `"php": "8.4.28"`, and
    `"message": "Persekitaran pembangunan sedia digunakan."`
- **First Composer library:**
  - `composer.json` – project manifest listing the required package (`vlucas/phpdotenv: ^5.8`).
  - `composer.lock` – records the exact resolved versions of `vlucas/phpdotenv` and its five dependencies.
  - `vendor/` – installed package source plus Composer's autoloader; not committed because it can be
    recreated with `composer install`.
