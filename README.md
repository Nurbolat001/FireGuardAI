# FireGuard AI

FireGuard AI is an Android-first Expo React Native app for AI-assisted forest fire risk forecasting and prevention.

## Stack

- Expo SDK 54, React Native 0.81, React 19.1
- TypeScript
- React Navigation
- Zustand
- Axios with retry and Secure Store cache
- React Native Maps, Expo Location, Expo Notifications
- Reanimated, NativeWind, React Native Chart Kit

## Run

```bash
npm install
npm run start
npm run android
```

## AI API

Set `EXPO_PUBLIC_AI_API_URL` in `.env` to enable a real AI service. Without it, the app uses a deterministic local AI fallback with the same request/response shape:

```json
{
  "temperature": 35,
  "humidity": 20,
  "windSpeed": 25,
  "rainfall": 0,
  "vegetationIndex": 0.8
}
```

Expected response:

```json
{
  "risk": "Высокий",
  "probability": 87,
  "analysis": "Высокая температура и сильный ветер создают риск возникновения пожара."
}
```

## Architecture

The app follows a feature-based structure under `src/`:

- `appConfig` - product config. Expo can treat `src/app` as an Expo Router route root, so this React Navigation app keeps config outside that reserved folder.
- `navigation` - stack, tabs, lazy screens
- `screens` - app screens
- `features` - feature entry points
- `services` - AI, weather, maps, location, notifications
- `store` - Zustand state
- `hooks`, `components`, `constants`, `utils`, `assets`
