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

[Hatanın nasıl düzeltildiğini ve kimin doğruladığını yazın.]
