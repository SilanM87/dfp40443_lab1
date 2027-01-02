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

## Bahagian 3: Latihan Formatif

### Soalan 1 (Struktur) – Peranan Model, View dan Controller

Apabila pengguna menghantar borang kemas kini profil:

- **Controller** menerima permintaan POST, menyemak token CSRF, mengesahkan dan menyucikan input,
  kemudian menghantar data yang bersih kepada Model. Controller juga menentukan tindakan seterusnya.
- **Model** mengandungi peraturan data dan logik pangkalan data: ia mengemas kini rekod profil
  pengguna dan memulangkan keputusan berjaya atau ralat pengesahan.
- **View** ialah lapisan paparan sahaja: ia memaparkan halaman/borang profil dengan data yang telah
  di-escape. Controller memilih View — jika berjaya, lencongkan ke halaman profil dengan mesej
  kejayaan; jika gagal, paparkan semula borang dengan ralat. View tidak mengandungi SQL atau logik
  perniagaan.

When a user submits a profile update form, the **Controller** receives the POST request, validates
the input (and CSRF token), and passes the clean data to the **Model**. The **Model** applies the
data rules, updates the user's profile record in the database, and reports success or failure. The
**Controller** then selects the **View**: redirect to the profile page with a success message, or
re-render the form with validation errors and old input. The **View** only displays escaped data
and contains no SQL or business logic.

### Soalan 2 (Keselamatan) – Mengapa HTTPS wajib berbanding HTTP

HTTP menghantar data dalam teks biasa (plain text), jadi sesiapa sahaja di rangkaian — contohnya
Wi-Fi awam, ISP, atau penyerang man-in-the-middle — boleh membaca atau mengubah kata laluan, kuki
sesi, dan maklumat perbankan. HTTPS menggunakan TLS untuk menyulitkan trafik, mengesahkan sijil
pelayan supaya pengguna benar-benar berhubung dengan laman yang sah, dan mengesan sebarang
pengubahsuaian data. Tanpa HTTPS, bukti log masuk dan ID sesi boleh dicuri lalu akaun diambil alih.
Oleh itu HTTPS wajib untuk borang log masuk, data peribadi dan transaksi perbankan.

HTTP sends data in plain text, so anyone on the network can read or modify passwords, session
cookies, and banking details. HTTPS uses TLS to encrypt the traffic, authenticate the server's
certificate, and detect tampering. Without HTTPS, login credentials and session IDs can be stolen
and accounts taken over, and a man-in-the-middle can alter what the user sees.

### Soalan 3 (Senario) – Pendekatan tak segerak

Permintaan segerak (synchronous) menyebabkan pelayar menunggu sambil seluruh halaman dimuat
semula, jadi antara muka terhenti (freeze) dan pengguna tidak boleh berbuat apa-apa. Pendekatan
tak segerak (asynchronous) menggunakan JavaScript `fetch()`/AJAX untuk menghantar permintaan
simpan di latar belakang; halaman kekal responsif. Apabila pelayan memulangkan JSON, hanya
bahagian yang berubah — seperti mesej status atau baris rekod baharu — dikemas kini, bukan
seluruh halaman. Dalam amali ini, `fetch('api_test.php')` mengemas kini perenggan `#result`
tanpa memuat semula halaman; butang boleh dinyahdayakan sementara menunggu untuk mengelakkan
penghantaran berganda.

A synchronous request makes the browser wait while the whole page reloads, freezing the interface.
An asynchronous request (AJAX/`fetch()`) sends the save request in the background, so the page
stays responsive; only the changed part (status message or new row) is updated from the JSON
response. In the lab, `fetch('api_test.php')` updates the result paragraph without reloading.

### Soalan 4 (Alat) – Fungsi Composer dan kepentingan `composer.json`

Composer ialah pengurus pustaka (dependency manager) PHP. Ia membaca `composer.json`, memuat turun
pustaka yang serasi ke dalam folder `vendor/`, menjana autoloader, dan merekodkan versi tepat yang
diselesaikan dalam `composer.lock`. Fail `composer.json` ialah manifes projek: ia menyatakan
pakej yang diperlukan (contohnya `vlucas/phpdotenv: ^5.8`), versi PHP serta sambungan (extensions),
peraturan autoload, dan skrip. Ia penting kerana merekodkan semua kebergantungan projek supaya
rakan sepasukan dan pelayan boleh menjalankan `composer install` dan mendapat versi yang sama
seperti yang telah diuji.

Composer is the PHP dependency manager: it reads `composer.json`, downloads compatible libraries
into `vendor/`, generates the autoloader, and writes the exact resolved versions to
`composer.lock`. `composer.json` is the project manifest declaring packages (for example
`vlucas/phpdotenv ^5.8`), PHP version/extensions, autoload rules, and scripts. It is important
because it documents every dependency so the project can be installed reproducibly with
`composer install`.
