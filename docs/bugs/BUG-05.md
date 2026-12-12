# BUG-05 – Mobil ekranda (375px) filtre açılır menüsünün veri tablosunun üzerine taşması

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-68 |
| Sprint | Sprint 2 |
| İlgili story | US-07 |
| Severity | Minor |
| Priority | Low |
| Atanan | Ece |
| Durum | Verified → Closed |

## Yeniden üretme adımları

Ekran genişliği 375px yapılır, envanter listesinde Kategori Filtresi açılır.

## Beklenen / gerçekleşen

Menü ekrana sığmalı; ancak sağa taşıp "İşlemler" sütununu kapatıyor.

## Çözüm

Düzeltme: 375 px ve altındaki ekranlar için filtre menüsüne ekran genişliğini aşmayan CSS kuralı (max-width: 100%, sola hizalı konum) eklendi. Menü artık "İşlemler" sütununu kapatmıyor.

Düzelten: Ece · Doğrulayan: Bahar (mobilde test), 5 Kasım 2026
