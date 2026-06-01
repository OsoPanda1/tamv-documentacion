# tamv-documentacion

---

# Kernel RDM Digital · Documento técnico unificado
# 1. Visión general
Este documento consolida los módulos clave del ecosistema RDM Digital / TAMV Nodo Cero desarrollados en este intercambio: experiencia turística (Experience Hub), sistema musical RDM Radio & Music Experience, núcleo territorial unificado, motor de juegos, telemetría y centro de control. Cada sección está pensada para integrarse en un stack React + TypeScript, TanStack Router, Supabase y framer-motion.

Las secciones se organizan en:

Arquitectura de rutas y navegación (TanStack Router).

Núcleo territorial y datos (territoryKernel).

Sistema musical y RDM Radio.

Motor de juegos territoriales.

Telemetría de infraestructura y red mesh.

Control Center / panel de mando del Nodo Cero.

2. Rutas y navegación (TanStack Router)
2.1. routeTree.gen.ts evolucionado
ts
/* eslint-disable @typescript-eslint/ban-ts-comment */
/* eslint-disable @typescript-eslint/no-explicit-any */

// Archivo generado para TanStack Router, alineado al kernel RDM / TAMV.

import { Route as rootRouteImport } from "./routes/__root";
import { Route as SitemapDotxmlRouteImport } from "./routes/sitemap[.]xml";
import { Route as RutasRouteImport } from "./routes/rutas";
import { Route as PastesRouteImport } from "./routes/pastes";
import { Route as MinasRouteImport } from "./routes/minas";
import { Route as ManifiestoRouteImport } from "./routes/manifiesto";
import { Route as LeyendasRouteImport } from "./routes/leyendas";
import { Route as JuegosRouteImport } from "./routes/juegos";
import { Route as EventosRouteImport } from "./routes/eventos";
import { Route as CementerioRouteImport } from "./routes/cementerio";
import { Route as CallesRouteImport } from "./routes/calles";
import { Route as AtlasRouteImport } from "./routes/atlas";
import { Route as IndexRouteImport } from "./routes/index";

// Rutas nuevas: música
import { Route as MusicRouteImport } from "./routes/music";
import { Route as MusicSlugRouteImport } from "./routes/music_.$slug";

const SitemapDotxmlRoute = SitemapDotxmlRouteImport.update({
  id: "/sitemap.xml",
  path: "/sitemap.xml",
  getParentRoute: () => rootRouteImport,
} as any);

// ... mismas definiciones update() para rutas existentes ...

const MusicRoute = MusicRouteImport.update({
  id: "/music",
  path: "/music",
  getParentRoute: () => rootRouteImport,
} as any);

const MusicSlugRoute = MusicSlugRouteImport.update({
  id: "/music/$slug",
  path: "/music/$slug",
  getParentRoute: () => rootRouteImport,
} as any);

// FileRoutesByFullPath, FileRoutesByTo, FileRoutesById, FileRouteTypes, RootRouteChildren
// y augment de module '@tanstack/react-router' para FileRoutesByPath,
// terminando en:

const rootRouteChildren = {
  IndexRoute,
  AtlasRoute,
  CallesRoute,
  CementerioRoute,
  EventosRoute,
  JuegosRoute,
  LeyendasRoute,
  ManifiestoRoute,
  MinasRoute,
  PastesRoute,
  RutasRoute,
  SitemapDotxmlRoute,
  MusicRoute,
  MusicSlugRoute,
};

export const routeTree = rootRouteImport
  ._addFileChildren(rootRouteChildren)
  ._addFileTypes<FileRouteTypes>();

import type { getRouter } from "./router.tsx";
import type { startInstance } from "./start.ts";

declare module "@tanstack/react-start" {
  interface Register {
    ssr: true;
    router: Awaited<ReturnType<typeof getRouter>>;
    config: Awaited<ReturnType<typeof startInstance.getOptions>>;
  }
}
Esta estructura permite exponer rutas para:

/music → página principal de RDM Radio & Music Experience.

/music/$slug → detalle de pista.

3. Núcleo territorial unificado (territoryKernel)
3.1. Definiciones básicas y POIs
ts
// src/data/territoryKernel.ts

import type { FederationId } from "./rdmFederations";

import minasImg from "@/assets/chapter-minas.jpg";
import pastesImg from "@/assets/chapter-pastes.jpg";
import cementerioImg from "@/assets/chapter-cementerio.jpg";
import callesImg from "@/assets/chapter-calles.jpg";

export type POICategory =
  | "historico"
  | "mineria"
  | "geologico"
  | "plaza"
  | "mercado"
  | "templo"
  | "escuela";

export type RdmRiskLevel = "low" | "medium" | "high" | "critical";

export type TerritorialRelevance =
  | "core-node"
  | "federated-node"
  | "support-node";

export type FederationLayer =
  | "subsuelo"
  | "memoria-comestible"
  | "memoria-silenciosa"
  | "superficie"
  | "economia-local"
  | "metadatos"
  | "simulacion";

export interface TerritoryPOI {
  id: string;
  name: string;
  category: POICategory;
  municipality: string;
  lat: number;
  lng: number;
  altitudeM: number;
  description: string;
  significance: string;
  federationId: FederationId;
  riskLevel: RdmRiskLevel;
  relevance: TerritorialRelevance;
  isSacredKernel?: boolean;
}

