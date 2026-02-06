//Eksperimen 1//
sessionTest: [hilang/ada?] hilang
persistentTest: [hilang/ada?] ada

//Eksperimen 2//
Cookie dengan Path=/admin akan dikirim ke:
- /admin ✓ atau ✗?✓ 
- /admin/dashboard ✓ atau ✗? ✓
- /profile ✓ atau ✗? ✗
- / ✓ atau ✗? ✗ 

|           Halaman          | cookieRoot | cookieAdmin |
|         /index.html        |      ✓     |     ✗      |
|      /admin/index.html     |      ✓     |     ✓      |
| /admin/dashboard/index.html|      ✓     |     ✓      |

//Eksperimen 3//
Cookie Secure tersimpan di localhost HTTP? Ya
Mengapa bisa tersimpan? Cookie Secure hanya bisa disimpan jika menggunakan HTTPS. Browser mungkin mengizinkannya lewat pengecualian, tetapi di production dengan HTTP, cookie akan ditolak. Karena itu, HTTPS wajib digunakan.

Pertanyaan Refleksi
Jawab pertanyaan berikut di bagian "Catatan Eksperimen":
1. **Mengapa session cookie (tanpa Max-Age) berguna untuk login?**
Session cookie berguna untuk login karena otomatis hilang saat browser ditutup, sehingga lebih aman dan tidak menyimpan login terlalu lama.
2. **Jika kamu membuat aplikasi e-commerce, atribut apa yang akan kamu gunakan untuk cookie session ID? Jelaskan alasannya.**
Atribut cookie session ID e-commerce: Secure, HttpOnly, SameSite, Max-Age.
Digunakan untuk keamanan HTTPS, mencegah XSS, mengurangi CSRF, dan mengatur masa berlaku session.
3. **Apa risiko keamanan jika cookie session TIDAK menggunakan HttpOnly?**
Tanpa HttpOnly, cookie bisa diakses JavaScript dan berisiko dicuri lewat serangan XSS.
4. **Kapan sebaiknya menggunakan Expires vs Max-Age?**
Expires dipakai jika butuh tanggal kedaluwarsa tertentu, sedangkan Max-Age lebih disarankan karena berbasis durasi dan konsisten.
5. **Apa yang terjadi jika Domain cookie di-set ke `.example.com`?**
Domain .example.com membuat cookie berlaku untuk semua subdomain.

