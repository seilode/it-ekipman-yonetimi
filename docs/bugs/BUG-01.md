# BUG-01 – Eşzamanlı iki kullanıcının aynı test sunucusunu aynı saate rezerve etmesi

| Alan | Değer |
| --- | --- |
| Jira | SCRUM-64 |
| Sprint | Sprint 3 |
| İlgili story | US-15 |
| Severity | Critical |
| Priority | High |
| Atanan | Bahar |
| Durum | Verified → Closed |

## Yeniden üretme adımları

İki ayrı tarayıcı oturumunda iki kullanıcıyla giriş yapılır, ikisinde de Test Sunucusu-01 için aynı saat aralığı seçilir ve aynı anda onaylanır.

## Beklenen / gerçekleşen

İlk istek onaylanmalı, ikinciye çakışma uyarısı çıkmalı; ancak işlem kilidi olmadığı için iki çakışan kayıt oluşuyor.

## Çözüm

[Hatanın nasıl düzeltildiğini ve kimin doğruladığını yazın.]