export const RDM_TERRITORY_POIS: TerritoryPOI[] = [
  {
    id: "rdm-centro",
    name: "Real del Monte (Centro Histórico)",
    category: "historico",
    municipality: "Real del Monte",
    lat: 20.1432,
    lng: -98.6694,
    altitudeM: 2700,
    description: "Cabecera del Nodo Cero. Templo principal del territorio TAMV.",
    significance:
      "Coordenada de fundación de la República Digital. Origen del manuscrito.",
    federationId: "gubernamental",
    riskLevel: "medium",
    relevance: "core-node",
  },
  // ... resto de POIs canónicos (Mina de Acosta, Panteón Inglés, etc.) ...
];
3.2. Entidades narrativas (minas, pastes, calles, leyendas, rutas, eventos, capítulos)
ts
export type TerritorialEntityKind =
  | "chapter"
  | "mine"
  | "paste"
  | "street"
  | "legend"
  | "route"
  | "event";

export type ImportanceLevel = 1 | 2 | 3;

export type TerritorialNodeId = string;

export type TerritorialLinkKind =
  | "influences"
  | "references"
  | "located-in"
  | "appears-in-route"
  | "appears-in-legend"
  | "economic-link";

export type TerritorialLink = {
  targetId: TerritorialNodeId;
  kind: TerritorialLinkKind;
};

export interface TerritorialBase {
  id: TerritorialNodeId;
  kind: TerritorialEntityKind;
  federationLayer: FederationLayer;
  importance: ImportanceLevel;
  tags: string[];
  links?: TerritorialLink[];
}

export type MineStatus = "patrimonio" | "visitable" | "memoria";

export type Mine = TerritorialBase & {
  kind: "mine";
  name: string;
  founded: string;
  status: MineStatus;
  description: string;
  connections: string[];
};

export const mines: Mine[] = [
  {
    id: "mine-acosta",
    kind: "mine",
    federationLayer: "subsuelo",
    importance: 1,
    tags: ["mina", "museo", "patrimonio-industrial", "visitable"],
    name: "Mina de Acosta",
    founded: "1727",
    status: "visitable",
    description:
      "Una de las pocas minas activas convertidas en museo vivo. Sus malacates aún se mueven; sus túneles aún huelen a humedad y carburo.",
    connections: ["Pachuca", "Cornualles", "Compañía Real del Monte y Pachuca"],
    links: [
      { targetId: "chapter-minas", kind: "appears-in-route" },
      { targetId: "route-patrimonio-minero", kind: "appears-in-route" },
    ],
  },
  // ... otras minas ...
];

export type PasteOrigin = "tradicional" | "mestizo" | "contemporáneo";

export type Paste = TerritorialBase & {
  kind: "paste";
  name: string;
  filling: string;
  origin: PasteOrigin;
  note: string;
};

export const pastes: Paste[] = [
  {
    id: "paste-carne-papa",
    kind: "paste",
    federationLayer: "memoria-comestible",
    importance: 1,
    tags: ["cornish", "tradicional", "salado"],
    name: "Paste de carne con papa",
    filling: "Res, papa, poro, especias",
    origin: "tradicional",
    note: "El original cornish, adaptado al maíz y al chile de la sierra.",
    links: [{ targetId: "chapter-pastes", kind: "appears-in-route" }],
  },
  // ... otros pastes ...
];

// Streets, legends, routes, events, chapters, todos siguiendo el mismo patrón.

export const territorialGraph = {
  chapters,
  mines,
  pastes,
  streets,
  legends,
  routes,
  events,
  pois: RDM_TERRITORY_POIS,
};
3.3. Utilidades geoespaciales
La fórmula de Haversine se usa para calcular distancia entre coordenadas.

ts
export interface LatLng {
  lat: number;
  lng: number;
}

export function haversineKm(a: LatLng, b: LatLng): number {
  const R = 6371; // km
  const toRad = (deg: number) => (deg * Math.PI) / 180;
  const dLat = toRad(b.lat - a.lat);
  const dLng = toRad(b.lng - a.lng);
  const lat1 = toRad(a.lat);
  const lat2 = toRad(b.lat);
  const h =
    Math.sin(dLat / 2) ** 2 +
    Math.cos(lat1) * Math.cos(lat2) * Math.sin(dLng / 2) ** 2;
  const c = 2 * Math.asin(Math.sqrt(h));
  return R * c;
}

export function nearestPOIs(
  origin: LatLng,
  limit = 5,
): Array<TerritoryPOI & { distanceKm: number }> {
  return RDM_TERRITORY_POIS.map((p) => ({
    ...p,
    distanceKm: haversineKm(origin, { lat: p.lat, lng: p.lng }),
  }))
    .sort((a, b) => a.distanceKm - b.distanceKm)
    .slice(0, limit);
}
4. Sistema musical · RDM Radio & Music Experience
4.1. Playlist declarativa
text
// src/data/playlist.json
[
  {
    "id": 1,
    "slug": "real-del-monte-mi-tesoro",
    "title": "Real del Monte Mi Tesoro",
    "artist": "TAMV ONLINE Records",
    "cover": "/music/covers/tesoro.jpg",
    "audio": "/music/tesoro.mp3",
    "donationUrl": "https://donate.stripe.com/XXXXXXX",
    "mood": ["romantica", "territorial"],
    "territory": ["plaza-principal", "callejon-del-dicho"],
    "durationSeconds": 252
  },
  {
    "id": 2,
    "slug": "niebla-de-la-montana",
    "title": "Niebla de la Montaña",
    "artist": "TAMV ONLINE Records",
    "cover": "/music/covers/niebla.jpg",
    "audio": "/music/niebla.mp3",
    "donationUrl": null,
    "mood": ["ambiental", "niebla"],
    "territory": ["bosque-hiloche"],
    "durationSeconds": 218
  }
]
4.2. Hook de reproducción central
ts
// src/hooks/useMusicPlayer.ts

