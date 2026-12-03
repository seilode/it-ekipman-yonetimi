# IT Ekipman Yönetimi ve Kaynak Planlama Sistemi

Düzce Üniversitesi · YBS 471 Yazılım Yönetimi · 2026-2027 Güz Dönem Projesi

Kurumdaki bilgisayar, yazılım lisansı, test cihazı ve toplantı kiti gibi IT varlıklarını kayıttan hurdaya kadar izleyen bir sistemin Agile/Scrum ile yönetimi. Sistem talep, onay ve zimmet süreçlerini dijitalleştirir. Paylaşımlı kaynakların rezervasyonunu planlar, KVKK denetimi için değiştirilemez kayıt tutar.

Bu repo projenin yönetim çıktılarını sürüm kontrolüyle tutar: user story dosyaları, test senaryoları, bug raporları, planlama belgeleri (WBS, CPM, COCOMO), risk kaydı, kalite güvence ve konfigürasyon planları, sprint raporları.

## Ekip ve roller

| Üye | Epic sorumluluğu | Product Owner | Scrum Master |
| --- | --- | --- | --- |
| Selin | EPİC-2 IT Ekipman Envanter ve Yaşam Döngüsü (ISO 19770) | Sprint 3 (1. yarı) | Sprint 2 |
| Sude (Zeynep Sude) | EPİC-4 Raporlama, Amortisman, Uyarı ve Denetim Analitiği | Sprint 3 (2. yarı) | Sprint 3 (1. yarı) |
| Esma | EPİC-1 Kimlik, Rol Yetkilendirme ve KVKK Altyapısı | Sprint 2 | Sprint 1 |
| Bahar | EPİC-3 Talep, Onay İş Akışı ve Zimmet/Kaynak Planlama | Sprint 1 | Sprint 0 |
| Ece | EPİC-5 Paylaşımlı Kaynak Rezervasyonu ve Self-Servis Portalı | Sprint 4 | Sprint 3 (2. yarı) |
| Sena | EPİC-6 Bakım, Garanti, Kritik Stok Uyarıları ve Hurda Yönetimi | Sprint 0 | Sprint 4 |

## Kullanıcı rolleri

Sistem Yöneticisi · IT Varlık Sorumlusu · Departman Yöneticisi · Standart Çalışan

## Sprint özeti

| Sprint | Tarih | Taahhüt | Tamamlanan |
| --- | --- | --- | --- |
| Sprint 0 (Hazırlık) | 15–22 Ekim | 3 Task | 3 Task |
| Sprint 1 | 22–29 Ekim | 31 SP | 31 SP |
| Sprint 2 | 29 Ekim – 5 Kasım | 29 SP | 29 SP |
| Sprint 3 | 5–12 Kasım | 33 SP | 33 SP |
| Sprint 4 | 12–19 Kasım | 27 SP | 27 SP |
| **Toplam** | | **120 SP** | **120 SP** |

6 Epic · 24 User Story · 6 Bug · 7 Task (3'ü kriz simülasyonu)

## Bağlantılar

- Jira: [Jira proje bağlantısı]
- Trello: [Trello pano bağlantısı]

## Dal stratejisi

- `main`: teslim edilmiş, onaylı sürüm. Doğrudan gönderim kapalı, yalnızca Pull Request ile değişir.
- `develop`: çalışmaların birleştirildiği dal.
- `feature/<kod>-<kısa-ad>`: her story, Epic ya da belge için ayrı dal (örnek: `feature/US-05-ekipman-kaydi`). İş bitince `develop`'a PR açılır.
- `hotfix/<BUG-kodu>-<kısa-ad>`: kritik hata. `main`'den açılır, hem `main`'e hem `develop`'a birleştirilir.

Commit mesajlarında Jira anahtarı yazılır: `SCRUM-36 US-05: kabul kriterleri eklendi`.

## Klasör yapısı

```
docs/
  epics/          Epic özetleri
  user-stories/   US-01 … US-24
  bugs/           BUG-01 … BUG-06
  planning/       WBS, CPM, FP, COCOMO
  risk/           Risk kaydı
  qa/             SQA test planı
  konfigurasyon/  Konfigürasyon yönetimi planı
  kvkk/           Kullanıcı kılavuzu ve KVKK
  sprints/        Sprint Planning, Standup, Review, Retrospektif
  final/          Final rapor ve sunum
design/           Ekran taslakları
```

## Yapay zekâ kullanım beyanı

Projede yapay zekâ araçları şu yerlerde kullanılmıştır: Google Gemini (Jira Timeline kullanımı için yönlendirme), Claude (sprint rapor taslakları, bu reponun iskeleti, README ve CI dosyası). Tüm içerik ekip tarafından kontrol edilmiş ve düzenlenmiştir.
