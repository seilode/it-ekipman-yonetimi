# Sprint 2 – Sprint Planning Notu

Sprint 2 – Talep-Onay-Zimmet, Risk Yönetimi ve Kalite Güvence

29 Ekim – 5 Kasım 2026 · PO: Esma · SM: Selin · Geliştiriciler: Bahar, Sude, Ece, Sena

## Sprint hedefi

Standart Çalışanın katalogdan gerekçeli talep açıp Departman Yöneticisinin bütçe etkisiyle onayladığı, IT Varlık Sorumlusunun stoktan atayıp PDF zimmet tutanağı ürettiği uçtan uca süreci tamamlamak. Toplu CSV aktarımı ve QR etiketiyle envanteri sahada kullanılabilir hale getirmek. Risk kaydını güncellemek ve kalite güvence kurallarını uygulamak.

## Kapasite planlaması

29 Ekim resmî tatil olduğu için 4 iş günü var: 6 kişi × 4 gün × 2,5 saat ≈ 60 saat. Sprint 1 velocity'si 31 SP; tatil nedeniyle 29 SP alındı.

## Seçilen iş kalemleri

| Story | Jira | Başlık | SP | Sorumlu |
| --- | --- | --- | --- | --- |
| US-04 | SCRUM-39 | Departman ve maliyet merkezi tanımlarını dinamik düzenleme | 1 | Selin |
| US-08 | SCRUM-40 | Excel/CSV doğrulamalı toplu içe aktarma | 8 | Selin |
| US-09 | SCRUM-41 | Otomatik QR/barkod etiketi üretme ve yazdırma | 5 | Ece |
| US-12 | SCRUM-42 | Katalogdan gerekçeli talep | 5 | Ece |
| US-13 | SCRUM-43 | Bütçe etkisiyle talep onay/reddi | 5 | Sude |
| US-14 | SCRUM-44 | Stoktan atama ve PDF zimmet tutanağı | 5 | Sena |
| Toplam |  |  | 29 |  |

## Notlar

- *Ek işler:* TASK-04 Kriz Simülasyonu 1: müşteriden gelen acil sosyal medya entegrasyonu talebi (CR-01, Bahar). Risk kaydının güncellenmesi (Esma, PO olarak). Not: TASK-04, Jira'ya toplu girişte yanlışlıkla Sprint 4'e kaydedildi.
- *Risk yönetimi:* Sprint 0'da hazırlanan risk kaydı (TASK-03) bu sprintte yeniden puanlandı ve 10 riske çıkarıldı; her riske 4A stratejisi verildi. Yüksek riskler (skor ≥ 12): KVKK ihlali (15), kapsam değişikliği (12), toplu aktarımda bozuk veri (12), PO/SM'nin geliştirme yükü (12), vize haftası (12), KVKK gereksinimlerinin netleşmemesi (12).
- *Kalite güvence kuralları:* (1) Kabul kriterleri PO onayı olmadan sprinte girmez. (2) Her kriter bir test senaryosuna dönüşür, olumsuz durum mutlaka test edilir. (3) Test eden kişi story'yi yazandan farklıdır. (4) Hata Jira'da story, severity, adımlar ve beklenen/gerçekleşen ile açılır. (5) Açık High/Highest bug varken story Done sayılmaz.
