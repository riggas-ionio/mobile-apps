# React Native Lab Exercises 8
## Lab Exercises: Sign in with Wikimedia (OAuth 2.0 + PKCE)

**Prerequisites**: Completed [Lab 07](../lab07/README-EN.md) — `poiapp` fetches POIs from the Wikimedia APIs, with a cache.  
A Wikimedia account (the same for Wikipedia, Wikidata, Commons). If you don't have one: [create an account](https://meta.wikimedia.org/wiki/Special:CreateAccount).

**Lab goals**:
- ✅ **OAuth 2.0 Authorization Code flow with PKCE** — sign-in **without** a client secret and **without** a backend of our own
- ✅ Registering an app (**OAuth consumer**) with Wikimedia
- ✅ A secure browser with **`expo-web-browser`**, PKCE with **`expo-crypto`**
- ✅ Storing tokens in the **Keychain / Keystore** with **`expo-secure-store`**
- ✅ **Refreshing** the access token with the refresh token
- ✅ `AuthContext`, a login screen, **guest** mode, profile, sign-out
- ✅ (Optional) **Progress sync** in the user's own account with `action=options`

Final result: the app opens with a **"Sign in with Wikimedia" / "Continue as guest"** screen and the team members. After signing in, the **Profile** tab shows the Wikimedia username — and the sign-in "survives" when you close and reopen the app.

---

## Exercise 0: Installation

```bash
cd ~/ReactNativeLab/poiapp
npx expo install expo-secure-store expo-web-browser expo-crypto expo-linking
npx expo start
```

| Package | Role |
|---|---|
| `expo-web-browser` | Opens the sign-in page in the system's **secure** browser (ASWebAuthenticationSession / Custom Tabs) |
| `expo-crypto` | Random numbers & SHA-256 for PKCE |
| `expo-linking` | The address (URL) through which the browser returns to the app |
| `expo-secure-store` | Encrypted storage: Keychain (iOS), Keystore (Android) |

<div class="tip">

**Web**: `expo-secure-store` does **not** work on the web. Test on a phone with Expo Go.

</div>

---

## Theory: OAuth 2.0 with PKCE on a phone without a backend

```
   App                       Browser                          meta.wikimedia.org
    │ 1. verifier (random)       │                                     │
    │    challenge = SHA256(v)   │                                     │
    │──2. /authorize?client_id&challenge&state ──────────────────────▶│
    │                            │◀── 3. the user signs in & approves  │
    │                            │◀── 4. redirect: ?code=…&state=… ────│
    │◀── 5. back to the app (through the bridge page)                  │
    │──6. POST /access_token  code + verifier ───────────────────────▶│
    │◀── 7. access_token (+ refresh_token) ───────────────────────────│
    │──8. GET /resource/profile   Authorization: Bearer … ───────────▶│
```

| Concept | Meaning |
|---|---|
| **Client ID** | Your app's "name" at Wikimedia. It is **not** a secret |
| **Client secret** | A secret key — **not** in a mobile app: anyone who downloads the app could extract it. Hence: a **non-confidential** consumer |
| **PKCE** | Instead of a secret: the app creates a random **verifier** and sends only its **SHA-256**. In step 6 it shows the verifier — only the app knows it. A stolen `code` is **useless** |
| **state** | Random text that must come back **unchanged** — protection against CSRF |
| **Access token** | The "key" to the APIs, **short**-lived |
| **Refresh token** | Gets a new access token without the user signing in again. **Long**-lived → the most valuable thing you hold |

**Why a "bridge page"?** In Expo Go the return address is something like `exp://192.168.1.5:8081/--/oauth` — different on every computer and network, while Wikimedia wants a **fixed** callback URL (and prefers HTTPS). Solution: we register a **fixed HTTPS page** as the callback (`oauth-redirect/index.html` in this folder) that simply "forwards" the `code` and `state` back to the app. The app's address travels inside the `state`.

---

## Exercise 1: Registering the app (OAuth consumer)

<div class="exercise">

**Goal**: A **client ID** for your app

