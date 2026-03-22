# Ion Topos — Teknik Dokümantasyon

**TÜBİTAK Proje Sonuç Bölümü — Yazılım Teknik Raporu**

---

## 1. Proje Özeti

**Ion Topos**, Türkiye'nin tarihi ve kültürel mekanlarını interaktif bir harita üzerinde sergileyen bir web uygulamasıdır. Kullanıcılar; harita üzerindeki işaretçilere tıklayarak veya arama çubuğunu kullanarak tarihi mekanlara ulaşabilir, fotoğraf galerisini inceleyebilir ve mekanın açıklamasını Türkçe sesli okuma ile dinleyebilir.

**Hedef kitle:** Tarih meraklıları, öğrenciler, araştırmacılar ve kültürel mirasa ilgi duyan her yaştan kullanıcı.

**Temel özellikler:**

- OpenStreetMap tabanlı interaktif harita
- Mekan arama (Türkçe karakter desteğiyle)
- Fotoğraf karuseli (otomatik geçiş)
- Türkçe sesli okuma (Text-to-Speech)
- Kullanıcının GPS konumunu haritada gösterme
- Supabase gerçek zamanlı veri senkronizasyonu
- TÜBİTAK proje belgesi PDF görüntüleyici

---

## 2. Kullanılan Teknolojiler

### 2.1 Frontend Framework

| Teknoloji      | Sürüm  | Açıklama                                                                                                                                 |
| -------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Next.js**    | 16.1.6 | React tabanlı full-stack web framework. App Router mimarisi, Server Components, SSR ve statik site oluşturma özellikleri kullanılmıştır. |
| **React**      | 19.2.3 | Kullanıcı arayüzü oluşturma kütüphanesi. Fonksiyonel bileşenler ve hook'lar kullanılmıştır.                                              |
| **React DOM**  | 19.2.3 | React'ın tarayıcı DOM'una bağlanmasını sağlar.                                                                                           |
| **TypeScript** | 5.x    | Strict mode etkin JavaScript üst kümesi. Tüm tip tanımlamaları eksiksiz yazılmıştır.                                                     |

### 2.2 Harita & Coğrafi Bilgi Sistemi

| Teknoloji         | Sürüm | Açıklama                                                                                              |
| ----------------- | ----- | ----------------------------------------------------------------------------------------------------- |
| **Leaflet**       | 1.9.4 | Açık kaynaklı interaktif harita kütüphanesi. OpenStreetMap tile'ları ile kullanılmıştır.              |
| **React-Leaflet** | 5.0.0 | Leaflet'in React bileşenleri olarak kullanılmasını sağlayan sarmalayıcı kütüphane.                    |
| **OpenStreetMap** | —     | Açık kaynak harita verisi sağlayıcısı. Tile URL: `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png` |

### 2.3 State Yönetimi

| Teknoloji   | Sürüm  | Açıklama                                                                                                                                           |
| ----------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Zustand** | 5.0.11 | Hafif ve minimalist global state yönetim kütüphanesi. Redux alternatifi olarak tercih edilmiştir. Selector pattern ile gereksiz re-render önlenir. |

### 2.4 Backend & Veritabanı

| Teknoloji       | Sürüm  | Açıklama                                                                                                                            |
| --------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Supabase JS** | 2.97.0 | PostgreSQL tabanlı Backend-as-a-Service. Veritabanı sorguları ve gerçek zamanlı veri güncellemeleri (Realtime) için kullanılmıştır. |

### 2.5 Stil & UI

| Teknoloji          | Sürüm | Açıklama                                                                          |
| ------------------ | ----- | --------------------------------------------------------------------------------- |
| **Tailwind CSS**   | 4.x   | Utility-first CSS framework. `@import "tailwindcss"` v4 sözdizimi kullanılmıştır. |
| **clsx**           | 2.1.1 | Koşullu CSS sınıfı birleştirme yardımcısı.                                        |
| **tailwind-merge** | 3.4.0 | Çakışan Tailwind sınıflarını birleştiren yardımcı kütüphane.                      |

### 2.6 Medya & İçerik

| Teknoloji     | Sürüm  | Açıklama                                                                                                    |
| ------------- | ------ | ----------------------------------------------------------------------------------------------------------- |
| **Swiper**    | 12.1.0 | Dokunmatik destekli görsel karuseli kütüphanesi. Otomatik geçiş ve sayfalama özellikleriyle kullanılmıştır. |
| **react-pdf** | 10.4.1 | PDF belgelerini tarayıcıda görüntüleyen kütüphane. PDF.js worker ile çalışır.                               |

### 2.7 Tarayıcı Yerleşik API'ler

| API                                           | Açıklama                                                                             |
| --------------------------------------------- | ------------------------------------------------------------------------------------ |
| **Web Speech API** (`speechSynthesis`)        | Türkçe metin sesli okuma (TTS). Tarayıcı tarafından sağlanır, ek kütüphane gerekmez. |
| **Geolocation API** (`navigator.geolocation`) | Kullanıcının GPS konumunu almak için kullanılır.                                     |
| **ResizeObserver**                            | PDF görüntüleyicide container genişliğini takip eder.                                |

### 2.8 Font Optimizasyonu

| Font           | Açıklama                                                                         |
| -------------- | -------------------------------------------------------------------------------- |
| **Geist Sans** | Next.js varsayılan sans-serif font. `next/font/google` ile self-host edilmiştir. |
| **Noto Serif** | Başlıklar için kullanılan serif font. 400 ve 700 weight ile yüklenmiştir.        |

### 2.9 Geliştirme Araçları

| Araç                     | Sürüm | Açıklama                                                            |
| ------------------------ | ----- | ------------------------------------------------------------------- |
| **ESLint**               | 9.x   | Kod kalite denetimi. `eslint-config-next` kuralları kullanılmıştır. |
| **@tailwindcss/postcss** | 4.x   | Tailwind CSS PostCSS eklentisi.                                     |

---

## 3. Proje Dizin Yapısı

```
iontopos/
├── app/                              # Next.js App Router sayfaları
│   ├── layout.tsx                    # Kök düzen (font, metadata, lang="tr")
│   ├── page.tsx                      # Ana sayfa — interaktif harita
│   ├── globals.css                   # Global stiller, tema değişkenleri
│   └── tubitak/
│       └── page.tsx                  # TÜBİTAK PDF görüntüleyici sayfası
│
├── components/                       # React bileşenleri
│   ├── map/
│   │   ├── MapContainer.tsx          # SSR kapatılmış harita sarmalayıcı
│   │   ├── MapView.tsx               # Ana harita görünümü (marker, tile, zoom)
│   │   ├── MapMarker.tsx             # Tarihi mekan işaretçisi
│   │   ├── MapFlyTo.tsx              # Harita kamera animasyonu
│   │   └── UserLocationMarker.tsx    # Kullanıcı konum işaretçisi (GPS)
│   ├── panel/
│   │   ├── LocationPanel.tsx         # Kaydırmalı mekan detay paneli
│   │   ├── ImageSlider.tsx           # Swiper görsel karuseli
│   │   └── AudioPlayer.tsx           # TTS ses oynatıcı
│   ├── ui/
│   │   ├── SearchBar.tsx             # Arama çubuğu (klavye erişilebilirliği)
│   │   ├── MyLocationButton.tsx      # "Konumuma git" butonu
│   │   ├── Button.tsx                # Yeniden kullanılabilir buton bileşeni
│   │   └── LoadingSpinner.tsx        # Yükleme ekranı animasyonu
│   ├── pdf/
│   │   └── PdfViewer.tsx             # PDF belge görüntüleyici
│   └── StoreInitializer.tsx          # Zustand store başlatıcı + Supabase Realtime
│
├── hooks/                            # Özel React hook'ları
│   ├── useGeolocation.ts             # Tarayıcı Geolocation API sarmalayıcı
│   └── useTextToSpeech.ts            # Web Speech API sarmalayıcı
│
├── lib/
│   ├── stores/
│   │   └── locationStore.ts          # Zustand global state tanımı
│   ├── supabase/
│   │   ├── types.ts                  # Veritabanı tipleri ve dönüştürücü
│   │   ├── client.ts                 # Tarayıcı Supabase istemcisi
│   │   └── server.ts                 # Sunucu taraflı Supabase istemcisi
│   ├── constants.ts                  # Uygulama sabitleri
│   └── utils.ts                      # Yardımcı fonksiyonlar (cn helper)
│
├── types/
│   └── location.ts                   # Temel TypeScript arayüzleri
│
├── public/
│   ├── markers/
│   │   └── default.svg               # Harita işaretçi SVG ikonu
│   ├── assets/
│   │   └── tubitak_proje.pdf         # TÜBİTAK proje belgesi
│   └── pdf.worker.min.mjs            # PDF.js web worker
│
├── supabase/
│   └── seed.sql                      # Veritabanı başlangıç verileri
│
├── package.json                      # Bağımlılıklar ve betikler
├── next.config.ts                    # Next.js yapılandırması
├── tsconfig.json                     # TypeScript yapılandırması
├── eslint.config.mjs                 # ESLint yapılandırması
└── postcss.config.mjs                # PostCSS yapılandırması
```

