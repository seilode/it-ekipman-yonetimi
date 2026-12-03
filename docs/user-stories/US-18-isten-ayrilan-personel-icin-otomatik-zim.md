# US-18 – İşten ayrılan personel için otomatik zimmet iade/ilişik kesme kontrolü

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-52 |
| Epic | EPİC-3 (SCRUM-29) – Talep, Onay İş Akışı ve Zimmetleme Süreçleri |
| Story Point | 2 |
| Sprint | Sprint 4 |
| Atanan | Esma |

## User Story

Bir IT Varlık Sorumlusu olarak, durumu "İşten Ayrılıyor / Pasif" olarak işaretlenen bir çalışanın üzerinde hâlâ iade edilmemiş zimmetli cihaz veya aktif lisans varsa sistemin kırmızı alarm vermesini istiyorum, çünkü personel kurumdan ayrılmadan tüm donanımları eksiksiz geri alıp erişimlerini kapatmalıyım.

## Kabul Kriterleri

- [ ] Given üzerinde 2 aktif zimmetli ekipman bulunan bir çalışan için "İşten Ayrılış (Offboarding)" süreci tetiklendiğinde, When iade durumu kontrol edildiğinde, Then sistem çalışanın kaydında ve IT uyarı panelinde "İlişik Kesme Engeli: 2 Açık Zimmet Var" kırmızı alarmı gösterir.
- [ ] Given açık zimmetli tüm cihazların iadesi sisteme girildiğinde, When tekrar kontrol edildiğinde, Then kırmızı alarm kalkar ve "Zimmet İlişiği Kesildi — Onaylı" belgesi üretilebilir hale gelir.
- [ ] Hatalı durum: [geçersiz giriş veya yetkisiz erişimde ne olur]

## Test Senaryosu

| Adım | Beklenen sonuç | Gerçek sonuç |
| --- | --- | --- |
| 1. | | |
| 2. | | |

## Notlar

Bu dosya SCRUM-52 ile eşleşir. Commit mesajlarında `SCRUM-52` anahtarını kullanın.
