# BUG-02 – Toplu CSV içe aktarımda Türkçe karakterlerin (ş, ğ, ü, İ) bozulması

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-65 |
| Sprint | Sprint 2 |
| İlgili story | US-08 |
| Severity | Major |
| Priority | High |
| Atanan | Selin |
| Durum | Verified → Closed |

## Yeniden üretme adımları

Windows-1254 kodlamalı, içinde "Mühendislik", "Ağ Cihazı" geçen CSV dosyası Toplu İçe Aktar ekranından yüklenir.

## Beklenen / gerçekleşen

Karakterler düzgün kaydedilmeli; ancak "M?hendislik", "A? Cihaz?" şeklinde bozuluyor.

## Çözüm

Düzeltme: İçe aktarma sırasında dosyanın kodlaması algılanıp Windows-1254'ten UTF-8'e dönüştürülüyor; indirilen örnek şablon UTF-8 olarak veriliyor. "Mühendislik" ve "Ağ Cihazı" artık bozulmadan kaydediliyor.

Düzelten: Selin · Doğrulayan: Sena, 4 Kasım 2026
