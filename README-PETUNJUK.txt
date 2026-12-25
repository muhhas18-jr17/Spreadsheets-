# AI SMART SPREADSHEET — Paket pemasangan

## Isi paket
- `index.html`: aplikasi web lengkap.
- `supabase/functions/ai-spreadsheet/index.ts`: backend OCR Gemini.
- `supabase/config.toml`: konfigurasi fungsi.

## 1. Buat Supabase
1. Buat proyek baru di https://supabase.com/dashboard.
2. Buka Authentication > Sign In / Providers (atau Sign In Methods) dan aktifkan Anonymous Sign-ins.
3. Buka Project Settings > API. Salin Project URL dan publishable key (atau anon key lama).
4. Di Edge Functions > Secrets, tambahkan:
   - `GEMINI_API_KEY` = API key Gemini milik Anda
   - `GEMINI_MODEL` = `gemini-2.5-flash` (opsional; model dapat diganti jika nama model berubah/akses berbeda).

## 2. Pasang Edge Function
Buat function bernama `ai-spreadsheet` di Supabase Dashboard > Edge Functions.
Salin isi `supabase/functions/ai-spreadsheet/index.ts` ke editor function, lalu Deploy.
Pastikan Verify JWT aktif. Frontend melakukan anonymous sign-in dan memanggil function dengan sesi tersebut.

## 3. Hubungkan frontend
Di `index.html`, ganti:
- `PASTE_PROJECT_URL_HERE`
- `PASTE_PUBLISHABLE_OR_ANON_KEY_HERE`

dengan nilai proyek Supabase Anda. Jangan pernah menaruh Gemini API key atau service_role key di HTML.

## 4. Pasang ke GitHub
Ganti seluruh isi `index.html` di repository GitHub dengan file dari paket ini, lalu Commit changes. Vercel akan deploy otomatis.

## Fitur yang tersedia
- Multi-workbook dan multi-sheet (disimpan di localStorage browser).
- Edit sel langsung, formula bar, auto-save lokal.
- Rumus SUM, AVERAGE, MIN, MAX, COUNT, COUNTA, IF sederhana dan operasi + - * /.
- Import foto JPG/PNG/WEBP lewat Gemini Vision.
- Export XLSX, PDF, dan PNG.

## Catatan
- Data workbook saat ini tersimpan di browser/perangkat yang digunakan, bukan sinkron antarperangkat. Ekspor XLSX sebagai cadangan.
- Formula engine ini mendukung rumus dasar, bukan seluruh kompatibilitas Microsoft Excel.
- Pastikan penggunaan Gemini API sesuai kuota, harga, dan kebijakan akun Google AI Studio Anda.
- Endpoint function memerlukan pengguna anonymous Supabase. Aktifkan Anonymous Sign-ins.
