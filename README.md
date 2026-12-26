# ROOTWISE AI: Yapay Zekâ Destekli 8D Problem Çözme

Kalite mühendisinin bir hatayı D0'dan D8'e kadar çözmesine eşlik eden web uygulaması. Koç soru sorar, benzer eski vakaları ve kök neden adaylarını getirir, adayları üretim verisiyle sınar; kalite kapısı eksik ya da çelişkili adımı durdurur. **Doğrulama, onay ve imza insandadır.**

**[Problem](#problem)** · **[Neler yapar](#neler-yapar)** · **[Farkımız](#farkımız)** · **[Teknolojiler](#teknolojiler)**

## Problem

Üretim hattında hata çıkar, 8D raporu açılır, kök neden yazılır, rapor kapanır. Birkaç ay sonra aynı hata aynı makinede yeniden çıkar.

- Kök neden çoğu zaman veriye değil tahmine dayanır. "Operatör hatası" yazılır ve sorgulanmaz.
- Form bir zorunluluk gibi doldurulur: uzun, tekrarlı, tek başına.
- Geçmiş 8D'ler arşivde kalır; önceki çözümün işe yaramadığı fark edilmez.

## Neler yapar

| Aşama | Uygulamada |
|---|---|
| Açılış | Yeni 8D formu. Aynı sorun daha önce etkili bir önlemle çözüldüyse **kısa yol** önerilir; istenirse tam 8D'ye dönülür. |
| D0–D3 | Koçla sohbet. Cevaplar forma yazılır, ekip ve faaliyetler kartlarla eklenir. |
| D4 | Benzer vakalar, kök neden adayları, balık kılçığı, 5 Neden. Adaylar MES verisiyle sınanır, kanıt kaynak kayda (MES, SAP, BOM, PFMEA) bağlanır. |
| D5–D6 | Düzeltici faaliyet önerileri ve önce/sonra doğrulaması. Hedefe ulaşmayan faaliyet "etkili" diye kapanamaz. |
| D7 | PFMEA ve doküman güncellemeleri; aynı kalıbı kullanan parçalara yaygınlaştırma kararı. |
| D8 | Müşteri kabulü, ekip takdiri, uzman incelemesi ve imzası. |
| Her adımda | Kalite kapısı: **yeşil** geçer, **sarı** gerekçeyle geçer, **kırmızı** durur. |
| Çıktı | 8D raporu (HTML, PDF, Word), A3 özeti (HTML, PDF). Müşteri ve kişi adları maskelenebilir. |
| Yönetim | Yönetici paneli, tekrar eden makine duruşlarından 8D açma, şirket ve çalışan verisini Excel'den yükleme. |

## Farkımız

**Yapay zekâ önerir, veri sınar, insan karar verir.**

- **Hipotez sınaması:** önerilen neden, kayıt numarasıyla izlenebilen üretim verisine karşı sınanır.
- **Kalite kapısı:** her adımı kurallar ve model birlikte değerlendirir. Kuralın koyduğu engeli yapay zekâ kaldıramaz; yalnız kişiyi suçlayan kök neden geçemez.
- **Etkisiz 8D alarmı:** aynı hata yeniden çıkarsa daha açılışta söylenir; eski 8D kullanıcı onayıyla "etkisiz" sayılır.
- **Uydurmaz:** dayanak yoksa aday kök neden yazmaz, hangi kaydın gerektiğini sorar.
- **Daha kısa form:** şirketin yüklediği parça, proses, makine, vardiya ve çalışan verisi hazır seçenek olarak gelir (Excel şablonuyla yüklenir).
- **Gizlilik:** kişi ve şirket adları modele gitmeden maskelenir, her şirketin verisi ayrıdır, benzer vaka aramasının embedding modeli yerelde çalışır.

## Teknolojiler

- **Arayüz:** React, Vite
- **Backend:** FastAPI (Python)
- **Veri:** PostgreSQL, Qdrant (benzer vaka araması)
- **Yapay zekâ:** büyük dil modeli ve yerelde çalışan embedding modeli

## Not

Tüm veriler kurgudur; firma ve kişi adları uydurmadır.
