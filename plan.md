# Krishi Kalyan implementation plan

## Scope

Build the first working mobile release of Krishi Kalyan on the fixed Manus Expo Router / React Native / TypeScript / NativeWind starter. The release prioritizes a usable farmer dashboard, farm and field registration, manual soil-reading entry, explainable rule-based recommendations, a truthful assistant boundary, and routes for future devices, knowledge, history, settings, and help. It must not fabricate sensor measurements, weather, prices, disease results, device connections, AI activity, or user records.

The managed server and database remain enabled from initialization. The current UI uses a local persisted workspace through AsyncStorage so the app is useful before authentication or external hardware is configured; the server boundary and schema remain separate and ready for ownership-safe expansion. No private credentials are added to the client.

## Architecture

- `app/` contains Expo Router screens: Home, Farms, Soil, Assistant, More, and focused modal-like routes for adding farms, fields, and readings.
- `lib/store.tsx` owns the persisted farmer workspace state and actions. Presentation components never write storage directly.
- `lib/agriculture.ts` owns deterministic soil validation and cautious rule-based irrigation interpretation. It labels the result as rule-based and stores evidence/limitations in the UI.
- `components/` contains the shared visual system: logo mark, cards, badges, section headers, buttons, and empty states.
- `server/` and `drizzle/` preserve the starter's managed API/database boundary for future authenticated synchronization; no unauthenticated private data procedure is exposed in this slice.
- `public/manus-routes.json` declares every page route for preview tooling.
- `README.md`, `.env.example`, and this plan document the setup and limitations.
- `server/gemini.ts` is a server-only Gemini adapter. It validates assistant input, bounds recent history, builds the agricultural system instruction, applies a local process rate window and timeout, calls the official `@google/genai` SDK, and converts provider failures into safe tRPC errors.
- `app/(tabs)/assistant.tsx` keeps temporary conversation state in memory and calls `trpc.assistant.ask`; no Gemini credential or server-only module is imported into the client.
- `server/weather.ts` is a server-side Open-Meteo adapter. It accepts only validated farm coordinates, maps documented current-weather fields and WMO condition codes, enforces a bounded timeout/rate window, and returns safe provider errors with attribution metadata.
- `app/(tabs)/index.tsx` calls `trpc.weather.current` only when the selected farm has valid latitude and longitude, caches the result for 15 minutes, and keeps coordinate-missing, loading, provider-error, and successful states distinct.
- `services/locationService.ts` owns native Expo foreground permission, browser geolocation fallback, device-service checks, bounded position acquisition, coordinate validation, and settings recovery.
- `hooks/use-current-location.ts` owns mounted/request identity guards so stale GPS responses cannot overwrite newer attempts or manual edits, and failed attempts preserve the last successful location.
- `components/FarmLocationFields.tsx` keeps detected GPS values distinct from manual coordinates, requires explicit replacement/confirmation, and exposes accuracy/capture/source evidence to Add Farm.
- `app/add-farm.tsx` sends confirmed coordinates through the protected `farms.create` mutation when a session exists, retains the returned managed ID locally, and otherwise saves honestly to local storage without claiming sync.

## Design direction

### Candidate styles

- **Field Notes Modernism** (0.06): warm paper surfaces, compact information blocks, and a quiet editorial rhythm inspired by a farmer's field notebook.
- **Monsoon Utility** (0.04): high-contrast green, blue, and amber status bands built for quick decisions in changing weather.
- **Terrace Rhythm** (0.08): repeated horizontal field-row motifs, soft earth neutrals, and strong one-handed action placement.

Chosen: **Forest Command Centre**, refined from the supplied dark Krishi Kalyan master prompt: deep forest backgrounds, green signal accents, real agricultural photography, restrained borders, and evidence-led farm panels.

