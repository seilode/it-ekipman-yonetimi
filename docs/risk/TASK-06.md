# TASK-06 – Kriz Simülasyonu 3: Kritik KVKK Yetki Açığı (BUG-03) Acil Hotfix Süreci

Jira: SCRUM-62 · Sprint 3 · Sorumlu: Sena · İlgili hata: BUG-03 (SCRUM-66)

## 1. Olay özeti

| Alan | Değer |
| --- | --- |
| Tespit | 6 Kasım 2026, güvenlik testi (Esma) |
| Hata | Standart Çalışan, URL'deki ID'yi değiştirerek (/handover/pdf/104 → 105) başka personelin zimmet PDF'ini görebiliyor (IDOR) |
| Etkilenen story | US-14 (zimmet tutanağı), US-16 (Zimmetlerim) |
| Severity / Priority | Critical / Highest |
| KVKK etkisi | Kişisel verinin (ad, cihaz, seri no) yetkisiz kişilerce görülmesi |

## 2. Hotfix süreci

| Adım | Ne yapıldı | Kim | Zaman |
| --- | --- | --- | --- |
| 1. Tespit ve kayıt | BUG-03 Jira'da Critical açıldı | Esma | 6 Kas |
| 2. Önceliklendirme | Sprint içindeki diğer işlerin önüne alındı | Sude (SM), Selin (PO) | 6 Kas |
| 3. Kök neden | PDF isteğinde yalnızca oturum kontrolü vardı, kaydın sahibi kontrol edilmiyordu | Sude | 6 Kas |
| 4. Düzeltme | Sunucu tarafında sahiplik kontrolü eklendi; yetkisiz istek 403 döner ve audit log'a yazılır | Sude | 6–9 Kas |
| 5. Regresyon testi | Zimmet, talep ve rapor ekranlarında aynı açık türü tarandı | Esma | 9 Kas |
| 6. Kapanış | BUG-03 Verified → Closed; süreç belgelendi | Sena | 9 Kas |

## 3. GitHub'da hotfix akışı

1. `main` dalından `hotfix/BUG-03-idor` dalı açılır.
2. Düzeltme notu bu dala commit edilir: `SCRUM-66 BUG-03: zimmet PDF sahiplik kontrolu`.
3. `main`'e PR açılır, en az bir kişi inceler, birleştirilir.
4. Aynı değişiklik `develop`'a da birleştirilir.

## 4. Önleyici aksiyonlar

- Her sprintte en az bir güvenlik test senaryosu (yetki ve URL manipülasyonu).
- Kabul kriterlerine "başka kullanıcının kaydına erişim reddedilir" kriteri eklenir.