**Steps**:
1. Sign in to [meta.wikimedia.org](https://meta.wikimedia.org) and open [Special:OAuthConsumerRegistration/propose/oauth2](https://meta.wikimedia.org/wiki/Special:OAuthConsumerRegistration/propose/oauth2)
2. Fill in:
   - **Application name**: e.g. `IonioPOI team07 (Ionian University course project)`
   - **Application description**: a short description — that it is a course project, what it does
   - **This consumer is for use only by …** (owner-only): **NO** — otherwise there is no sign-in flow
   - **OAuth "callback" URL**: the address of the bridge page given by the instructors (e.g. `https://riggas-ionio.github.io/mobile-apps/oauth/`)
   - **Client is confidential**: **NO** (empty) — the app cannot keep a secret
   - **Types of grants / Applicable grants**: **User identity verification only**
3. Submit and copy the **client ID** (you don't need the client secret)
4. Write `auth/config.js` (below) with your client ID and your team members

</div>

```js
// auth/config.js — OAuth settings (from your consumer's page on meta.wikimedia.org)
export const CLIENT_ID = 'PUT_YOUR_CLIENT_ID_HERE';

// The HTTPS "return" page you registered as the consumer's callback URL
export const REDIRECT_URI = 'https://riggas-ionio.github.io/mobile-apps/oauth/';

export const OAUTH = 'https://meta.wikimedia.org/w/rest.php/oauth2';
export const META_API = 'https://meta.wikimedia.org/w/api.php';

// Shown on the login screen
export const TEAM = [
  { name: 'Full Name 1', am: 'inf20xx001' },
  { name: 'Full Name 2', am: 'inf20xx002' },
];
```

<div class="tip">

**Approval**: Consumers that ask **only for identification** are approved **automatically**. For more rights (e.g. `editmyoptions` in the optional Exercise 7) the consumer waits for approval by the OAuth admins — but **its creator** can use it from the first moment for testing.  
**What we NEVER put in code / GitHub**: client secrets, tokens, passwords. The client ID is allowed — it is public.  
**The bridge page** (`oauth-redirect/index.html`) is a simple static page (e.g. on GitHub Pages). Read its code: it forwards **only** to `exp://` or to a scheme like `gr.ionio.poiapp://`.

</div>

---

## Exercise 2: The OAuth flow with PKCE

<div class="exercise">

**Goal**: A `login()` function that opens Wikimedia's sign-in page and returns tokens

**Steps**:
1. Create an `auth/` folder and `auth/oauth.js`
2. Match each piece of the code to a step of the diagram in the Theory section
3. Temporarily, before `openAuthSessionAsync`, add `console.log(returnUrl, authUrl)`. What return address do you have? Does it change if you connect to another Wi-Fi?

</div>

```js
// auth/oauth.js — OAuth 2.0 Authorization Code + PKCE with Wikimedia
import * as WebBrowser from 'expo-web-browser';
import * as Linking from 'expo-linking';
import * as Crypto from 'expo-crypto';
import { CLIENT_ID, OAUTH, REDIRECT_URI } from './config';
import { USER_AGENT } from '../utils/wikimedia';

// base64 → base64url (no + / =), as PKCE requires
const toBase64Url = b64 => b64.replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

const randomString = bytes =>
  toBase64Url(btoa(String.fromCharCode(...Crypto.getRandomBytes(bytes))));

// PKCE: a random "secret" (verifier) and its SHA-256 (challenge)
async function createPkce() {
  const verifier = randomString(32);
  const hash = await Crypto.digestStringAsync(Crypto.CryptoDigestAlgorithm.SHA256, verifier, {
    encoding: Crypto.CryptoEncoding.BASE64,
  });
  return { verifier, challenge: toBase64Url(hash) };
}

// Shared by "code → tokens" and "refresh token → tokens"
async function tokenRequest(params) {
  const res = await fetch(`${OAUTH}/access_token`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
      'User-Agent': USER_AGENT,
      'Api-User-Agent': USER_AGENT,
    },
    body: new URLSearchParams({ client_id: CLIENT_ID, ...params }).toString(),
  });
  const json = await res.json();
  if (!res.ok) {
    const err = new Error(json.error_description ?? json.error ?? `HTTP ${res.status}`);
    err.isAuthError = true; // the server rejected our credentials (not a network problem)
    throw err;
  }
  return {
    accessToken: json.access_token,
    refreshToken: json.refresh_token ?? params.refresh_token,
    expiresAt: Date.now() + json.expires_in * 1000,
  };
}

export async function login() {
  const { verifier, challenge } = await createPkce();

  // Where the browser will return to: in Expo Go e.g. exp://192.168.1.5:8081/--/oauth
  const returnUrl = Linking.createURL('oauth');
  // state = a random part (against CSRF) + the return address for the bridge page
  const state = `${randomString(16)}.${toBase64Url(btoa(returnUrl))}`;

  const authUrl = `${OAUTH}/authorize?${new URLSearchParams({
    response_type: 'code',
    client_id: CLIENT_ID,
    redirect_uri: REDIRECT_URI,
    state,
    code_challenge: challenge,
    code_challenge_method: 'S256',
  })}`;

  // Opens a secure browser; it closes as soon as a URL starting with returnUrl opens
  // preferEphemeralSession: a clean session without stale Safari cookies (iOS)
  const result = await WebBrowser.openAuthSessionAsync(authUrl, returnUrl, {
    preferEphemeralSession: true,
  });
  if (result.type !== 'success') return null; // the user closed the browser

  const { queryParams } = Linking.parse(result.url);
  if (queryParams.state !== state) throw new Error('Wrong state — possible CSRF attack');
  if (queryParams.error) throw new Error(queryParams.error_description ?? queryParams.error);

  return tokenRequest({
    grant_type: 'authorization_code',
    code: queryParams.code,
    redirect_uri: REDIRECT_URI,
    code_verifier: verifier,
  });
}

export const refreshTokens = refreshToken =>
  tokenRequest({ grant_type: 'refresh_token', refresh_token: refreshToken });

// User info — the access token ALWAYS goes in the header, never in the URL
export async function fetchProfile(accessToken) {
  const res = await fetch(`${OAUTH}/resource/profile`, {
    headers: { Authorization: `Bearer ${accessToken}`, 'User-Agent': USER_AGENT },
  });
  if (!res.ok) {
    const err = new Error(`HTTP ${res.status}`);
    err.isAuthError = res.status === 401 || res.status === 403; // invalid / expired token
    throw err;
  }
  return res.json(); // { username, editcount, groups, registered, ... }
}
```

<div class="tip">

**`openAuthSessionAsync(authUrl, returnUrl, { preferEphemeralSession: true })`**: Opens a **system** browser (not a WebView!). With `preferEphemeralSession`, iOS opens a **clean** session without Safari's cookies; otherwise stale Wikimedia cookies can break sign-in with an `invalid returnUrlToken` error. The cost: the user types their password on every sign-in (Android ignores the option). The app **never** sees the user's password. The browser closes as soon as a URL starting with `returnUrl` opens.  
**`Linking.createURL('oauth')`**: In Expo Go → `exp://<IP>:8081/--/oauth`. In your own build (development build / APK) → `<scheme>://oauth`, with the `scheme` from `app.json` (e.g. `"scheme": "gr.ionio.poiapp"`).  
**The token in the header**: `Authorization: Bearer …`, **never** in the URL — URLs end up in logs and history.

</div>

**Questions**:
1. Someone "steals" the `code` from the bridge page. What are they missing to get a token?
2. Why do we check that the returned `state` is **the same** as the one we sent?

---

## Exercise 3: Secure token storage

<div class="exercise">

**Goal**: Tokens are stored encrypted and "survive" when the app closes

**Steps**:
1. Create `auth/tokenStore.js`
2. Compare with Lab 07's `utils/cache.js`: why **not** AsyncStorage here?

</div>

```js
// auth/tokenStore.js — tokens in the Keychain (iOS) / Keystore (Android)
import * as SecureStore from 'expo-secure-store';

// Separate keys: SecureStore recommends values up to ~2 KB
const KEYS = { accessToken: 'accessToken', refreshToken: 'refreshToken', expiresAt: 'expiresAt' };

export async function saveTokens(tokens) {
  await SecureStore.setItemAsync(KEYS.accessToken, tokens.accessToken);
  await SecureStore.setItemAsync(KEYS.refreshToken, tokens.refreshToken);
  await SecureStore.setItemAsync(KEYS.expiresAt, String(tokens.expiresAt));
}

export async function loadTokens() {
  const [accessToken, refreshToken, expiresAt] = await Promise.all([
    SecureStore.getItemAsync(KEYS.accessToken),
    SecureStore.getItemAsync(KEYS.refreshToken),
    SecureStore.getItemAsync(KEYS.expiresAt),
  ]);
  if (!accessToken || !refreshToken) return null;
  return { accessToken, refreshToken, expiresAt: Number(expiresAt) };
}

export async function clearTokens() {
  await Promise.all(Object.values(KEYS).map(k => SecureStore.deleteItemAsync(k)));
}
```

<div class="tip">

| | AsyncStorage | SecureStore |
|---|---|---|
| Encryption | ❌ A plain file | ✅ Keychain / Keystore |
| Size | Large data (cache) | Small values (~2 KB) |
| For | Cache, settings, progress | **Tokens**, passwords, keys |

</div>

---

## Exercise 4: AuthContext

<div class="exercise">

**Goal**: An `AuthContext` knows whether the user is signed in or a guest, and **always** provides a valid access token

**Steps**:
1. Create `context/AuthContext.js`
2. Identify the 4 states (`status`) and when each one changes
3. Study `getAccessToken()`: what happens if two screens call it at the same time with an expired token?

</div>

```jsx
// context/AuthContext.js — who is signed in, and a valid access token whenever needed
import { createContext, useCallback, useContext, useEffect, useMemo, useRef, useState } from 'react';
import { fetchProfile, login as oauthLogin, refreshTokens } from '../auth/oauth';
import { clearTokens, loadTokens, saveTokens } from '../auth/tokenStore';

const AuthContext = createContext(null);
const EXPIRY_MARGIN_MS = 60 * 1000; // refresh 1 minute BEFORE it expires

export function AuthProvider({ children }) {
  // 'loading' → 'signedOut' | 'guest' | 'signedIn'
  const [status, setStatus] = useState('loading');
  const [user, setUser] = useState(null);
  const [error, setError] = useState(null);
  const tokensRef = useRef(null);        // tokens do NOT need a re-render
  const refreshingRef = useRef(null);    // one refresh at a time

  // Returns a valid access token — refreshes it if it is expiring
  const getAccessToken = useCallback(async () => {
    const tokens = tokensRef.current;
    if (!tokens) throw new Error('You are not signed in');
    if (Date.now() < tokens.expiresAt - EXPIRY_MARGIN_MS) return tokens.accessToken;

    if (!refreshingRef.current) {
      refreshingRef.current = refreshTokens(tokens.refreshToken)
        .then(async fresh => {
          tokensRef.current = fresh;
          await saveTokens(fresh);
          return fresh;
        })
        .finally(() => { refreshingRef.current = null; });
    }
    return (await refreshingRef.current).accessToken;
  }, []);

  // On startup: are there stored tokens?
  useEffect(() => {
    (async () => {
      tokensRef.current = await loadTokens();
      if (!tokensRef.current) return setStatus('signedOut');
      setStatus('signedIn'); // signed in — even without a network
      try {
        setUser(await fetchProfile(await getAccessToken()));
      } catch (err) {
        if (err.isAuthError) {
          // the refresh token expired or was revoked → sign in again
          await clearTokens();
          tokensRef.current = null;
          setStatus('signedOut');
        }
        // otherwise: there is simply no connection — we'll try again later
      }
    })();
  }, [getAccessToken]);

  const login = useCallback(async () => {
    setError(null);
    try {
      const tokens = await oauthLogin();
      if (!tokens) return; // cancelled by the user
      tokensRef.current = tokens;
      await saveTokens(tokens);
      setUser(await fetchProfile(tokens.accessToken));
      setStatus('signedIn');
    } catch (err) {
      setError(err.message);
    }
  }, []);

  const logout = useCallback(async () => {
    await clearTokens();
    tokensRef.current = null;
    setUser(null);
    setStatus('signedOut');
  }, []);

  const continueAsGuest = useCallback(() => setStatus('guest'), []);

  const value = useMemo(
    () => ({ status, user, error, login, logout, continueAsGuest, getAccessToken }),
    [status, user, error, login, logout, continueAsGuest, getAccessToken]
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth must be used within an AuthProvider');
  return ctx;
}
```

<div class="tip">

**`useRef` for the tokens**: When a token changes, **no** screen needs to be redrawn — so it is not state. Screens ask for a token through `getAccessToken()` at the moment they need it.  
**One refresh at a time**: `refreshingRef` holds the Promise of the refresh that is "running". A second request waits for the **same** Promise — otherwise we would send two refreshes with the same refresh token.  
**Offline ≠ signed out**: If there is no network at startup, the user **stays** signed in. They are signed out only if Wikimedia **rejects** the tokens (`isAuthError`).

</div>

---

## Exercise 5: Login & profile screens

<div class="exercise">

**Goal**: A login screen with "Sign in with Wikimedia", "Continue as guest" and the team members; a Profile tab

**Steps**:
1. Create `screens/LoginScreen.js` and `screens/ProfileScreen.js`
2. Replace `App.js` (below): `AuthProvider` wraps **everything**, and `RootNavigator` shows different screens depending on `status`
3. Test the **whole** flow:
   - Sign in → approve on Wikimedia's page → back to the app → Profile with your name
   - **Fully close** the app and reopen it: are you still signed in?
   - Sign out → login screen → "Continue as guest" → Profile
4. **Token refresh**: temporarily change `EXPIRY_MARGIN_MS` to `24 * 60 * 60 * 1000` (every token "expires") and open Profile. Does it work? Change it back

</div>

```jsx
// screens/LoginScreen.js — sign in, guest, team members
import { useState } from 'react';
import { ActivityIndicator, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { useAuth } from '../context/AuthContext';
import { TEAM } from '../auth/config';

export default function LoginScreen() {
  const { login, continueAsGuest, error } = useAuth();
  const [busy, setBusy] = useState(false);

  const onLogin = async () => {
    setBusy(true);
    await login();
    setBusy(false);
  };

  return (
    <View style={styles.container}>
      <Text style={styles.logo}>🗺️</Text>
      <Text style={styles.title}>IonioPOI</Text>
      <Text style={styles.subtitle}>Points of interest from Wikimedia's open data</Text>

      <TouchableOpacity style={styles.primary} onPress={onLogin} disabled={busy}>
        {busy ? <ActivityIndicator color="white" /> : <Text style={styles.primaryText}>Sign in with Wikimedia</Text>}
      </TouchableOpacity>
      <TouchableOpacity style={styles.secondary} onPress={continueAsGuest}>
        <Text style={styles.secondaryText}>Continue as guest</Text>
      </TouchableOpacity>
      {error && <Text style={styles.error}>Sign-in failed: {error}</Text>}

      <View style={styles.team}>
        <Text style={styles.teamTitle}>Team</Text>
        {TEAM.map(m => (
          <Text key={m.am} style={styles.member}>{m.name} · {m.am}</Text>
        ))}
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', padding: 30, backgroundColor: '#f8f9fa' },
  logo: { fontSize: 56, textAlign: 'center' },
  title: { fontSize: 30, fontWeight: 'bold', textAlign: 'center', color: '#2c3e50' },
  subtitle: { fontSize: 14, textAlign: 'center', color: '#7f8c8d', marginTop: 6, marginBottom: 30 },
  primary: { backgroundColor: '#3366cc', padding: 15, borderRadius: 10, alignItems: 'center' },
  primaryText: { color: 'white', fontSize: 16, fontWeight: 'bold' },
  secondary: { padding: 15, alignItems: 'center', marginTop: 8 },
  secondaryText: { color: '#3366cc', fontSize: 15 },
  error: { color: '#e74c3c', textAlign: 'center', marginTop: 10 },
  team: { marginTop: 40, alignItems: 'center' },
  teamTitle: { fontSize: 13, color: '#95a5a6', marginBottom: 4 },
  member: { fontSize: 14, color: '#2c3e50' },
});
```

```jsx
// screens/ProfileScreen.js
import { ScrollView, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { useAuth } from '../context/AuthContext';
import { useCollection } from '../context/CollectionContext';

export default function ProfileScreen() {
  const { status, user, logout, login } = useAuth();
  const { count } = useCollection();

  if (status === 'guest') {
    return (
      <View style={styles.center}>
        <Text style={styles.guest}>You are a guest. Sign in for a profile and progress sync.</Text>
        <TouchableOpacity style={styles.primary} onPress={login}>
          <Text style={styles.primaryText}>Sign in with Wikimedia</Text>
        </TouchableOpacity>
      </View>
    );
  }

  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.avatar}>👤</Text>
      <Text style={styles.username}>{user?.username ?? '…'}</Text>
      {!user && <Text style={styles.muted}>Offline — your details will load later</Text>}
      {user && (
        <>
          <Text style={styles.muted}>Edits on the wikis: {user.editcount}</Text>
          <Text style={styles.muted}>Groups: {user.groups.join(', ')}</Text>
        </>
      )}

      <View style={styles.stat}>
        <Text style={styles.statNumber}>{count}</Text>
        <Text style={styles.statLabel}>collected POIs</Text>
      </View>

      <TouchableOpacity style={styles.logout} onPress={logout}>
        <Text style={styles.logoutText}>Sign out</Text>
      </TouchableOpacity>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { alignItems: 'center', padding: 30 },
  center: { flex: 1, justifyContent: 'center', padding: 30 },
  guest: { textAlign: 'center', color: '#7f8c8d', marginBottom: 20 },
  avatar: { fontSize: 64 },
  username: { fontSize: 24, fontWeight: 'bold', color: '#2c3e50', marginTop: 8 },
  muted: { color: '#7f8c8d', marginTop: 4 },
  stat: { marginTop: 30, alignItems: 'center' },
  statNumber: { fontSize: 40, fontWeight: 'bold', color: '#27ae60' },
  statLabel: { color: '#7f8c8d' },
  primary: { backgroundColor: '#3366cc', padding: 15, borderRadius: 10, alignItems: 'center' },
  primaryText: { color: 'white', fontSize: 16, fontWeight: 'bold' },
  logout: { marginTop: 40, padding: 12 },
  logoutText: { color: '#e74c3c', fontSize: 16 },
});
```

<details>
<summary>App.js (full)</summary>

```jsx
// App.js
import { ActivityIndicator, View } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { Ionicons } from '@expo/vector-icons';
import HomeScreen from './screens/HomeScreen';
import MapScreen from './screens/MapScreen';
import ListScreen from './screens/ListScreen';
import PoiScreen from './screens/PoiScreen';
import LoginScreen from './screens/LoginScreen';
import ProfileScreen from './screens/ProfileScreen';
import { AuthProvider, useAuth } from './context/AuthContext';
import { LocationProvider } from './context/LocationContext';
import { CollectionProvider } from './context/CollectionContext';
import { PoisProvider } from './context/PoisContext';

const Stack = createNativeStackNavigator();
const Tab = createBottomTabNavigator();

const icon = name => ({ color, size }) => <Ionicons name={name} color={color} size={size} />;

function Tabs() {
  return (
    <Tab.Navigator>
      <Tab.Screen name="Home" component={HomeScreen} options={{ title: 'Home', tabBarIcon: icon('home') }} />
      <Tab.Screen name="Map" component={MapScreen} options={{ title: 'Map', tabBarIcon: icon('map') }} />
      <Tab.Screen name="List" component={ListScreen} options={{ title: 'Nearby', tabBarIcon: icon('list') }} />
      <Tab.Screen name="Profile" component={ProfileScreen} options={{ title: 'Profile', tabBarIcon: icon('person') }} />
    </Tab.Navigator>
  );
}

function RootNavigator() {
  const { status } = useAuth();

  if (status === 'loading') {
    return (
      <View style={{ flex: 1, justifyContent: 'center' }}>
        <ActivityIndicator size="large" color="#3366cc" />
      </View>
    );
  }

  // Different screens depending on the status — no navigate() on login/logout
  return (
    <Stack.Navigator>
      {status === 'signedOut' ? (
        <Stack.Screen name="Login" component={LoginScreen} options={{ headerShown: false }} />
      ) : (
        <>
          <Stack.Screen name="Tabs" component={Tabs} options={{ headerShown: false }} />
          <Stack.Screen
            name="Poi"
            component={PoiScreen}
            options={({ route }) => ({ title: route.params.title ?? 'POI' })}
          />
        </>
      )}
    </Stack.Navigator>
  );
}

export default function App() {
  return (
    <AuthProvider>
      <LocationProvider>
        <PoisProvider>
          <CollectionProvider>
            <NavigationContainer>
              <RootNavigator />
            </NavigationContainer>
          </CollectionProvider>
        </PoisProvider>
      </LocationProvider>
    </AuthProvider>
  );
}
```

</details>

<div class="tip">

**Conditions instead of `navigate()`**: On login / logout we do **not** call `navigation.navigate('Login')`. `RootNavigator` shows a **different set of screens** depending on `status` — React Navigation switches screens by itself, and the user cannot go "back" to the login screen with the back button.  
**Guest**: Browsing POIs does **not** require signing in — users should be able to see the app before giving anything.

</div>

**Questions**:
1. Tap "Sign in" and then close the browser without signing in. What does `login()` return? What does the user see?
2. On Wikimedia's approval page, which rights does your app ask for? Why is it good that they are so few?

---

## Exercise 6: Security tests

<div class="exercise">

**Goal**: See that the protection mechanisms work

**Steps**:
1. Temporarily change `CLIENT_ID` to a wrong value. What message does Wikimedia show?
2. Temporarily, in `login()`, change `code_verifier: verifier` to `code_verifier: 'wrong'`. What does `/access_token` answer?
3. Open [Special:OAuthManageMyGrants](https://meta.wikimedia.org/wiki/Special:OAuthManageMyGrants) and **revoke** your app's access. Reopen the app: what happens?

</div>

---

## Exercise 7 (optional): Progress sync without a backend

<div class="exercise">

**Goal**: Collected POIs are stored **in the user's account** at Wikimedia, so they find them on another device too

**Steps**:
1. Your consumer also needs the right **"Edit your user preferences and JSON configuration"** (`editmyoptions`). Propose a **new** consumer with it (it will wait for approval, but its creator can test it right away)
2. Create `api/progress.js`
3. In `CollectionContext`, add a `MERGE` action (below)
4. In `ProfileScreen`, add a "☁️ Sync progress" button (below)
5. Check in, sync, sign out, close the app, sign in again and sync: did your collection come back?

</div>

```js
// api/progress.js — the user's progress in their own account (action=options), with no backend of our own
import { META_API } from '../auth/config';
import { USER_AGENT } from '../utils/wikimedia';

// A personal preference: only the user can see it. The name MUST start with "userjs-"
const OPTION = 'userjs-ioniopoi';

async function api(accessToken, params, method = 'GET') {
  const body = new URLSearchParams({ format: 'json', formatversion: '2', ...params }).toString();
  const res = await fetch(method === 'GET' ? `${META_API}?${body}` : META_API, {
    method,
    headers: {
      Authorization: `Bearer ${accessToken}`,
      'User-Agent': USER_AGENT,
      ...(method === 'POST' && { 'Content-Type': 'application/x-www-form-urlencoded' }),
    },
    body: method === 'POST' ? body : undefined,
  });
  const json = await res.json();
  if (json.error) throw new Error(json.error.info);
  return json;
}

export async function loadProgress(accessToken) {
  const json = await api(accessToken, { action: 'query', meta: 'userinfo', uiprop: 'options' });
  const raw = json.query.userinfo.options?.[OPTION];
  return raw ? JSON.parse(raw) : {};
}

export async function saveProgress(accessToken, progress) {
  // Every change to the account needs a CSRF token
  const tokens = await api(accessToken, { action: 'query', meta: 'tokens', type: 'csrf' });
  await api(accessToken, {
    action: 'options',
    optionname: OPTION,
    optionvalue: JSON.stringify(progress),
    token: tokens.query.tokens.csrftoken,
  }, 'POST');
}
```

```jsx
// context/CollectionContext.js — additions
// ...in the reducer
case 'MERGE':
  // Merge with the progress from another device — keep the EARLIEST check-in of each POI
  return Object.fromEntries(
    [...new Set([...Object.keys(state), ...Object.keys(action.payload)])].map(id => [
      id,
      Math.min(state[id] ?? Infinity, action.payload[id] ?? Infinity),
    ])
  );
// ...in the value
merge: remote => dispatch({ type: 'MERGE', payload: remote }),
```

```jsx
// screens/ProfileScreen.js — additions
import { useState } from 'react';
import { loadProgress, saveProgress } from '../api/progress';
// ...
const { status, user, logout, login, getAccessToken } = useAuth();
const { count, collected, merge } = useCollection();
const [syncMessage, setSyncMessage] = useState(null);

const sync = async () => {
  try {
    setSyncMessage('Syncing...');
    const token = await getAccessToken();
    const remote = await loadProgress(token);
    const all = { ...remote.collected, ...collected };
    merge(remote.collected ?? {});
    await saveProgress(token, { collected: all });
    setSyncMessage(`✅ ${Object.keys(all).length} POIs in your account`);
  } catch (err) {
    setSyncMessage(`Error: ${err.message}`);
  }
};
// ...in the JSX, before Sign out
<TouchableOpacity style={styles.primary} onPress={sync}>
  <Text style={styles.primaryText}>☁️ Sync progress</Text>
</TouchableOpacity>
{syncMessage && <Text style={styles.muted}>{syncMessage}</Text>}
```

<div class="tip">

**`userjs-…`**: Personal preferences defined by an app. **Only** the user can see them (and the app, with their permission) — they are not public. Keep them **small** (a few KB).  
**CSRF token**: Every change to the account (`POST`) needs a token from `meta=tokens` — the same mechanism as every edit on Wikipedia.  
**Who wins?** Two devices with different progress: here we keep the **union** of the collections. Think about the assignment's points and badges.

</div>

---

## 🎯 Bonus Challenge A: Automatic sync

Sync automatically after every check-in (only if the user is signed in). Careful: without a connection the check-in must **succeed** locally — the sync happens later.

## 🎯 Bonus Challenge B: The collection "survives" locally

Store `CollectionContext`'s `collected` in AsyncStorage (Lab 07) so it isn't lost when the app closes — even for guests.

---

## Common Troubleshooting Issues

### Issue 1: "Client authentication failed" / `invalid_client`
- Wrong `CLIENT_ID`, or the consumer was registered as **confidential** (it must be non-confidential)

### Issue 2: Wikimedia says the callback / `redirect_uri` doesn't match
- `REDIRECT_URI` in `auth/config.js` must be **exactly** the same as the consumer's callback URL (including the trailing `/`)

### Issue 3: After approval the browser stays on the bridge page and doesn't return to the app
- Tap the "Open the app" button (some browsers require a user "tap")
- The page says "Invalid request": the `state` doesn't contain an `exp://…` address — check `login()`

### Issue 4: "Wrong state — possible CSRF attack"
- You started two sign-ins at the same time, or the app reloaded while you were on the sign-in page. Try again

### Issue 5: After some hours, Profile shows an `HTTP 401` / `403` error
- The access token expired and was not refreshed: all requests must get their token from `getAccessToken()`, not from a stored variable

### Issue 6: An `expo-secure-store` error in the browser
- It is not supported on the web — test on a phone

### Issue 7: `permissiondenied` / `mwoauth-invalid-authorization` on `action=options`
- The consumer doesn't have the `editmyoptions` right, or you signed in with an account that is not the creator of a **not yet approved** consumer

---

## Checklist

**OAuth**:
- [ ] A consumer at Wikimedia: OAuth 2.0, **non-confidential**, only the necessary rights
- [ ] Sign-in with PKCE (`S256`) and a `state` check
- [ ] No secret / token in the code or on GitHub

**Tokens**:
- [ ] Tokens in `expo-secure-store` — not in AsyncStorage
- [ ] The sign-in "survives" when the app closes
- [ ] Refresh with the refresh token before the access token expires
- [ ] Sign-out deletes the tokens; revocation at Wikimedia → login screen

**Screens**:
- [ ] Sign in with Wikimedia, "Continue as guest", team members with student IDs
- [ ] Profile: Wikimedia username, number of collected POIs
- [ ] (Optional) Progress sync with `action=options`

---