---

## 4. Sayfa Yapısı

### 4.1 Kök Düzen — `app/layout.tsx`

- **Tür:** Server Component
- **Görev:** Tüm sayfaları saran HTML iskeleti. Font yüklemesi, metadata ve `lang="tr"` ayarlarını içerir.
- **Fontlar:** Geist Sans (sans-serif), Noto Serif (başlıklar)
- **Metadata:** Başlık, açıklama ve anahtar kelimeler tanımlanmıştır.

### 4.2 Ana Sayfa — `app/page.tsx`

- **Tür:** Server Component (async)
- **Route:** `/`
- **Görev:** Supabase'den mekan verilerini sunucu tarafında çeker ve harita arayüzünü render eder.
- **İçerdiği bileşenler:** `StoreInitializer`, `MapContainer`, `SearchBar`, `LocationPanel`, `MyLocationButton`
- **Veri akışı:** Supabase → `toHistoricalLocation` → `StoreInitializer` props → Zustand store

### 4.3 TÜBİTAK Sayfası — `app/tubitak/page.tsx`

- **Tür:** Client Component
- **Route:** `/tubitak`
- **Görev:** TÜBİTAK proje belgesini (`/assets/tubitak_proje.pdf`) görüntüler.
- **Dinamik import:** `PdfViewer` bileşeni `next/dynamic` ile lazy yüklenir (`ssr: false`).

---

## 5. Bileşen Mimarisi

### 5.1 Harita Bileşenleri (`components/map/`)

#### `MapContainer.tsx`

- **Tür:** Client Component (`"use client"`)
- **Görev:** Leaflet'in tarayıcı API'lerine ihtiyaç duyması nedeniyle `next/dynamic` ile SSR kapatılmış `MapView` sarmalayıcısıdır. Yükleme sırasında `LoadingSpinner` gösterilir.

#### `MapView.tsx`

- **Tür:** Client Component
- **Görev:** React-Leaflet `MapContainer` bileşenini render eder. Harita katmanını (TileLayer), tüm mekan işaretçilerini, kamera animasyonunu ve kullanıcı konum işaretçisini içerir.
- **Kullandığı:** `useLocationStore`, `useGeolocation`, `MapMarker`, `MapFlyTo`, `UserLocationMarker`

#### `MapMarker.tsx`

- **Tür:** Client Component
- **Görev:** Her tarihi mekan için haritaya yerleştirilen işaretçi. Aktif/pasif ikon durumları vardır. Aktif ikon %30 daha büyük ve altın rengi gölgeli görünür.
- **Props:** `location: HistoricalLocation`, `isActive: boolean`
- **Etkileşim:** Tıklandığında `selectLocation` action'ını çağırır.

#### `MapFlyTo.tsx`

- **Tür:** Client Component
- **Görev:** Zustand store'daki `flyToTarget` değiştiğinde harita kamerasını 1.5 saniye animasyonla hedef konuma taşır.
- **Teknik:** `useMap()` hook'u ile Leaflet harita örneğine erişir.

#### `UserLocationMarker.tsx`

- **Tür:** Client Component
- **Görev:** Kullanıcının GPS konumunu haritada gösteren, nabız animasyonlu mavi nokta işaretçisi.
- **Props:** `latitude: number`, `longitude: number`
- **Teknik:** Leaflet `divIcon` ile özel HTML/CSS tabanlı ikon oluşturulur.

### 5.2 Panel Bileşenleri (`components/panel/`)

#### `LocationPanel.tsx`

- **Tür:** Client Component
- **Görev:** Seçili mekânın detaylarını gösteren sol taraftan kaydırmalı panel. İçeriği: başlık, ilçe/şehir, görsel karuseli, özet metin, sesli okuma, etiketler ve "Tümünü Gör" butonu.
- **Animasyon:** `translate-x` CSS transform ile kayma efekti (`duration-300`).
- **Boyut:** Mobilde %85 ekran genişliği, masaüstünde 400px sabit.

#### `ImageSlider.tsx`

- **Tür:** Client Component
- **Görev:** Swiper kütüphanesiyle görsel karuseli. 5 saniyede bir otomatik geçiş yapar, kullanıcı etkileşiminde otomatik geçiş durur.
- **Props:** `images: LocationImage[]`
- **Özellikler:** Sayfalama nokta göstergesi, aktif slayt altyazısı, görsel yoksa yer tutucu.

#### `AudioPlayer.tsx`

- **Tür:** Client Component
- **Görev:** Türkçe Web Speech API ile mekan özetini sesli okur. Oynat/Duraklat/Devam Et/Durdur durumlarını yönetir.
- **Props:** `text: string`
- **Davranış:** Panel kapandığında veya mekan değiştiğinde otomatik durur.

### 5.3 UI Bileşenleri (`components/ui/`)

#### `SearchBar.tsx`

- **Tür:** Client Component
- **Görev:** Mekan adı, ilçe ve şehre göre anlık filtreleme yapan arama çubuğu. Türkçe karakter desteği (`toLocaleLowerCase("tr-TR")`).
- **Klavye erişilebilirliği:** ↑↓ ok tuşları, Enter, Escape tam destekli.
- **ARIA:** `role="combobox"`, `role="listbox"`, `role="option"`, `aria-expanded`, `aria-activedescendant`
- **Mobil davranış:** Panel açıkken ekran dışına kaydırılır.

#### `MyLocationButton.tsx`

- **Tür:** Client Component
- **Görev:** Sağ altta sabit konumlu, kullanıcının GPS konumuna harita kamerasını uçuran buton. GPS yoksa veya hata varsa görünmez.

#### `Button.tsx`

- **Tür:** Client Component
- **Görev:** Yeniden kullanılabilir buton bileşeni. `primary`, `secondary`, `ghost` varyantları ve `sm`, `md`, `lg` boyutları desteklenir.
- **Props:** `variant?: Variant`, `size?: Size` + tüm HTML buton özellikleri

#### `LoadingSpinner.tsx`

- **Görev:** Harita yüklenirken gösterilen tam ekran yükleme animasyonu. Dönen çerçeve, nabız eden arka plan ve zıplayan noktalar içerir.

### 5.4 Diğer Bileşenler

#### `StoreInitializer.tsx`

- **Tür:** Client Component
- **Görev:** Sunucu tarafından gelen ilk konum listesini Zustand store'a yükler. Supabase Realtime aboneliği kurarak veritabanı değişikliklerinde store'u günceller. Unmount'ta aboneliği iptal eder.
- **Props:** `initialLocations: HistoricalLocation[]`

#### `PdfViewer.tsx` (`components/pdf/`)

- **Tür:** Client Component
- **Görev:** `react-pdf` kütüphanesiyle PDF belgesi render eder. Sayfa gezintisi, `ResizeObserver` ile duyarlı genişlik ayarı desteklenir.
- **Props:** `src: string`

---

## 6. Özel Hook'lar

### `useGeolocation.ts`

Tarayıcı Geolocation API'sini saran özel hook.

**Döndürdüğü değerler:**

```typescript
{
  latitude: number | null;
  longitude: number | null;
  error: string | null;
  loading: boolean;
}
```

**Davranış:**

- `navigator.geolocation.getCurrentPosition()` ile tek seferlik konum sorgusu yapar.
- `enableHighAccuracy: false`, timeout: 10 saniye, maksimum önbellek süresi: 5 dakika.
- Geolocation desteklenmiyorsa hata mesajı döner.

---

### `useTextToSpeech.ts`

Tarayıcı Web Speech API'sini saran özel hook. Türkçe sesli okuma sağlar.

**Döndürdüğü değerler:**

```typescript
{
  isPlaying: boolean
  isPaused: boolean
  isSupported: boolean
  speak: (text: string) => void
  pause: () => void
  resume: () => void
  stop: () => void
}
```

