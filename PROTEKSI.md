# Panduan Proteksi Konten – Ujian Online SMKN Bojonggambir

Proteksi di `index.html` hanya **pencegah (deterrent)** di sisi browser. Halaman web tidak bisa
menjamin pemblokiran screenshot, screen recording, kamera eksternal, atau Developer Tools.
Perlindungan yang benar-benar kuat ada di sisi server dan di APK wrapper (poin di bawah).

## 1. Android (APK / WebView): FLAG_SECURE

Ini satu-satunya cara yang benar-benar memblokir screenshot dan screen recording di Android.

```kotlin
// MainActivity.kt – panggil SEBELUM setContentView()
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    window.setFlags(
        WindowManager.LayoutParams.FLAG_SECURE,
        WindowManager.LayoutParams.FLAG_SECURE
    )
    setContentView(R.layout.activity_main)

    val web = findViewById<WebView>(R.id.webview)
    WebView.setWebContentsDebuggingEnabled(false)   // matikan inspect via chrome://inspect
    web.isLongClickable = false
    web.setOnLongClickListener { true }              // blok long-press menu
    web.settings.javaScriptEnabled = true
    web.settings.allowFileAccess = false
    web.settings.setSupportZoom(false)
}
```

Efek FLAG_SECURE: hasil screenshot hitam, rekaman layar hitam, dan thumbnail di app switcher disembunyikan.

iOS (jika membuat wrapper): pantau `UIScreen.main.isCaptured` dan
`UIApplication.userDidTakeScreenshotNotification`, lalu sembunyikan konten / tampilkan peringatan.

## 2. Sisi server (yang paling penting)

Masalah saat ini: link Google Form di Google Sheet yang dipublikasikan bisa dibaca siapa saja
(lewat URL CSV di source code), sehingga soal bisa dibuka sebelum jadwal.

Rekomendasi:

1. **Jangan publikasikan kolom `form_url` di CSV publik.** Simpan di sheet privat.
2. Buat endpoint Google Apps Script yang memeriksa waktu di server dan baru mengembalikan link soal saat jadwal tiba:

```javascript
// Apps Script (Web App: Execute as "Me", akses "Anyone")
function doGet(e) {
  const baris = e.parameter.id;                       // indeks ujian
  const sh = SpreadsheetApp.getActive().getSheetByName('PRIVAT');
  const r = sh.getDataRange().getValues()[Number(baris) + 1];
  const [kelas, mapel, tanggal, jam, formUrl] = r;
  const mulai = new Date(tanggal + 'T' + jam + ':00+07:00').getTime();
  const selesai = mulai + 60 * 60000;
  const now = Date.now();
  const ok = now >= mulai && now < selesai;
  return ContentService.createTextOutput(JSON.stringify(ok ? { url: formUrl } : { url: null }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

3. Di Google Form: aktifkan **Batasi 1 tanggapan**, **Wajib login**, acak urutan soal/opsi,
   dan nonaktifkan tampilan skor/jawaban sebelum waktu ujian berakhir.
4. Isi `LOG_ENDPOINT` di `index.html` dengan URL Apps Script yang menyimpan audit log (kolom: sesi, jenis, waktu, kelas, mapel).
5. Siapkan pengawas ruang: kamera/foto fisik tidak bisa dicegah oleh software.

## 3. Yang diterapkan di index.html

| Fitur | Keterangan | Batasan |
|---|---|---|
| Nonaktif seleksi teks, copy/cut/paste, klik kanan, drag & drop | Input/select tetap normal | Bisa dilewati dengan reader mode / disable JS |
| Blok F12, Ctrl+Shift+I/J/C/K, Ctrl+U/S/P | Muncul notifikasi, tidak mengeluarkan siswa | Tidak berlaku di dalam iframe Google Form (beda domain) |
| Deteksi DevTools (heuristik ukuran jendela) | Peringatan setelah 3 deteksi berturut-turut | Bisa false positive/negative; dilewati di perangkat sentuh |
| Watermark berulang + kode sesi | Memudahkan pelacakan jika layar difoto | Foto/screenshot tetap bisa dibuat |
| Perisai saat tab/app disembunyikan | Menutup konten di app switcher | Tidak mencegah screenshot saat halaman aktif |
| Deteksi PrintScreen, cetak diblokir (CSS @media print) | Kosongkan clipboard + peringatan | Win+Shift+S, Snipping Tool, kamera tidak terdeteksi |
| Audit log (memori + opsional ke endpoint) | Tanpa localStorage | Perlu backend untuk penyimpanan permanen |
| Gambar tidak bisa di-drag/long-press | `draggable=false`, callout dimatikan | Logo tetap bisa diunduh lewat URL |

Tidak ada data sensitif di localStorage; sessionStorage hanya menyimpan bendera `sambutan`.
