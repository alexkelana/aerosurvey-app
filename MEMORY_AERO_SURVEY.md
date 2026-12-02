# Memory Sesi — Alur app.py (AeroSurvey Pro v3.2.1)

Aturan sesi ini:
- Editing dilakukan di lokal saja, TIDAK push ke remote.
- Test jalankan aplikasi di lokal setelah diedit.
- Commit dilakukan di lokal saja.

## Ringkasan file
- `app.py` — skrip Streamlit utama (~46 KB, 1172 baris)
- `requirements.txt` — streamlit, requests, folium, streamlit-folium, pandas, Pillow, streamlit-js-eval
- Remote: https://github.com/alexkelana/aerosurvey-app.git (branch main, working tree clean)

## Alur aplikasi

### 1. Konfigurasi & Inisialisasi (baris 1–257)
- `st.set_page_config`: judul "AeroSurvey Pro - Pelaporan Survey Udara", icon ✈️, layout wide, sidebar collapsed.
- Custom CSS menyembunyikan sidebar, toolbar GitHub/Deploy Cloud; membangun `.app-header`.
- `get_secret(key, default_val)`: baca `st.secrets` dengan fallback default.
- Session State defaults: `config` (ADMIN_EMAIL, APPS_SCRIPT_URL, ADMIN_PIN, UPLOAD_ROOT_FOLDER_ID, ADMIN_BACKUP_ROOT_FOLDER_ID, SUMMARY_SHEET_ID, ORDER_SITES_MAP_URL, SOP_DRIVE_URL), `role="petugas"`, `is_phase1_completed=False`, `is_phase2_enabled=False`, `site`, `pilot_name`, `pilot_email`, `drone_model`, `custom_drone`, `created_folder_url`, `coords`/`lat`/`lng` (default Jakarta -6.2088, 106.8456), `reports=[]`, `gps_detected`, `coords_from_top_exif`, `top_photo_name`, `map_token`, `coord_text_input`.
- `consume_gps_query_params()`: baca `gps_lat`/`gps_lng` dari URL query params → tulis ke session state, hapus param dari URL (dipakai di awal run sebelum widget koordinat).
- `DRONE_OPTIONS`: daftar model drone + "Lainnya...".

### 2. Helper Functions (baris 283–558)
- `is_valid_email(email)`: validasi format email via regex.
- `_ratio_to_float`, `_dms_to_decimal`: konversi GPS EXIF.
- `extract_image_exif(file_bytes, filename)`: baca EXIF via PIL (DateTime, Make/Model, GPSInfo) → dict status OK/PARTIAL/FAIL.
- `render_exif_inspector()`: uploader multi-file JPG/JPEG/TIFF → tabel metadata + metrik OK/Sebagian/Gagal.
- `backend_config_payload()`: subset config yang dikirim ke backend Code.gs.
- `check_mail_quota()`: panggil backend `action=mailQuota` (POST, fallback GET).
- `create_drive_folder(site_name, month_str, email_pilot)`: backend `action=createFolder`; demo/mock jika tidak ada APPS_SCRIPT_URL.
- `submit_survey_report(report_data)`: simpan ke `st.session_state.reports`, backend `action=submitReport`; offline mode jika gagal/tidak ada URL.

### 3. Header (baris 564–577)
- Role pill (Administrator / Petugas Lapangan) + bulan aktif.

### 4. Main Tabs (gantikan sidebar) — baris 582–1172

#### Tab 1: ✈️ Formulir Survey
- Expander "Cek Metadata EXIF foto" (render_exif_inspector).
- **Tahap 1: Buat Folder Upload di Google Drive**
  - Input Nama Site / ID Tower + Email Pilot (disabled setelah phase1 selesai).
  - Tombol "📁 Buat Folder Upload" → validasi email → create_drive_folder → simpan created_folder_url, tombol buka folder Drive.
  - Card aturan wajib verifikasi EXIF (GPS, altitude, waktu) pada 7 foto + 1 video.
  - Tombol "✓ Selesai Upload (Lanjut ke Tahap 2)" → is_phase1_completed=True, is_phase2_enabled=True, st.rerun().
- **Tahap 2: Pengisian Data Laporan & Koordinat Lokasi** (terkunci sampai Tahap 1 selesai)
  - Input Nama Pilot, selectbox Model Drone ("Lainnya..." → input custom), Site readonly.
  - Upload Foto Top Tower (JPG/JPEG) → extract_image_exif → kunci koordinat lat/lng, coords_from_top_exif=True.
  - Peta Folium (satelit Esri + OSM) menampilkan titik dari EXIF saja (tidak ada input manual koordinat).
  - Tombol "🚀 Kirim Laporan": validasi nama pilot & coords_from_top_exif → bangun report_payload → submit_survey_report → tampilkan rekap sinkronisasi + tombol buka folder backup.
  - Tombol "🔄 Buat Laporan Baru (Reset)" → reset session state phase + st.rerun().

#### Tab 2: ⚙️ Pengaturan
- Mode Akses: admin kembali ke petugas; petugas masukkan PIN (default "1234") untuk buka admin.
- Jika admin: form konfigurasi backend (URL Apps Script, Email Admin, PIN, ID Folder Upload, ID Folder Backup, ID Sheet Rekap, Link Order Sites Map, Link SOP Drive) → tombol "Simpan Pengaturan".
- Cek Kuota MailApp: tombol panggil check_mail_quota() → tampilkan sisa kuota.
- Rekapitulasi Survey (Sesi Ini): total laporan, bulan aktif, status backend; tabel laporan + tombol Ekspor CSV.

#### Tab 3: 📄 Bantuan & Dokumen
- Tombol Buka Order Sites Map.
- Dokumen SOP: link Google Drive (/view → /preview untuk iframe), iframe preview, tombol unduh PDF SOP_Pelaporan_Survey_Aerial.pdf (baca dari file lokal).
- Alur kerja singkat (4 langkah).
- Caption: AeroSurvey Pro v3.2.1 · Aerial Jaya.

## Titik entri perubahan yang umum diedit
- Session state defaults (baris 141–216)
- DRONE_OPTIONS (baris 259–277)
- Helper functions (baris 283–558)
- Tab 1 form & submit (baris 591–936)
- Tab 2 konfigurasi admin (baris 941–1091)
- Tab 3 bantuan & SOP (baris 1096–1172)