**Davranış:**

- `useSyncExternalStore` ile SSR uyumlu `isSupported` kontrolü.
- Bileşen unmount'ta `speechSynthesis.cancel()` ile bellek sızıntısı önlenir.
- Dil: `tr-TR`, hız: `0.9x`

---

## 7. Veri & State Yönetimi

### 7.1 TypeScript Tipleri — `types/location.ts`

```typescript
export interface LocationImage {
  src: string; // Görsel URL'si
  alt: string; // Alternatif metin
  caption?: string; // Opsiyonel altyazı
}

export interface LocationCoordinates {
  lat: number; // Enlem
  lng: number; // Boylam
}

export interface HistoricalLocation {
  id: number;
  slug: string; // URL dostu benzersiz tanımlayıcı
  name: string; // Mekan adı (örn. "Efes Antik Kenti")
  district: string; // İlçe (örn. "Selçuk")
  city: string; // Şehir (örn. "İzmir")
  coordinates: LocationCoordinates;
  summary: string; // Mekan açıklaması (TTS için de kullanılır)
  images: LocationImage[];
  tags?: string[]; // Kategoriler (örn. ["Arkeoloji", "Antik Kent"])
}
```

### 7.2 Zustand Store — `lib/stores/locationStore.ts`

**State şeması:**

```typescript
interface LocationState {
  locations: HistoricalLocation[]; // Tüm mekanlar listesi
  selectedLocation: HistoricalLocation | null; // Seçili mekan
  isPanelOpen: boolean; // Detay paneli açık mı?
  flyToTarget: FlyToTarget | null; // Harita kamera hedefi
}

interface FlyToTarget {
  coordinates: LocationCoordinates;
  zoom: number;
}
```

**Action'lar:**
| Action | Açıklama |
|--------|----------|
| `setLocations(locations)` | Tüm mekan listesini günceller |
| `selectLocation(location)` | Mekan seçer ve paneli açar |
| `setSelectedLocation(location)` | Sadece seçimi yapar, paneli açmaz |
| `clearSelection()` | Seçimi temizler ve paneli kapatır |
| `closePanel()` | Sadece paneli kapatır |
| `setFlyToTarget(target)` | Kamera animasyon hedefini ayarlar |
| `clearFlyToTarget()` | Animasyon hedefini temizler |

### 7.3 Supabase Veritabanı Yapısı — `lib/supabase/types.ts`

**Veritabanı tablosu (`locations`):**

```typescript
export interface LocationRow {
  id: number;
  slug: string;
  name: string;
  district: string;
  city: string;
  lat: number; // Enlem (float)
  lng: number; // Boylam (float)
  summary: string;
  tags: string[] | null;
  images: Array<{ src: string; alt: string; caption?: string }>;
}
```

**Veri dönüştürücü:**

```typescript
export const toHistoricalLocation = (row: LocationRow): HistoricalLocation => ({
  id: row.id,
  slug: row.slug,
  name: row.name,
  district: row.district,
  city: row.city,
  coordinates: { lat: row.lat, lng: row.lng },
  summary: row.summary,
  tags: row.tags ?? undefined,
  images: row.images,
});
```

### 7.4 Supabase İstemcileri

**Tarayıcı istemcisi** (`lib/supabase/client.ts`):

```typescript
export const supabaseBrowserClient = createClient(supabaseUrl, supabaseAnonKey);
```

**Sunucu istemcisi** (`lib/supabase/server.ts`):

```typescript
export const createServerClient = () =>
  createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL ?? "",
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY ?? "",
  );
```

---

## 8. Mimari & Veri Akışı

### 8.1 SSR Veri Akışı (Sayfa Yüklenirken)

```
Kullanıcı tarayıcıya girer
        ↓
Next.js Server Component (app/page.tsx)
        ↓
createServerClient() → Supabase PostgreSQL
        ↓
supabase.from("locations").select("*").order("name")
        ↓
LocationRow[] → toHistoricalLocation() → HistoricalLocation[]
        ↓
<StoreInitializer initialLocations={locations} />
        ↓
useLocationStore.setLocations(initialLocations)
        ↓
Zustand store güncellenir
        ↓
MapView / SearchBar lokasyonları render eder
```

### 8.2 Supabase Realtime Akışı

```
Veritabanında değişiklik olur
        ↓
Supabase "postgres_changes" eventi tetiklenir
        ↓
StoreInitializer'daki channel.on() dinleyicisi çalışır
        ↓
supabase.from("locations").select("*") tekrar sorgulanır
        ↓
setLocations() ile Zustand store güncellenir
        ↓
Tüm bileşenler yeni veriyi otomatik gösterir
```

### 8.3 Mekan Seçim Akışı

```
Kullanıcı harita işaretçisine tıklar
        ↓
MapMarker → selectLocation(location)
        ↓
Zustand: selectedLocation = location, isPanelOpen = true
        ↓
LocationPanel kayarak görünür
ImageSlider, AudioPlayer, etiketler render edilir
        ↓
[Opsiyonel] SearchBar → setSelectedLocation() + setFlyToTarget()
        ↓
MapFlyTo: map.flyTo([lat, lng], zoom, { duration: 1.5 })
```

### 8.4 SSR / CSR Kararları

| Bileşen / Dosya                      | Tür                   | Gerekçe                                    |
| ------------------------------------ | --------------------- | ------------------------------------------ |
| `app/page.tsx`                       | Server Component      | Supabase verisi sunucuda çekilir, SEO      |
| `app/layout.tsx`                     | Server Component      | Statik shell, font yükleme                 |
| `components/map/MapContainer.tsx`    | Client (`ssr: false`) | Leaflet tarayıcı API'lerine ihtiyaç duyar  |
| `components/map/MapView.tsx`         | Client                | Leaflet hook'ları kullanır                 |
| `components/map/MapMarker.tsx`       | Client                | Etkileşim ve hook gerektirir               |
| `components/map/MapFlyTo.tsx`        | Client                | `useMap()` hook'u sadece client'ta çalışır |
| `components/panel/LocationPanel.tsx` | Client                | State ve kullanıcı etkileşimi              |
| `components/panel/ImageSlider.tsx`   | Client                | Swiper ve state gerektirir                 |
| `components/panel/AudioPlayer.tsx`   | Client                | Web Speech API tarayıcıya özgü             |
| `components/ui/SearchBar.tsx`        | Client                | Input state, klavye event'ları             |
| `components/ui/MyLocationButton.tsx` | Client                | Geolocation API                            |
| `components/StoreInitializer.tsx`    | Client                | Zustand ve Supabase Realtime               |
| `app/tubitak/page.tsx`               | Client                | PDF viewer dynamic import                  |
| `components/pdf/PdfViewer.tsx`       | Client (`ssr: false`) | PDF.js tarayıcıya özgü                     |

---

## 9. Sabitler & Yapılandırma

### 9.1 Uygulama Sabitleri — `lib/constants.ts`

```typescript
// Harita
export const MAP_CENTER = { lat: 39.0, lng: 35.0 }; // Türkiye merkezi
export const MAP_DEFAULT_ZOOM = 6;
export const TILE_URL = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
export const TILE_ATTRIBUTION =
  '&copy; <a href="...">OpenStreetMap</a> contributors';

// İşaretçi boyutları
export const MARKER_SIZE = { width: 36, height: 36 };
export const MARKER_ANCHOR = { x: 18, y: 36 };

// Sesli okuma
export const TTS_LANG = "tr-TR"; // Türkçe
export const TTS_RATE = 0.9; // 0.9x hız

// Konum servisi
export const GEOLOCATION_MAX_AGE = 300000; // 5 dakika
export const GEOLOCATION_TIMEOUT = 10000; // 10 saniye

// Animasyon
export const AUTOPLAY_DELAY = 5000; // 5 saniyede bir slayt geçişi
export const SEARCH_FLY_TO_ZOOM = 14; // Arama sonrası zoom seviyesi
export const USER_LOCATION_ZOOM = 14; // Konum butonu zoom seviyesi
```

### 9.2 Next.js Yapılandırması — `next.config.ts`

```typescript
const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "*.supabase.co",
        pathname: "/storage/v1/object/public/**",
      },
    ],
  },
};
```

Supabase Storage'dan gelen görsellerin `next/image` ile optimize edilmesine izin verir.

