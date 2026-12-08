# BUG-06 – Garanti/lisans bitişine tam 30 gün kala uyarının tetiklenmemesi (sınır değer hatası)

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-69 |
| Sprint | Sprint 3 |
| İlgili story | US-20 |
| Severity | Major |
| Priority | Medium |
| Atanan | Sena |
| Durum | Verified → Closed |

## Yeniden üretme adımları

Bitiş tarihi tam 30 gün sonrası olan lisans oluşturulur, Uyarı Merkezi açılır.

## Beklenen / gerçekleşen

30 gün ve daha az kalanlar listelenmeli; sorguda <= 30 yerine < 30 kullanıldığı için 30. günde uyarı çıkmıyor.

## Çözüm

Düzeltme: Uyarı sorgusundaki `< 30` koşulu `<= 30` olarak değiştirildi; bitişine tam 30 gün kalan kayıtlar artık uyarı listesinde görünüyor.

Düzelten: Sena · Doğrulayan: Esma, 11 Kasım 2026
