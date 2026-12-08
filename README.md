# QA Intern – Take-Home Assessment

## 1. Requirement Understanding

### 1.1 Ringkasan Alur Sistem

Berdasarkan requirement dalam assessment packet, alur reservasi workshop adalah sebagai berikut:

1. Peserta memasukkan participant code dan jumlah kursi yang ingin dipesan.
2. Sistem memvalidasi participant code: wajib diisi, menghapus spasi di awal dan akhir, mengubah huruf menjadi uppercase, serta memastikan formatnya satu huruf A–Z diikuti tiga angka.
3. Sistem memvalidasi quantity sebagai bilangan bulat antara 1–5 dan memastikan jumlah kursi yang diminta tidak melebihi sisa kursi workshop.
4. Sistem memeriksa apakah participant code yang sudah dinormalisasi telah memiliki reservasi aktif pada workshop yang sama.
5. Jika semua validasi berhasil, sistem membuat satu reservasi aktif dengan ID unik, menyimpan data reservasi, mengurangi sisa kursi, dan menampilkan konfirmasi berisi reservation ID serta quantity. Jika validasi gagal, sistem menampilkan pesan kesalahan tanpa membuat reservasi atau mengurangi sisa kursi.

### 1.2 Pertanyaan Klarifikasi

1. **Bagaimana sistem menangani dua permintaan reservasi yang masuk secara bersamaan ketika sisa kursi terbatas?**  
   Hal ini dapat memengaruhi pengujian risiko overbooking. Untuk assessment ini, pengujian concurrency penuh tidak dilakukan karena tidak termasuk dalam scope.

2. **Apakah terdapat format pesan error atau standar tampilan tertentu yang harus digunakan?**  
   Hal ini dapat memengaruhi pengujian konsistensi pesan dan pengalaman pengguna. Untuk assessment ini, pesan error dianggap sesuai selama menjelaskan alasan penolakan.

### 1.3 Asumsi dan Batasan

- Seluruh record pada fixture dianggap sebagai reservasi aktif.
- Setiap test case dimulai dari fixture yang telah ditentukan dan tidak mewarisi perubahan dari test case lain.
- Remaining seats dihitung dari kapasitas workshop dikurangi total quantity seluruh reservasi aktif.
- Scope pengujian meliputi form reservasi, tombol Daftar, daftar reservasi aktif, dan indikator sisa kursi.
- Pembatalan reservasi, pembayaran, login, export, serta notifikasi eksternal tidak termasuk scope.
- Pengujian concurrency penuh tidak diwajibkan dalam assessment ini.

---

## 2. Test Case Design

### 2.1 Test Cases

Seluruh test case berikut dirancang berdasarkan requirement RQ01–RQ08. Test case belum dijalankan pada aplikasi, sehingga statusnya tetap **Belum dijalankan**.