### 9.3 TypeScript Yapılandırması — `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "strict": true,
    "jsx": "react-jsx",
    "moduleResolution": "bundler",
    "paths": { "@/*": ["./*"] }
  }
}
```

Strict mod etkin. `@/` alias ile kök dizine kısa yol erişimi.

### 9.4 Yardımcı Fonksiyon — `lib/utils.ts`

```typescript
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export const cn = (...inputs: ClassValue[]): string => {
  return twMerge(clsx(inputs));
};
```

Tüm bileşenlerde koşullu Tailwind sınıfı birleştirmek için kullanılır.

---

## 10. Yazılan Kaynak Kodlar

### 10.1 `app/layout.tsx`

```typescript
import type { Metadata } from "next";
import { Geist } from "next/font/google";
import { Noto_Serif } from "next/font/google";
import "./globals.css";

const geistSans = Geist({
  variable: "--font-geist-sans",
  subsets: ["latin", "latin-ext"],
});

const notoSerif = Noto_Serif({
  variable: "--font-noto-serif",
  subsets: ["latin", "latin-ext"],
  weight: ["400", "700"],
});

export const metadata: Metadata = {
  title: "Ion Topos - Tarihi Mekanları Keşfet",
  description:
    "Türkiye'nin tarihi mekanlarını interaktif harita üzerinde keşfedin. Efes, Göbeklitepe, Pamukkale ve daha fazlası.",
  keywords: [
    "tarihi mekanlar",
    "interaktif harita",
    "Türkiye tarihi",
    "arkeoloji",
    "kültürel miras",
  ],
};

const RootLayout = ({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) => {
  return (
    <html lang="tr">
      <body
        className={`${geistSans.variable} ${notoSerif.variable} antialiased`}
      >
        {children}
      </body>
    </html>
  );
};

export default RootLayout;
```

---

### 10.2 `app/page.tsx`

```typescript
import { MapContainer } from "@/components/map/MapContainer";
import { LocationPanel } from "@/components/panel/LocationPanel";
import { MyLocationButton } from "@/components/ui/MyLocationButton";
import { SearchBar } from "@/components/ui/SearchBar";
import { StoreInitializer } from "@/components/StoreInitializer";
import { createServerClient } from "@/lib/supabase/server";
import { toHistoricalLocation, type LocationRow } from "@/lib/supabase/types";

const Home = async () => {
  let locations: ReturnType<typeof toHistoricalLocation>[] = [];
  if (process.env.NEXT_PUBLIC_SUPABASE_URL) {
    const supabase = createServerClient();
    const { data } = await supabase.from("locations").select("*").order("name");
    locations = ((data as LocationRow[] | null) ?? []).map(
      toHistoricalLocation,
    );
  }

  return (
    <main className="relative h-screen w-full overflow-hidden">
      <StoreInitializer initialLocations={locations} />
      <MapContainer />
      <SearchBar />
      <LocationPanel />
      <MyLocationButton />
    </main>
  );
};

export default Home;
```

---

### 10.3 `app/tubitak/page.tsx`

```typescript
"use client";

import dynamic from "next/dynamic";

const PdfViewer = dynamic(
  () => import("@/components/pdf/PdfViewer").then((m) => m.PdfViewer),
  {
    ssr: false,
    loading: () => (
      <div className="flex items-center justify-center h-96 text-muted text-sm">
        Yükleniyor...
      </div>
    ),
  },
);

const TubitakPage = () => {
  return (
    <main className="min-h-screen bg-background">
      <PdfViewer src="/assets/tubitak_proje.pdf" />
    </main>
  );
};

export default TubitakPage;
```

---

### 10.4 `types/location.ts`

```typescript
export interface LocationImage {
  src: string;
  alt: string;
  caption?: string;
}

export interface LocationCoordinates {
  lat: number;
  lng: number;
}

export interface HistoricalLocation {
  id: number;
  slug: string;
  name: string;
  district: string;
  city: string;
  coordinates: LocationCoordinates;
  summary: string;
  images: LocationImage[];
  tags?: string[];
}
```

---

### 10.5 `lib/stores/locationStore.ts`

```typescript
import { create } from "zustand";
import type { HistoricalLocation, LocationCoordinates } from "@/types/location";

interface FlyToTarget {
  coordinates: LocationCoordinates;
  zoom: number;
}

interface LocationState {
  locations: HistoricalLocation[];
  selectedLocation: HistoricalLocation | null;
  isPanelOpen: boolean;
  flyToTarget: FlyToTarget | null;
  setLocations: (locations: HistoricalLocation[]) => void;
  selectLocation: (location: HistoricalLocation) => void;
  setSelectedLocation: (location: HistoricalLocation) => void;
  clearSelection: () => void;
  closePanel: () => void;
  setFlyToTarget: (target: FlyToTarget) => void;
  clearFlyToTarget: () => void;
}

export const useLocationStore = create<LocationState>((set) => ({
  locations: [],
  selectedLocation: null,
  isPanelOpen: false,
  flyToTarget: null,
  setLocations: (locations) => set({ locations }),
  selectLocation: (location) =>
    set({ selectedLocation: location, isPanelOpen: true }),
  setSelectedLocation: (location) => set({ selectedLocation: location }),
  clearSelection: () => set({ selectedLocation: null, isPanelOpen: false }),
  closePanel: () => set({ isPanelOpen: false }),
  setFlyToTarget: (target) => set({ flyToTarget: target }),
  clearFlyToTarget: () => set({ flyToTarget: null }),
}));
```

---

### 10.6 `lib/supabase/types.ts`

```typescript
import type { HistoricalLocation } from "@/types/location";

export interface Database {
  public: {
    Tables: {
      locations: {
        Row: LocationRow;
        Insert: LocationRow;
        Update: Partial<LocationRow>;
        Relationships: [];
      };
    };
    Views: Record<string, never>;
    Functions: Record<string, never>;
    Enums: Record<string, never>;
    CompositeTypes: Record<string, never>;
  };
}

export interface LocationRow {
  id: number;
  slug: string;
  name: string;
  district: string;
  city: string;
  lat: number;
  lng: number;
  summary: string;
  tags: string[] | null;
  images: Array<{ src: string; alt: string; caption?: string }>;
}

export const toHistoricalLocation = (row: LocationRow): HistoricalLocation => ({
  id: row.id,
  slug: row.slug,
  name: row.name,
  district: row.district,
  city: row.city,
  coordinates: { lat: row.lat, lng: row.lng },
  summary: row.summary,
  tags: row.tags ?? undefined,
  images: row.images,
});
```

---

### 10.7 `lib/supabase/client.ts`

```typescript
import { createClient } from "@supabase/supabase-js";

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabaseBrowserClient = createClient(supabaseUrl, supabaseAnonKey);
```

---

### 10.8 `lib/supabase/server.ts`

```typescript
import { createClient } from "@supabase/supabase-js";

export const createServerClient = () =>
  createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL ?? "",
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY ?? "",
  );
```

---

### 10.9 `lib/constants.ts`

```typescript
import type { LocationCoordinates } from "@/types/location";

export const MAP_CENTER: LocationCoordinates = {
  lat: 39.0,
  lng: 35.0,
};

export const MAP_DEFAULT_ZOOM = 6;

export const TILE_URL = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
export const TILE_ATTRIBUTION =
  '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors';

export const MARKER_SIZE = { width: 36, height: 36 };
export const MARKER_ANCHOR = { x: 18, y: 36 };

export const TTS_LANG = "tr-TR";
export const TTS_RATE = 0.9;

export const GEOLOCATION_MAX_AGE = 300000; // 5 minutes
export const GEOLOCATION_TIMEOUT = 10000;

export const AUTOPLAY_DELAY = 5000;

export const SEARCH_FLY_TO_ZOOM = 14;

export const USER_LOCATION_ZOOM = 14;
```

---

### 10.10 `lib/utils.ts`

```typescript
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export const cn = (...inputs: ClassValue[]): string => {
  return twMerge(clsx(inputs));
};
```

---

### 10.11 `components/map/MapContainer.tsx`

```typescript
"use client";

import dynamic from "next/dynamic";
import { LoadingSpinner } from "@/components/ui/LoadingSpinner";

const MapView = dynamic(() => import("./MapView").then((mod) => mod.MapView), {
  ssr: false,
  loading: () => <LoadingSpinner />,
});

export const MapContainer = () => {
  return (
    <div className="fixed inset-0">
      <MapView />
    </div>
  );
};
```

---

### 10.12 `components/map/MapView.tsx`

```typescript
"use client";

