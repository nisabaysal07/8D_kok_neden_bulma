# ROOTWISE AI: Yapay Zekâ Destekli 8D Problem Çözme

Kalite mühendisinin bir hatayı D0'dan D8'e kadar çözmesine eşlik eden web uygulaması. Koç soru sorar, benzer eski vakaları ve kök neden adaylarını getirir, adayları üretim verisiyle sınar; kalite kapısı eksik ya da çelişkili adımı durdurur. **Doğrulama, onay ve imza insandadır.**

**[Problem](#problem)** · **[Neler yapar](#neler-yapar)** · **[Farkımız](#farkımız)** · **[Ekran görüntüleri](#ekran-görüntüleri)** · **[Mimari](#mimari)**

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

## Ekran görüntüleri

Görüntüler örnek (sahte) veriyle alınmıştır.

| Giriş | Açık 8D'ler |
|---|---|
| ![Giriş ekranı](gorseller/giris.png) | ![Açık 8D listesi](gorseller/acik-8d.png) |
| **Tekrarlayan sorun uyarısı** | **8D çalışma ekranı** |
| ![Benzer 8D uyarısı](gorseller/tekrarlayan-sorun.png) | ![Koçla sohbet ve öneri kartları](gorseller/8d-calisma.png) |
| **Onay kuyruğu** | **Uzman incelemesi** |
| ![Onay bekleyenler](gorseller/onay-kuyrugu.png) | ![İnceleme ekranı](gorseller/inceleme.png) |
| **Yönetici paneli** | **Hata dağılımı** |
| ![Yönetici paneli genel bakış](gorseller/dashboard.png) | ![Hata ısı haritası](gorseller/dashboard-hatalar.png) |

## Mimari

```mermaid
flowchart LR
  U["Kullanıcı<br/>8D sorumlusu · Kalite uzmanı · Yönetici"] --> FE["React 19 + Vite<br/>TanStack Query"]
  FE -- "REST + SSE, JWT<br/>/api/v1" --> API["FastAPI (tek süreç)"]
  API --> PG[("PostgreSQL 17<br/>JSONB + Türkçe FTS")]
  API --> QD[("Qdrant 1.18<br/>benzer vaka")]
  API --> EMB["bge-m3 ONNX<br/>API içinde, yerel"]
  API --> CSV["data/ CSV<br/>MES · SAP · BOM · PFMEA"]
  API -- "maskeli metin" --> LLM["Nebius Token Factory<br/>veya Ollama"]
```

<details>
<summary><b>Sohbet mesajı akışı</b></summary>

```mermaid
sequenceDiagram
  participant FE as Frontend
  participant API as messages route
  participant AI as ai/service
  participant GW as LLM gateway
  participant DB as PostgreSQL
  FE->>API: POST mesaj (client_message_id)
  API->>DB: yetki ve kilit kontrolü, mesajı kaydet
  API->>AI: StepReplyInput
  alt kodla cevaplanabiliyor
    AI-->>API: hazır yanıt (model çağrısı yok)
  else model gerekiyor
    AI->>GW: maskeli prompt + şema
    GW-->>AI: akan metin, sonunda doğrulanmış JSON
    AI-->>API: maske çözülür, kurallarla süzülür
  end
  API-->>FE: SSE (token, field_update, ...)
```

Sekme kapansa da cevap arka planda tamamlanıp kaydedilir.

</details>

<details>
<summary><b>Kalite kapısı</b></summary>

```mermaid
flowchart LR
  D["Vaka belgesi"] --> R["Backend kuralları<br/>services/gates.py"]
  R --> A["AI kapısı<br/>gate/service.py"]
  R --> M["merge_gate"]
  A --> M
  M --> C{"yeşil · sarı · kırmızı"}
```

- En kötü renk geçerlidir. Backend engeli yapay zekâ sonucuyla kalkmaz.
- AI kapısı hata verir ya da süreyi aşarsa yalnız backend sonucu kullanılır.

</details>

<details>
<summary><b>İnceleme ve kapanış</b></summary>

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Yazılıyor
  Yazılıyor --> İncelemede: D0-D8 tamam, açık itiraz yok
  İncelemede --> Düzeltmede: uzman geri gönderir
  Düzeltmede --> İncelemede: yeniden gönderilir
  İncelemede --> İmzada: uzman onaylar
  İmzada --> Düzeltmede: imza reddi
  İmzada --> Kapalı: kalite uzmanı imzalar
  Kapalı --> [*]: 90 gün etkinlik izlemesi
```

Kişi kendi 8D'sini onaylayamaz. İstisna: 8D sorumlusu kalite uzmanıysa ayrı inceleme ve imza yoktur.

</details>

## Not

Tüm veriler kurgudur; firma ve kişi adları uydurmadır.