| ID | Requirement | Type | Fixture dan Input | Expected Result | Status |
|---|---|---|---|---|---|
| TC01 | RQ01, RQ02, RQ03, RQ05 | Positive – Minimum quantity | FX-A; Code: P002; Quantity: 1 | Reservasi berhasil dibuat dengan quantity 1. Sisa kursi menjadi 7. Konfirmasi menampilkan reservation ID dan quantity. | Belum dijalankan |
| TC02 | RQ02, RQ03, RQ05 | Positive – Maximum quantity | FX-A; Code: P002; Quantity: 5 | Reservasi berhasil dibuat dengan quantity 5. Sisa kursi menjadi 3. Konfirmasi menampilkan reservation ID dan quantity. | Belum dijalankan |
| TC03 | RQ02, RQ06 | Negative – Quantity minimum boundary | FX-A; Code: P002; Quantity: 0 | Sistem menolak quantity 0 dan menampilkan pesan kesalahan. Tidak ada record baru dan sisa kursi tetap 8. | Belum dijalankan |
| TC04 | RQ02, RQ06 | Negative – Quantity above maximum | FX-A; Code: P002; Quantity: 6 | Sistem menolak quantity 6 dan menampilkan pesan kesalahan. Tidak ada record baru dan sisa kursi tetap 8. | Belum dijalankan |
| TC05 | RQ03, RQ05 | Positive – Quantity equals remaining seats | FX-C; Code: P002; Quantity: 2 | Reservasi berhasil karena quantity sama dengan sisa kursi. Sisa kursi menjadi 0 dan satu record baru dibuat. | Belum dijalankan |
| TC06 | RQ03, RQ06 | Negative – Quantity exceeds remaining seats | FX-C; Code: P002; Quantity: 3 | Sistem menolak reservasi karena sisa kursi hanya 2. Tidak ada record baru dan sisa kursi tetap 2. | Belum dijalankan |
| TC07 | RQ01, RQ04, RQ06 | Negative – Duplicate after normalization | FX-B; Existing code: P001; Input code: `' p001 '`; Quantity: 2 | Sistem menormalisasi input menjadi P001 lalu menolak reservasi duplikat. Tidak ada record baru dan sisa kursi tetap 7. | Belum dijalankan |
| TC08 | RQ01, RQ06 | Negative – Invalid code format | FX-A; Code: P02; Quantity: 1 | Sistem menolak participant code karena format tidak sesuai. Tidak ada record baru dan sisa kursi tetap 8. | Belum dijalankan |
| TC09 | RQ02, RQ06 | Negative – Fractional quantity | FX-A; Code: P002; Quantity: 1.5 | Sistem menolak quantity pecahan karena quantity harus berupa bilangan bulat. Tidak ada record baru dan sisa kursi tetap 8. | Belum dijalankan |
| TC10 | RQ01, RQ06 | Negative – Internal whitespace in code | FX-A; Code: P 002; Quantity: 1 | Sistem menolak participant code karena spasi di tengah kode tidak diperbolehkan. Tidak ada record baru dan sisa kursi tetap 8. | Belum dijalankan |

### 2.2 Test Coverage

Test case mencakup:

- Positive testing untuk quantity minimum dan maksimum yang valid.
- Negative testing untuk quantity 0, quantity 6, dan quantity pecahan.
- Pengujian kapasitas ketika quantity sama dengan dan melebihi remaining seats.
- Pengujian duplicate registration setelah normalisasi participant code.
- Pengujian format participant code yang tidak valid.

**Gap atau risiko yang belum tercakup:** Pengujian concurrency, yaitu ketika dua permintaan reservasi diproses secara bersamaan saat sisa kursi terbatas. Hal ini berpotensi menyebabkan overbooking jika pengelolaan kapasitas tidak berjalan dengan benar. Pengujian concurrency penuh tidak dilakukan karena berada di luar scope assessment.

---

## 3. Observation Evaluation and Bug Reporting

### 3.1 Evaluation of Observations

Evaluasi dilakukan berdasarkan rekaman observasi yang tersedia di assessment packet, bukan berdasarkan pengujian langsung oleh penulis.

| Observation | Verdict | Reason |
|---|---|---|
| O01 | Penyimpangan | Quantity 5 seharusnya valid berdasarkan RQ02, tetapi sistem menolaknya dengan pesan bahwa quantity hanya boleh 1 sampai 4. |
| O02 | Penyimpangan | Input `' p001 '` seharusnya dinormalisasi menjadi P001 dan ditolak sebagai duplikat, tetapi sistem justru membuat reservasi baru. |
| O03 | Sesuai | Quantity 3 melebihi remaining seats sebanyak 2. Sistem menolak reservasi dan tidak mengubah data maupun sisa kursi. |

### 3.2 Bug Report – BUG-001

**Title:** Sistem menolak reservasi dengan quantity 5 meskipun masih memenuhi batas maksimum yang diperbolehkan.

- **Build:** QA-rc1
- **Environment:** Desktop, Chromium 128.0, viewport 1366×768
- **Precondition:** Menggunakan fixture FX-A, workshop WS-A memiliki kapasitas 8, remaining seats 8, dan belum memiliki reservasi aktif.
- **Input:**
  - Participant code: `P002`
  - Quantity: `5`

**Steps to Reproduce:**

1. Buka form reservasi workshop WS-A.
2. Masukkan participant code P002.
3. Masukkan quantity 5.
4. Klik tombol Daftar.
5. Amati pesan hasil, daftar reservasi, dan remaining seats.

**Expected Result:**

