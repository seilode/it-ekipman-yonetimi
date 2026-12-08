# TASK-02 – IFPUG İşlev Puanı (FP) ve COCOMO Maliyet/Efor Kestirimi

Jira: SCRUM-58 · Sprint 0 · Sorumlu: Sude

## 1. Bileşen sayımı

Bileşenler 24 user story'den çıkarılmıştır. Hepsi "ortalama" karmaşıklıkta kabul edilmiştir.

| Tür | Bileşenler | Adet | Ağırlık (ortalama) | Puan |
| --- | --- | --- | --- | --- |
| ILF (iç mantıksal dosya) | Kullanıcı/rol, varlık (donanım+lisans), departman/maliyet merkezi, talep, zimmet, rezervasyon, bakım kaydı, audit log, stok eşiği | 9 | 10 | 90 |
| EIF (dış arayüz dosyası) | Kurumsal e-posta/kullanıcı dizini | 1 | 7 | 7 |
| EI (dış girdi) | Giriş, rol yetkisi, departman ekle/düzenle, varlık kaydı, durum değişimi, CSV içe aktarım, talep, onay/ret, zimmet atama, bakım kaydı, rezervasyon, arıza/iade, stok eşiği, hurda çıkışı, offboarding, sayım yükleme | 16 | 4 | 64 |
| EO (dış çıktı) | PDF zimmet tutanağı, QR etiket PDF, TCO dashboardu, amortisman raporu, sayım uyuşmazlık raporu, yoğunluk raporu, CSV/PDF dışa aktarım, kritik stok uyarısı, garanti/lisans uyarısı, offboarding alarmı | 10 | 5 | 50 |
| EQ (dış sorgu) | Envanter arama, Zimmetlerim, audit log görüntüleme, onay bekleyen talepler, rezervasyon takvimi | 5 | 4 | 20 |
| **UFP (düzeltilmemiş işlev puanı)** | | | | **231** |

## 2. Değer ayarlama faktörü (VAF)

14 genel sistem özelliği 0–5 arası puanlanmıştır.

| Özellik | Puan | Özellik | Puan |
| --- | --- | --- | --- |
| Veri iletişimi | 4 | Çevrimiçi güncelleme | 4 |
| Dağıtık veri işleme | 1 | Karmaşık işleme | 3 |
| Performans (2 sn arama) | 3 | Yeniden kullanılabilirlik | 2 |
| Yoğun kullanılan yapılandırma | 2 | Kurulum kolaylığı | 2 |
| İşlem hızı | 2 | Operasyon kolaylığı | 3 |
| Çevrimiçi veri girişi | 5 | Çoklu ortam | 2 |
| Son kullanıcı verimliliği | 4 | Değişime uygunluk | 1 |
| **Toplam (TDI)** | | | **38** |

VAF = 0,65 + 0,01 × 38 = 1,03
**AFP = 231 × 1,03 ≈ 238 FP**

## 3. KLOC tahmini

Java benzeri bir dil için FP başına yaklaşık 53 satır kabul edilmiştir:
238 × 53 ≈ 12 600 satır = **12,6 KLOC**

## 4. COCOMO (Basic, organik mod)

- Efor: E = 2,4 × (12,6)^1,05 ≈ **34,3 kişi-ay**
- Süre: T = 2,5 × (34,3)^0,38 ≈ **9,6 ay**
- Ortalama ekip: 34,3 / 9,6 ≈ **3,6 tam zamanlı kişi**

## 5. Yorum

Tahmin, ürünün tam olarak kodlanması durumunda yaklaşık 3–4 kişilik tam zamanlı bir ekibin 9–10 ayına karşılık gelir. Ekibimiz haftada kişi başı yaklaşık 10 saat çalıştığı ve proje bir yazılım yönetimi projesi olduğu için 4 sprintlik kapsam, gereksinim, tasarım ve test dokümantasyonu düzeyinde (MVP) tutulmuştur. Bileşen karmaşıklıkları ve 14 özelliğin puanları ekip değerlendirmesidir; farklı değerler kullanırsanız hesabı güncelleyin.
