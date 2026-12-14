# Krishi Kalyan

Krishi Kalyan is a mobile-first Expo / React Native farming assistant for recording farm structure and manual soil observations with transparent, cautious guidance. It is built on the Manus fixed Expo starter with managed server and database capabilities enabled.

## Run locally in the project

```bash
pnpm install --prefer-offline
pnpm db:push
pnpm dev
```

Metro/Web runs on port 8081 and the API runs on port 3000. Use the project Preview or Expo Go connection supplied by Manus rather than hardcoding a host.

## Current working slice

The app includes a persistent local farmer workspace, farm and field registration, a dark forest `Your farm today` Dashboard with a real agricultural hero, verified current weather when farm coordinates exist, a field-level aerial context route, validated manual soil readings, an explainable moisture rule, the five-tab mobile shell, and truthful boundary screens for assistant, devices, knowledge, history, settings, and help. Records are stored locally through AsyncStorage in this first slice so a farmer can use the core workflow before a managed auth session is present.

The managed backend is not decorative: the schema includes owner-scoped `farms`, `fields`, and `soilReadings` tables, and protected tRPC list/create procedures enforce the authenticated owner and parent relationships. The UI will use the local workspace until a real Manus OAuth session is present; the next sync milestone can safely bridge the same records to these procedures without weakening ownership checks.

The current interface does not claim that the user is signed in, that local records have been synchronized to the shared database, that a physical sensor is connected, or that weather exists when the selected farm has no verified coordinates.

## Account and soil-device registration

The public welcome screen, auth screen, and first-use onboarding route are wired to the configured secure OAuth provider. Sign-up and sign-in are separate UI modes, and the app never asks for or stores a Google password. If the provider is not configured in the current environment, the app shows the provider error instead of creating a dummy session.

After authentication, a farmer can register an ESP32-compatible device from **More → Devices** or onboarding. Registration is owner-scoped in the managed database and validates the selected farm and optional field before creating a record. Supported connection labels are **Wi-Fi / HTTP**, **MQTT**, and **Manual registration**. A newly registered device is deliberately shown as **Waiting for data**; it is not labelled connected and no soil values are displayed until a future authenticated ingestion pipeline accepts a verified device message. The device screen also exposes the identifier, connection method, and last verified message time when the backend has one.

## GPS and farm location

Add Farm now has a complete location flow. On native Android/iOS it requests foreground permission through `expo-location`, checks that device location services are enabled, reads a bounded fresh position, validates latitude/longitude ranges, and captures accuracy, timestamp, and source. On Expo Web it uses the browser geolocation API with the same validation and timeout behavior. The form always keeps manual coordinates available.

Detected coordinates are not silently copied over entered values. When a new GPS result would replace coordinates already present in the form, the farmer must choose **Keep entered** or **Use GPS position**. Manual edits invalidate the detected-location marker until the farmer confirms again. Permission-denied, services-disabled, timeout, unavailable, and invalid-coordinate states have separate copy with retry and settings actions where the platform supports them. A failed GPS request never clears existing form values.

When a Manus-authenticated session is available, Add Farm sends the validated record through the protected `farms.create` tRPC mutation. The returned managed farm ID is kept on the local record as `serverId`. If no authenticated session is present, the same validated record is saved locally and the UI says so; it does not pretend that synchronization happened. The managed `farms` table now stores coordinate accuracy, capture time, and location source in addition to latitude and longitude.

Expo Web preview cannot prove native permission prompts or device GPS hardware. Use a physical Expo Go/native build for the native permission path; use the browser's location permission prompt for Web. The app's code and preview UI are ready for both surfaces.

## Dashboard weather integration

