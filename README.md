# ROOTWISE AI: Yapay Zekâ Destekli 8D Problem Çözme

Kalite mühendisinin bir hatayı D0'dan D8'e kadar çözmesine eşlik eden web uygulaması. Koç soru sorar, benzer eski vakaları ve kök neden adaylarını getirir, adayları üretim verisiyle sınar; kalite kapısı eksik ya da çelişkili adımı durdurur. **Doğrulama, onay ve imza insandadır.**

**[Problem](#problem)** · **[Neler yapar](#neler-yapar)** · **[Farkımız](#farkımız)** · **[Hızlı başlangıç](#hızlı-başlangıç)** · **[Hesaplar](#giriş-hesapları)** · **[Ayarlar](#ayarlar)** · **[Mimari](#mimari)** · **[Testler](#testler)** · **[Klasörler](#klasörler)**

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

## Hızlı başlangıç

Gerekenler:

- Docker Desktop
- Node.js 20.19+ ya da 22.12+
- `models/bge-m3/` klasörü (BAAI/bge-m3 ONNX, ~2,3 GB). Depoda yok; [Hugging Face BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3) sayfasından repo köküne (`models/bge-m3`) indirilir:

  ```
  pip install huggingface_hub
  hf download BAAI/bge-m3 --include "onnx/*" "sparse_linear.pt" --local-dir models/bge-m3
  ```


**1. Ortam dosyası.** `.env.example` dosyasını `.env` adıyla kopyalayın ve şunları doldurun: `POSTGRES_PASSWORD`, `QDRANT_API_KEY`, `JWT_SECRET_KEY`, `DEMO_USER_PASSWORD`, `NEBIUS_API_KEY`. `.env` git'e girmez.

**2. Backend** (repo kökünde):

```
docker compose up -d --build
docker exec rootwise-api python -m app.search.indexer
```

Açılışta veritabanı geçişleri ve başlangıç verisi (41 arşiv vakası, 60 demo vakası, kullanıcılar, PFMEA, maskeleme sözlüğü) yüklenir. İkinci komut benzer vaka aramasını indeksler; veri değişince tekrar çalıştırın.

API: `http://localhost:8000/api/v1` (sağlık: `/health`).

**3. Frontend.** `frontend/.env.local` dosyasını oluşturun:

```
VITE_USE_MOCKS=false
VITE_API_BASE=http://localhost:8000/api/v1
```

```
cd frontend
npm ci
npm run dev -- --host 127.0.0.1
```

Arayüz: `http://127.0.0.1:5173`. `.env.local` yoksa sahte API (MSW) ile backend'siz açılır.

## Giriş hesapları

Parola: `.env` içindeki `DEMO_USER_PASSWORD`.

| E-posta | Rol | Ana ekran |
|---|---|---|
| `ayse@rootwise.local` | 8D sorumlusu | `/cases` |
| `mehmet@rootwise.local` | Kalite uzmanı (inceler, imzalar) | `/reviews` |
| `admin@rootwise.local` | Yönetici | `/dashboard`, `/data` |

Giriş ekranındaki **Kaydolun** ile yeni hesap açılır; yeni hesap 8D sorumlusu rolüyle gelir.

## Ayarlar

| Değişken | Anlamı |
|---|---|
| `LLM_PROVIDER` | Varsayılan `nebius`; yerel model için Ollama. |
| `AI_MODE` | `live` değilse yapay zekâ örnek cevap döner. |
| `GATE_LLM` | `on` ise kapıda ayrıca model değerlendirmesi yapılır. |
| `DEMO_MODE` | `off`, `record`, `replay`. `replay` kayıtlı cevapları oynatır. |
| `LLM_MODEL_D4` | D4 için ayrı model. |
| `SIMILAR_MIN_DENSE`, `SIMILAR_MIN_SPARSE` | Benzer vaka eşiği (isteğe bağlı). |
| `CORS_ORIGINS` | İzinli arayüz adresleri. |

Sunum ayarı: `GATE_LLM=on`, `LLM_MODEL_D4=meta-models/muse-spark-open`, `LLM_REASONING_EFFORT_D4` boş. Kayıt ve oynatma aynı ayarlarla yapılır.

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

## Testler

Backend:

```
cd backend
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt -r requirements-dev.txt
.venv\Scripts\python -m pytest -q
```

Frontend:

```
cd frontend
npm run lint
npm run build
npx playwright install
npm run qa
```

- Canlı yapay zekâ ile uçtan uca test (çalışan Docker ortamında, vaka bırakmaz): `backend` içinde `RUN_E2E=1` ortam değişkeniyle `python -m pytest tests/e2e`.
- Demo provası: `backend` içinde `PYTHONPATH=.` ile `python scripts/demo_sahne.py PROVA` (`HAZIRLA`: sahne vakası açar, `KAYIT` / `OYNATMA`: sahne kaydı).

## Klasörler

| Klasör | İçerik |
|---|---|
| `backend/` | API, yapay zekâ koçu (`app/ai`), kalite kapısı (`app/gate`), model geçidi (`app/llm`), hipotez sınama (`app/hypothesis`), arama, testler |
| `frontend/` | React arayüzü |
| `schema/` | Vaka veri sözleşmesi (`qualimind_case.schema.json`) |
| `data/` | Arşiv, demo vakaları, ana veri, MES / SAP / BOM / PFMEA örnekleri |
| `docs/` | API sözleşmesi (`openapi.yaml`), veritabanı şeması, mimari |

API değişince `docs/openapi.yaml` ve `frontend/contracts/openapi.yaml` birlikte güncellenir, frontend tipleri `npm run gen:api` ile üretilir.

## Notlar

- Tüm veriler kurgudur; firma ve kişi adları uydurmadır. SAP ve MES bağlantısı CSV dosyalarından okunur.
