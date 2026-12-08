# Sprint 2 – Sprint Review Raporu

Sprint 2 – Talep-Onay-Zimmet, Risk Yönetimi ve Kalite Güvence

29 Ekim – 5 Kasım 2026 · PO: Esma · SM: Selin · Geliştiriciler: Bahar, Sude, Ece, Sena

## Sonuç

29 SP'lik taahhüdün tamamı bitti (%100). Velocity: 29 SP. 2 bug bulundu ve sprint içinde çözüldü; bir kapsam değişikliği talebi CCB süreciyle karara bağlandı.

## Tamamlanan işler

| İş kalemi | SP | Durum |
| --- | --- | --- |
| US-04 Departman/maliyet merkezi | 1 | Tamamlandı |
| US-08 Toplu CSV aktarımı | 8 | Tamamlandı |
| US-09 QR/barkod etiketi | 5 | Tamamlandı |
| US-12 Gerekçeli talep | 5 | Tamamlandı |
| US-13 Bütçe etkili onay/ret | 5 | Tamamlandı |
| US-14 PDF zimmet tutanağı | 5 | Tamamlandı |
| BUG-02 CSV Türkçe karakter (Major/High) | – | Çözüldü |
| BUG-05 Mobil filtre taşması (Minor/Low) | – | Çözüldü |
| TASK-04 Kriz 1: CR-01 ve CCB kararı | – | Tamamlandı |

## Kriz Simülasyonu 1 – Kapsam değişikliği talebi (CR-01, TASK-04)

Paylaşımlı kaynak rezervasyonunun (US-15) kapsamının genişletilmesi talep edildi. Ekip değişikliği doğrudan sprinte almadı:

1. **Kayıt:** Bahar talebi CR-01 numarasıyla kaydetti (TASK-04, SCRUM-60).
2. **Etki analizi:** Kapsam, zaman (Sprint 3 kapasitesi) ve story point üzerindeki etki çıkarıldı.
3. **CCB kararı:** PO Esma, SM Selin ve Bahar'dan oluşan Değişiklik Kontrol Kurulu talebi değerlendirdi.
4. **Yeniden planlama:** Sprint 2'nin kapsamı değişmedi; değişiklik US-15'e işlenip Sprint 3'e planlandı. Demir Üçgen ilkesine göre zaman sabit tutuldu.

## Kriz Simülasyonu 2 – Acil sosyal medya entegrasyonu talebi (CR-01, TASK-04)

2 Kasım'da PO, müşterinin pazar analizine dayanarak sisteme 3 hafta içinde sosyal medya entegrasyonu eklenmesini, aksi halde lansmanın yapılamayacağını iletti. Ekip talebi doğrudan sprinte almadı:

1. *Kayıt:* Bahar talebi CR-01 numarasıyla değişiklik talep formuna işledi (TASK-04, SCRUM-60). Risk kaydında R2 (Organizasyonel, O=4, E=3, skor 12) gerçekleşti.
2. *Etki analizi:* Tam entegrasyon yaklaşık 13 SP. Sprint 3'ün kapasitesi (33 SP) doluydu; 3 hafta gerçekçi değildi.
3. *Karar (3 Kasım):* PO Esma, SM Selin ve Bahar kısmi kabul kararı verdi. MVP (~5 SP) Product Backlog'un en üstüne alındı; çoklu kanal (~8 SP) sonraki sürüme bırakıldı.
4. *4A stratejisi:* Mitigate. Sprint 2'nin hedefi değişmedi.
5. *Paydaş iletişimi:* Müşteriye karar ve gerekçesi yazılı olarak bildirildi.

## Demo notları

Bir çalışan katalogdan geliştirici dizüstü bilgisayarı talep etti. Departman yöneticisi kalan bütçeyi görüp onayladı, IT stoktan cihaz atayıp PDF zimmet tutanağını üretti. Windows-1254 kodlamalı 20 satırlık CSV Türkçe karakterleri bozulmadan içe aktarıldı. Seçilen cihazlar için toplu QR etiket PDF'i oluşturuldu.

## Geri bildirimler

Zimmet PDF'ine yalnızca sahibinin erişebildiği ayrıca test edilmeli (KVKK riski, skor 15). Sprint 3'te güvenlik testi yapılacak.