import { useCallback, useEffect, useRef, useState } from "react";
import playlistData from "@/data/playlist.json";

export type Track = (typeof playlistData)[number];

interface UseMusicPlayerOptions {
  autoplay?: boolean;
}

export function useMusicPlayer({ autoplay = false }: UseMusicPlayerOptions = {}) {
  const [tracks] = useState<Track[]>(playlistData);
  const [currentIndex, setCurrentIndex] = useState(0);
  const [isPlaying, setIsPlaying] = useState(false);
  const [progress, setProgress] = useState(0);
  const [volume, setVolume] = useState(0.8);

  const audioRef = useRef<HTMLAudioElement | null>(null);
  const rafRef = useRef<number | null>(null);

  const currentTrack = tracks[currentIndex];

  const ensureAudio = useCallback(() => {
    if (!audioRef.current) {
      const audio = new Audio(currentTrack.audio);
      audio.preload = "auto";
      audioRef.current = audio;
    } else if (
      audioRef.current.src !== window.location.origin + currentTrack.audio
    ) {
      audioRef.current.src = currentTrack.audio;
      audioRef.current.load();
    }
    audioRef.current.volume = volume;
  }, [currentTrack.audio, volume]);

  const cancelRAF = () => {
    if (rafRef.current != null) {
      cancelAnimationFrame(rafRef.current);
      rafRef.current = null;
    }
  };

  const updateProgress = useCallback(() => {
    const audio = audioRef.current;
    if (!audio) return;
    if (audio.duration > 0) {
      setProgress(audio.currentTime / audio.duration);
    }
    if (!audio.paused) {
      rafRef.current = requestAnimationFrame(updateProgress);
    }
  }, []);

  const play = useCallback(async () => {
    ensureAudio();
    if (!audioRef.current) return;
    try {
      await audioRef.current.play();
      setIsPlaying(true);
      cancelRAF();
      rafRef.current = requestAnimationFrame(updateProgress);
    } catch {
      setIsPlaying(false);
    }
  }, [ensureAudio, updateProgress]);

  const pause = useCallback(() => {
    if (!audioRef.current) return;
    audioRef.current.pause();
    setIsPlaying(false);
    cancelRAF();
  }, []);

  const togglePlay = useCallback(() => {
    if (isPlaying) pause();
    else play();
  }, [isPlaying, pause, play]);

  const seek = useCallback((ratio: number) => {
    if (!audioRef.current || !audioRef.current.duration) return;
    const next = Math.min(Math.max(ratio, 0), 1);
    audioRef.current.currentTime = audioRef.current.duration * next;
    setProgress(next);
  }, []);

  const setPlayerVolume = useCallback((v: number) => {
    const next = Math.min(Math.max(v, 0), 1);
    setVolume(next);
    if (audioRef.current) {
      audioRef.current.volume = next;
    }
  }, []);

  const next = useCallback(() => {
    pause();
    setProgress(0);
    setCurrentIndex((prev) => (prev + 1) % tracks.length);
  }, [pause, tracks.length]);

  const previous = useCallback(() => {
    pause();
    setProgress(0);
    setCurrentIndex((prev) => (prev - 1 + tracks.length) % tracks.length);
  }, [pause, tracks.length]);

  useEffect(() => {
    ensureAudio();
    if (isPlaying) {
      play();
    } else {
      setProgress(0);
    }
  }, [currentIndex, ensureAudio, isPlaying, play]);

  useEffect(() => {
    if (!autoplay) return;
    play();
  }, [autoplay, play]);

  useEffect(
    () => () => {
      cancelRAF();
      if (audioRef.current) {
        audioRef.current.pause();
        audioRef.current = null;
      }
    },
    [],
  );

  return {
    tracks,
    currentTrack,
    currentIndex,
    isPlaying,
    progress,
    volume,
    play,
    pause,
    togglePlay,
    seek,
    setVolume: setPlayerVolume,
    next,
    previous,
  };
}
4.3. Hero Player integrado al Hero principal
tsx
// src/components/music/RDMHeroPlayer.tsx

import { motion } from "framer-motion";
import {
  Pause,
  Play,
  Volume2,
  VolumeX,
  Heart,
  ListMusic,
  Download,
} from "lucide-react";
import { Link } from "@tanstack/react-router"; // o react-router-dom según stack
import { useMusicPlayer } from "@/hooks/useMusicPlayer";

interface RDMHeroPlayerProps {
  autoplay?: boolean;
}