The Dashboard calls the server-side `weather.current` tRPC query only when the selected farm has valid latitude and longitude values. The server requests current conditions from [Open-Meteo](https://open-meteo.com/en/docs), maps documented WMO weather codes, applies an eight-second timeout and a bounded local refresh limit, and returns a safe error when the provider fails. The client caches the result for 15 minutes and keeps loading, successful, provider-error, and missing-coordinate states separate.

The UI shows temperature, condition, humidity, wind speed, precipitation, the provider observation time, and the required [Open-Meteo attribution](https://open-meteo.com/). The app does not infer irrigation, spraying, harvest timing, or crop health from weather alone. Open-Meteo access is documented as keyless for non-commercial use with CC BY 4.0 data attribution; review its current usage and commercial terms before production scale-up.

## Gemini assistant configuration

The Assistant tab now sends validated questions through the existing tRPC backend to Google's official `@google/genai` SDK. The Gemini key is read only by the server from `GEMINI_API_KEY`; it is never placed in Expo configuration, frontend state, or request parameters. The default model is `gemini-2.5-flash` and can be changed server-side with `GEMINI_MODEL`. Requests use a bounded timeout controlled by `GEMINI_TIMEOUT_MS` between 5,000 and 60,000 milliseconds, defaulting to 25,000.

For local development, copy `.env.example` to `.env` and set `GEMINI_API_KEY` in that server-only file. Do not paste the key into chat, commit `.env`, or use an `EXPO_PUBLIC_` variable. Managed Preview and any deployed backend need the same secret configured separately through the environment/secret configuration for that environment; a local `.env` does not configure remote Preview automatically.

Assistant requests accept a bounded recent conversation, optional farmer-provided crop/field context, and an optional language preference. The server applies agricultural safety instructions, validates message lengths and roles, limits local requests to a small per-IP window, and returns safe user-facing errors for missing keys, rejected keys, quota limits, blocked/empty output, and upstream failures. The local rate limit is process-local and is not a globally accurate control across multiple server instances.

Conversation messages are kept in frontend memory for the current screen session only. They are not written to the database and the app does not claim long-term memory. Gemini text answers are not live weather, market research, disease confirmation, laboratory soil analysis, or a substitute for a qualified local agricultural professional. Provider availability, retention terms, quota, and pricing can change; review the Google Gemini terms and the project account configuration before production use.

## Environment

Copy `.env.example` to `.env` only when running the managed server locally. Never commit private values or place them in the Expo public runtime configuration.

## Agricultural image assets

The Dashboard uses six verified, locally bundled JPEG photographs in `assets/images/`: `farm-banner.jpg`, `rice-field.jpg`, `farmer.jpg`, `crop-field.jpg`, `healthy-crops.jpg`, and `weather-landscape.jpg`. They are integrated through `components/FarmImage.tsx` with static Expo `require` paths, resized for mobile use, and labelled as decorative agricultural references. The search sources were public Unsplash and Pexels result pages; the photos never stand in for live farm, weather, sensor, or mapped-boundary data.

## Windows startup note

The available environment is a Linux Sandbox, so the reported Windows `ELIFECYCLE -4058` condition could not be reproduced against the user's Windows shell. The existing scripts remain unchanged and run as separate listeners: Metro/Web on `8081` and the API on `3000`. In PowerShell, use the documented scripts from the project directory; if the child-process error recurs, first repair the command processor environment and then start the listeners separately:

```powershell
$env:ComSpec = "$env:SystemRoot\System32\cmd.exe"
$env:Path = "$env:SystemRoot\System32;$env:Path"
pnpm dev:server
# In a second PowerShell window:
pnpm dev:metro
```

Do not stop all Node processes blindly; check whether ports `3000` or `8081` are already occupied before deciding whether to stop a specific process.

## Verification

```bash
pnpm check
pnpm test
```

## Known limitations

Authentication requires the configured OAuth environment and cross-device synchronization for records created while signed out is not silently claimed. ESP32 message ingestion, crop prices, and image-based disease identification remain behind explicit configuration boundaries. Weather is available only for farms with verified coordinates and a successful Open-Meteo response. Gemini text assistance is implemented, but manual reading interpretation remains deterministic rule-based guidance and all agricultural recommendations must be checked against local agronomic context before action.


## Krishi Kalyan Pro expansion foundation

The More tab now links to **Krishi Kalyan Pro**, a searchable module catalogue for the approved agriculture ecosystem. The backend also includes protected `workspace.records` and `workspace.createRecord` procedures backed by the additive `workspaceRecords` migration. These generic records are a foundation for incremental modules, not a claim that every catalogue item is already live. See `PRO_EXPANSION_STATUS.md` for implementation boundaries and migration instructions.
