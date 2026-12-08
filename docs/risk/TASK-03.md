# TASK-03 – Proje Risk Kaydı ve Olasılık-Etki Matrisi

Jira: SCRUM-59 · Sprint 0 (Sprint 2'de güncellendi) · Sorumlu: Esma

Olasılık (O) ve etki (E) 1–5 arası puanlanır. Skor = O × E. 12 ve üzeri yüksek, 6–11 orta, 5 ve altı düşük risktir.

| No | Risk | Kategori | O | E | Skor | Önlem | Sahibi | Gerçekleşme |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | Yetkisiz erişim / KVKK ihlali | KVKK | 3 | 5 | 15 | RBAC, audit log, her ekranda yetki testi | Esma | Gerçekleşti (BUG-03), hotfix |
| R2 | Sprint ortasında kapsam değişikliği | Operasyonel | 3 | 4 | 12 | Değişiklik talebi + CCB kararı | Bahar | Gerçekleşti (CR-01) |
| R3 | Toplu aktarımda bozuk veri | Teknik | 3 | 4 | 12 | Şablon doğrulama, örnek dosya testi | Selin | Gerçekleşti (BUG-02) |
| R4 | PO/SM'ye yüksek geliştirme yükü | Operasyonel | 4 | 3 | 12 | Rol sahibine en fazla 5 SP | SM | Sprint 2'de gerçekleşti |
| R5 | Vize haftasında zaman darlığı | Operasyonel | 4 | 3 | 12 | İşleri sprint başına almak | SM | Sprint 3'te izlendi |
| R6 | Ekip üyesinin kapasite kaybı | Operasyonel | 2 | 5 | 10 | Her işin ikinci bileni, rotasyon | Ece | Gerçekleşti (Kriz 2) |
| R7 | Eşzamanlılık ve sınır değer hataları | Teknik | 3 | 3 | 9 | Kabul kriterlerine kenar durumlar | Sena | Gerçekleşti (BUG-01, BUG-06) |

## Olasılık-etki matrisi

| Olasılık ↓ / Etki → | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| *5* | | | | | |
| *4* | | | R4, R5 | | |
| *3* | | | R7 | R2, R3 | R1 |
| *2* | | | | | R6 |
| *1* | | | | | |

Kırmızı bölge (skor ≥ 12): R1, R2, R3, R4, R5 · Sarı (6–11): R6, R7
