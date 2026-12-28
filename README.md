# IT313_Ontario_Francismie_AuthApp

A React Native Expo application for Laboratory 15: Campus Connect Accounts and Saved Events.

## Features

- Register and log in using Supabase Auth.
- Persistent login session using AsyncStorage.
- AuthContext with `getSession` and `onAuthStateChange`.
- Guarded navigation: Login/Register when signed out; Events/Saved/Profile tabs when signed in.
- Save and unsave events using Supabase.
- TanStack Query hooks with loading, error, empty states, and cache invalidation.
- Row Level Security (RLS) policies so each account can access only its own saved events.


## 4. Run the app

```bash
npx expo start
```

Scan the QR code with Expo Go, or press `a` to open an Android emulator.
