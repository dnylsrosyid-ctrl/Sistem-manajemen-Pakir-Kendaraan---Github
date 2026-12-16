# Sistem Manajemen Parkir Kendaraan — INF209 (Oracle Database)

Proyek akhir mata kuliah **INF209 — Sistem Basis Data**, Program Studi Informatika, Fakultas Teknologi dan Desain, Universitas Pembangunan Jaya (Semester Gasal 2026/2027).

Sistem ini dirancang untuk menggantikan pencatatan parkir manual dengan basis data relasional **Oracle Database** yang memenuhi normalisasi **3NF**, dilengkapi *constraint* integritas data, kontrol transaksi (TCL), *VIEW*, optimasi *index* (`DBMS_XPLAN`), serta otomasi **PL/SQL** (*Trigger*, *Explicit Cursor*, dan *Stored Procedure*).

---

## 1. Lingkungan & Versi Perangkat Lunak

* **DBMS:** Oracle AI Database / Oracle FreeSQL / Oracle Database Express Edition `[isi versi yang digunakan, misal: 23ai / 21c]`
* **Client Tool:** Oracle SQL Developer `[isi versi]` / Visual Studio Code
* **Bahasa:** SQL & PL/SQL (Oracle Dialect)
* **Dependensi Eksternal:** Tidak ada (seluruh skrip berjalan langsung pada skema Oracle kosong).

---

## 2. Daftar Anggota Kelompok & Kontribusi

| No | Nama Lengkap | NIM | Peran & Kontribusi |
| :--- | :--- | :--- | :--- |
| 1 | Rafli Aurelio | 2025071027 | Perancangan skema 6 tabel (3NF), DDL/DML, PL/SQL Trigger & Prosedur, pengujian |
| 2 | `[Nama Anggota 2]` | `[NIM]` | `[Kontribusi]` |
| 3 | `[Nama Anggota 3]` | `[NIM]` | `[Kontribusi]` |

---

## 3. Struktur Direktori Paket Akhir (D12)

```text
INF209_ParkirKendaraan/
├── D01_Analisis_Kebutuhan.pdf
├── D02_Desain_ERD_Normalisasi_DataDictionary.pdf
├── SQL/
│   ├── 01_ddl_schema.sql              # D03: Tabel & constraint (PK, FK, UNIQUE, CHECK, NOT NULL)
│   ├── 02_dml_seed.sql                # D04: Data uji sintetis & operasi DML (INSERT, UPDATE, DELETE)
│   ├── 03_dql_business_queries.sql    # D05: 5 pertanyaan bisnis (JOIN, GROUP BY, HAVING, subquery)
│   ├── 04_tcl_and_views.sql           # D06: SAVEPOINT/ROLLBACK/COMMIT & 3 jenis VIEW
│   └── 05_optimization_plsql.sql      # D07: Index, DBMS_XPLAN, Trigger, Procedure & Cursor
├── D08_Test_Plan_dan_Evidence.pdf
├── D09_Laporan_Teknis.pdf
├── D10_Slide_Presentasi.pdf
├── D11_Bukti_Publikasi_Artikel_LinkedIn.pdf
└── README.md

