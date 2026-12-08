# Sprint 3 – Sprint Review Raporu

Sprint 3 – Rezervasyon, Bakım ve Uyarılar, Konfigürasyon Yönetimi, PO/SM Rotasyonu

5–12 Kasım 2026 · PO: Selin (1. yarı) → Sude (2. yarı) · SM: Sude (1. yarı) → Ece (2. yarı) · Geliştiriciler: 1. yarı: Bahar, Esma, Ece, Sena · 2. yarı: Bahar, Esma, Selin, Sena

## Sonuç

33 SP'lik taahhüdün tamamı bitti (%100). Velocity: 33 SP, dönemin en yüksek değeri. İki kriz bu sprintte yaşandı; 3 bug çözüldü, biri kritik güvenlik açığıydı.

## Tamamlanan işler

| İş kalemi | SP | Durum |
| --- | --- | --- |
| US-10 Bakım maliyet takibi | 5 | Tamamlandı |
| US-15 Çakışma kontrollü rezervasyon | 8 | Tamamlandı |
| US-16 Zimmetlerim ekranı | 5 | Tamamlandı |
| US-17 Kritik stok uyarısı | 5 | Tamamlandı |
| US-19 TCO dashboardu | 5 | Tamamlandı |
| US-20 30 gün kala uyarı | 5 | Tamamlandı |
| BUG-01 Çift rezervasyon (Critical/High) | – | Çözüldü |
| BUG-03 IDOR açığı (Critical/Highest) | – | Hotfix ile çözüldü |
| BUG-06 30. gün sınır değer hatası (Major/Medium) | – | Çözüldü |
| TASK-05 Kriz 2, TASK-06 Kriz 3 | – | Tamamlandı |

## Kriz Simülasyonu 2 – Ekip üyesi kapasite kaybı (TASK-05)

Sprintin ortasında ekibin kapasitesi beklenmedik biçimde düştü. Ekip şu adımları izledi:

1. **Durum tespiti:** Kalan iş ve kalan kapasite burndown üzerinden çıkarıldı.
2. **Rol rotasyonu:** 9 Kasım'da PO rolü Selin'den Sude'ye, SM rolü Sude'den Ece'ye geçti; devir 20 dakikalık toplantıyla yapıldı.
3. **İş yükü dengeleme:** Kalan test ve doğrulama işleri Esma ve Selin'e kaydırıldı.
4. **Kapsam kararı:** Kalan işler yeni dağılımla sığdığı için sprint hedefinden ödün verilmedi; 33 SP'nin tamamı bitti.

> [Doldurulacak] Kapasitesi düşen ekip üyesini ve hangi işlerin kime geçtiğini yazın.

## Kriz Simülasyonu 3 – Kritik KVKK yetki açığı ve hotfix (TASK-06, BUG-03)

6 Kasım'daki güvenlik testinde, Standart Çalışan rolündeki bir kullanıcının adres çubuğundaki ID'yi değiştirerek (/handover/pdf/104 → 105) başka personelin zimmet PDF'ini görebildiği tespit edildi.

1. **Önceliklendirme:** BUG-03 Critical/Highest olarak açıldı ve diğer işlerin önüne alındı.
2. **Düzeltme:** Sude, PDF isteğinde sunucu tarafında sahiplik kontrolü ekledi; yetkisiz istek artık 403 döner.
3. **Regresyon:** Esma, aynı açık türü için zimmet, talep ve rapor ekranlarını yeniden test etti.
4. **Süreç kaydı:** Sena hotfix adımlarını TASK-06'da belgeledi. GitHub'da düzeltme hotfix/BUG-03 dalından main'e açılan PR ile gösterilir.

## Demo notları

Test Sunucusu-01 takvimden rezerve edildi; kesişen saat için ikinci kullanıcıya çakışma uyarısı çıktı. Çalışan Zimmetlerim ekranında yalnızca kendi cihazlarını gördü ve arıza bildirdi. Dizüstü stoku eşiğin altına düşünce kritik stok uyarısı oluştu. Lisansına 25 gün kalan sunucu uyarı listesinde göründü. TCO dashboardu departman filtresiyle gösterildi.

## Geri bildirimler

Denetim için logların ve envanter özetinin dışa aktarılabilmesi gerekiyor; US-24'te karşılanacak.
