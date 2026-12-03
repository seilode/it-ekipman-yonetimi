# US-22 – Fiziksel sayım ile sistem kaydı karşılaştırma (fark/kayıp raporu)

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-54 |
| Epic | EPİC-4 (SCRUM-30) – Raporlama, Amortisman, Uyarı ve Envanter Doğrulama |
| Story Point | 5 |
| Sprint | Sprint 4 |
| Atanan | Esma |

## User Story

Bir IT Varlık Sorumlusu olarak, saha sayımında QR/barkod ile okutulan veya listelenen fiziksel cihaz listesini sistemdeki "Stokta/Zimmetli" kayıtlarla karşılaştırıp kayıp veya yeri değişmiş varlıkları gösteren uyuşmazlık raporu almak istiyorum, çünkü envanter doğruluğunu denetlemeliyim.

## Kabul Kriterleri

- [ ] Given sistemde kayıtlı 50 cihaz varken sahada 48 cihazın seri numarası okutulup sayım listesi yüklendiğinde, When "Mutabakat Raporu Oluştur" butonuna basıldığında, Then eşleşen 48 cihaz "Doğrulandı", okutulmayan 2 cihaz ise "Sayımda Bulunamadı / Kayıp Riski" olarak raporlanır.

- [ ] Given sistemde "Stokta" görünen bir cihaz fiziksel sayımda farklı bir departmanda tespit edildiğinde, When rapor üretildiğinde, Then sistem lokasyon/durum uyuşmazlığını ayrı bir satırda vurgular.
- [ ] Hatalı durum: [geçersiz giriş veya yetkisiz erişimde ne olur]

## Test Senaryosu

| Adım | Beklenen sonuç | Gerçek sonuç |
| --- | --- | --- |
| 1. | | |
| 2. | | |

## Notlar

Bu dosya SCRUM-54 ile eşleşir. Commit mesajlarında `SCRUM-54` anahtarını kullanın.
