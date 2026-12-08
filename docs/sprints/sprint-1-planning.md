# Sprint 1 – Sprint Planning Notu

Sprint 1 – Kimlik, Güvenlik ve Envanter Temeli

22–29 Ekim 2026 · PO: Bahar · SM: Esma · Geliştiriciler: Selin, Sude, Ece, Sena

## Sprint hedefi

Kullanıcıların rol bazlı yetkiyle güvenli giriş yapabildiği, her işlemin KVKK denetim kaydına yazıldığı ve IT Varlık Sorumlusunun donanım ve lisansları kaydedip arayabildiği temeli kurmak.

## Kapasite planlaması

6 kişi × 5 gün × 2 saat = 60 saat. PO ve SM yarı zamanlı geliştirme yaptığı için geliştirmeye yaklaşık 50 saat kalıyor. Sprint 0 kararıyla güvenlik story'leri öne alındı; 31 SP taahhüt edildi.

## Seçilen iş kalemleri

| Story | Jira | Başlık | SP | Sorumlu |
| --- | --- | --- | --- | --- |
| US-01 | SCRUM-33 | 4 rol için modül bazlı RBAC yetki matrisi | 3 | Selin |
| US-02 | SCRUM-34 | Kurumsal e-posta ve güçlü parola ile güvenli giriş | 5 | Sude |
| US-03 | SCRUM-35 | Zaman damgalı, değiştirilemez KVKK Audit Log | 5 | Esma |
| US-05 | SCRUM-36 | Donanım ve lisansları seri no/garanti ile kaydetme | 8 | Selin |
| US-06 | SCRUM-37 | Yaşam döngüsü durum makinesi | 5 | Ece |
| US-07 | SCRUM-38 | Filtreli anlık arama (2 sn altı) | 5 | Ece |
| Toplam |  |  | 31 |  |

## Notlar

- **Ek iş:** Sena, sprintteki story'lerin test senaryolarını yazacak ve EPİC-6 story'lerinin ayrıntılarını hazırlayacak.
- **Risk:** Selin'de 11 SP var (US-05 8 SP). Gecikme olursa Sena destek verecek.
- **Bağımlılıklar:** US-01 → US-02 → US-03; US-05 → US-06 → US-07.
