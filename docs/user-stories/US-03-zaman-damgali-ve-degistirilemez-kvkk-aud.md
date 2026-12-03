# US-03 – Zaman damgalı ve değiştirilemez KVKK Audit Log kaydı

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-35 |
| Epic | EPİC-1 (SCRUM-27) – Kimlik, Rol Yetkilendirme ve Güvenlik (Denetim) |
| Story Point | 5 |
| Sprint | Sprint 1 |
| Atanan | Esma |

## User Story

Bir Bilgi Güvenliği ve KVKK Denetçisi olarak, sistemde yapılan tüm ekleme, güncelleme, zimmetleme ve silme işlemlerinin kullanıcı, zaman damgası ve eski/yeni değerleriyle kaydedilmesini istiyorum, çünkü olası bir veri sızıntısında veya envanter kaybında geriye dönük iz sürebilmeliyim.

## Kabul Kriterleri

- [ ] Given bir kullanıcı ekipman kaydını güncellediğinde veya zimmet atadığında, When işlem kaydedildiğinde, Then Audit Log tablosuna kullanıcı, tarih-saat, işlem türü ve eski/yeni değer otomatik yazılır.

- [ ] Given herhangi bir kullanıcı log ekranını açtığında, When bir log satırını silmeye veya değiştirmeye çalıştığında, Then sistem izin vermez (salt okunur).
- [ ] Hatalı durum: [geçersiz giriş veya yetkisiz erişimde ne olur]

## Test Senaryosu

| Adım | Beklenen sonuç | Gerçek sonuç |
| --- | --- | --- |
| 1. | | |
| 2. | | |

## Notlar

Bu dosya SCRUM-35 ile eşleşir. Commit mesajlarında `SCRUM-35` anahtarını kullanın.
