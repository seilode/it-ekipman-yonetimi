# US-21 – Yıllık doğrulama kampanyası başlatma ve zimmet onay bildirimi

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-53 |
| Epic | EPİC-4 (SCRUM-30) – Raporlama, Amortisman, Uyarı ve Envanter Doğrulama |
| Story Point | 8 |
| Sprint | Sprint 4 |
| Atanan | Esma |

## User Story

Bir Mali İşler / IT Yöneticisi olarak, envanterdeki donanımların alış maliyeti, ekonomik ömür (ör. 3 veya 5 yıl) ve hurda değeri üzerinden yıllık doğrusal amortisman tutarlarını ve güncel net defter değerlerini raporlamak istiyorum, çünkü yenileme bütçesini ve muhasebe değerlemelerini doğru planlamalıyım.

## Kabul Kriterleri

- [ ] Given alış maliyeti 30.000 TL, hurda değeri 0 TL ve ekonomik ömrü 3 yıl olan bir dizüstü bilgisayar kaydedildiğinde, When amortisman raporu çalıştırıldığında, Then sistem yıllık amortismanı (30.000 - 0) / 3 = 10.000 TL olarak hesaplar ve geçen süreye göre güncel net defter değerini listeler.

- [ ] Given ekonomik ömrünü tamamlamış bir ekipman raporda görüntülendiğinde, When net defter değeri hesaplandığında, Then değer hurda değerinin altına düşmez (negatif defter değeri oluşmaz).
- [ ] Hatalı durum: [geçersiz giriş veya yetkisiz erişimde ne olur]

## Test Senaryosu

| Adım | Beklenen sonuç | Gerçek sonuç |
| --- | --- | --- |
| 1. | | |
| 2. | | |

## Notlar

Bu dosya SCRUM-53 ile eşleşir. Commit mesajlarında `SCRUM-53` anahtarını kullanın.