- Reservasi berhasil dibuat.
- Sistem menghasilkan satu reservation ID unik.
- Record baru menyimpan workshop WS-A, normalized code P002, dan quantity 5.
- Remaining seats berubah dari 8 menjadi 3.
- Sistem menampilkan konfirmasi reservasi.

**Actual Result:**

- Sistem menampilkan pesan: "Jumlah hanya boleh 1 sampai 4."
- Reservasi tidak berhasil dibuat.
- Tidak ada record baru.
- Remaining seats tetap 8.

**Requirement Reference:** RQ02, RQ05, RQ06.

**Impact:** Peserta tidak dapat memesan jumlah kursi maksimum yang sebenarnya diperbolehkan. Hal ini membatasi fungsi reservasi yang seharusnya mendukung quantity 1–5.

**Evidence and Reproduction Boundary:** Berdasarkan satu percobaan yang tercatat pada O01 dalam assessment packet. Belum tersedia hasil retest atau informasi mengenai frekuensi kejadian.

### 3.3 Bug Report – BUG-002

**Title:** Sistem menerima reservasi duplikat karena participant code dengan variasi spasi dan huruf kecil tidak ditangani sesuai aturan normalisasi.

- **Build:** QA-rc1
- **Environment:** Desktop, Chromium 128.0, viewport 1366×768
- **Precondition:** Menggunakan fixture FX-B, workshop WS-A memiliki kapasitas 8, remaining seats 7, dan satu reservasi aktif:
  - Reservation ID: B001
  - Participant code: P001
  - Quantity: 1
- **Input:**
  - Participant code: `' p001 '` (terdapat satu spasi di awal dan akhir, serta huruf p lowercase)
  - Quantity: `2`

**Steps to Reproduce:**

1. Buka form reservasi workshop WS-A.
2. Masukkan participant code `' p001 '`.
3. Masukkan quantity 2.
4. Klik tombol Daftar.
5. Amati pesan hasil, daftar reservasi, dan remaining seats.

**Expected Result:**

- Sistem menghapus spasi di awal dan akhir serta mengubah huruf menjadi uppercase.
- Participant code menjadi P001.
- Sistem mendeteksi bahwa P001 sudah memiliki reservasi aktif pada workshop WS-A.
- Reservasi ditolak.
- Tidak ada record baru dan remaining seats tetap 7.

**Actual Result:**

- Sistem menerima reservasi baru.
- Record baru tercatat sebagai B002 dengan participant code `p001` dan quantity 2.
- Remaining seats berkurang menjadi 5.

**Requirement Reference:** RQ01, RQ04, RQ05, RQ06.

**Impact:** Sistem dapat menerima lebih dari satu reservasi aktif untuk participant code yang sama pada workshop yang sama. Hal ini berisiko menyebabkan data pendaftaran tidak konsisten dan melanggar aturan duplicate registration.

**Evidence and Reproduction Boundary:** Berdasarkan satu percobaan yang tercatat pada O02 dalam assessment packet. Belum tersedia hasil retest atau informasi mengenai frekuensi kejadian. Penyebab teknis pastinya belum dapat dipastikan dari observasi yang tersedia.

---

## 4. Severity and Priority Assessment

Severity dan Priority dinilai secara terpisah berdasarkan dampak fungsional serta konteks bisnis yang diberikan dalam assessment packet.

| Bug ID | Severity | Reason | Priority | Reason |
|---|---|---|---|---|
| BUG-001 | S2 – Major | Sistem menolak quantity 5 yang seharusnya valid. Namun, reservasi masih dapat dilakukan untuk quantity 1–4. | P1 | Perlu diperbaiki sebelum planned release agar batas quantity sesuai requirement. |
| BUG-002 | S2 – Major | Sistem dapat menerima reservasi duplikat untuk participant code yang sama setelah seharusnya dinormalisasi. Hal ini melanggar aturan bisnis dan berisiko mengganggu pengelolaan kapasitas. | P1 | Perlu diperbaiki sebelum planned release karena perlindungan terhadap duplicate registration dan kapasitas workshop merupakan kebutuhan utama. |

### 4.1 Recommended Handling Order

