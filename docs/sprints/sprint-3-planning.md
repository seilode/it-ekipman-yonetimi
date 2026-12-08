# Sprint 3 – Sprint Planning Notu

Sprint 3 – Rezervasyon, Bakım ve Uyarılar, Konfigürasyon Yönetimi, PO/SM Rotasyonu

5–12 Kasım 2026 · PO: Selin (1. yarı) → Sude (2. yarı) · SM: Sude (1. yarı) → Ece (2. yarı) · Geliştiriciler: 1. yarı: Bahar, Esma, Ece, Sena · 2. yarı: Bahar, Esma, Selin, Sena

## Sprint hedefi

Çakışma kontrollü kaynak rezervasyonunu, Zimmetlerim self-servis ekranını, bakım maliyet takibini, kritik stok ve garanti/lisans uyarılarını ve TCO dashboardunu tamamlamak. Konfigürasyon yönetimi kurallarını belirlemek ve PO/SM rotasyonunu yapmak.

## Kapasite planlaması

60 saat. Ortalama velocity 30 SP; vize haftası riskine karşı işler ilk günlere alınarak 33 SP taahhüt edildi.

## Seçilen iş kalemleri

| Story | Jira | Başlık | SP | Sorumlu |
| --- | --- | --- | --- | --- |
| US-10 | SCRUM-45 | Bakım ve onarım kayıtlarının maliyetli takibi | 5 | Sena |
| US-15 | SCRUM-46 | Çakışma kontrollü kaynak rezervasyonu (CR-01 dahil) | 8 | Bahar |
| US-16 | SCRUM-47 | Zimmetlerim ekranı, arıza/iade talebi | 5 | Bahar |
| US-17 | SCRUM-48 | Kritik stok eşiği uyarısı | 5 | Sena |
| US-19 | SCRUM-49 | Birim bazlı dağılım ve TCO dashboardu | 5 | Sude |
| US-20 | SCRUM-50 | Garanti/lisans bitişine 30 gün kala uyarı | 5 | Sena |
| Toplam |  |  | 33 |  |

## Notlar

- **Ek işler:** Esma, Sprint 2 review'unda istenen güvenlik testini (zimmet PDF ve onay ekranları) yapacak. Risk: Sena'da 15 SP var; kapasite düşerse işler Esma'ya kaydırılacak.
- **Konfigürasyon yönetimi kuralları:** Konfigürasyon öğeleri story dosyaları, test senaryoları, bug raporları, planlama belgeleri, risk ve kriz kayıtları ile sprint raporlarıdır. Dal stratejisi: main (onaylı sürüm), develop (sprint işleri), feature/<Epic>, hotfix/<BUG>. main'e yalnızca PR, en az bir onay ve başarılı CI ile değişiklik girer. Commit mesajlarında Jira anahtarı yazılır. GitHub reposu bu kurallarla 3 Aralık'ta kurulmuştur.
- **Rol rotasyonu:** Hocanın takvimine göre bu sprintte PO ve SM değişti. Kriz 2 (kapasite kaybı) nedeniyle 9 Kasım'da ikinci bir devir yapıldı: PO Selin → Sude, SM Sude → Ece.