import { MapContainer, TileLayer, ZoomControl } from "react-leaflet";
import { useLocationStore } from "@/lib/stores/locationStore";
import {
  MAP_CENTER,
  MAP_DEFAULT_ZOOM,
  TILE_URL,
  TILE_ATTRIBUTION,
} from "@/lib/constants";
import { MapMarker } from "./MapMarker";
import { MapFlyTo } from "./MapFlyTo";
import { UserLocationMarker } from "./UserLocationMarker";
import { useGeolocation } from "@/hooks/useGeolocation";

export const MapView = () => {
  const locations = useLocationStore((s) => s.locations);
  const selectedLocation = useLocationStore((s) => s.selectedLocation);
  const { latitude, longitude } = useGeolocation();

  return (
    <MapContainer
      center={[MAP_CENTER.lat, MAP_CENTER.lng]}
      zoom={MAP_DEFAULT_ZOOM}
      zoomControl={false}
      className="h-full w-full"
    >
      <MapFlyTo />
      <TileLayer attribution={TILE_ATTRIBUTION} url={TILE_URL} />
      <ZoomControl position="bottomright" />

      {locations.map((location) => (
        <MapMarker
          key={location.id}
          location={location}
          isActive={selectedLocation?.id === location.id}
        />
      ))}

      {latitude !== null && longitude !== null && (
        <UserLocationMarker latitude={latitude} longitude={longitude} />
      )}
    </MapContainer>
  );
};
```

---

### 10.13 `components/map/MapMarker.tsx`

```typescript
"use client";

import { useCallback } from "react";
import { Marker, Tooltip } from "react-leaflet";
import L from "leaflet";
import { useLocationStore } from "@/lib/stores/locationStore";
import { MARKER_SIZE, MARKER_ANCHOR } from "@/lib/constants";
import type { HistoricalLocation } from "@/types/location";

const defaultIcon = L.icon({
  iconUrl: "/markers/default.svg",
  iconSize: [MARKER_SIZE.width, MARKER_SIZE.height],
  iconAnchor: [MARKER_ANCHOR.x, MARKER_ANCHOR.y],
  tooltipAnchor: [0, -MARKER_ANCHOR.y],
});

const activeIcon = L.icon({
  iconUrl: "/markers/default.svg",
  iconSize: [MARKER_SIZE.width * 1.3, MARKER_SIZE.height * 1.3],
  iconAnchor: [MARKER_ANCHOR.x * 1.3, MARKER_ANCHOR.y * 1.3],
  tooltipAnchor: [0, -MARKER_ANCHOR.y * 1.3],
  className: "custom-marker active",
});

const inactiveIcon = L.icon({
  ...defaultIcon.options,
  className: "custom-marker",
});

interface MapMarkerProps {
  location: HistoricalLocation;
  isActive: boolean;
}

export const MapMarker = ({ location, isActive }: MapMarkerProps) => {
  const selectLocation = useLocationStore((s) => s.selectLocation);

  const handleClick = useCallback(() => {
    selectLocation(location);
  }, [selectLocation, location]);

  const icon = isActive ? activeIcon : inactiveIcon;

  return (
    <Marker
      position={[location.coordinates.lat, location.coordinates.lng]}
      icon={icon}
      eventHandlers={{ click: handleClick }}
    >
      <Tooltip direction="top" offset={[0, -10]}>
        {location.name}
      </Tooltip>
    </Marker>
  );
};
```

---

### 10.14 `components/map/MapFlyTo.tsx`

```typescript
"use client";

import { useEffect } from "react";
import { useMap } from "react-leaflet";
import { useLocationStore } from "@/lib/stores/locationStore";

export const MapFlyTo = () => {
  const map = useMap();
  const flyToTarget = useLocationStore((s) => s.flyToTarget);
  const clearFlyToTarget = useLocationStore((s) => s.clearFlyToTarget);

  useEffect(() => {
    if (flyToTarget) {
      map.flyTo(
        [flyToTarget.coordinates.lat, flyToTarget.coordinates.lng],
        flyToTarget.zoom,
        { duration: 1.5 },
      );
      clearFlyToTarget();
    }
  }, [flyToTarget, map, clearFlyToTarget]);

  return null;
};
```

---

### 10.15 `components/map/UserLocationMarker.tsx`

```typescript
"use client";

import { useMemo } from "react";
import { Marker, Tooltip } from "react-leaflet";
import L from "leaflet";

interface UserLocationMarkerProps {
  latitude: number;
  longitude: number;
}

const createPulsingIcon = () =>
  L.divIcon({
    className: "",
    html: `
      <div class="user-location-marker">
        <div class="user-location-pulse"></div>
        <div class="user-location-dot"></div>
      </div>
    `,
    iconSize: [24, 24],
    iconAnchor: [12, 12],
  });

export const UserLocationMarker = ({ latitude, longitude }: UserLocationMarkerProps) => {
  const icon = useMemo(() => createPulsingIcon(), []);

  return (
    <Marker position={[latitude, longitude]} icon={icon}>
      <Tooltip direction="top" offset={[0, -14]}>
        Konumunuz
      </Tooltip>
    </Marker>
  );
};
```

---

### 10.16 `components/panel/LocationPanel.tsx`

```typescript
"use client";

import { useRouter } from "next/navigation";
import { useLocationStore } from "@/lib/stores/locationStore";
import { cn } from "@/lib/utils";
import { ImageSlider } from "./ImageSlider";
import { AudioPlayer } from "./AudioPlayer";

export const LocationPanel = () => {
  const router = useRouter();
  const selectedLocation = useLocationStore((s) => s.selectedLocation);
  const isPanelOpen = useLocationStore((s) => s.isPanelOpen);
  const closePanel = useLocationStore((s) => s.closePanel);

  const handleDetailClick = () => {
    closePanel();
    router.push("/tubitak");
  };

  return (
    <aside
      aria-label="Konum detayları"
      className={cn(
        "fixed left-0 top-3 z-40 h-[calc(100%-24px)] overflow-hidden rounded-2xl bg-surface shadow-2xl transition-transform duration-300 ease-in-out",
        "w-[85vw] md:top-4 md:h-[calc(100%-32px)] md:w-[400px] md:rounded-3xl",
        isPanelOpen && selectedLocation
          ? "translate-x-3 md:translate-x-4"
          : "-translate-x-full",
      )}
    >
      {selectedLocation && (
        <div className="h-full overflow-y-auto overscroll-contain">
          {/* Kapatma butonu */}
          <button
            onClick={closePanel}
            className={cn(
              "absolute right-4 top-4 z-10 flex h-10 w-10 items-center justify-center rounded-lg",
              "bg-linear-to-br from-red-500 to-red-600 text-white shadow-lg",
              "transition-all duration-200 hover:shadow-xl hover:scale-110 active:scale-95",
            )}
            aria-label="Kapat"
          >
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none"
              stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" aria-hidden="true">
              <line x1="18" y1="6" x2="6" y2="18" />
              <line x1="6" y1="6" x2="18" y2="18" />
            </svg>
          </button>

          <div className="flex flex-col gap-4 p-5">
            {/* Başlık */}
            <header className="space-y-2 border-b border-gray-200 pb-4">
              <h2 className="font-serif text-3xl font-bold bg-linear-to-r from-primary to-primary-light bg-clip-text text-transparent">
                {selectedLocation.name}
              </h2>
              <p className="text-sm text-muted">
                <span className="font-medium text-foreground">
                  {selectedLocation.district}, {selectedLocation.city}
                </span>
              </p>
            </header>

            <ImageSlider images={selectedLocation.images} />

            {/* Özet */}
            <div className="space-y-3 rounded-xl bg-linear-to-br from-gray-50 to-gray-100 p-4 border border-gray-200">
              <p className="text-xs font-semibold text-muted uppercase tracking-wider">Özet</p>
              <p className="text-sm leading-relaxed text-foreground">
                {selectedLocation.summary}
              </p>
            </div>

            <AudioPlayer text={selectedLocation.summary} />

            {/* Etiketler */}
            {selectedLocation.tags && selectedLocation.tags.length > 0 && (
              <div className="space-y-3">
                <p className="text-xs font-semibold text-muted uppercase tracking-wider">Kategori</p>
                <div className="flex flex-wrap gap-2">
                  {selectedLocation.tags.map((tag, index) => (
                    <span
                      key={tag}
                      className="inline-flex items-center gap-1.5 rounded-full px-3 py-1.5 text-xs font-medium text-white"
                      style={{
                        backgroundColor: [
                          "rgb(139, 69, 19)",
                          "rgb(210, 105, 30)",
                          "rgb(184, 134, 11)",
                          "rgb(160, 82, 45)",
                          "rgb(139, 90, 43)",
                        ][index % 5],
                      }}
                    >
                      {tag}
                    </span>
                  ))}
                </div>
              </div>
            )}

            {/* Detay linki */}
            <nav className="pt-2">
              <button
                onClick={handleDetailClick}
                className="flex items-center justify-center gap-2 rounded-lg bg-linear-to-r from-secondary to-blue-600 px-4 py-3 text-sm font-semibold text-white shadow-lg w-full"
              >
                Tümünü Gör
              </button>
            </nav>
          </div>
        </div>
      )}
    </aside>
  );
};
```

---

### 10.17 `components/panel/ImageSlider.tsx`

```typescript
"use client";

