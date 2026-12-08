# BUG-03 – Çalışan rolünün URL ID parametresini değiştirerek başkasının zimmet PDF'ini görmesi (IDOR)

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-66 |
| Sprint | Sprint 3 |
| İlgili story | US-14 & US-16 |
| Severity | Critical |
| Priority | Critical |
| Atanan | Sude |
| Durum | Verified → Closed |

## Yeniden üretme adımları

Standart Çalışan kendi zimmet tutanağını açar (/handover/pdf/104), adres çubuğundaki ID'yi 105 yapar.

## Beklenen / gerçekleşen

Sistem 403 dönmeli; ancak başka personele ait zimmet PDF'i görüntüleniyor.

## Çözüm

[Hatanın nasıl düzeltildiğini ve kimin doğruladığını yazın.]
