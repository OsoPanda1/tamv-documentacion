# 🗺️ TAMV Documentación

> **Kernel RDM Digital** · Sistema Operativo Territorial Soberano  
> Nodo Cero: Real del Monte, Hidalgo

[![Stack](https://img.shields.io/badge/Stack-React%2FTypeScript-blue?style=flat-square&logo=react)](https://react.dev)
[![TanStack Router](https://img.shields.io/badge/Router-TanStack-purple?style=flat-square)](https://tanstack.com/router)
[![Supabase](https://img.shields.io/badge/Database-Supabase-green?style=flat-square&logo=supabase)](https://supabase.com)
[![Motion](https://img.shields.io/badge/Motion-Framer-pink?style=flat-square&logo=framer)](https://www.framer.com/motion)
[![License](https://img.shields.io/badge/License-TAMV%20Sovereign-red?style=flat-square)](#)

---

## 📑 Tabla de Contenidos

- [🎯 Visión General](#-visión-general)
- [🏗️ Arquitectura](#-arquitectura)
- [🎵 Sistema Musical](#-sistema-musical--rdm-radio)
- [🎮 Motor de Juegos](#-motor-de-juegos-territoriales)
- [📊 Telemetría](#-telemetría--infraestructura)
- [🎛️ Control Center](#-control-center)
- [⚙️ Stack Técnico](#-stack-técnico)
- [📦 Instalación](#-instalación)

---

## 🎯 Visión General

**TAMV Documentación** consolida los módulos clave del ecosistema **RDM Digital**, una plataforma inmersiva que integra:

| Componente | Descripción |
|---|---|
| 🧭 **Experience Hub** | Experiencia turística territorial interactiva |
| 🎵 **RDM Radio** | Sistema musical con streaming y donaciones |
| 🗺️ **Territory Kernel** | Núcleo de datos geoespacial y narrativos |
| 🎮 **Game Engine** | Motor de juegos territoriales inmersivos |
| 📡 **Telemetría** | Monitoreo de infraestructura y red mesh |
| 🎛️ **Control Center** | Panel de mando del Nodo Cero |

---

## 🏗️ Arquitectura

### Rutas y Navegación (TanStack Router)

Estructura de rutas basada en el sistema de archivos:

```
/                          → Home
├── /atlas                 → Mapa interactivo
├── /rutas                 → Rutas turísticas
├── /minas                 → Patrimonio minero
├── /pastes                → Gastronomía territorial
├── /calles                → Geografía urbana
├── /leyendas              → Narrativas y folklore
├── /eventos               → Calendario territorial
├── /juegos                → Motor de juegos
├── /cementerio            → Memoria histórica
├── /manifiesto            → Principios TAMV
├── /music                 → RDM Radio (playlist)
└── /music/$slug           → Detalle de canción
```

**Implementación:**

```typescript
// src/routes/routeTree.gen.ts
import { Route as MusicRouteImport } from "./routes/music";
import { Route as MusicSlugRouteImport } from "./routes/music_.$slug";

const MusicRoute = MusicRouteImport.update({
  id: "/music",
  path: "/music",
  getParentRoute: () => rootRouteImport,
});

const MusicSlugRoute = MusicSlugRouteImport.update({
  id: "/music/$slug",
  path: "/music/$slug",
  getParentRoute: () => rootRouteImport,
});

const rootRouteChildren = {
  // ... otras rutas ...
  MusicRoute,
  MusicSlugRoute,
};

export const routeTree = rootRouteImport
  ._addFileChildren(rootRouteChildren)
  ._addFileTypes<FileRouteTypes>();
```

---

## 🌍 Núcleo Territorial Unificado

### 📍 Definiciones Base

**territoryKernel** define la estructura geoespacial y narrativa del territorio:

```typescript
// src/data/territoryKernel.ts

export type POICategory = 
  | "historico" | "mineria" | "geologico" 
  | "plaza" | "mercado" | "templo" | "escuela";

export type FederationLayer =
  | "subsuelo" | "memoria-comestible" 
  | "memoria-silenciosa" | "superficie"
  | "economia-local" | "metadatos" | "simulacion";

export interface TerritoryPOI {
  id: string;
  name: string;
  category: POICategory;
  lat: number;
  lng: number;
  altitudeM: number;
  federationId: FederationId;
  riskLevel: "low" | "medium" | "high" | "critical";
  relevance: "core-node" | "federated-node" | "support-node";
}
```

### 🔗 Entidades Narrativas

Minas, pastes, calles, leyendas, rutas y eventos conforman un **grafo territorial**:

```typescript
export type TerritorialEntityKind =
  | "chapter" | "mine" | "paste" | "street"
  | "legend" | "route" | "event";

export type TerritorialLink = {
  targetId: TerritorialNodeId;
  kind: "influences" | "references" | "located-in"
     | "appears-in-route" | "appears-in-legend" | "economic-link";
};

export const territorialGraph = {
  chapters, mines, pastes, streets, legends, routes, events,
  pois: RDM_TERRITORY_POIS,
};
```

### 📐 Utilidades Geoespaciales

```typescript
// Cálculo de distancias con fórmula de Haversine
export function haversineKm(a: LatLng, b: LatLng): number {
  const R = 6371; // km
  const toRad = (deg: number) => (deg * Math.PI) / 180;
  const dLat = toRad(b.lat - a.lat);
  const dLng = toRad(b.lng - a.lng);
  const lat1 = toRad(a.lat);
  const lat2 = toRad(b.lat);
  const h = Math.sin(dLat / 2) ** 2 +
            Math.cos(lat1) * Math.cos(lat2) * Math.sin(dLng / 2) ** 2;
  const c = 2 * Math.asin(Math.sqrt(h));
  return R * c;
}

// Obtener POIs cercanos
export function nearestPOIs(origin: LatLng, limit = 5) {
  return RDM_TERRITORY_POIS
    .map(p => ({
      ...p,
      distanceKm: haversineKm(origin, { lat: p.lat, lng: p.lng }),
    }))
    .sort((a, b) => a.distanceKm - b.distanceKm)
    .slice(0, limit);
}
```

---

## 🎵 Sistema Musical · RDM Radio

### 📻 Playlist Declarativa

```json
// src/data/playlist.json
[
  {
    "id": 1,
    "slug": "real-del-monte-mi-tesoro",
    "title": "Real del Monte Mi Tesoro",
    "artist": "TAMV ONLINE Records",
    "cover": "/music/covers/tesoro.jpg",
    "audio": "/music/tesoro.mp3",
    "donationUrl": "https://donate.stripe.com/...",
    "mood": ["romantica", "territorial"],
    "territory": ["plaza-principal", "callejon-del-dicho"],
    "durationSeconds": 252
  }
]
```

### 🎛️ Hook de Reproducción Central

```typescript
// src/hooks/useMusicPlayer.ts
export function useMusicPlayer({ autoplay = false } = {}) {
  const [tracks] = useState<Track[]>(playlistData);
  const [currentIndex, setCurrentIndex] = useState(0);
  const [isPlaying, setIsPlaying] = useState(false);
  const [progress, setProgress] = useState(0);
  const [volume, setVolume] = useState(0.8);

  const audioRef = useRef<HTMLAudioElement | null>(null);

  // Control de reproducción
  const play = useCallback(async () => {
    ensureAudio();
    await audioRef.current?.play();
    setIsPlaying(true);
  }, []);

  const pause = useCallback(() => {
    audioRef.current?.pause();
    setIsPlaying(false);
  }, []);

  const togglePlay = useCallback(() => {
    if (isPlaying) pause();
    else play();
  }, [isPlaying, pause, play]);

  return {
    tracks, currentTrack, isPlaying, progress, volume,
    play, pause, togglePlay, seek, setVolume, next, previous,
  };
}
```

### 🎙️ Hero Player

Componente integrado al Hero principal con controles avanzados:

```tsx
// src/components/music/RDMHeroPlayer.tsx
export function RDMHeroPlayer({ autoplay = false }) {
  const { currentTrack, isPlaying, progress, volume, togglePlay, seek, setVolume }
    = useMusicPlayer({ autoplay });

  return (
    <motion.div
      className="rounded-2xl border border-border/70 bg-card/80 backdrop-blur-xl"
      initial={{ opacity: 0, y: 12 }}
      animate={{ opacity: 1, y: 0 }}
    >
      {/* Cover + Metadata */}
      <div className="flex items-center gap-4 border-b border-border/60 px-4 py-3">
        <img src={currentTrack.cover} alt={currentTrack.title} />
        <div className="min-w-0 flex-1">
          <p className="text-gold text-[10px] uppercase">Ahora sonando</p>
          <p className="font-display text-sm">{currentTrack.title}</p>
          <p className="text-muted-foreground text-[11px]">{currentTrack.artist}</p>
        </div>
        <button onClick={togglePlay}>
          {isPlaying ? <Pause /> : <Play />}
        </button>
      </div>

      {/* Progress Bar */}
      <div className="px-4 pt-3 pb-2">
        <div className="h-1.5 w-full bg-gradient-to-r cursor-pointer" onClick={handleSeek}>
          <div style={{ width: `${progress * 100}%` }} />
        </div>
      </div>

      {/* Controls */}
      <div className="flex justify-between px-4 py-2.5">
        <div className="flex gap-2">
          <button><Heart /> Apoyar</button>
          <button><ListMusic /> Playlist</button>
          <button><Download /> Descargar</button>
        </div>
        <div className="flex items-center gap-2">
          <button onClick={() => setVolume(isMuted ? 0.8 : 0)}>
            {isMuted ? <VolumeX /> : <Volume2 />}
          </button>
        </div>
      </div>
    </motion.div>
  );
}
```

### 💾 Servicio Supabase

```typescript
// src/services/musicService.ts

export async function registerPlay({ track_id, played_at }) {
  const { data, error } = await supabase
    .from("music_plays")
    .insert({ track_id, played_at: played_at ?? new Date().toISOString() })
    .select()
    .single();
  return data;
}

export async function registerDonation({
  track_id, amount, currency = "MXN", provider, provider_session_id,
}) {
  const { data, error } = await supabase
    .from("music_donations")
    .insert({ track_id, amount, currency, provider, provider_session_id })
    .select()
    .single();
  return data;
}
```

### 🗄️ Esquema Supabase

```sql
-- Tracks
CREATE TABLE IF NOT EXISTS public.music_tracks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug TEXT UNIQUE NOT NULL,
  title TEXT NOT NULL,
  artist TEXT NOT NULL,
  cover_url TEXT,
  audio_url TEXT NOT NULL,
  duration INTEGER,
  moods TEXT[] DEFAULT '{}'::TEXT[],
  territories TEXT[] DEFAULT '{}'::TEXT[],
  created_at TIMESTAMPTZ DEFAULT timezone('utc'::TEXT, now())
);

-- Reproducciones
CREATE TABLE IF NOT EXISTS public.music_plays (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  track_id UUID NOT NULL REFERENCES public.music_tracks(id) ON DELETE CASCADE,
  played_at TIMESTAMPTZ DEFAULT timezone('utc'::TEXT, now())
);

-- Donaciones
CREATE TABLE IF NOT EXISTS public.music_donations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  track_id UUID NOT NULL REFERENCES public.music_tracks(id) ON DELETE CASCADE,
  amount NUMERIC(12,2) NOT NULL,
  currency TEXT DEFAULT 'MXN',
  provider TEXT,
  provider_session_id TEXT,
  created_at TIMESTAMPTZ DEFAULT timezone('utc'::TEXT, now())
);

CREATE INDEX idx_music_plays_track_id ON public.music_plays(track_id);
CREATE INDEX idx_music_donations_track_id ON public.music_donations(track_id);
```

---

## 🎮 Motor de Juegos Territoriales

### 📋 Juegos Disponibles

| Juego | Descripción | Mecánica |
|---|---|---|
| 🧠 **Memoria** | Parejas de símbolos territoriales | Volteado y matching |
| 🧩 **Trivia** | Preguntas sobre territorio y cultura | Opción múltiple con timer |
| 🗺️ **Ruta** | Recorrido interactivo del Paste | SVG path interactivo |

### Componente Principal

```typescript
// src/components/games/EngineCore.tsx

export type GameId = "memoria" | "trivia" | "ruta";

const MEMO_SYMBOLS = ["⛰️", "⛏️", "🥟", "☕", "🕯️", "✝️", "🌫️", "🪙"];

type MemoCard = {
  sym: string;
  flipped: boolean;
  matched: boolean;
};

// Integración con Supabase para trivia dinámicas
// Fallback a datos territoriales estáticos
// Sistema de scoring y timing
```

---

## 📊 Telemetría · Infraestructura

### 📡 Monitoreo en Tiempo Real

```typescript
// src/components/telemetry/Telemetry.tsx

type TelemetrySnapshot = {
  requestsPerMin: number;
  avgLatencyMs: number;
  cpuUsagePct: number;
  memoryUsagePct: number;
  meshOnline: number;
  meshTotal: number;
  bandwidthMb: number;
  logs: string[];
  lastUpdate: string;
};
```

### 🎨 Visualización

- **Requests/min**: Carga de API
- **Latencia**: Tiempo de respuesta promedio
- **CPU**: Uso de procesador
- **Memoria**: Uso de RAM
- **Red Mesh**: Estado de nodos soberanos (12 máximo)
- **Logs en vivo**: Stream de eventos del kernel

### 🚨 Umbrales de Alerta

```typescript
function severityColorForCpu(cpu: number) {
  if (cpu >= 90) return "text-red-500";        // Crítico
  if (cpu >= 75) return "text-amber-400";      // Advertencia
  if (cpu >= 50) return "text-gold";           // Moderado
  return "text-success";                       // Normal
}

function severityColorForLatency(latency: number) {
  if (latency >= 150) return "text-red-500";   // Crítico
  if (latency >= 110) return "text-amber-400"; // Advertencia
  if (latency >= 80) return "text-gold";       // Moderado
  return "text-success";                       // Normal
}
```

---

## 🎛️ Control Center

### Panel de Mando del Nodo Cero

Centro operativo que integra:

| Métrica | Rango |
|---|---|
| 👥 Usuarios Activos | 80-200 |
| ⚡ Latencia | 60-150ms |
| 📍 Lugares Indexados | 142 |
| ⏱️ Uptime | 99.7% |
| 🤖 Intents IA | 500-1200 |

### 7 Federaciones TAMV

```
🛡️ IDENTITY_CORE          → Online
💾 LEDGER_2DBD            → Online
🖥️ COMPUTE_EDGE           → Online
🌐 ALAMEXA_NEXUS          → Standby
🧠 UTAMV_NEURAL           → Online
📡 MEDIA_BROADCAST        → Online
🔮 RDM_TWIN_4D            → Online
```

### 🌡️ Subsistemas

**Clima en Tiempo Real**
- Temperatura: 14°C
- Condiciones: Bruma
- Humedad: 78%
- Altitud: 2,700m

**Red Mesh Soberana**
- Nodos online: 10/12
- Alcance: 7.5km
- Bandwidth: Real-time

**Infraestructura**
- CPU: 15-45%
- RAM: 30-65%
- Req/min: 80-200

**TAMV-Consensus**
- Integridad Global: 0.94
- Estado: SOVEREIGN_LOCKED
- Estatuto de Dignidad: ✓

---

## ⚙️ Stack Técnico

```yaml
Frontend:
  - React 18+
  - TypeScript 5+
  - TanStack Router (routing)
  - Framer Motion (animaciones)
  - Tailwind CSS (estilos)
  - Lucide React (iconos)

Backend:
  - Supabase (PostgreSQL + Auth)
  - REST API
  - Real-time subscriptions

Audio/Media:
  - Web Audio API
  - Native Audio element
  - Streaming HTTP

Geolocalización:
  - Haversine distance
  - Lat/Lng coordinates
  - Proximity queries

DevOps:
  - Node.js runtime
  - SSR-ready (TanStack Start)
  - Mesh networking
  - Prometheus monitoring
```

---

## 📦 Instalación

### Requisitos

- Node.js 18+
- npm o yarn
- Variables de entorno Supabase

### Setup

```bash
# 1. Clonar repositorio
git clone https://github.com/OsoPanda1/tamv-documentacion.git
cd tamv-documentacion

# 2. Instalar dependencias
npm install

# 3. Configurar .env
cp .env.example .env.local

# Variables requeridas:
# VITE_SUPABASE_URL=https://your-project.supabase.co
# VITE_SUPABASE_ANON_KEY=your-anon-key

# 4. Iniciar servidor de desarrollo
npm run dev

# 5. Build para producción
npm run build

# 6. Deploy
npm run deploy
```

---

## 📖 Convenciones

### Tipos TypeScript

```typescript
// Types descriptivos con sufijos claros
export type POICategory = "historico" | "mineria" | ...;
export type RdmRiskLevel = "low" | "medium" | "high" | "critical";
export type TerritorialRelevance = "core-node" | "federated-node" | ...;

// Interfaces para estructuras complejas
export interface TerritoryPOI {
  id: string;
  name: string;
  // ...
}

// Tipos de unión para variantes
export type TerritorialEntityKind = "chapter" | "mine" | "paste" | ...;
```

### Estructura de Archivos

```
src/
├── data/              # Datos estáticos y kernels
│   ├── territoryKernel.ts
│   └── playlist.json
├── hooks/             # Hooks React reutilizables
│   ├── useMusicPlayer.ts
│   └── useGeolocation.ts
├── components/        # Componentes React
│   ├── music/
│   ├── games/
│   ├── telemetry/
│   └── control/
├── services/          # Servicios (API, BD)
│   └── musicService.ts
├── routes/            # TanStack Router routes
│   └── __root.tsx
└── types/             # Tipos globales
    └── database.types.ts
```

### Estilos

```tsx
// Tailwind CSS con variables de tema
const cardBase = "bg-card border border-border rounded-xl p-4 shadow-sm";

// Uso de colores semánticos
export const colors = {
  gold: "from-gold via-accent to-emerald-400",
  success: "text-success",
  warning: "text-amber-400",
  error: "text-red-500",
};
```

---

## 🚀 Roadmap

- [x] Núcleo territorial unificado
- [x] Sistema musical integrado
- [x] Motor de juegos
- [x] Telemetría en vivo
- [x] Control Center
- [ ] Realidad aumentada (AR)
- [ ] Mapeo 3D/4D inmersivo
- [ ] IA de especialización territorial
- [ ] Blockchain para identidad soberana
- [ ] Red mesh autónoma

---

## 📝 Licencia

**TAMV Soberano** © 2024  
Sistema Operativo Territorial Soberano  
Licencia: Estatuto de Dignidad Territorial

---

## 👥 Contribuidores

- **Equipo TAMV MD-X4** - Desarrollo principal
- **OsoPanda1** - Coordinación

---

## 📞 Contacto & Soporte

- 📧 Email: [contacto@tamv.digital](mailto:contacto@tamv.digital)
- 🐙 GitHub: [@OsoPanda1](https://github.com/OsoPanda1)
- 🌐 Web: [tamv.digital](https://tamv.digital)

---

<div align="center">

**¨Real del Monte, Hidalgo · Nodo Cero · República Digital¨**

*Soberanía Territorial Inmersiva*

</div>