import { useState } from "react";
import { Swiper, SwiperSlide } from "swiper/react";
import { Pagination, Autoplay, A11y } from "swiper/modules";
import Image from "next/image";
import type { LocationImage } from "@/types/location";
import { AUTOPLAY_DELAY } from "@/lib/constants";
import "swiper/css";
import "swiper/css/pagination";

interface ImageSliderProps {
  images: LocationImage[];
}

export const ImageSlider = ({ images }: ImageSliderProps) => {
  const [activeIndex, setActiveIndex] = useState(0);

  if (images.length === 0) {
    return (
      <div className="flex aspect-video items-center justify-center rounded-2xl bg-gray-100 text-muted">
        <p className="text-sm">Görsel bulunamadı</p>
      </div>
    );
  }

  return (
    <div className="space-y-2">
      <div className="overflow-hidden rounded-2xl shadow-lg">
        <Swiper
          modules={[Pagination, Autoplay, A11y]}
          pagination={{ clickable: true }}
          autoplay={{ delay: AUTOPLAY_DELAY, disableOnInteraction: true }}
          loop={images.length > 1}
          onSlideChange={(swiper) => setActiveIndex(swiper.realIndex)}
          className="aspect-video w-full"
        >
          {images.map((image) => (
            <SwiperSlide key={image.src}>
              <div className="relative aspect-video w-full">
                <Image
                  src={image.src}
                  alt={image.alt}
                  fill
                  className="object-cover"
                  sizes="(max-width: 768px) 85vw, 400px"
                  priority
                  unoptimized
                />
              </div>
            </SwiperSlide>
          ))}
        </Swiper>
      </div>

      {images[activeIndex]?.caption && (
        <div className="rounded-lg bg-primary/10 px-4 py-2.5 border border-primary/20">
          <p className="text-xs font-semibold text-primary uppercase tracking-wide mb-1">
            Resim {activeIndex + 1}
          </p>
          <p className="text-sm text-foreground">{images[activeIndex].caption}</p>
        </div>
      )}
    </div>
  );
};
```

---

### 10.18 `components/panel/AudioPlayer.tsx`

```typescript
"use client";

import { useCallback, useEffect } from "react";
import { useTextToSpeech } from "@/hooks/useTextToSpeech";
import { useLocationStore } from "@/lib/stores/locationStore";
import { cn } from "@/lib/utils";

interface AudioPlayerProps {
  text: string;
}

export const AudioPlayer = ({ text }: AudioPlayerProps) => {
  const { isPlaying, isPaused, isSupported, speak, pause, resume, stop } =
    useTextToSpeech();
  const isPanelOpen = useLocationStore((s) => s.isPanelOpen);

  // Panel kapandığında sesli okumayı durdur
  useEffect(() => {
    if (!isPanelOpen && (isPlaying || isPaused)) {
      stop();
    }
  }, [isPanelOpen, stop]);

  // Mekan değiştiğinde sesli okumayı sıfırla
  useEffect(() => {
    stop();
  }, [text, stop]);

  const handleSpeak = useCallback(() => speak(text), [speak, text]);
  const handlePause = useCallback(() => pause(), [pause]);
  const handleResume = useCallback(() => resume(), [resume]);
  const handleStop = useCallback(() => stop(), [stop]);

  if (!isSupported) return null;

  return (
    <div className="space-y-2">
      <p className="text-xs font-semibold text-muted uppercase tracking-wider">
        Sesli Okuma
      </p>
      <div className="flex items-center gap-2">
        {!isPlaying && !isPaused && (
          <button onClick={handleSpeak} aria-label="Metni sesli oku"
            className="flex items-center gap-2 rounded-lg px-3 py-2 text-sm font-medium bg-primary text-white">
            <span>Dinle</span>
          </button>
        )}
        {isPlaying && (
          <>
            <button onClick={handlePause} aria-label="Duraklet"
              className="flex items-center gap-2 rounded-lg px-3 py-2 text-sm font-medium bg-primary text-white">
              <span>Duraklet</span>
            </button>
            <button onClick={handleStop} aria-label="Durdur"
              className="flex items-center gap-2 rounded-lg px-3 py-2 text-sm font-medium border-2 border-primary text-primary">
            </button>
          </>
        )}
        {isPaused && (
          <>
            <button onClick={handleResume} aria-label="Devam et"
              className="flex items-center gap-2 rounded-lg px-3 py-2 text-sm font-medium bg-primary text-white">
              <span>Devam Et</span>
            </button>
            <button onClick={handleStop} aria-label="Durdur"
              className="flex items-center gap-2 rounded-lg px-3 py-2 text-sm font-medium border-2 border-primary text-primary">
            </button>
          </>
        )}
      </div>
    </div>
  );
};
```

---

### 10.19 `components/ui/SearchBar.tsx`

```typescript
"use client";

import { useState, useRef, useCallback, useEffect, useMemo } from "react";
import { useLocationStore } from "@/lib/stores/locationStore";
import { SEARCH_FLY_TO_ZOOM } from "@/lib/constants";
import { cn } from "@/lib/utils";
import type { HistoricalLocation } from "@/types/location";