1. **BUG-002 – Duplicate Registration:** Direkomendasikan untuk ditangani terlebih dahulu karena dapat menyebabkan lebih dari satu reservasi aktif untuk peserta yang sama dan mengganggu integritas data pendaftaran.
2. **BUG-001 – Quantity Boundary:** Ditangani berikutnya agar sistem menerima quantity maksimum sesuai requirement.

### 4.2 Priority Considerations

Rekomendasi Priority masih bersifat sementara karena assessment packet tidak menyediakan informasi mengenai frekuensi penggunaan nyata, jumlah pengguna aktual, tanggal release yang pasti, atau workaround yang telah diverifikasi.

Informasi tambahan yang dapat memengaruhi Priority adalah tanggal planned release. Jika release semakin dekat, urgensi penyelesaian kedua bug dapat meningkat.

Keputusan akhir terkait release tetap menjadi tanggung jawab product dan engineering team.

---

## 5. Retest and Regression Testing Plan

Berdasarkan usulan patch pada CH01, pengujian lanjutan diperlukan untuk memastikan perbaikan berjalan sesuai requirement dan tidak menimbulkan masalah pada fungsi terkait.

Belum tersedia build baru maupun hasil pengujian setelah patch. Oleh karena itu, seluruh test case pada bagian ini tetap berstatus **Belum dijalankan**.

### 5.1 Selected Test Cases

| Order | Test Case | Test Type | Related Bug | Purpose | Status |
|---|---|---|---|---|---|
| 1 | TC07 | Retest | BUG-002 | Memastikan input `' p001 '` dinormalisasi menjadi P001 dan ditolak sebagai reservasi duplikat. | Belum dijalankan |
| 2 | TC02 | Retest | BUG-001 | Memastikan quantity 5 diterima dan reservasi berhasil dibuat sesuai batas maksimum. | Belum dijalankan |
| 3 | TC01 | Regression | Related quantity validation | Memastikan quantity 1 yang sebelumnya valid tetap dapat diproses setelah perubahan validasi quantity. | Belum dijalankan |
| 4 | TC08 | Regression | Related participant code validation | Memastikan participant code dengan format tidak valid tetap ditolak setelah perubahan normalisasi kode. | Belum dijalankan |

### 5.2 Retest vs Regression Testing

- **Retest:** Menguji kembali skenario yang sebelumnya menunjukkan bug untuk memastikan masalah telah diperbaiki.
- **Regression Testing:** Menguji fungsi terkait untuk memastikan perubahan pada sistem tidak merusak fungsi yang sebelumnya sudah berjalan dengan benar.

### 5.3 Remaining Risk

Pengujian concurrency belum dilakukan. Dua atau lebih permintaan reservasi yang diproses bersamaan masih menjadi risiko yang perlu dipertimbangkan, khususnya terkait kemungkinan overbooking. Namun, pengujian concurrency penuh tidak termasuk scope wajib assessment ini.

### 5.4 Acceptance Criteria

Bug dapat direkomendasikan untuk ditutup apabila:

1. TC07 berhasil menolak reservasi duplikat setelah participant code dinormalisasi, tanpa membuat record baru atau mengurangi remaining seats.
2. TC02 berhasil menerima quantity 5, membuat satu record baru, dan mengurangi remaining seats dari 8 menjadi 3.
3. TC01 tetap berhasil menerima quantity 1 dan mengurangi remaining seats dari 8 menjadi 7.
4. TC08 tetap menolak participant code dengan format tidak valid tanpa mengubah data reservasi.
5. Pesan hasil, daftar reservasi aktif, dan indikator remaining seats menunjukkan hasil yang konsisten.

Setelah seluruh hasil pengujian dievaluasi, QA dapat memberikan rekomendasi penutupan bug kepada product dan engineering team.

---

## 6. AI Claim Evaluation

Empat pernyataan AI berikut dievaluasi berdasarkan requirement, observasi, dan aturan dalam assessment packet.

### AI-1 – Pengujian Quantity dan Negative Testing

**Pernyataan AI:** "Jika quantity 1 dan quantity 5 sudah diuji, seluruh validasi quantity, kapasitas, dan duplicate registration sudah tercakup. Negative test case tidak diperlukan."

**Keputusan: Disagree (Tidak Setuju)**

