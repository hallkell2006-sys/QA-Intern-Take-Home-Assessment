# AI Usage Documentation

## 1. AI Tool Used

**Tool:** ChatGPT (OpenAI)

ChatGPT digunakan sebagai asisten selama pengerjaan assessment untuk membantu memahami requirement, menganalisis skenario pengujian, dan menyusun dokumentasi.

## 2. Sections Assisted by AI

Berikut adalah bagian assessment yang dikerjakan dengan bantuan ChatGPT:

| Assessment Section | AI Assistance |
|---|---|
| 1. Requirement Understanding | Membantu memahami functional requirements, validation rules, fixtures, dan batasan assessment. |
| 2. Test Case Design | Membantu merancang 10 test case yang mencakup positive, negative, boundary, capacity, dan duplicate registration scenarios. |
| 3. Observation Evaluation and Bug Reporting | Membantu mengevaluasi O01, O02, dan O03 serta menyusun bug report berdasarkan penyimpangan yang ditemukan. |
| 4. Severity and Priority Assessment | Membantu menganalisis dampak setiap bug dan menentukan rekomendasi severity serta priority. |
| 5. Retest and Regression Testing | Membantu memilih test case untuk retest dan regression serta menentukan acceptance criteria. |
| 6. AI Claim Evaluation | Membantu mengevaluasi empat pernyataan AI berdasarkan requirement dan bukti dalam assessment packet. |

## 3. Example of AI Claim Verification

**AI Claim:**

"Because CH01 proposes patches for both bugs, QA can immediately close BUG-001 and BUG-002 without performing retesting or regression testing."

**Verification Result:** Disagree (Rejected)

**Reason:**

Setelah memeriksa assessment packet, CH01 hanya berisi usulan perbaikan dari developer. Belum tersedia bukti berupa build baru, hasil retest, maupun regression testing.

Oleh karena itu, kedua bug belum dapat ditutup hanya berdasarkan usulan patch tersebut.

**Evidence Reference:** CH01 and R02.

**Final Decision:**

Pernyataan AI ditolak karena usulan perbaikan belum membuktikan bahwa masalah telah berhasil diselesaikan. Retest dan regression testing tetap diperlukan sebelum QA merekomendasikan penutupan bug.

## 4. Verification Approach

Saran dan hasil analisis dari AI diperiksa kembali berdasarkan assessment packet, khususnya:

- Functional requirements (RQ01–RQ08).
- Assessment fixtures (FX-A, FX-B, FX-C).
- Recorded observations (O01–O03).
- Additional simulation rules (R01–R06).
- Change proposal (CH01).

Setiap saran AI yang tidak sesuai dengan informasi dalam assessment packet diperbaiki atau ditolak.

## 5. Limitations

- Bantuan AI tidak menggantikan pengujian aplikasi secara langsung.
- Tidak ada aplikasi yang di-install, dijalankan, atau diuji secara langsung.
- Tidak ada hasil pengujian yang dibuat-buat.
- Seluruh test case yang dirancang tetap memiliki status **Belum dijalankan**.
- Keputusan akhir diperiksa kembali berdasarkan requirement dan bukti yang tersedia dalam assessment packet.

## 6. Declaration

ChatGPT digunakan sebagai asisten pembelajaran dan dokumentasi selama pengerjaan assessment. Seluruh saran yang diberikan AI diperiksa kembali berdasarkan assessment packet sebelum dimasukkan ke dalam hasil akhir.
