TASK-03 – Proje Risk Kayıt Defteri (Risk Register) ve Olasılık-Etki Matrisi

Jira: SCRUM-59 · Sprint 0'da oluşturuldu, her sprint sonunda güncellendi · Sorumlu: Esma

Olasılık (O) ve Etki (E) 1–5 arası puanlanır. Skor = O × E. 12 ve üzeri yüksek, 6–11 orta, 5 ve altı düşük risktir. Strateji sütunu 4A modeline göredir: Avoid (Kaçınma), Mitigate (Azaltma), Transfer (Aktarma), Accept (Kabul).

| ID | Risk tanımı | Kategori | O | E | Skor | Strateji | Yanıt planı | Sorumlu | Durum |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | Yetkisiz erişim / KVKK ihlali | Teknik / Yasal | 3 | 5 | 15 | Mitigate | RBAC, audit log, her ekranda yetki testi, kritik hatada hotfix | Esma | Gerçekleşti (BUG-03) → hotfix ile kapatıldı |
| R2 | Sprint ortasında kapsam değişikliği talebi | Organizasyonel | 4 | 3 | 12 | Mitigate | Talep CR formuyla kaydedilir, etki analizi yapılır, CCB / Sprint Planning'de karar verilir | PO | Gerçekleşti (CR-01, Kriz 1) |
| R3 | Toplu veri aktarımında bozuk / hatalı veri | Teknik | 3 | 4 | 12 | Mitigate | Şablon doğrulama, örnek dosyayla test, kodlama kontrolü | Selin | Gerçekleşti (BUG-02) |
| R4 | PO/SM rolündeki üyeye yüksek geliştirme yükü | Organizasyonel | 4 | 3 | 12 | Mitigate | Rol sahibine sprintte en fazla 5 SP | SM | Sprint 2'de gerçekleşti, kural eklendi |
| R5 | Vize haftasında zaman darlığı | Organizasyonel | 4 | 3 | 12 | Accept | Zaman rezervi; işler sprint başına alınır | SM | Sprint 3'te izlendi |
| R6 | KVKK gereksinimlerinin (imha, log saklama) netleşmemesi | Dış / Yasal | 3 | 4 | 12 | Avoid | Belirsiz maddeler netleşmeden sprinte alınmaz; KVKK kontrol listesi Sprint 0'da sabitlendi | PO | Gerçekleşmedi |
| R7 | Ekip üyesinin kapasite kaybı / dersi bırakması | Organizasyonel | 2 | 5 | 10 | Mitigate | Her işin ikinci bileni, rol rotasyonu, iş yeniden dağıtımı | Ece | Gerçekleşti (Kriz 2) |
| R8 | Eşzamanlılık ve sınır değer hataları | Teknik | 3 | 3 | 9 | Mitigate | Kabul kriterlerine kenar durumlar, "test eden başka kişi" kuralı | Sena | Gerçekleşti (BUG-01, BUG-06) |
| R9 | Jira / GitHub kayıtlarının geç veya toplu girilmesi (iz kaybı) | Organizasyonel | 3 | 3 | 9 | Mitigate | Kayıtların sprint içinde güncellenmesi, haftalık kontrol | SM | Gerçekleşti (kayıtlar 27 Kasım'da toplu girildi) |
| R10 | Dış servis / kütüphane bağımlılığı (PDF, QR, e-posta) | Teknik / Dış | 2 | 3 | 6 | Transfer | Olgun, desteklenen kütüphane ve servis kullanımı | Ece | Gerçekleşmedi |

## Olasılık-etki matrisi

| Olasılık ↓ / Etki → | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| *5* | | | | | |
| *4* | | | R2, R4, R5 | | |
| *3* | | | R8, R9 | R3, R6 | R1 |
| *2* | | | R10 | | R7 |
| *1* | | | | | |

Yüksek (≥ 12): R1, R2, R3, R4, R5, R6 · Orta (6–11): R7, R8, R9, R10

## İzleme

Risk kayıt defteri her sprint sonunda Retrospektif'te gözden geçirildi; gerçekleşen riskler "Durum" sütununda işaretlendi. Kalıntı risk: R1 için hotfix sonrası düzenli yetki testi sürdürülür. İkincil risk: R2'de değişikliğin bir sonraki sprinte alınması, o sprintin kapasitesini daraltır.
