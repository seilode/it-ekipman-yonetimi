# TASK-01 – WBS (İş Kırılım Yapısı), CPM Kritik Yol ve Ağ Diyagramı

Jira: SCRUM-57 · Sprint 0 · Sorumlu: Selin

## 1. WBS (İş Kırılım Yapısı)

```
1.0 IT Ekipman Yönetimi ve Kaynak Planlama Sistemi
├── 1.1 Proje Yönetimi
│   ├── 1.1.1 Sprint planlama, standup, review, retrospektif
│   ├── 1.1.2 Risk ve değişiklik yönetimi (risk kaydı, CCB)
│   └── 1.1.3 Raporlama (sprint raporları, final rapor)
├── 1.2 Gereksinim Yönetimi
│   ├── 1.2.1 Kullanıcı rolleri ve vizyon
│   └── 1.2.2 Product Backlog (6 Epic, 24 story, kabul kriterleri)
├── 1.3 EPİC-1 Kimlik, Rol Yetkilendirme ve KVKK Altyapısı (US-01–04)
├── 1.4 EPİC-2 Envanter ve Yaşam Döngüsü (US-05–08)
├── 1.5 EPİC-3 Talep, Onay ve Zimmet (US-12, 13, 14, 18)
├── 1.6 EPİC-4 Raporlama, Amortisman ve Denetim (US-19, 21, 22, 24)
├── 1.7 EPİC-5 Rezervasyon ve Self-Servis (US-09, 15, 16, 23)
├── 1.8 EPİC-6 Bakım, Garanti, Stok ve Hurda (US-10, 11, 17, 20)
├── 1.9 Kalite Güvence
│   ├── 1.9.1 Test senaryoları
│   └── 1.9.2 Hata takibi (BUG-01–06)
├── 1.10 Konfigürasyon Yönetimi
│   ├── 1.10.1 GitHub reposu ve dal stratejisi
│   └── 1.10.2 CI pipeline (TASK-07)
└── 1.11 Kapanış
    ├── 1.11.1 Final rapor
    └── 1.11.2 Sunum ve demo
```

## 2. CPM etkinlik tablosu

Süreler iş günü cinsindendir. Etkinlikler story gruplarına göre oluşturulmuş, öncüller Jira'daki "Blocks" bağlantılarından türetilmiştir.

| Kod | Etkinlik | Süre | Öncül | ES | EF | LS | LF | Bolluk | Kritik |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | Gereksinim analizi ve backlog (Sprint 0) | 5 | – | 0 | 5 | 0 | 5 | 0 | EVET |
| B | Kimlik ve güvenlik: US-01, 02, 03 | 5 | A | 5 | 10 | 7 | 12 | 2 | |
| C | Envanter temeli: US-05, 06, 07 | 5 | A | 5 | 10 | 5 | 10 | 0 | EVET |
| D | Departman/maliyet merkezi: US-04 | 1 | B | 10 | 11 | 14 | 15 | 4 | |
| E | Toplu aktarım ve QR: US-08, 09 | 4 | C | 10 | 14 | 14 | 18 | 4 | |
| F | Talep-onay-zimmet: US-12, 13, 14 | 5 | B, C | 10 | 15 | 12 | 17 | 2 | |
| G | Rezervasyon ve self-servis: US-15, 16 | 4 | F | 15 | 19 | 17 | 21 | 2 | |
| H | Bakım ve uyarılar: US-10, 17, 20 | 5 | C | 10 | 15 | 10 | 15 | 0 | EVET |
| I | TCO dashboardu: US-19 | 3 | D, H | 15 | 18 | 15 | 18 | 0 | EVET |
| J | Raporlar: US-21, 22, 24 | 5 | E, I | 18 | 23 | 18 | 23 | 0 | EVET |
| K | Offboarding ve hurda: US-18, 11 | 2 | F, H | 15 | 17 | 21 | 23 | 6 | |
| L | Kaynak yoğunluk raporu: US-23 | 2 | G | 19 | 21 | 21 | 23 | 2 | |
| M | Kapanış: final rapor ve sunum | 5 | J, K, L | 23 | 28 | 23 | 28 | 0 | EVET |

**Kritik yol:** A → C → H → I → J → M · **Proje süresi:** 28 iş günü

Kritik yoldaki bir etkinlikte 1 günlük gecikme projeyi 1 gün geciktirir. En fazla bolluk K etkinliğindedir (6 gün).

## 3. Ağ diyagramı

```
        ┌─► B (5) ─┬─► D (1) ────────────┐
        │          │                     ▼
A (5) ──┤          └─► F (5) ─┬─► G (4) ─► L (2) ──┐
        │          ┌──────────┘                     │
        └─► C (5) ─┼─► E (4) ──────────────┐        │
                   │                       ▼        ▼
                   └─► H (5) ─┬─► I (3) ─► J (5) ─► M (5)
                              └─► K (2) ───────────►┘
```

Kritik yol: A – C – H – I – J – M (kalın gösterilmesi önerilir). Diyagramı draw.io ile çizip görsel olarak da ekleyebilirsiniz.