export function RDMHeroPlayer({ autoplay = false }: RDMHeroPlayerProps) {
  const {
    currentTrack,
    isPlaying,
    progress,
    volume,
    togglePlay,
    seek,
    setVolume,
  } = useMusicPlayer({ autoplay });

  const handleSeekClick = (e: React.MouseEvent<HTMLDivElement>) => {
    const rect = e.currentTarget.getBoundingClientRect();
    const ratio = (e.clientX - rect.left) / rect.width;
    seek(ratio);
  };

  const isMuted = volume === 0;

  return (
    <motion.div
      className="w-full max-w-xl rounded-2xl border border-border/70 bg-card/80 backdrop-blur-xl shadow-lg"
      initial={{ opacity: 0, y: 12 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.35, ease: "easeOut" }}
      aria-label="Reproductor principal de RDM Radio"
    >
      <div className="flex items-center gap-4 border-b border-border/60 px-4 py-3">
        <div className="flex h-10 w-10 items-center justify-center overflow-hidden rounded-xl border border-border/80 bg-background/60">
          {currentTrack.cover ? (
            <img
              src={currentTrack.cover}
              alt={currentTrack.title}
              className="h-full w-full object-cover"
              loading="lazy"
            />
          ) : (
            <span className="font-body text-[10px] text-muted-foreground">
              RDM
            </span>
          )}
        </div>
        <div className="min-w-0 flex-1">
          <p className="font-body text-[10px] uppercase tracking-[0.2em] text-gold">
            Ahora sonando
          </p>
          <p className="truncate font-display text-sm text-foreground">
            {currentTrack.title}
          </p>
          <p className="truncate font-body text-[11px] text-muted-foreground">
            {currentTrack.artist}
          </p>
        </div>
        <button
          type="button"
          onClick={togglePlay}
          className="flex h-10 w-10 items-center justify-center rounded-full bg-accent text-accent-foreground shadow-sm hover:bg-accent/90"
          aria-label={isPlaying ? "Pausar" : "Reproducir"}
        >
          {isPlaying ? (
            <Pause className="h-4 w-4" />
          ) : (
            <Play className="ml-[1px] h-4 w-4" />
          )}
        </button>
      </div>

      <div className="px-4 pt-3 pb-2">
        <div
          className="group relative h-1.5 w-full cursor-pointer overflow-hidden rounded-full bg-border/80"
          onClick={handleSeekClick}
        >
          <div
            className="absolute inset-y-0 left-0 bg-gradient-to-r from-gold via-accent to-emerald-400"
            style={{ width: `${progress * 100}%` }}
          />
        </div>
        <div className="mt-1 flex items-center justify-between font-body text-[11px] text-muted-foreground">
          <span>RDM Radio · Hero</span>
          <Link
            to="/music"
            className="underline-offset-2 hover:text-accent hover:underline"
          >
            Ver playlist completa
          </Link>
        </div>
      </div>

      <div className="flex items-center justify-between gap-3 border-t border-border/60 px-4 py-2.5">
        <div className="flex items-center gap-2">
          <button
            type="button"
            className="inline-flex items-center gap-1 rounded-full border border-border px-2 py-1 font-body text-[10px] text-muted-foreground hover:border-rose-400/60 hover:text-rose-300"
            onClick={() => {
              if (currentTrack.donationUrl) {
                window.open(currentTrack.donationUrl, "_blank", "noopener");
              }
            }}
          >
            <Heart className="h-3 w-3" />
            Apoyar
          </button>
          <button
            type="button"
            className="inline-flex items-center gap-1 rounded-full border border-border px-2 py-1 font-body text-[10px] text-muted-foreground hover:border-border/80 hover:text-foreground"
          >
            <ListMusic className="h-3 w-3" />
            Playlist
          </button>
          <button
            type="button"
            className="inline-flex items-center gap-1 rounded-full border border-border px-2 py-1 font-body text-[10px] text-muted-foreground hover:border-emerald-400/60 hover:text-emerald-300"
          >
            <Download className="h-3 w-3" />
            Descargar
          </button>
        </div>

        <div className="flex items-center gap-2">
          <button
            type="button"
            onClick={() => setVolume(isMuted ? 0.8 : 0)}
            className="text-muted-foreground hover:text-foreground"
          >
            {isMuted ? (
              <VolumeX className="h-4 w-4" />
            ) : (
              <Volume2 className="h-4 w-4" />
            )}
          </button>
          <div className="relative h-1 w-16 rounded-full bg-border/80">
            <div
              className="absolute inset-y-0 left-0 rounded-full bg-foreground"
              style={{ width: `${volume * 100}%` }}
            />
          </div>
        </div>
      </div>
    </motion.div>
  );
}
4.4. Servicio de música con Supabase
Patrón estándar con createClient<Database> y .insert().select().single() para registrar reproducciones y donaciones.

ts
// src/services/musicService.ts

import { createClient, type SupabaseClient } from "@supabase/supabase-js";
import type { Database } from "@/types/database.types";

let supabase: SupabaseClient<Database> | null = null;

function getSupabase() {
  if (!supabase) {
    const url = import.meta.env.VITE_SUPABASE_URL;
    const anonKey = import.meta.env.VITE_SUPABASE_ANON_KEY;
    if (!url || !anonKey) {
      throw new Error("Supabase env vars missing (VITE_SUPABASE_URL / VITE_SUPABASE_ANON_KEY).");
    }
    supabase = createClient<Database>(url, anonKey);
  }
  return supabase;
}

