---
title: Engineering Roadmap
---

# Engineering Roadmap

Daftar inisiatif arsitektur dan penyempurnaan platform yang masih berjalan:

- [ ] **Verifikasi Backup & Off-Cluster Sync**: Memastikan _scheduled backup CronJob_ berjalan normal dan melengkapi konfigurasi secret terenkripsi (`SealedSecret`) untuk sinkronisasi off-cluster.
- [ ] **Formalisasi Standar Reliabilitas**: Menetapkan target **SLA**, **RPO**, dan **RTO** serta jadwal pengujian _restore_ backup berkala.
