# Krishi Kalyan delivery checklist

## Working farmer dashboard

- [x] Home opens as a mobile-first dark agricultural command centre with a generic “Your farm today” title, the subtitle “Start with what you can verify.”, summary cards for farms/fields/area/recorded crops, coordinate-aware weather states, soil availability, and clear empty states.
- [x] The dashboard never fills missing sensor values with invented measurements; unavailable weather and soil states explain what is not connected or recorded.
- [x] Quick actions route to working add-farm, add-field, soil-reading, and assistant flows.
- [x] The dashboard shows the selected real farm context, supports switching between real farm records when more than one exists, and filters field/readings summaries to that farm.
- [x] The dashboard shows only the supported latest valid manual readings, with units, source, timestamp, and field context; it does not claim a sensor is connected.
- [x] Needs-attention content is derived only from real setup or invalid-reading records; the no-alert state explicitly avoids claiming that crop conditions are safe.
- [x] Weather uses verified Open-Meteo current data when the selected farm has coordinates; otherwise it remains explicitly unavailable, and no temperature, forecast, rainfall, humidity, or wind values are fabricated.

## Farm, field, and crop foundation

- [x] Farmers can create a farm with name, state, district, village/town, positive area, supported area unit, optional coordinates, and notes.
- [x] Farmers can create a field attached to an accessible farm, with a field name, positive area, area unit, and optional current crop.
- [x] Saved farm and field records persist locally between launches in this first slice, with clear copy that server synchronization/authentication remains a managed boundary.
- [x] Protected tRPC procedures and owner-scoped managed tables exist for authenticated farm and field synchronization.
- [x] Forms reject missing/invalid required data and preserve entered values on validation failure.

## Soil monitoring and guidance

- [x] Soil Monitoring presents measurement types, source/status labels, timestamps, empty states, and a working “Enter Soil Reading” route.
- [x] Manual readings require farm, field, measurement type, numeric value, unit, measurement time, and method; supported ranges are validated without silent clamping.
- [x] Saved readings retain manual source, measurement timestamp, record creation timestamp, validation status, and unit.
- [x] Protected tRPC procedures and owner-scoped managed tables exist for authenticated soil-reading synchronization.
- [x] Rule-based irrigation guidance cites the observed reading, configured rule, missing context, and limitations; it is never presented as an AI diagnosis or exact prescription.

## Assistant, devices, knowledge, and history boundaries

- [x] The assistant route clearly says when no real AI provider is configured and labels responses as guidance boundaries rather than model output.
- [x] Devices states say no supported sensor is connected until a real integration is configured.
- [x] Knowledge, History, Settings, Notifications, and Help routes resolve to useful, truthful screens or empty states.

## Mobile UX and engineering

- [x] Mobile bottom navigation exposes Home, Farms, Soil, Assistant, and More; current route is highlighted.
- [x] The visual system uses accessible green/earth/amber/blue status colors, readable text, and no emoji as the navigation icon system.
- [x] `public/manus-routes.json`, `.env.example`, `README.md`, database starter files, and setup instructions are present.
- [x] TypeScript checks pass and the Metro/API listeners are verified before delivery.

## Supplied visual reference alignment

- [x] The app opens with a warm, image-led welcome screen using the reference's rounded crop-hero composition, while keeping copy and data claims truthful to Krishi Kalyan.
- [x] The dashboard uses the supplied master prompt's dark forest surfaces, green agricultural accents, restrained borders, rounded cards, compact quick actions, and dark bottom navigation rhythm.
- [x] Crop visuals are isolated in reusable generated assets and used as contextual field imagery rather than as fabricated farm measurements, forecasts, or yield claims.
- [x] Farm overview uses Overview/Monitoring segmented navigation with schedule, cultivated-area, resource-usage, health, hardware-panel, and field-zone sections.
- [x] Field overview uses an aerial context panel, traceable evidence card, unavailable-yield state, and a clearly labelled rule-based insight boundary.
- [x] The actual Expo Dashboard includes a reusable native agricultural image component and a real photographic hero banner using a valid local asset path.
- [x] Six optimized local JPEG agricultural photographs exist under `assets/images/` and are used in suitable Dashboard sections with accessibility labels; photographs are explicitly decorative and never presented as live weather, sensor, mapped-boundary, or crop-diagnosis evidence.
- [x] The Dashboard preserves real weather/sensor boundaries: missing weather remains unavailable, supported manual readings remain source/timestamp labelled, and no fabricated live values or AI recommendations were added.
- [x] The existing Windows startup scripts and ports were inspected; the reported `ELIFECYCLE -4058` condition was not reproducible in the Linux Sandbox, so no unverified script rewrite or blanket process termination was applied. PowerShell recovery commands are documented.
- [x] The Dashboard and its mobile navigation use the requested dark forest token family: `#09130F`, `#101D17`, `#14251C`, `#1B3024`, `#233B2D`, `#65D98A`, `#35B86B`, `#2A6845`, `#F3F8F3`, `#B6C8BA`, `#829789`, `#294334`, `#243A2C`, and the documented weather/status colors.
- [x] The Dashboard uses a server-side Open-Meteo current-weather query only when the selected farm has valid latitude and longitude; it provides loading, successful provider-data, retryable failure, and missing-coordinate states without fabricating weather values.
- [x] Open-Meteo current fields are mapped from the documented response, WMO condition codes are grouped explicitly, requests use a bounded timeout and refresh limit, the client caches for 15 minutes, and the UI displays provider attribution and observation time.