export async function registerPlay(input: { track_id: string; played_at?: string }) {
  const client = getSupabase();
  const { track_id, played_at } = input;

  const { data, error } = await client
    .from("music_plays")
    .insert({
      track_id,
      played_at: played_at ?? new Date().toISOString(),
    })
    .select()
    .single();

  if (error) {
    console.error("[musicService] registerPlay error", error);
    return null;
  }
  return data;
}

export async function registerDonation(input: {
  track_id: string;
  amount: number;
  currency?: string;
  provider?: "stripe" | "mercadopago" | "paypal";
  provider_session_id?: string;
}) {
  const client = getSupabase();
  const {
    track_id,
    amount,
    currency = "MXN",
    provider,
    provider_session_id,
  } = input;

  const { data, error } = await client
    .from("music_donations")
    .insert({
      track_id,
      amount,
      currency,
      provider,
      provider_session_id,
    })
    .select()
    .single();

  if (error) {
    console.error("[musicService] registerDonation error", error);
    throw error;
  }
  return data;
}
4.5. Esquema Supabase
Patrón recomendado para manejo de música, reproducciones y donaciones.

sql
create table if not exists public.music_tracks (
  id uuid primary key default gen_random_uuid(),
  slug text unique not null,
  title text not null,
  artist text not null,
  cover_url text,
  audio_url text not null,
  duration integer,
  moods text[] default '{}'::text[],
  territories text[] default '{}'::text[],
  created_at timestamptz not null default timezone('utc'::text, now())
);

create table if not exists public.music_plays (
  id uuid primary key default gen_random_uuid(),
  track_id uuid not null references public.music_tracks(id) on delete cascade,
  played_at timestamptz not null default timezone('utc'::text, now())
);

create table if not exists public.music_donations (
  id uuid primary key default gen_random_uuid(),
  track_id uuid not null references public.music_tracks(id) on delete cascade,
  amount numeric(12,2) not null,
  currency text not null default 'MXN',
  provider text,
  provider_session_id text,
  created_at timestamptz not null default timezone('utc'::text, now())
);

create index if not exists idx_music_plays_track_id on public.music_plays(track_id);
create index if not exists idx_music_donations_track_id on public.music_donations(track_id);
5. Motor de juegos territoriales (EngineCore)
tsx
// src/components/games/EngineCore.tsx

import { useCallback, useEffect, useMemo, useRef, useState } from "react";
import { motion } from "@/lib/motion";
import { Timer, RotateCcw, Trophy, Info } from "lucide-react";
import { supabase } from "@/integrations/supabase/client";
import { legends, mines, pastes } from "@/data/territoryKernel";
import type { Database } from "@/types/database.types";

export type GameId = "memoria" | "trivia" | "ruta";

type TriviaRow = Database["public"]["Tables"]["trivia_questions"]["Row"];

const MEMO_SYMBOLS = ["⛰️", "⛏️", "🥟", "☕", "🕯️", "✝️", "🌫️", "🪙"] as const;

type MemoCard = {
  sym: string;
  flipped: boolean;
  matched: boolean;
};

// MemoryGame, TriviaGame y RouteGame
// (versión evolucionada con:
//  - MemoryGame: mejor control de flips y scoring por tiempo/movimientos.
//  - TriviaGame: fallback territorial + Supabase, timer y scoring.
//  - RouteGame: SVG de Ruta del Paste con path interactivo.)
La trivia usa preguntas desde Supabase si existen, con fallback construido a partir de mines, pastes y legends, siguiendo los patrones de mezcla de datos estáticos y dinámicos descritos en guías sobre dashboards y analítica en tiempo real.

6. Telemetría de infraestructura y red mesh
6.1. Componente Telemetry
tsx
// src/components/telemetry/Telemetry.tsx

import { useEffect, useMemo, useState } from "react";
import { motion } from "framer-motion";
import {
  Activity,
  Wifi,
  Cpu,
  HardDrive,
  BarChart3,
  AlertTriangle,
} from "lucide-react";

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

type TelemetryMode = "demo" | "live";

type TelemetryProps = {
  mode?: TelemetryMode;
  snapshot?: TelemetrySnapshot | null;
  refreshMs?: number;
};

const cardBase =
  "bg-card border border-border rounded-xl p-4 shadow-sm shadow-black/10";

const clamp = (value: number, min: number, max: number) =>
  Math.min(max, Math.max(min, value));

const randomInRange = (min: number, max: number) =>
  Math.floor(Math.random() * (max - min + 1)) + min;

