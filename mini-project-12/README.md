# Mini Case P12 — AI-Assisted Security Analysis & MITRE ATT&CK Mapping

Folder ini berisi pengerjaan **Project Mini Case Pertemuan 12** mata kuliah **Keamanan Komputer** menggunakan dataset `CIC-IDS2017.csv`, `RandomForestClassifier`, pemetaan **MITRE ATT&CK**, visualisasi alert, serta *AI-Assisted SOC Triage* dengan verifikasi manusia (*Human-in-the-Loop*).

## Skenario Terpilih
* **Kasus A — Pemetaan Jaringan Eksternal (`BENIGN` + `PortScan`)**
* **Konteks SOC:** Firewall perimeter mencatat lonjakan koneksi berdurasi singkat ke banyak port tujuan pada jam kerja.
* **MITRE ATT&CK:**
  * **Tactic:** Discovery (`TA0007`) / Reconnaissance (`TA0043`)
  * **Technique:** `T1046` (Network Service Discovery) & `T1595.001` (Active Scanning)

## Tahapan Pengerjaan di Notebook
1. **Tahap 1 — Preprocessing & Pelatihan Model IDS:** Memuat dan membersihkan `CIC-IDS2017.csv`, memfilter kelas `BENIGN` dan `PortScan`, lalu melatih `RandomForestClassifier` dan mengekstrak `predict_proba`.
2. **Tahap 2 — Alert Enrichment & MITRE ATT&CK Mapping:** Menyusun tabel alert berisi `Destination Port`, `Flow Duration`, `Total Fwd Packets`, `Flow Bytes/s`, `Confidence_Score`, `MITRE_Tactic`, `MITRE_Technique`, serta level `Severity` (`MEDIUM`, `HIGH`, `CRITICAL`).
3. **Tahap 3 — Visualisasi Dashboard Mini SOC:** Membuat grafik distribusi alert (`sns.countplot`) berdasarkan `Severity` / `MITRE_Technique` dengan label angka di tiap batang.
4. **Tahap 4 — AI-Assisted Triage & Human Verification:** Mengekspor minimal 2 alert berprioritas `HIGH`/`CRITICAL` ke format JSON (gaya log SIEM Wazuh), mengujinya dengan *SOC Triage Prompt* ke AI Assistant, dan melakukan verifikasi kritis manusia sebelum tindakan pemblokiran.

## Ketentuan File Pengumpulan
* **Notebook:** `KK_P12_MiniCase_[Nama]_[NIM].ipynb`
* **Laporan PDF:** `KK_P12_MiniCase_[Nama]_[NIM].pdf`