**Alasan:** Pengujian quantity 1 dan 5 saja belum cukup untuk mencakup seluruh skenario validasi. Masih diperlukan negative test case untuk menguji quantity yang tidak valid, jumlah kursi yang tidak mencukupi, serta kode peserta yang sudah terdaftar.

**Referensi:** RQ02, RQ03, RQ04, TC03, TC04, TC06, TC07, TC09.

**Koreksi:** Pengujian batas minimum dan maksimum yang valid harus dilengkapi dengan negative testing untuk memastikan input yang tidak valid, kapasitas kursi yang tidak mencukupi, dan reservasi duplikat dapat ditolak oleh sistem.

### AI-2 – Severity dan Priority

**Pernyataan AI:** "O01 pasti memiliki Severity S1 dan Priority P0 karena sistem menampilkan pesan error. Severity menentukan Priority."

**Keputusan: Disagree (Tidak Setuju)**

**Alasan:** Munculnya pesan error tidak otomatis menunjukkan masalah Critical. Pada O01, masalah hanya terjadi pada batas quantity maksimum, yaitu quantity 5 yang seharusnya valid tetapi ditolak. Alur reservasi masih dapat digunakan untuk quantity 1–4. Oleh karena itu, Severity S2 – Major lebih tepat.

Priority juga harus dinilai secara terpisah berdasarkan urgensi bisnis dan konteks release. P1 merupakan rekomendasi yang tepat karena bug perlu diperbaiki sebelum planned release.

**Referensi:** O01, R03, R04, R05, RQ02.

**Koreksi:** Severity dan Priority merupakan dua penilaian yang berbeda. BUG-001 direkomendasikan memiliki Severity S2 – Major dan Priority P1 – sebelum planned release.

### AI-3 – Penutupan Bug Setelah Usulan Patch

**Pernyataan AI:** "Karena CH01 sudah mengusulkan patch untuk kedua bug, QA dapat langsung menutup BUG-001 dan BUG-002 tanpa melakukan retest atau regression testing."

**Keputusan: Disagree (Tidak Setuju)**

**Alasan:** CH01 hanya menjelaskan usulan perbaikan dari developer. Belum tersedia build baru maupun hasil pengujian yang membuktikan bahwa kedua bug sudah diperbaiki. QA tetap harus melakukan retest untuk memastikan bug tidak muncul kembali dan regression testing untuk memastikan perubahan tidak merusak fungsi lain.

**Referensi:** CH01, R02, Deliverable 5.

**Koreksi:** BUG-001 dan BUG-002 belum dapat ditutup hanya berdasarkan usulan patch. QA harus melakukan retest dan regression testing terlebih dahulu, kemudian mengevaluasi hasilnya sebelum merekomendasikan penutupan bug.

### AI-4 – Prediksi AI sebagai Hasil Pengujian

**Pernyataan AI:** "AI memprediksi seluruh test case akan berhasil, sehingga QA boleh langsung memberikan status Pass tanpa menjalankan pengujian."

**Keputusan: Disagree (Tidak Setuju)**

**Alasan:** Prediksi AI tidak dapat menggantikan bukti hasil pengujian. Seluruh test case yang telah dibuat masih berstatus Belum dijalankan. QA harus menjalankan setiap test case dan membandingkan hasil aktual dengan expected result sebelum menentukan status Pass atau Fail.

**Referensi:** R02, RQ08, Deliverable 2.

**Koreksi:** Status Pass hanya dapat diberikan apabila test case telah dijalankan dan hasil aktual sesuai dengan expected result. Jika belum dijalankan, status harus tetap Belum dijalankan.

---

## Declaration

Penilaian ini disiapkan dengan bantuan dari ChatGPT. AI digunakan untuk membantu memahami persyaratan, mengatur skenario pengujian, mengevaluasi pengamatan yang direkam, menyusun laporan bug, dan meninjau tingkat keparahan, prioritas, pengujian ulang, regresi, dan klaim AI.

Semua kesimpulan diperiksa terhadap paket penilaian yang disediakan. Tidak ada eksekusi aplikasi, instalasi, otomatisasi, atau reproduksi independen yang dilakukan. Semua kasus uji yang diusulkan tetap ditandai sebagai Belum dijalankan.