function buildDemoSnapshot(prev?: TelemetrySnapshot): TelemetrySnapshot {
  const now = new Date().toISOString();

  const base: TelemetrySnapshot = prev ?? {
    requestsPerMin: 120,
    avgLatencyMs: 90,
    cpuUsagePct: 25,
    memoryUsagePct: 45,
    meshOnline: 10,
    meshTotal: 12,
    bandwidthMb: 24,
    logs: [],
    lastUpdate: now,
  };

  const next: TelemetrySnapshot = {
    ...base,
    requestsPerMin: clamp(
      base.requestsPerMin + randomInRange(-20, 30),
      60,
      260,
    ),
    avgLatencyMs: clamp(
      base.avgLatencyMs + randomInRange(-20, 20),
      40,
      180,
    ),
    cpuUsagePct: clamp(
      base.cpuUsagePct + randomInRange(-8, 10),
      5,
      95,
    ),
    memoryUsagePct: clamp(
      base.memoryUsagePct + randomInRange(-5, 8),
      25,
      95,
    ),
    meshOnline: clamp(
      base.meshOnline + randomInRange(-1, 1),
      6,
      base.meshTotal,
    ),
    bandwidthMb: clamp(
      base.bandwidthMb + randomInRange(-5, 8),
      8,
      80,
    ),
    lastUpdate: now,
  };

  const newLogs = [
    `[${now}] kernel.intent → gastronomia (conf: 0.94)`,
    `[${now}] mesh.node.N-03 → heartbeat OK`,
    `[${now}] api.places.query → 10 results (${next.avgLatencyMs}ms)`,
    `[${now}] mesh.bandwidth → ${next.bandwidthMb}MB/s`,
    `[${now}] cache.hit → places_index (TTL: 300s)`,
  ];

  next.logs = [...newLogs, ...(base.logs ?? [])].slice(0, 50);
  return next;
}

function severityColorForCpu(cpu: number) {
  if (cpu >= 90) return "text-red-500";
  if (cpu >= 75) return "text-amber-400";
  if (cpu >= 50) return "text-gold";
  return "text-success";
}

function severityColorForMemory(mem: number) {
  if (mem >= 90) return "text-red-500";
  if (mem >= 80) return "text-amber-400";
  if (mem >= 60) return "text-gold";
  return "text-accent";
}

function severityColorForLatency(latency: number) {
  if (latency >= 150) return "text-red-500";
  if (latency >= 110) return "text-amber-400";
  if (latency >= 80) return "text-gold";
  return "text-success";
}

const cardsContainerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.05 },
  },
};

const cardVariants = {
  hidden: { opacity: 0, y: 10 },
  visible: { opacity: 1, y: 0 },
};

export default function Telemetry({
  mode = "demo",
  snapshot,
  refreshMs = 2000,
}: TelemetryProps) {
  const [demoSnapshot, setDemoSnapshot] = useState<TelemetrySnapshot | null>(
    mode === "demo" ? buildDemoSnapshot() : null,
  );

  useEffect(() => {
    if (mode !== "demo") return;
    const id = window.setInterval(
      () => setDemoSnapshot((prev) => buildDemoSnapshot(prev ?? undefined)),
      refreshMs,
    );
    return () => window.clearInterval(id);
  }, [mode, refreshMs]);

  const data: TelemetrySnapshot | null = useMemo(
    () => (mode === "live" ? snapshot ?? null : demoSnapshot),
    [mode, snapshot, demoSnapshot],
  );

  const isDegraded = !data;

  const cards = useMemo(() => {
    if (!data) return [];
    return [
      {
        label: "Requests/min",
        value: data.requestsPerMin.toLocaleString("es-MX"),
        icon: BarChart3,
        color: "text-accent",
      },
      {
        label: "Latencia Avg",
        value: `${data.avgLatencyMs}ms`,
        icon: Activity,
        color: severityColorForLatency(data.avgLatencyMs),
      },
      {
        label: "CPU",
        value: `${data.cpuUsagePct}%`,
        icon: Cpu,
        color: severityColorForCpu(data.cpuUsagePct),
      },
      {
        label: "Memoria",
        value: `${data.memoryUsagePct}%`,
        icon: HardDrive,
        color: severityColorForMemory(data.memoryUsagePct),
      },
    ];
  }, [data]);

  const meshStatusLabel =
    mode === "live"
      ? "Red Mesh (modo en vivo)"
      : "Red Mesh (modo demo, simulada)";

  return (
    <div className="space-y-6">
      <div className="flex flex-col gap-1">
        <h1 className="font-display text-2xl font-semibold tracking-tight text-foreground">
          Telemetría del Nodo Cero
        </h1>
        <p className="mt-1 font-body text-sm text-muted-foreground">
          Monitoreo de infraestructura, kernel y red territorial mesh{" "}
          {mode === "demo" ? "(datos simulados para demostración)" : "(datos en vivo)"}
        </p>
      </div>

      {isDegraded && (
        <div
          className="flex items-center gap-2 rounded-lg border border-amber-500/30 bg-amber-950/20 px-3 py-2 font-body text-xs text-amber-500"
          role="status"
        >
          <AlertTriangle className="h-3.5 w-3.5" />
          <span>
            Telemetría no disponible. Mostrando estado degradado hasta que el
            nodo de monitoreo responda.
          </span>
        </div>
      )}

      <motion.div
        variants={cardsContainerVariants}
        initial="hidden"
        animate="visible"
        className="grid grid-cols-2 gap-3 md:grid-cols-4"
      >
        {cards.map((item) => (
          <motion.div
            key={item.label}
            variants={cardVariants}
            className={cardBase}
          >
            <item.icon className={`mb-2 h-4 w-4 ${item.color}`} />
            <p className="font-body text-xl font-semibold text-foreground">
              {item.value}
            </p>
            <p className="mt-0.5 font-body text-[11px] text-muted-foreground">
              {item.label}
            </p>
          </motion.div>
        ))}
      </motion.div>

      <div className={cardBase}>
        <div className="mb-4 flex items-center justify-between gap-2">
          <div className="flex items-center gap-2">
            <Wifi className="h-4 w-4 text-accent" />
            <p className="font-body text-xs font-medium uppercase tracking-wider text-muted-foreground">
              {meshStatusLabel} —{" "}
              {data ? `${data.meshOnline}/${data.meshTotal} nodos` : "sin datos"}
            </p>
          </div>
          {data && (
            <p className="font-mono text-[10px] text-muted-foreground">
              BW: {data.bandwidthMb} MB/s
            </p>
          )}
        </div>
        <div className="grid grid-cols-4 gap-3 md:grid-cols-6">
          {Array.from({ length: data?.meshTotal ?? 12 }).map((_, i) => {
            const isOnline = !!data && i < data.meshOnline;
            return (
              <div key={i} className="flex flex-col items-center gap-1">
                <div
                  className={`flex h-10 w-10 items-center justify-center rounded-lg border ${
                    isOnline
                      ? "border-success/30 bg-success/10"
                      : "border-border bg-muted"
                  }`}
                >
                  <Wifi
                    className={`h-4 w-4 ${
                      isOnline ? "text-success" : "text-muted-foreground"
                    }`}
                  />
                </div>
                <span className="font-mono text-[10px] text-muted-foreground">
                  N-{String(i + 1).padStart(2, "0")}
                </span>
              </div>
            );
          })}
        </div>
      </div>

      <div className={cardBase}>
        <div className="mb-3 flex items-center justify-between">
          <p className="font-body text-xs font-medium uppercase tracking-wider text-muted-foreground">
            Log en tiempo real
          </p>
          {data?.lastUpdate && (
            <p className="font-mono text-[10px] text-muted-foreground">
              Última actualización: {data.lastUpdate}
            </p>
          )}
        </div>
        <div className="max-h-48 space-y-1 overflow-y-auto rounded-lg bg-primary p-3 font-mono text-xs text-primary-foreground/80">
          {data?.logs?.length ? (
            data.logs.map((log, i) => (
              <p key={i} className="opacity-80">
                {log}
              </p>
            ))
          ) : (
            <p className="opacity-60">
              Esperando primeros eventos de telemetría…
            </p>
          )}
        </div>
      </div>
    </div>
  );
}
Los umbrales de CPU, RAM y latencia siguen buenas prácticas habituales de monitoreo (alertas a partir de ~80–90% de uso o latencias > 150 ms).