## GPS and farm location integration

- [x] Native Android/iOS uses Expo foreground location permission and checks whether device location services are enabled before requesting a current position.
- [x] Expo Web uses browser geolocation when available; both native and web paths validate latitude/longitude ranges and apply a bounded position timeout.
- [x] GPS state exposes loading, permission-denied, services-disabled, timeout, unavailable, and invalid-coordinate outcomes with retry actions and settings recovery where the platform supports it.
- [x] A failed or stale GPS request never clears existing manual or saved form coordinates, and unmounted/stale asynchronous results cannot overwrite newer requests.
- [x] Detected coordinates remain distinct from manual edits; replacing entered values requires an explicit Keep entered or Use GPS position decision.
- [x] Confirmed farm location captures latitude, longitude, accuracy, capture timestamp, and source, and the Add Farm save action persists those values rather than claiming that the confirmation itself saved them.
- [x] Authenticated Add Farm submissions call the protected `farms.create` mutation, validate coordinates and GPS metadata again on the server, retain the returned managed farm ID locally, and show a recoverable sync error without clearing the form.
- [x] The managed farm schema contains coordinate accuracy, capture timestamp, and source columns, with an additive migration applied.
- [x] Dashboard farm context displays saved GPS evidence and only enables selected-farm weather when a complete coordinate pair exists.
- [x] Native GPS permission behavior remains an Expo Go/native-device acceptance boundary; Web Preview verifies the form, browser fallback, and route compilation but cannot prove a physical device prompt.

## Gemini assistant integration

- [x] The existing Assistant tab sends user-submitted questions through the existing tRPC backend instead of calling Google from the client or returning hardcoded model-like answers.
- [x] The backend uses the official `@google/genai` SDK, reads `GEMINI_API_KEY` only server-side, supports configurable `GEMINI_MODEL`, and applies dedicated agricultural safety instructions.
- [x] Assistant requests validate bounded message text, recent history, optional crop/field context, and language; the server does not accept a client system prompt or API key.
- [x] The conversation keeps bounded in-memory screen-session history, shows loading/error/retry states, preserves the user's question on failure, and does not claim persistent chat storage.
- [x] Missing configuration, rejected keys, quota/rate limits, malformed or empty output, and upstream failures map to safe recoverable messages without exposing SDK errors or credentials.
- [x] Gemini requests have a bounded server-side timeout, and tRPC strips internal stack traces from client-visible errors.
- [x] `.env.example`, `.gitignore`, and README document server-only setup, Preview/deployment separation, local abuse-control limits, provider limitations, and the explicit text-only assistant boundary.

## Current engineering audit tracker

The following issues come from the attached engineering specification and this audit baseline.

### KK-01 — Authentication text-node warning
- **Observed:** The prompt reports `Unexpected text node: . A text node cannot be a child of a <View>.` with `app/auth.tsx` in the stack.
- **Root cause:** Not established. Current JSX inspection shows visible strings wrapped in `Text`; the warning was not reproduced by static checks.
- **Verification:** `pnpm check` passes; runtime console verification remains pending.
- **Status:** `NOT REPRODUCED`

### KK-02 — Onboarding text-node warning
- **Observed:** The prompt reports the same warning with `app/onboarding.tsx` in the stack.
- **Root cause:** Not established. Current JSX inspection shows visible strings wrapped in `Text`.
- **Verification:** `pnpm check` passes; runtime console verification remains pending.
- **Status:** `NOT REPRODUCED`

### KK-03 — Current-user API diagnostics
- **Observed:** Prior logs mention `[API] Error response received`, `[API] Request failed`, and `[API] getMe failed`.
- **Root cause:** Unauthenticated `/api/auth/me` intentionally returns HTTP 401, while the client previously collapsed every failure to `null` and logged it as an error. Preview API-base derivation is implemented for the `8081-` to `3000-` host pattern.
- **Change:** Added status-aware `ApiRequestError`; `getMe()` now treats only 401/403 as unauthenticated and rethrows network/server failures for the hook to classify.
- **Verification:** Direct request returned 401 with the expected sanitized response; typecheck, lint, and tests pass.
- **Status:** `FIXED`