- **Design Movement:** modern agricultural operations dashboard translated into a calm mobile tool, with a deep forest canvas, thin green borders, rounded cards, real farm photography, and green signal language.
- **Core Principles:** farmer-first clarity; evidence before confidence; one-handed action; visible limitations; operational density without fabricated metrics.
- **Color Philosophy:** `#09130F` is the quiet forest foundation, `#14251C` holds data, `#1B3024` elevates context, and `#65D98A` is reserved for actions and positive recorded states.
- **Layout Paradigm:** the Dashboard leads from header and farm context into an image-led agricultural hero, current weather, soil summary, attention states, quick actions, and supporting field imagery; farm and field routes retain their existing operational structures.
- **Signature Elements:** a leaf mark, green signal badges, dark segmented surfaces, restrained weather icons, real agricultural photographs, and source/status labels attached to every measurement or recommendation.
- **Interaction Philosophy:** actions are explicit, reversible where possible, and followed by server/local confirmation copy; empty states always explain the next useful step.
- **Animation:** restrained press opacity and short native transitions only; no decorative motion that slows scanning.
- **Typography System:** system sans-serif with heavy, high-contrast headings and compact uppercase eyebrow labels; body copy stays at readable mobile sizes.
- **Brand Essence:** a calm decision companion for Indian farmers that makes farm data understandable without pretending certainty. Personality: grounded, transparent, encouraging.
- **Brand Voice:** direct and practical. Example lines: “Start with what you can verify.” and “Your latest reading is a clue, not a verdict.”
- **Wordmark & Logo:** a simple sprouting leaf emerging from two field rows, paired with the Krishi Kalyan wordmark.
- **Signature Brand Color:** Agricultural Green `#65D98A`, paired with Forest `#09130F`, Primary Surface `#14251C`, and Elevated Surface `#1B3024`.

## Key flows

1. Home → Add your first farm → save → return to Home with the new farm summary.
2. Farms → Add Field → choose a farm → save → field count updates.
3. Soil → Enter Soil Reading → choose field/type/unit → preview → save → reading list and deterministic recommendation update.
4. Assistant → enter or select a question → validated tRPC mutation → server-only Gemini request → generated text or recoverable configuration/upstream error. The current screen keeps only bounded recent context and does not persist chat history.
5. More → Devices / Knowledge / History / Settings / Help → each route resolves to a truthful information page rather than a broken or decorative link.

## Validation and limitations

## Dashboard-only review pass

This pass keeps the redesign scoped to the Dashboard and shared navigation/theme variants. The Dashboard now uses the exact dark forest token family, keeps the selected farm visible, filters summaries by selected farm, exposes only valid recorded soil readings, loads current weather only for verified farm coordinates through the server-side Open-Meteo adapter, derives attention items from real workspace records, and keeps field imagery explicitly contextual rather than mapped or live. Unrelated forms, farm/field management, assistant, and supporting routes remain on their existing visual treatment.

## GPS integration pass

The GPS request is implemented through all required layers rather than stopping at a UI button: native/browser position acquisition → foreground permission and service checks → bounded timeout and coordinate validation → explicit farmer confirmation → existing Add Farm payload → protected authenticated API mutation when a session exists → managed farm columns for latitude, longitude, accuracy, capture timestamp, and source → local record with returned `serverId` → Dashboard coordinate evidence and selected-farm weather query. Manual entry remains a first-class fallback, and failed or stale requests never clear entered values.

- Required form fields and positive numeric ranges are validated before save.
- Soil readings preserve measurement time, creation time, source, status, and unit.
- Manual readings are clearly marked; no “live” wording is used.
- Rule-based guidance is not called AI diagnosis and includes missing context and limitations.
- Authentication and server synchronization are kept as a managed boundary; this first slice does not claim that an account is signed in when no session exists.
- Physical ESP32 devices, crop price, and disease-image analysis remain future configuration work. Weather is active through Open-Meteo only when a selected farm has verified coordinates; farms without coordinates remain unavailable. Gemini text assistance is active when `GEMINI_API_KEY` is configured, but it does not provide live search, crop prices, image disease identification, laboratory soil analysis, or guaranteed agronomic conclusions.

## Agricultural image asset pass

The Dashboard now includes six optimized local JPEG assets under `assets/images/`, selected from public Unsplash/Pexels agricultural image results and wired through the reusable native `components/FarmImage.tsx` component. `FarmBanner` is the real hero background; rice, farmer, healthy-crop, crop-row, and rural-landscape photographs appear in labelled supporting cards. Every photo is explicitly decorative and never presented as current weather, sensor evidence, live mapping, or a crop diagnosis. The Windows `ELIFECYCLE -4058` issue could not be reproduced in the Linux Sandbox; the existing scripts and ports were preserved, and separate PowerShell startup commands are documented in README.

## Weather integration pass

The Dashboard uses Open-Meteo's documented `/v1/forecast` current-weather fields (`temperature_2m`, `relative_humidity_2m`, `wind_speed_10m`, `precipitation`, and `weather_code`) through a server-side request. The provider is keyless for the documented non-commercial use case and requires CC BY 4.0 attribution, which the UI exposes next to successful weather data. The adapter validates coordinates, maps WMO condition groups, times out after eight seconds, limits repeated public refreshes, and never falls back to fabricated weather values.