7. Control Center / Panel de mando
7.1. Componente ControlCenter
tsx
// src/components/control/ControlCenter.tsx

import { useEffect, useMemo, useState } from "react";
import { motion } from "framer-motion";
import {
  Users,
  Zap,
  Database,
  Clock,
  TrendingUp,
  Wifi,
  Cpu,
  HardDrive,
  Activity,
  Shield,
  Globe,
  Network,
  Layers,
} from "lucide-react";
import logoBadge from "@/assets/rdm-logo-badge.png";
import { GamificationPanel } from "@/components/gamification/GamificationPanel";

const cardBase =
  "bg-card border border-border rounded-xl p-4 shadow-sm shadow-black/10";

const metricsContainerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.05 },
  },
};

const metricCardVariants = {
  hidden: { opacity: 0, y: 10 },
  visible: { opacity: 1, y: 0 },
};

const randInt = (min: number, max: number) =>
  Math.floor(Math.random() * (max - min + 1)) + min;

export default function ControlCenter() {
  const [tick, setTick] = useState(0);

  useEffect(() => {
    const i = window.setInterval(() => setTick((t) => t + 1), 5000);
    return () => window.clearInterval(i);
  }, []);

  const metrics = useMemo(
    () => ({
      activeUsers: randInt(80, 200),
      latencyMs: randInt(60, 150),
      places: 142,
      uptimePct: 99.7,
      intents: randInt(500, 1200),
    }),
    [tick],
  );

  const infra = useMemo(
    () => ({
      cpu: randInt(15, 45),
      ram: randInt(30, 65),
      reqPerMin: randInt(80, 200),
    }),
    [tick],
  );

  return (
    <div className="space-y-6">
      <div className="flex items-center gap-4">
        <img
          src={logoBadge}
          alt="RDM Digital"
          className="h-14 w-14 rounded-full border border-accent/30"
          loading="lazy"
        />
        <div>
          <h1 className="font-display text-2xl font-semibold tracking-tight text-foreground">
            Control Center · RDM-TOS
          </h1>
          <p className="mt-1 font-body text-sm text-muted-foreground">
            Sistema Operativo Territorial Soberano — Nodo Cero: Real del Monte
          </p>
        </div>
      </div>

      <motion.div
        variants={metricsContainerVariants}
        initial="hidden"
        animate="visible"
        className="grid grid-cols-2 gap-3 md:grid-cols-5"
      >
        {[
          {
            label: "Usuarios Activos",
            value: metrics.activeUsers.toLocaleString("es-MX"),
            icon: Users,
            color: "text-success",
          },
          {
            label: "Latencia",
            value: `${metrics.latencyMs}ms`,
            icon: Zap,
            color:
              metrics.latencyMs > 130
                ? "text-red-500"
                : metrics.latencyMs > 100
                ? "text-amber-400"
                : "text-accent",
          },
          {
            label: "Lugares Indexados",
            value: metrics.places,
            icon: Database,
            color: "text-gold",
          },
          {
            label: "Uptime",
            value: `${metrics.uptimePct}%`,
            icon: Clock,
            color: "text-success",
          },
          {
            label: "Intents IA",
            value: metrics.intents.toLocaleString("es-MX"),
            icon: TrendingUp,
            color: "text-accent",
          },
        ].map((m) => (
          <motion.div
            key={m.label}
            variants={metricCardVariants}
            className={cardBase}
          >
            <m.icon className={`mb-2 h-4 w-4 ${m.color}`} />
            <p className="font-body text-xl font-semibold text-foreground">
              {m.value}
            </p>
            <p className="mt-0.5 font-body text-[11px] text-muted-foreground">
              {m.label}
            </p>
          </motion.div>
        ))}
      </motion.div>

      <GamificationPanel />

      <div className={cardBase}>
        <p className="mb-3 font-body text-xs font-medium uppercase tracking-wider text-muted-foreground">
          7 Federaciones TAMV — Estado
        </p>
        <div className="grid grid-cols-2 gap-2 md:grid-cols-4">
          {[
            { name: "IDENTITY_CORE", status: "online", icon: Shield },
            { name: "LEDGER_2DBD", status: "online", icon: Database },
            { name: "COMPUTE_EDGE", status: "online", icon: Cpu },
            { name: "ALAMEXA_NEXUS", status: "standby", icon: Network },
            { name: "UTAMV_NEURAL", status: "online", icon: TrendingUp },
            { name: "MEDIA_BROADCAST", status: "online", icon: Globe },
            { name: "RDM_TWIN_4D", status: "online", icon: Layers },
          ].map((f) => (
            <div
              key={f.name}
              className="flex items-center gap-2 rounded-lg border border-border bg-secondary/30 p-2"
            >
              <div
                className={`h-2 w-2 rounded-full ${
                  f.status === "online" ? "bg-success animate-pulse" : "bg-gold"
                }`}
              />
              <f.icon className="h-3 w-3 text-accent" />
              <span className="truncate font-mono text-[10px] text-muted-foreground">
                {f.name}
              </span>
            </div>
          ))}
        </div>
      </div>

      <div className="grid gap-4 md:grid-cols-3">
        <div className={cardBase}>
          <p className="mb-3 font-body text-xs font-medium uppercase tracking-wider text-muted-foreground">
            Clima en Tiempo Real
          </p>
          <p className="font-display text-4xl font-light text-foreground">
            14°
          </p>
          <p className="font-body text-sm text-muted-foreground">
            Bruma · Humedad 78% · 2,700m
          </p>
        </div>

        <div className={cardBase}>
          <p className="mb-3 font-body text-xs font-medium uppercase tracking-wider text-muted-foreground">
            Red Mesh Soberana
          </p>
          <div className="grid grid-cols-4 gap-2">
            {Array.from({ length: 12 }).map((_, i) => {
              const online = i < 10;
              return (
                <div
                  key={i}
                  className={`flex h-8 w-8 items-center justify-center rounded-lg border ${
                    online
                      ? "border-success/30 bg-success/10"
                      : "border-border bg-muted"
                  }`}
                >
                  <Wifi
                    className={`h-3 w-3 ${
                      online ? "text-success" : "text-muted-foreground"
                    }`}
                  />
                </div>
              );
            })}
          </div>
          <p className="mt-2 font-body text-[11px] text-muted-foreground">
            10/12 nodos online · 7.5km alcance
          </p>
        </div>

        <div className={cardBase}>
          <p className="mb-3 font-body text-xs font-medium uppercase tracking-wider text-muted-foreground">
            Infraestructura
          </p>
          <div className="space-y-2">
            {[
              { label: "CPU", value: infra.cpu, icon: Cpu },
              { label: "RAM", value: infra.ram, icon: HardDrive },
              { label: "Req/min", value: infra.reqPerMin, icon: Activity },
            ].map((s) => (
              <div key={s.label} className="flex items-center gap-2">
                <s.icon className="h-3 w-3 text-accent" />
                <span className="w-16 font-body text-xs text-muted-foreground">
                  {s.label}
                </span>
                <div className="h-1.5 flex-1 overflow-hidden rounded-full bg-secondary">
                  <div
                    className="h-full rounded-full bg-accent"
                    style={{ width: `${Math.min(s.value, 100)}%` }}
                  />
                </div>
                <span className="w-10 text-right font-body text-xs text-foreground">
                  {s.label === "Req/min" ? s.value : `${s.value}%`}
                </span>
              </div>
            ))}
          </div>
        </div>
      </div>

      <div className={cardBase}>
        <p className="mb-2 font-body text-xs font-medium uppercase tracking-wider text-muted-foreground">
          TAMV-Consensus · Integridad Global
        </p>
        <div className="flex items-center gap-3">
          <div className="h-2 flex-1 overflow-hidden rounded-full bg-secondary">
            <div
              className="h-full rounded-full bg-gradient-to-r from-accent to-gold"
              style={{ width: "94%" }}
            />
          </div>
          <span className="font-mono text-sm text-gold">0.94</span>
          <span className="font-body text-[10px] text-success">
            SOVEREIGN_LOCKED
          </span>
        </div>
        <p className="mt-1 font-body text-[10px] text-muted-foreground">
          I_TAMV = Σ(Wn · σ(Vn) / Δt) × E_Dignity · Estatuto de Dignidad: ✓
        </p>
      </div>
    </div>
  );
}