### KK-04 — Authentication-hook failure classification
- **Observed:** Prior logs mention `fetchUser`/authentication-hook failures.
- **Root cause:** Network, missing session, expired session, and malformed response were previously collapsed into `user = null`; there is no infinite retry loop, but provider/session lifecycle remains configuration-dependent.
- **Change:** Non-authentication current-user failures now propagate to `useAuth` instead of being misreported as signed out.
- **Verification:** Typecheck, lint, and tests pass; no real provider session was available.
- **Status:** `BLOCKED BY CONFIGURATION`

### KK-05 — Manus login configuration
- **Observed:** `getLoginUrl()` throws `Manus login configuration is unavailable` when the portal URL or app ID is absent.
- **Root cause:** Client OAuth runtime configuration is unavailable in the current local environment.
- **Verification:** Exact source path confirmed in `constants/oauth.ts`; no credential values were inspected or exposed.
- **Status:** `BLOCKED BY CONFIGURATION`

### KK-06 — Provider end-to-end authentication
- **Observed:** Code contains OAuth exchange, callback, session creation, and logout routes.
- **Root cause:** No accessible provider credentials/session were available for a real redirect/callback test.
- **Verification:** Static flow inspection only.
- **Status:** `BLOCKED BY ACCESS`

### KK-07 — GPS/location flow
- **Observed:** Onboarding and Add Farm request location only after user action and support manual coordinates.
- **Root cause:** No code defect established in this audit.
- **Verification:** Existing location tests pass; native permission prompts cannot be tested in this sandbox.
- **Status:** `NOT REPRODUCED`

### KK-08 — Real ESP32 seven-in-one sensor ingestion
- **Observed:** Device registration and truthful waiting states exist; live ingestion is not implemented.
- **Root cause:** No verified firmware payload, protocol contract, device credentials, register map, calibration, or ingestion endpoint is present.
- **Verification:** Registration path reviewed; no physical hardware or legitimate fixture available.
- **Status:** `BLOCKED BY ACCESS`

### KK-09 — Baseline lint errors
- **Observed:** `pnpm lint` reports two JSX apostrophe errors and one unused `Image` import.
- **Root cause:** Unescaped apostrophes in JSX text and an unused import.
- **Change:** Escaped the JSX apostrophes and removed the unused `Image` import.
- **Verification:** `pnpm lint` passes.
- **Status:** `FIXED`

### KK-10 — Baseline checks
- **Observed:** TypeScript, tests, lint, and backend build pass after the targeted repairs.
- **Verification:** `pnpm check` passed; `pnpm lint` passed; `pnpm test` passed with 42 passed; `pnpm build` passed in the baseline and remains unaffected by the client-only changes.
- **Status:** `FIXED`

## KRISHI KALYAN 3.0 implementation updates

### KK-11 — Guest entry and privacy boundary
- **Requirement:** The first screen must visibly offer **Continue without signing in**; guest mode must not create a fake account or token and must keep private farm/device data protected.
- **Change:** Added persistent guest preference storage and a direct guest route into the public tab workspace. Public weather remains available without authentication. Private farm creation now shows a dismissible sign-in prompt instead of saving a guest-owned private record.
- **Verification:** Typecheck, lint, and tests pass; real browser/native relaunch behavior remains a platform acceptance boundary.
- **Status:** `FIXED, NOT FULLY VERIFIED`

### KK-12 — Public weather forecast and place search
- **Requirement:** Weather must work without a separate weather API key and support real coordinates or manual location selection with honest loading, failure, and attribution states.
- **Change:** Added public Open-Meteo forecast and geocoding procedures, bounded timeouts/rate limits, validated hourly/daily response mapping, a public Weather route, searchable town selection, and real GPS fallback through the existing location service.
- **Verification:** Open-Meteo response mapping, malformed-entry handling, coordinate validation, and provider-failure behavior are covered by tests. A live upstream response was not required for the local contract suite and is not claimed here.
- **Status:** `FIXED, NOT FULLY VERIFIED`

### KK-13 — Weather visualization
- **Requirement:** Guests can view charts based on actual public weather data; forecast values must not be presented as sensor history.
- **Change:** Added a responsive hourly temperature bar visualization and daily outlook list with provider timezone, units, freshness context, and explicit Open-Meteo attribution. Missing values remain unavailable rather than being filled.
- **Verification:** Typecheck and lint pass; runtime visual acceptance on Expo Go/native hardware remains outstanding.
- **Status:** `FIXED, NOT FULLY VERIFIED`

### KK-14 — Remaining external boundaries
- **Requirement:** Do not claim successful Google/Manus authentication, native permission prompts, Gemini output, or physical ESP32 ingestion without the required access.
- **Current state:** OAuth configuration, native device permission prompts, live Gemini credentials, and hardware protocol/access remain unavailable in this sandbox.
- **Status:** `BLOCKED BY CONFIGURATION`
