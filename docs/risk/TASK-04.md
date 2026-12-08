# TASK-04 – Kriz Simülasyonu 1: Acil Sosyal Medya Entegrasyonu Talebi (CR-01)

Jira: SCRUM-60 · Sprint 2 (Jira kaydında Sprint 4) · Sorumlu: Bahar

## 1. Değişiklik talep formu (CR)

| Alan | Değer |
| --- | --- |
| Talep no | CR-01 |
| Tarih | 2 Kasım 2026 |
| Talep eden | Müşteri (Product Owner aracılığıyla iletildi) |
| Talep edilen değişiklik | Sisteme sosyal medya entegrasyonu eklenmesi; sistem duyurularının kurumsal sosyal medya hesaplarında paylaşılabilmesi |
| Gerekçe | Müşterinin pazar analizi; bu özellik olmadan lansman yapılamayacağı belirtildi |
| İstenen süre | 3 hafta |
| Öncelik | Yüksek |

## 2. Risk kayıt defterine işlenmesi

| ID | Kategori | Olasılık | Etki | Skor | Strateji |
| --- | --- | --- | --- | --- | --- |
| R2 | Organizasyonel | 4 | 3 | 12 (Yüksek) | Mitigate |

## 3. Etki analizi (Demir Üçgen)

| Boyut | Etki |
| --- | --- |
| Kapsam | Yeni bir özellik; mevcut 24 story'nin dışında |
| Efor | Tam entegrasyon yaklaşık 13 SP (MVP ~5 SP + çoklu kanal ve otomatik paylaşım ~8 SP) |
| Zaman | 3 hafta, kalan iki sprintin neredeyse tamamı demek; Sprint 3 (33 SP) mevcut taahhütlerle dolu |
| Kalite / risk | Dış servis (sosyal medya API) bağımlılığı (R10); KVKK açısından paylaşılan verinin kişisel veri içermemesi gerekir |

## 4. Karar

- *Kurul:* Esma (PO), Selin (SM), Bahar (talebi analiz eden)
- *Toplantı:* 10 Kasım 2026
- *Karar:* Kısmi kabul
- *4A stratejisi:* Mitigate. Özellik ikiye bölündü; riskin etkisi azaltıldı.
- *Uygulama:* MVP (sistem duyurularının tek kurumsal sosyal medya hesabında paylaşılması, ~5 SP) Product Backlog'un en üstüne alındı. Çoklu kanal ve otomatik paylaşım (~8 SP) sonraki sürüme bırakıldı. Sprint 2 kapsamı değişmedi.
- *Süreç:* Hibrit. Talep resmi CR formuyla kayda geçti; önceliklendirme Agile yaklaşımla Sprint 3 Planning'de PO tarafından yapıldı (Sprint Backlog sprint içinde değişmez).

## 5. Paydaş iletişimi

Müşteriye PO aracılığıyla yazılı bilgi verildi: tam entegrasyonun 3 haftada eklenmesi mevcut taahhütleri ve kaliteyi riske atar; ihtiyacın çekirdeği olan duyuru paylaşımı (MVP) önceliklendirildi, diğer kanallar sonraki sürümde planlanır.
