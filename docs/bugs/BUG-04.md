# BUG-04 – Amortisman raporunda artık yıl (366 gün) hesabında 1 günlük sapma

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-67 |
| Sprint | Sprint 2 |
| İlgili story | US-21 |
| Severity | Minor |
| Priority | Medium |
| Atanan | Esma |
| Durum | Verified → Closed |

## Yeniden üretme adımları

Fatura tarihi 01.01.2024 olan cihaz eklenir, amortisman raporu 31.12.2024 itibarıyla çalıştırılır.

## Beklenen / gerçekleşen

Tam 1 yıllık amortisman hesaplanmalı; gün sayısı sabit 365 alındığı için 1 günlük fazla amortisman düşülüyor.

## Çözüm

Düzeltme: Amortisman hesabında gün sayısı sabit 365 yerine ilgili yılın gerçek gün sayısıyla (365 veya 366) hesaplanıyor. 01.01.2024 tarihli cihazda 31.12.2024 itibarıyla tam 1 yıllık amortisman çıkıyor.

Düzelten: Esma · Doğrulayan: Selin, 17 Kasım 2026
