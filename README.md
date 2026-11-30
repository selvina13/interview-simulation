# Interview Simulation Workspace — Selvina Ronna Ikhsani

Repository ini digunakan untuk menyimpan profil kandidat, daftar posisi target, dan catatan hasil latihan simulasi interview (HR/Behavioral, User/Technical, dan Management Trainee/Business Case) dalam **Bahasa Indonesia** maupun **Bahasa Inggris**.

## Struktur Repository

```text
interview-simulation/
├── README.md
├── context/
│   ├── profile_master.md                # Profil lengkap & terverifikasi kandidat (single source of truth)
│   ├── target_roles.md                  # Daftar perusahaan, posisi target, dan job description (JD)
│   └── companies/
│       └── <nama_perusahaan>.md         # Hasil riset profil perusahaan target & pemetaan ke profil kandidat
└── sessions/
    ├── hr_mock_logs.md                  # Log hasil simulasi interview HR / Behavioral (STAR)
    └── user_mock_logs.md                # Log hasil simulasi interview User / Technical & MT / Business Case
```

## Jalur Simulasi yang Didukung
1. **HR / Behavioral (STAR):** Perkenalan diri, motivasi, kepemimpinan, kolaborasi lintas fungsi, integritas, dan refleksi pengalaman.
2. **User / Technical:** Operations & IWS/OPEN+, OPL/TI & cascade training, SAP PM 03 MPNS, CIL/LOTO/SOC, MTBT, TOC, STPA, Lean Principles, Workload Analysis (FTE), Inventory Forecasting (Croston & SBA), Excel/Power BI, serta Supply Chain Management.
3. **Management Trainee (MT) / Business Case:** Pemecahan masalah terstruktur (MECE), estimasi kuantitatif, prioritisasi inisiatif operasional, dan rekomendasi tingkat eksekutif.

## Riset Perusahaan Otomatis & Alur Kerja
- Profil utama pada `context/profile_master.md` menjadi sumber kebenaran tunggal untuk seluruh latihan dan contoh jawaban perbaikan.
- Setiap kali Anda menyebut nama perusahaan untuk simulasi interview, agen otomatis melakukan riset profil perusahaan tersebut (**visi, misi, budaya/nilai perusahaan, dan fokus bisnis/operasionalnya**), menyimpannya ke `context/companies/<nama_perusahaan>.md`, dan mengaitkannya dengan pengalaman nyata Anda di `context/profile_master.md` untuk pertanyaan interview, evaluasi, dan contoh jawaban perbaikan.
- Setiap kali ada pembaruan profil (`context/profile_master.md`), penambahan target posisi (`context/target_roles.md`), penyimpanan riset perusahaan (`context/companies/<nama_perusahaan>.md`), atau penyimpanan hasil simulasi interview (`sessions/hr_mock_logs.md` maupun `sessions/user_mock_logs.md`), perubahan otomatis disinkronkan ke branch `main` (`git add .`, `git commit`, `git push origin main`).
