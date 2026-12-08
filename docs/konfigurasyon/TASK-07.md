# TASK-07 – GitHub Actions CI/CD Otomatik Test ve Lint Pipeline Kurulumu

Jira: SCRUM-63 · Sprint 4 · Sorumlu: Ece

## 1. Amaç

Her push ve Pull Request'te repodaki dosyaların otomatik kontrol edilmesi; hatalı içeriğin main ve develop dallarına girmesinin önlenmesi.

## 2. İş akışı dosyası

Dosya: `.github/workflows/ci.yml`

| Tetikleyici | Dallar |
| --- | --- |
| push | main, develop |
| pull_request | main, develop |

| Adım | Ne yapar |
| --- | --- |
| Checkout | Repo içeriğini çalışma ortamına alır |
| Markdown lint | Tüm .md dosyalarını markdownlint ile kontrol eder |
| Klasör yapısı kontrolü | README.md ve docs klasörünün varlığını doğrular |

## 3. Nasıl görülür?

GitHub → Actions sekmesi. Her PR sayfasında "Checks" bölümünde yeşil tik ✓ (başarılı) ya da kırmızı ✗ (başarısız) görünür.

## 4. Konfigürasyon yönetimine katkısı

main dalına yalnızca PR ile ve CI başarılıysa değişiklik girer. Bu, konfigürasyon öğelerinin kontrolsüz değişmesini engeller.

## 5. Kanıt

![Başarılı CI çalıştırması](ci-basarili.png)