export const SearchBar = () => {
  const [query, setQuery] = useState("");
  const [isOpen, setIsOpen] = useState(false);
  const [activeIndex, setActiveIndex] = useState(-1);
  const inputRef = useRef<HTMLInputElement>(null);
  const containerRef = useRef<HTMLDivElement>(null);

  const locations = useLocationStore((s) => s.locations);
  const setSelectedLocation = useLocationStore((s) => s.setSelectedLocation);
  const setFlyToTarget = useLocationStore((s) => s.setFlyToTarget);
  const isPanelOpen = useLocationStore((s) => s.isPanelOpen);
  const selectedLocation = useLocationStore((s) => s.selectedLocation);

  // Türkçe karakter duyarlı filtreleme
  const results = useMemo(() => {
    const trimmed = query.trim();
    if (trimmed.length === 0) return [];
    const normalizedQuery = trimmed.toLocaleLowerCase("tr-TR");
    return locations.filter((location) => {
      const name = location.name.toLocaleLowerCase("tr-TR");
      const city = location.city.toLocaleLowerCase("tr-TR");
      const district = location.district.toLocaleLowerCase("tr-TR");
      return (
        name.includes(normalizedQuery) ||
        city.includes(normalizedQuery) ||
        district.includes(normalizedQuery)
      );
    });
  }, [query, locations]);

  const handleSelect = useCallback(
    (location: HistoricalLocation) => {
      setSelectedLocation(location);
      setFlyToTarget({ coordinates: location.coordinates, zoom: SEARCH_FLY_TO_ZOOM });
      setQuery("");
      setIsOpen(false);
      setActiveIndex(-1);
    },
    [setSelectedLocation, setFlyToTarget],
  );

  // Dışarı tıklandığında dropdown'ı kapat
  useEffect(() => {
    const handleClickOutside = (event: MouseEvent) => {
      if (containerRef.current && !containerRef.current.contains(event.target as Node)) {
        setIsOpen(false);
        setActiveIndex(-1);
      }
    };
    document.addEventListener("mousedown", handleClickOutside);
    return () => document.removeEventListener("mousedown", handleClickOutside);
  }, []);

  // Klavye navigasyonu
  const handleKeyDown = useCallback(
    (e: React.KeyboardEvent<HTMLInputElement>) => {
      if (e.key === "Escape") { setIsOpen(false); return; }
      if (!isOpen || results.length === 0) return;
      if (e.key === "ArrowDown") {
        e.preventDefault();
        setActiveIndex((prev) => (prev < results.length - 1 ? prev + 1 : 0));
      } else if (e.key === "ArrowUp") {
        e.preventDefault();
        setActiveIndex((prev) => (prev > 0 ? prev - 1 : results.length - 1));
      } else if (e.key === "Enter" && activeIndex >= 0) {
        e.preventDefault();
        handleSelect(results[activeIndex]);
      }
    },
    [isOpen, results, activeIndex, handleSelect],
  );

  // ... JSX kısmı (dropdown listesi, input, ARIA nitelikleri)
  return (
    <div ref={containerRef} className={cn(
      "fixed top-4 right-4 z-50 w-72 md:w-80",
      isPanelOpen && selectedLocation
        ? "max-md:translate-x-[calc(100%+1rem)] max-md:opacity-0"
        : "translate-x-0 opacity-100",
    )}>
      <input
        ref={inputRef}
        type="text"
        value={query}
        onChange={(e) => { setQuery(e.target.value); setIsOpen(true); }}
        onKeyDown={handleKeyDown}
        placeholder="Mekan ara..."
        role="combobox"
        aria-expanded={isOpen && query.trim().length > 0}
        aria-haspopup="listbox"
        aria-autocomplete="list"
        aria-controls="search-results"
      />
      {isOpen && query.trim().length > 0 && (
        <ul id="search-results" role="listbox">
          {results.map((location, index) => (
            <li
              key={location.id}
              role="option"
              aria-selected={index === activeIndex}
              onMouseDown={() => handleSelect(location)}
            >
              <p>{location.name}</p>
              <p>{location.district}, {location.city}</p>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
};
```

---

### 10.20 `components/ui/MyLocationButton.tsx`

```typescript
"use client";

import { useGeolocation } from "@/hooks/useGeolocation";
import { useLocationStore } from "@/lib/stores/locationStore";
import { USER_LOCATION_ZOOM } from "@/lib/constants";

export const MyLocationButton = () => {
  const { latitude, longitude, error } = useGeolocation();
  const setFlyToTarget = useLocationStore((s) => s.setFlyToTarget);
  const closePanel = useLocationStore((s) => s.closePanel);

  if (error !== null || latitude === null || longitude === null) return null;

  const handleClick = () => {
    closePanel();
    setFlyToTarget({
      coordinates: { lat: latitude, lng: longitude },
      zoom: USER_LOCATION_ZOOM,
    });
  };

  return (
    <button
      onClick={handleClick}
      aria-label="Konumuma git"
      className="fixed bottom-28 right-2.5 z-1000 flex h-9 w-9 items-center justify-center rounded-full bg-white shadow-2xl"
    >
      {/* Hedef ikonu SVG */}
    </button>
  );
};
```

---

### 10.21 `components/ui/Button.tsx`

```typescript
import { type ButtonHTMLAttributes } from "react";
import { cn } from "@/lib/utils";

type Variant = "primary" | "secondary" | "ghost";
type Size = "sm" | "md" | "lg";

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: Variant;
  size?: Size;
}

const VARIANT_CLASSES: Record<Variant, string> = {
  primary: "bg-primary text-white hover:bg-primary-light",
  secondary: "bg-secondary text-white hover:bg-secondary/90",
  ghost: "bg-transparent text-foreground hover:bg-black/5",
} as const;

const SIZE_CLASSES: Record<Size, string> = {
  sm: "px-3 py-1.5 text-sm",
  md: "px-4 py-2 text-sm",
  lg: "px-6 py-3 text-base",
} as const;

export const Button = ({
  variant = "primary",
  size = "md",
  className,
  children,
  ...props
}: ButtonProps) => {
  return (
    <button
      className={cn(
        "inline-flex items-center justify-center rounded-lg font-medium transition-colors",
        "focus:outline-none focus:ring-2 focus:ring-primary/50 focus:ring-offset-2",
        "disabled:pointer-events-none disabled:opacity-50",
        VARIANT_CLASSES[variant],
        SIZE_CLASSES[size],
        className
      )}
      {...props}
    >
      {children}
    </button>
  );
};
```

---

### 10.22 `components/ui/LoadingSpinner.tsx`

```typescript
export const LoadingSpinner = () => {
  return (
    <div className="fixed inset-0 flex flex-col items-center justify-center bg-background">
      {/* Animasyonlu arka plan elementleri */}
      <div className="absolute inset-0 opacity-40">
        <div className="absolute top-1/4 left-1/4 w-64 h-64 bg-primary/20 rounded-full blur-3xl animate-pulse" />
        <div className="absolute bottom-1/4 right-1/4 w-72 h-72 bg-primary/10 rounded-full blur-3xl animate-pulse" />
      </div>

      <div className="relative z-10 flex flex-col items-center justify-center">
        {/* Dönen spinner */}
        <div className="h-16 w-16 animate-spin rounded-full border-4 border-primary/20 border-t-primary" />

        <p className="mt-8 font-serif text-3xl font-bold text-primary">
          Ion Topos
        </p>
        <p className="mt-3 text-sm text-muted">Harita yükleniyor...</p>

        {/* Zıplayan noktalar */}
        <div className="mt-6 flex gap-2">
          <div className="h-2 w-2 bg-primary rounded-full animate-bounce" style={{ animationDelay: "0ms" }} />
          <div className="h-2 w-2 bg-primary/70 rounded-full animate-bounce" style={{ animationDelay: "150ms" }} />
          <div className="h-2 w-2 bg-primary/50 rounded-full animate-bounce" style={{ animationDelay: "300ms" }} />
        </div>
      </div>
    </div>
  );
};
```

---

### 10.23 `components/StoreInitializer.tsx`

```typescript
"use client";

import { useEffect, useRef } from "react";
import { createClient } from "@supabase/supabase-js";
import { useLocationStore } from "@/lib/stores/locationStore";
import { toHistoricalLocation, type LocationRow } from "@/lib/supabase/types";
import type { HistoricalLocation } from "@/types/location";

interface StoreInitializerProps {
  initialLocations: HistoricalLocation[];
}

export const StoreInitializer = ({
  initialLocations,
}: StoreInitializerProps) => {
  const initialized = useRef(false);
  const setLocations = useLocationStore((s) => s.setLocations);

  useEffect(() => {
    if (!initialized.current) {
      setLocations(initialLocations);
      initialized.current = true;
    }

    if (!process.env.NEXT_PUBLIC_SUPABASE_URL) return;

    const supabase = createClient(
      process.env.NEXT_PUBLIC_SUPABASE_URL,
      process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    );

    const channel = supabase
      .channel("locations-realtime")
      .on(
        "postgres_changes",
        { event: "*", schema: "public", table: "locations" },
        async () => {
          const { data } = await supabase
            .from("locations")
            .select("*")
            .order("name");

          if (data)
            setLocations((data as LocationRow[]).map(toHistoricalLocation));
        },
      )
      .subscribe();

    return () => {
      supabase.removeChannel(channel);
    };
  }, []);

  return null;
};
```

---

### 10.24 `components/pdf/PdfViewer.tsx`

```typescript
"use client";

import { useState, useRef, useEffect } from "react";
import { Document, Page, pdfjs } from "react-pdf";
import "react-pdf/dist/Page/AnnotationLayer.css";
import "react-pdf/dist/Page/TextLayer.css";
import { cn } from "@/lib/utils";

pdfjs.GlobalWorkerOptions.workerSrc = "/pdf.worker.min.mjs";

interface PdfViewerProps {
  src: string;
}

export const PdfViewer = ({ src }: PdfViewerProps) => {
  const [numPages, setNumPages] = useState(0);
  const [pageNumber, setPageNumber] = useState(1);
  const [containerWidth, setContainerWidth] = useState(0);
  const containerRef = useRef<HTMLDivElement>(null);

  // ResizeObserver ile duyarlı genişlik
  useEffect(() => {
    const container = containerRef.current;
    if (!container) return;
    const observer = new ResizeObserver((entries) => {
      const entry = entries[0];
      if (entry) setContainerWidth(entry.contentRect.width);
    });
    observer.observe(container);
    return () => observer.disconnect();
  }, []);

  return (
    <div className="flex flex-col items-center gap-6 py-8 px-4">
      {/* Sayfa navigasyon çubuğu */}
      <div className="flex items-center gap-4 sticky top-4 z-10 bg-surface/90 rounded-xl px-6 py-3 shadow-lg">
        <button
          onClick={() => setPageNumber((p) => Math.max(1, p - 1))}
          disabled={pageNumber <= 1}
          aria-label="Önceki sayfa"
          className="flex h-9 w-9 items-center justify-center rounded-lg bg-primary text-white disabled:opacity-40"
        >
          ‹
        </button>
        <span className="text-sm font-medium">{pageNumber} / {numPages || "—"}</span>
        <button
          onClick={() => setPageNumber((p) => Math.min(numPages, p + 1))}
          disabled={pageNumber >= numPages}
          aria-label="Sonraki sayfa"
          className="flex h-9 w-9 items-center justify-center rounded-lg bg-primary text-white disabled:opacity-40"
        >
          ›
        </button>
      </div>

      {/* PDF render */}
      <div ref={containerRef} className="w-full max-w-4xl">
        <Document
          file={src}
          onLoadSuccess={({ numPages }) => setNumPages(numPages)}
        >
          <Page
            pageNumber={pageNumber}
            width={containerWidth || undefined}
            className="shadow-xl rounded-lg overflow-hidden"
            renderAnnotationLayer
            renderTextLayer
          />
        </Document>
      </div>
    </div>
  );
};
```

---

### 10.25 `hooks/useGeolocation.ts`

```typescript
"use client";

import { useState, useEffect } from "react";
import { GEOLOCATION_MAX_AGE, GEOLOCATION_TIMEOUT } from "@/lib/constants";

interface GeolocationState {
  latitude: number | null;
  longitude: number | null;
  error: string | null;
  loading: boolean;
}

const getInitialState = (): GeolocationState => ({
  latitude: null,
  longitude: null,
  error:
    typeof navigator !== "undefined" && !navigator.geolocation
      ? "Geolocation not supported"
      : null,
  loading: typeof navigator !== "undefined" && !!navigator.geolocation,
});

export const useGeolocation = (): GeolocationState => {
  const [state, setState] = useState<GeolocationState>(getInitialState);

  useEffect(() => {
    if (!navigator.geolocation) return;

    const handleSuccess = (position: GeolocationPosition) => {
      setState({
        latitude: position.coords.latitude,
        longitude: position.coords.longitude,
        error: null,
        loading: false,
      });
    };

    const handleError = (error: GeolocationPositionError) => {
      setState((prev) => ({ ...prev, error: error.message, loading: false }));
    };

    navigator.geolocation.getCurrentPosition(handleSuccess, handleError, {
      enableHighAccuracy: false,
      timeout: GEOLOCATION_TIMEOUT,
      maximumAge: GEOLOCATION_MAX_AGE,
    });
  }, []);

  return state;
};
```

---

### 10.26 `hooks/useTextToSpeech.ts`

```typescript
"use client";

import {
  useState,
  useCallback,
  useEffect,
  useRef,
  useSyncExternalStore,
} from "react";
import { TTS_LANG, TTS_RATE } from "@/lib/constants";

interface TextToSpeechState {
  isPlaying: boolean;
  isPaused: boolean;
}

interface TextToSpeechReturn extends TextToSpeechState {
  isSupported: boolean;
  speak: (text: string) => void;
  pause: () => void;
  resume: () => void;
  stop: () => void;
}

const getIsSupported = (): boolean =>
  typeof window !== "undefined" && "speechSynthesis" in window;

const subscribe = () => () => {};

export const useTextToSpeech = (): TextToSpeechReturn => {
  const isSupported = useSyncExternalStore(
    subscribe,
    getIsSupported,
    () => false,
  );
  const [state, setState] = useState<TextToSpeechState>({
    isPlaying: false,
    isPaused: false,
  });
  const utteranceRef = useRef<SpeechSynthesisUtterance | null>(null);

  // Unmount'ta bellek temizleme
  useEffect(() => {
    return () => {
      window.speechSynthesis?.cancel();
    };
  }, []);

  const speak = useCallback((text: string) => {
    if (!window.speechSynthesis) return;
    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(text);
    utterance.lang = TTS_LANG; // "tr-TR"
    utterance.rate = TTS_RATE; // 0.9
    utterance.onstart = () => setState({ isPlaying: true, isPaused: false });
    utterance.onend = () => setState({ isPlaying: false, isPaused: false });
    utterance.onerror = () => setState({ isPlaying: false, isPaused: false });
    utteranceRef.current = utterance;
    window.speechSynthesis.speak(utterance);
  }, []);

  const pause = useCallback(() => {
    window.speechSynthesis?.pause();
    setState({ isPlaying: false, isPaused: true });
  }, []);

  const resume = useCallback(() => {
    window.speechSynthesis?.resume();
    setState({ isPlaying: true, isPaused: false });
  }, []);

  const stop = useCallback(() => {
    window.speechSynthesis?.cancel();
    setState({ isPlaying: false, isPaused: false });
  }, []);

  return { ...state, isSupported, speak, pause, resume, stop };
};
```

---

## 11. Stil & Tema

### 11.1 CSS Değişkenleri (Renk Paleti)

`app/globals.css` içinde tanımlanan özel CSS değişkenleri:

```css
:root {
  --background: #faf8f5; /* Krem beyaz arka plan */
  --foreground: #2c1810; /* Koyu kahverengi metin */
  --primary: #8b4513; /* Eyer kahvesi — ana renk */
  --primary-light: #d2691e; /* Çikolata kahvesi — hover rengi */
  --secondary: #1e90ff; /* Dodger mavisi — konum & butonlar */
  --accent: #ffd700; /* Altın sarısı — aktif gösterge */
  --surface: #ffffff; /* Saf beyaz — panel yüzeyleri */
  --muted: #6b5a4e; /* Sönük kahve — ikincil metin */
}
```

### 11.2 Tailwind v4 Tema Entegrasyonu

```css
@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-primary-light: var(--primary-light);
  --color-secondary: var(--secondary);
  --color-accent: var(--accent);
  --color-surface: var(--surface);
  --color-muted: var(--muted);
  --font-sans: var(--font-geist-sans);
  --font-serif: var(--font-noto-serif);
}
```

CSS değişkenleri Tailwind renk sistemiyle entegre edilmiştir. `bg-primary`, `text-muted` gibi utility sınıfları bu değişkenleri kullanır.

### 11.3 Leaflet Özelleştirmeleri

```css
/* Zoom butonu stillemesi */
.leaflet-control-zoom a {
  background: var(--surface) !important;
  color: var(--foreground) !important;
  width: 36px !important;
  height: 36px !important;
}

/* İşaretçi hover animasyonu */
.custom-marker {
  transition: transform 0.2s ease;
}
.custom-marker:hover {
  transform: scale(1.2);
}
.custom-marker.active {
  filter: drop-shadow(0 0 8px var(--primary-light));
  transform: scale(1.3);
}
```

### 11.4 Kullanıcı Konum Animasyonu

```css
/* Nabız halka animasyonu */
@keyframes pulse-ring {
  0% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 0.4;
  }
  100% {
    transform: translate(-50%, -50%) scale(2.5);
    opacity: 0;
  }
}

.user-location-pulse {
  animation: pulse-ring 2s ease-out infinite;
}

/* Erişilebilirlik: Hareket azaltma tercihi */
@media (prefers-reduced-motion: reduce) {
  .custom-marker {
    transition: none;
  }
  .user-location-pulse {
    animation: none;
  }
}
```

### 11.5 Swiper Özelleştirmeleri

```css
.swiper-pagination-bullet {
  background: white !important;
  opacity: 0.6 !important;
}
.swiper-pagination-bullet-active {
  opacity: 1 !important;
  background: var(--accent) !important; /* Altın rengi aktif nokta */
}
```

---

## 12. Geliştirme Komutları

```bash
# Bağımlılıkları yükle
pnpm install

# Geliştirme sunucusunu başlat
pnpm run dev       # http://localhost:3000

# Üretim derlemesi
pnpm run build

# Üretim sunucusunu başlat
pnpm run start

# ESLint denetimi
pnpm run lint
```

---

## 13. Ortam Değişkenleri

Projenin çalışması için `.env.local` dosyasında tanımlanması gereken değişkenler:

```
NEXT_PUBLIC_SUPABASE_URL=https://[proje-id].supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=[anonim-anahtar]
```

Bu değişkenler hem sunucu hem de tarayıcı tarafında kullanılmaktadır. `NEXT_PUBLIC_` öneki sayesinde tarayıcıya güvenli şekilde aktarılır.
