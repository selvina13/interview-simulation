# Interview Simulation Workspace — Selvina Ronna Ikhsani

Repository ini digunakan untuk menyimpan profil kandidat, daftar posisi target, dan catatan hasil latihan simulasi interview (HR/Behavioral, User/Technical, dan Management Trainee/Business Case) dalam **Bahasa Indonesia** maupun **Bahasa Inggris**.

## Struktur Repository

```text
interview-simulation/
├── README.md
├── context/
│   ├── profile_master.md      # Profil lengkap & terverifikasi kandidat (single source of truth)
│   └── target_roles.md        # Daftar perusahaan, posisi target, dan job description (JD)
└── sessions/
    ├── hr_mock_logs.md        # Log hasil simulasi interview HR / Behavioral (STAR)
    └── user_mock_logs.md      # Log hasil simulasi interview User / Technical & MT / Business Case
```

## Jalur Simulasi yang Didukung
1. **HR / Behavioral (STAR):** Perkenalan diri, motivasi, kepemimpinan, kolaborasi lintas fungsi, integritas, dan refleksi pengalaman.
2. **User / Technical:** Operations & IWS/OPEN+, OPL/TI & cascade training, SAP PM 03 MPNS, CIL/LOTO/SOC, MTBT, TOC, STPA, Lean Principles, Workload Analysis (FTE), Inventory Forecasting (Croston & SBA), Excel/Power BI, serta Supply Chain Management.
3. **Management Trainee (MT) / Business Case:** Pemecahan masalah terstruktur (MECE), estimasi kuantitatif, prioritisasi inisiatif operasional, dan rekomendasi tingkat eksekutif.

## Alur Kerja & Sinkronisasi Git Otomatis
- Profil utama pada `context/profile_master.md` menjadi sumber kebenaran tunggal untuk seluruh latihan dan contoh jawaban perbaikan.
- Setiap kali ada pembaruan profil (`context/profile_master.md`), penambahan target posisi (`context/target_roles.md`), atau penyimpanan hasil simulasi interview (`sessions/hr_mock_logs.md` maupun `sessions/user_mock_logs.md`), perubahan otomatis disimpan ke repository dan disinkronkan ke branch `main` (`git add .`, `git commit`, `git push origin main`).
