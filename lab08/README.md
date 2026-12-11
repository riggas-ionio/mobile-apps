# React Native Lab Exercises 8
## Εργαστηριακές Ασκήσεις: Σύνδεση με Wikimedia (OAuth 2.0 + PKCE)

**Προαπαιτούμενα**: Ολοκληρωμένο το [Lab 07](../lab07/README.md) — το `poiapp` φέρνει POIs από τα APIs της Wikimedia, με cache.  
Λογαριασμός στη Wikimedia (ο ίδιος για Wikipedia, Wikidata, Commons). Αν δεν έχετε: [δημιουργία λογαριασμού](https://meta.wikimedia.org/wiki/Special:CreateAccount).

**Στόχοι του εργαστηρίου**:
- ✅ **OAuth 2.0 Authorization Code flow με PKCE** — σύνδεση **χωρίς** client secret και **χωρίς** δικό μας backend
- ✅ Καταχώριση εφαρμογής (**OAuth consumer**) στη Wikimedia
- ✅ Ασφαλής browser με **`expo-web-browser`**, PKCE με **`expo-crypto`**
- ✅ Αποθήκευση tokens στο **Keychain / Keystore** με **`expo-secure-store`**
- ✅ **Ανανέωση** του access token με το refresh token
- ✅ `AuthContext`, οθόνη σύνδεσης, **επισκέπτης**, προφίλ, αποσύνδεση
- ✅ (Προαιρετικά) **Συγχρονισμός προόδου** στον λογαριασμό του χρήστη με `action=options`

Τελικό αποτέλεσμα: η εφαρμογή ανοίγει με οθόνη **«Σύνδεση με Wikimedia» / «Συνέχεια ως επισκέπτης»** και τα μέλη της ομάδας. Μετά τη σύνδεση, το tab **Προφίλ** δείχνει το όνομα χρήστη της Wikimedia — και η σύνδεση "επιζεί" όταν κλείσετε και ξανανοίξετε την εφαρμογή.

---

## Άσκηση 0: Εγκατάσταση

```bash
cd ~/ReactNativeLab/poiapp
npx expo install expo-secure-store expo-web-browser expo-crypto expo-linking
npx expo start
```

| Package | Ρόλος |
|---|---|
| `expo-web-browser` | Ανοίγει τη σελίδα σύνδεσης σε **ασφαλή** browser του συστήματος (ASWebAuthenticationSession / Custom Tabs) |
| `expo-crypto` | Τυχαίοι αριθμοί & SHA-256 για το PKCE |
| `expo-linking` | Η διεύθυνση (URL) στην οποία επιστρέφει ο browser στην εφαρμογή |
| `expo-secure-store` | Κρυπτογραφημένη αποθήκευση: Keychain (iOS), Keystore (Android) |

<div class="tip">

**Web**: Το `expo-secure-store` **δεν** λειτουργεί στο web. Δοκιμάστε σε κινητό με Expo Go.

</div>

---

## Θεωρία: OAuth 2.0 με PKCE σε κινητό χωρίς backend

```
 Εφαρμογή                    Browser                          meta.wikimedia.org
    │ 1. verifier (τυχαίο)       │                                     │
    │    challenge = SHA256(v)   │                                     │
    │──2. /authorize?client_id&challenge&state ──────────────────────▶│
    │                            │◀── 3. ο χρήστης συνδέεται & εγκρίνει │
    │                            │◀── 4. redirect: ?code=…&state=… ────│
    │◀── 5. επιστροφή στην εφαρμογή (μέσω της σελίδας-γέφυρας)        │
    │──6. POST /access_token  code + verifier ───────────────────────▶│
    │◀── 7. access_token (+ refresh_token) ───────────────────────────│
    │──8. GET /resource/profile   Authorization: Bearer … ───────────▶│
```

| Έννοια | Σημασία |
|---|---|
| **Client ID** | Το "όνομα" της εφαρμογής σας στη Wikimedia. **Δεν** είναι μυστικό |
| **Client secret** | Μυστικό κλειδί — **όχι** σε κινητή εφαρμογή: όποιος κατεβάσει την εφαρμογή θα μπορούσε να το εξάγει. Γι' αυτό: consumer **μη εμπιστευτικός** (non-confidential) |
| **PKCE** | Αντί για secret: η εφαρμογή φτιάχνει ένα τυχαίο **verifier** και στέλνει μόνο το **SHA-256** του. Στο βήμα 6 δείχνει το verifier — μόνο αυτή το ξέρει. Ένα κλεμμένο `code` είναι **άχρηστο** |
| **state** | Τυχαίο κείμενο που πρέπει να επιστρέψει **ίδιο** — προστασία από CSRF |
| **Access token** | "Κλειδί" για τα APIs, **σύντομης** διάρκειας |
| **Refresh token** | Φέρνει νέο access token χωρίς να ξανασυνδεθεί ο χρήστης. **Μακράς** διάρκειας → ό,τι πιο πολύτιμο έχετε |

**Γιατί "σελίδα-γέφυρα";** Στο Expo Go η διεύθυνση επιστροφής είναι κάτι σαν `exp://192.168.1.5:8081/--/oauth` — διαφορετική σε κάθε υπολογιστή και δίκτυο, ενώ η Wikimedia θέλει **σταθερό** callback URL (και προτιμά HTTPS). Λύση: δηλώνουμε ως callback μια **σταθερή HTTPS σελίδα** (`oauth-redirect/index.html` αυτού του φακέλου) που απλά "προωθεί" το `code` και το `state` πίσω στην εφαρμογή. Η διεύθυνση της εφαρμογής ταξιδεύει μέσα στο `state`.

---

## Άσκηση 1: Καταχώριση εφαρμογής (OAuth consumer)

<div class="exercise">

**Στόχος**: Ένα **client ID** για την εφαρμογή σας

**Βήματα**:
1. Συνδεθείτε στο [meta.wikimedia.org](https://meta.wikimedia.org) και ανοίξτε το [Special:OAuthConsumerRegistration/propose/oauth2](https://meta.wikimedia.org/wiki/Special:OAuthConsumerRegistration/propose/oauth2)
2. Συμπληρώστε:
   - **Application name**: π.χ. `IonioPOI team07 (Ionian University course project)`
   - **Application description**: σύντομη περιγραφή — ότι είναι εργασία μαθήματος, τι κάνει
   - **This consumer is for use only by …** (owner-only): **ΟΧΙ** — αλλιώς δεν υπάρχει ροή σύνδεσης
   - **OAuth "callback" URL**: η διεύθυνση της σελίδας-γέφυρας που σας έδωσαν οι διδάσκοντες (π.χ. `https://riggas-ionio.github.io/mobile-apps/oauth/`)
   - **Client is confidential**: **ΟΧΙ** (κενό) — η εφαρμογή δεν μπορεί να κρατήσει μυστικό
   - **Types of grants / Applicable grants**: **User identity verification only** (μόνο ταυτοποίηση)
3. Υποβάλετε και αντιγράψτε το **client ID** (το client secret δεν το χρειάζεστε)
4. Γράψτε το `auth/config.js` (παρακάτω) με το client ID σας και τα μέλη της ομάδας

</div>

```js
// auth/config.js — ρυθμίσεις OAuth (από τη σελίδα του consumer στο meta.wikimedia.org)
export const CLIENT_ID = 'ΒΑΛΤΕ_ΕΔΩ_ΤΟ_CLIENT_ID';

// Η σελίδα "επιστροφής" (HTTPS) που δηλώσατε ως callback URL στον consumer
export const REDIRECT_URI = 'https://riggas-ionio.github.io/mobile-apps/oauth/';

export const OAUTH = 'https://meta.wikimedia.org/w/rest.php/oauth2';
export const META_API = 'https://meta.wikimedia.org/w/api.php';

// Εμφανίζονται στην οθόνη σύνδεσης
export const TEAM = [
  { name: 'Ονοματεπώνυμο 1', am: 'inf20xx001' },
  { name: 'Ονοματεπώνυμο 2', am: 'inf20xx002' },
];
```

<div class="tip">

**Έγκριση**: Οι consumers που ζητούν **μόνο ταυτοποίηση** εγκρίνονται **αυτόματα**. Για περισσότερα δικαιώματα (π.χ. `editmyoptions` στην προαιρετική Άσκηση 7) ο consumer περιμένει έγκριση από τους OAuth admins — αλλά **ο δημιουργός του** μπορεί να τον χρησιμοποιήσει από την πρώτη στιγμή για δοκιμές.  
**Τι ΔΕΝ βάζουμε ποτέ σε κώδικα / GitHub**: client secret, tokens, κωδικούς. Το client ID επιτρέπεται — είναι δημόσιο.  
**Η σελίδα-γέφυρα** (`oauth-redirect/index.html`) είναι μια απλή στατική σελίδα (π.χ. στο GitHub Pages). Διαβάστε τον κώδικά της: προωθεί **μόνο** σε `exp://` ή σε scheme τύπου `gr.ionio.poiapp://`.

</div>

---

## Άσκηση 2: Η ροή OAuth με PKCE

<div class="exercise">

**Στόχος**: Μια συνάρτηση `login()` που ανοίγει τη σελίδα σύνδεσης της Wikimedia και επιστρέφει tokens

**Βήματα**:
1. Δημιουργήστε φάκελο `auth/` και το `auth/oauth.js`
2. Αντιστοιχίστε κάθε κομμάτι του κώδικα σε ένα βήμα του διαγράμματος της Θεωρίας
3. Προσωρινά, πριν από το `openAuthSessionAsync`, κάντε `console.log(returnUrl, authUrl)`. Τι διεύθυνση επιστροφής έχετε; Αλλάζει αν συνδεθείτε σε άλλο Wi-Fi;

</div>

```js
// auth/oauth.js — OAuth 2.0 Authorization Code + PKCE με τη Wikimedia
import * as WebBrowser from 'expo-web-browser';
import * as Linking from 'expo-linking';
import * as Crypto from 'expo-crypto';
import { CLIENT_ID, OAUTH, REDIRECT_URI } from './config';
import { USER_AGENT } from '../utils/wikimedia';

// base64 → base64url (χωρίς + / =), όπως απαιτεί το PKCE
const toBase64Url = b64 => b64.replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

const randomString = bytes =>
  toBase64Url(btoa(String.fromCharCode(...Crypto.getRandomBytes(bytes))));

// PKCE: ένα τυχαίο "μυστικό" (verifier) και το SHA-256 του (challenge)
async function createPkce() {
  const verifier = randomString(32);
  const hash = await Crypto.digestStringAsync(Crypto.CryptoDigestAlgorithm.SHA256, verifier, {
    encoding: Crypto.CryptoEncoding.BASE64,
  });
  return { verifier, challenge: toBase64Url(hash) };
}

// Κοινό για "code → tokens" και "refresh token → tokens"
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
    err.isAuthError = true; // ο server απέρριψε τα στοιχεία μας (όχι πρόβλημα δικτύου)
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

  // Πού θα επιστρέψει ο browser: στο Expo Go είναι π.χ. exp://192.168.1.5:8081/--/oauth
  const returnUrl = Linking.createURL('oauth');
  // state = τυχαίο κομμάτι (κατά του CSRF) + η διεύθυνση επιστροφής για τη σελίδα-γέφυρα
  const state = `${randomString(16)}.${toBase64Url(btoa(returnUrl))}`;

  const authUrl = `${OAUTH}/authorize?${new URLSearchParams({
    response_type: 'code',
    client_id: CLIENT_ID,
    redirect_uri: REDIRECT_URI,
    state,
    code_challenge: challenge,
    code_challenge_method: 'S256',
  })}`;

  // Ανοίγει ασφαλή browser· κλείνει μόλις ανοίξει ένα URL που ξεκινά με returnUrl
  // preferEphemeralSession: καθαρή συνεδρία χωρίς παλιά cookies του Safari (iOS)
  const result = await WebBrowser.openAuthSessionAsync(authUrl, returnUrl, {
    preferEphemeralSession: true,
  });
  if (result.type !== 'success') return null; // ο χρήστης έκλεισε τον browser

  const { queryParams } = Linking.parse(result.url);
  if (queryParams.state !== state) throw new Error('Λάθος state — πιθανή επίθεση CSRF');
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

// Στοιχεία χρήστη — το access token πάει ΠΑΝΤΑ στο header, ποτέ στο URL
export async function fetchProfile(accessToken) {
  const res = await fetch(`${OAUTH}/resource/profile`, {
    headers: { Authorization: `Bearer ${accessToken}`, 'User-Agent': USER_AGENT },
  });
  if (!res.ok) {
    const err = new Error(`HTTP ${res.status}`);
    err.isAuthError = res.status === 401 || res.status === 403; // άκυρο / ληγμένο token
    throw err;
  }
  return res.json(); // { username, editcount, groups, registered, ... }
}
```

<div class="tip">

**`openAuthSessionAsync(authUrl, returnUrl, { preferEphemeralSession: true })`**: Ανοίγει έναν browser του **συστήματος** (όχι WebView!). Με το `preferEphemeralSession` το iOS ανοίγει **καθαρή** συνεδρία, χωρίς τα cookies του Safari· αλλιώς, παλιά cookies της Wikimedia μπορεί να χαλάσουν τη σύνδεση με σφάλμα `invalid returnUrlToken`. Το τίμημα: ο χρήστης πληκτρολογεί τον κωδικό του σε κάθε σύνδεση (στο Android η επιλογή αγνοείται). Η εφαρμογή **δεν** βλέπει ποτέ τον κωδικό του χρήστη. Ο browser κλείνει μόλις ανοίξει ένα URL που ξεκινά με `returnUrl`.  
**`Linking.createURL('oauth')`**: Στο Expo Go → `exp://<IP>:8081/--/oauth`. Σε δικό σας build (development build / APK) → `<scheme>://oauth`, με το `scheme` του `app.json` (π.χ. `"scheme": "gr.ionio.poiapp"`).  
**Το token στο header**: `Authorization: Bearer …`, **ποτέ** στο URL — τα URLs καταγράφονται σε logs και ιστορικό.

</div>

**Ερωτήσεις**:
1. Κάποιος "κλέβει" το `code` από τη σελίδα-γέφυρα. Τι του λείπει για να πάρει token;
2. Γιατί ελέγχουμε ότι το `state` που επέστρεψε είναι **ίδιο** με αυτό που στείλαμε;

---

## Άσκηση 3: Ασφαλής αποθήκευση tokens

<div class="exercise">

**Στόχος**: Τα tokens αποθηκεύονται κρυπτογραφημένα και "επιζούν" όταν κλείνει η εφαρμογή

**Βήματα**:
1. Δημιουργήστε το `auth/tokenStore.js`
2. Συγκρίνετε με το `utils/cache.js` του Lab 07: γιατί **όχι** AsyncStorage εδώ;

</div>

```js
// auth/tokenStore.js — tokens στο Keychain (iOS) / Keystore (Android)
import * as SecureStore from 'expo-secure-store';

// Ξεχωριστά κλειδιά: το SecureStore προτείνει τιμές έως ~2 KB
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
| Κρυπτογράφηση | ❌ Απλό αρχείο | ✅ Keychain / Keystore |
| Μέγεθος | Μεγάλα δεδομένα (cache) | Μικρές τιμές (~2 KB) |
| Για | Cache, ρυθμίσεις, πρόοδος | **Tokens**, κωδικοί, κλειδιά |

</div>

---

## Άσκηση 4: AuthContext

<div class="exercise">

**Στόχος**: Ένα `AuthContext` γνωρίζει αν ο χρήστης είναι συνδεδεμένος ή επισκέπτης, και δίνει **πάντα έγκυρο** access token

**Βήματα**:
1. Δημιουργήστε το `context/AuthContext.js`
2. Εντοπίστε τις 4 καταστάσεις (`status`) και πότε αλλάζει η καθεμία
3. Μελετήστε το `getAccessToken()`: τι γίνεται αν δύο οθόνες το καλέσουν ταυτόχρονα με ληγμένο token;

</div>

```jsx
// context/AuthContext.js — ποιος είναι συνδεδεμένος, και ένα έγκυρο access token όποτε χρειαστεί
import { createContext, useCallback, useContext, useEffect, useMemo, useRef, useState } from 'react';
import { fetchProfile, login as oauthLogin, refreshTokens } from '../auth/oauth';
import { clearTokens, loadTokens, saveTokens } from '../auth/tokenStore';

const AuthContext = createContext(null);
const EXPIRY_MARGIN_MS = 60 * 1000; // ανανέωση 1 λεπτό ΠΡΙΝ λήξει

export function AuthProvider({ children }) {
  // 'loading' → 'signedOut' | 'guest' | 'signedIn'
  const [status, setStatus] = useState('loading');
  const [user, setUser] = useState(null);
  const [error, setError] = useState(null);
  const tokensRef = useRef(null);        // τα tokens ΔΕΝ χρειάζονται re-render
  const refreshingRef = useRef(null);    // ένα refresh τη φορά

  // Επιστρέφει έγκυρο access token — το ανανεώνει αν λήγει
  const getAccessToken = useCallback(async () => {
    const tokens = tokensRef.current;
    if (!tokens) throw new Error('Δεν είστε συνδεδεμένοι');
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

  // Στην εκκίνηση: υπάρχουν αποθηκευμένα tokens;
  useEffect(() => {
    (async () => {
      tokensRef.current = await loadTokens();
      if (!tokensRef.current) return setStatus('signedOut');
      setStatus('signedIn'); // συνδεδεμένος — ακόμα και χωρίς δίκτυο
      try {
        setUser(await fetchProfile(await getAccessToken()));
      } catch (err) {
        if (err.isAuthError) {
          // το refresh token έληξε ή ανακλήθηκε → ξανά σύνδεση
          await clearTokens();
          tokensRef.current = null;
          setStatus('signedOut');
        }
        // αλλιώς: απλώς δεν υπάρχει σύνδεση — θα ξαναδοκιμάσουμε αργότερα
      }
    })();
  }, [getAccessToken]);

  const login = useCallback(async () => {
    setError(null);
    try {
      const tokens = await oauthLogin();
      if (!tokens) return; // ακυρώθηκε από τον χρήστη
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
  if (!ctx) throw new Error('useAuth πρέπει να χρησιμοποιείται μέσα σε AuthProvider');
  return ctx;
}
```

<div class="tip">

**`useRef` για τα tokens**: Όταν αλλάζει ένα token, **καμία** οθόνη δεν χρειάζεται να ξαναζωγραφιστεί — άρα δεν είναι state. Οι οθόνες ζητούν token μέσω του `getAccessToken()` τη στιγμή που το χρειάζονται.  
**Ένα refresh τη φορά**: Το `refreshingRef` κρατάει το Promise του refresh που "τρέχει". Ένα δεύτερο αίτημα περιμένει το **ίδιο** Promise — αλλιώς θα στέλναμε δύο refresh με το ίδιο refresh token.  
**Offline ≠ αποσύνδεση**: Αν στην εκκίνηση δεν υπάρχει δίκτυο, ο χρήστης **μένει** συνδεδεμένος. Αποσυνδέεται μόνο αν η Wikimedia **απορρίψει** τα tokens (`isAuthError`).

</div>

---

## Άσκηση 5: Οθόνες σύνδεσης & προφίλ

<div class="exercise">

**Στόχος**: Οθόνη σύνδεσης με «Σύνδεση με Wikimedia», «Συνέχεια ως επισκέπτης» και τα μέλη της ομάδας· tab Προφίλ

**Βήματα**:
1. Δημιουργήστε τα `screens/LoginScreen.js` και `screens/ProfileScreen.js`
2. Αντικαταστήστε το `App.js` (παρακάτω): ο `AuthProvider` τυλίγει **τα πάντα**, και ο `RootNavigator` δείχνει διαφορετικές οθόνες ανάλογα με το `status`
3. Δοκιμάστε **όλη** τη ροή:
   - Σύνδεση → εγκρίνετε στη σελίδα της Wikimedia → επιστροφή στην εφαρμογή → Προφίλ με το όνομά σας
   - **Κλείστε εντελώς** την εφαρμογή και ξανανοίξτε την: είστε ακόμα συνδεδεμένοι;
   - Αποσύνδεση → οθόνη σύνδεσης → «Συνέχεια ως επισκέπτης» → Προφίλ
4. **Ανανέωση token**: προσωρινά αλλάξτε το `EXPIRY_MARGIN_MS` σε `24 * 60 * 60 * 1000` (κάθε token "λήγει") και ανοίξτε το Προφίλ. Λειτουργεί; Επαναφέρετε το

</div>

```jsx
// screens/LoginScreen.js — σύνδεση, επισκέπτης, μέλη της ομάδας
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
      <Text style={styles.subtitle}>Σημεία ενδιαφέροντος από τα ανοιχτά δεδομένα της Wikimedia</Text>

      <TouchableOpacity style={styles.primary} onPress={onLogin} disabled={busy}>
        {busy ? <ActivityIndicator color="white" /> : <Text style={styles.primaryText}>Σύνδεση με Wikimedia</Text>}
      </TouchableOpacity>
      <TouchableOpacity style={styles.secondary} onPress={continueAsGuest}>
        <Text style={styles.secondaryText}>Συνέχεια ως επισκέπτης</Text>
      </TouchableOpacity>
      {error && <Text style={styles.error}>Η σύνδεση απέτυχε: {error}</Text>}

      <View style={styles.team}>
        <Text style={styles.teamTitle}>Ομάδα</Text>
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
        <Text style={styles.guest}>Είστε επισκέπτης. Συνδεθείτε για προφίλ και συγχρονισμό προόδου.</Text>
        <TouchableOpacity style={styles.primary} onPress={login}>
          <Text style={styles.primaryText}>Σύνδεση με Wikimedia</Text>
        </TouchableOpacity>
      </View>
    );
  }

  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.avatar}>👤</Text>
      <Text style={styles.username}>{user?.username ?? '…'}</Text>
      {!user && <Text style={styles.muted}>Χωρίς σύνδεση — τα στοιχεία θα φορτώσουν αργότερα</Text>}
      {user && (
        <>
          <Text style={styles.muted}>Επεξεργασίες στα wikis: {user.editcount}</Text>
          <Text style={styles.muted}>Ομάδες: {user.groups.join(', ')}</Text>
        </>
      )}

      <View style={styles.stat}>
        <Text style={styles.statNumber}>{count}</Text>
        <Text style={styles.statLabel}>συλλεγμένα POIs</Text>
      </View>

      <TouchableOpacity style={styles.logout} onPress={logout}>
        <Text style={styles.logoutText}>Αποσύνδεση</Text>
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
<summary>App.js (πλήρες)</summary>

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
      <Tab.Screen name="Home" component={HomeScreen} options={{ title: 'Αρχική', tabBarIcon: icon('home') }} />
      <Tab.Screen name="Map" component={MapScreen} options={{ title: 'Χάρτης', tabBarIcon: icon('map') }} />
      <Tab.Screen name="List" component={ListScreen} options={{ title: 'Κοντά μου', tabBarIcon: icon('list') }} />
      <Tab.Screen name="Profile" component={ProfileScreen} options={{ title: 'Προφίλ', tabBarIcon: icon('person') }} />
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

  // Διαφορετικές οθόνες ανάλογα με την κατάσταση — όχι navigate() στο login/logout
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

**Συνθήκες αντί για `navigate()`**: Στο login / logout **δεν** κάνουμε `navigation.navigate('Login')`. Ο `RootNavigator` δείχνει **άλλο σύνολο οθονών** ανάλογα με το `status` — το React Navigation αλλάζει μόνο του οθόνη, και ο χρήστης δεν μπορεί να γυρίσει "πίσω" στην οθόνη σύνδεσης με το back.  
**Επισκέπτης**: Η περιήγηση στα POIs **δεν** χρειάζεται σύνδεση — ο χρήστης πρέπει να μπορεί να δει την εφαρμογή πριν δώσει οτιδήποτε.

</div>

**Ερωτήσεις**:
1. Πατήστε «Σύνδεση» και μετά κλείστε τον browser χωρίς να συνδεθείτε. Τι επιστρέφει το `login()`; Τι βλέπει ο χρήστης;
2. Στη σελίδα έγκρισης της Wikimedia, ποια δικαιώματα ζητάει η εφαρμογή σας; Γιατί είναι καλό να είναι τόσο λίγα;

---

## Άσκηση 6: Δοκιμές ασφάλειας

<div class="exercise">

**Στόχος**: Να δείτε ότι οι μηχανισμοί προστασίας δουλεύουν

**Βήματα**:
1. Αλλάξτε προσωρινά το `CLIENT_ID` σε λάθος τιμή. Τι μήνυμα δείχνει η Wikimedia;
2. Προσωρινά, στο `login()`, αλλάξτε το `code_verifier: verifier` σε `code_verifier: 'λάθος'`. Τι απαντά το `/access_token`;
3. Ανοίξτε το [Special:OAuthManageMyGrants](https://meta.wikimedia.org/wiki/Special:OAuthManageMyGrants) και **ανακαλέστε** την πρόσβαση της εφαρμογής σας. Ξανανοίξτε την εφαρμογή: τι γίνεται;

</div>

---

## Άσκηση 7 (προαιρετική): Συγχρονισμός προόδου χωρίς backend

<div class="exercise">

**Στόχος**: Τα συλλεγμένα POIs αποθηκεύονται **στον λογαριασμό** του χρήστη στη Wikimedia, ώστε να τα βρει και σε άλλη συσκευή

**Βήματα**:
1. Στον consumer σας χρειάζεται επιπλέον το δικαίωμα **«Edit your user preferences and JSON configuration»** (`editmyoptions`). Προτείνετε **νέο** consumer με αυτό (θα περιμένει έγκριση, αλλά ο δημιουργός του μπορεί να τον δοκιμάσει αμέσως)
2. Δημιουργήστε το `api/progress.js`
3. Στο `CollectionContext` προσθέστε action `MERGE` (παρακάτω)
4. Στο `ProfileScreen` προσθέστε κουμπί «☁️ Συγχρονισμός προόδου» (παρακάτω)
5. Κάντε check-in, συγχρονίστε, αποσυνδεθείτε, κλείστε την εφαρμογή, ξανασυνδεθείτε και συγχρονίστε: επανήλθε η συλλογή;

</div>

```js
// api/progress.js — η πρόοδος του χρήστη στον λογαριασμό του (action=options), χωρίς δικό μας backend
import { META_API } from '../auth/config';
import { USER_AGENT } from '../utils/wikimedia';

// Προσωπική ρύθμιση: μόνο ο ίδιος ο χρήστης τη βλέπει. Το όνομα ΠΡΕΠΕΙ να ξεκινά με "userjs-"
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
  // Κάθε αλλαγή στον λογαριασμό χρειάζεται CSRF token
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
// context/CollectionContext.js — προσθήκες
// ...στον reducer
case 'MERGE':
  // Ένωση με την πρόοδο από άλλη συσκευή — κρατάμε το ΠΙΟ ΠΑΛΙΟ check-in κάθε POI
  return Object.fromEntries(
    [...new Set([...Object.keys(state), ...Object.keys(action.payload)])].map(id => [
      id,
      Math.min(state[id] ?? Infinity, action.payload[id] ?? Infinity),
    ])
  );
// ...στο value
merge: remote => dispatch({ type: 'MERGE', payload: remote }),
```

```jsx
// screens/ProfileScreen.js — προσθήκες
import { useState } from 'react';
import { loadProgress, saveProgress } from '../api/progress';
// ...
const { status, user, logout, login, getAccessToken } = useAuth();
const { count, collected, merge } = useCollection();
const [syncMessage, setSyncMessage] = useState(null);

const sync = async () => {
  try {
    setSyncMessage('Συγχρονισμός...');
    const token = await getAccessToken();
    const remote = await loadProgress(token);
    const all = { ...remote.collected, ...collected };
    merge(remote.collected ?? {});
    await saveProgress(token, { collected: all });
    setSyncMessage(`✅ ${Object.keys(all).length} POIs στον λογαριασμό σας`);
  } catch (err) {
    setSyncMessage(`Σφάλμα: ${err.message}`);
  }
};
// ...στο JSX, πριν από την Αποσύνδεση
<TouchableOpacity style={styles.primary} onPress={sync}>
  <Text style={styles.primaryText}>☁️ Συγχρονισμός προόδου</Text>
</TouchableOpacity>
{syncMessage && <Text style={styles.muted}>{syncMessage}</Text>}
```

<div class="tip">

**`userjs-…`**: Προσωπικές ρυθμίσεις που ορίζει μια εφαρμογή. Τις βλέπει **μόνο** ο ίδιος ο χρήστης (και η εφαρμογή με την άδειά του) — δεν είναι δημόσιες. Κρατήστε τες **μικρές** (μερικά KB).  
**CSRF token**: Κάθε αλλαγή στον λογαριασμό (`POST`) χρειάζεται ένα token από το `meta=tokens` — ίδιος μηχανισμός με κάθε επεξεργασία στη Wikipedia.  
**Ποιος κερδίζει;** Δύο συσκευές με διαφορετική πρόοδο: εδώ κρατάμε την **ένωση** των συλλογών. Σκεφτείτε για τους πόντους και τα badges της εργασίας.

</div>

---

## 🎯 Bonus Challenge A: Αυτόματος συγχρονισμός

Συγχρονίστε αυτόματα μετά από κάθε check-in (μόνο αν ο χρήστης είναι συνδεδεμένος). Προσοχή: χωρίς σύνδεση το check-in πρέπει να **πετυχαίνει** τοπικά — ο συγχρονισμός γίνεται αργότερα.

## 🎯 Bonus Challenge B: Η συλλογή "επιζεί" τοπικά

Αποθηκεύστε το `collected` του `CollectionContext` στο AsyncStorage (Lab 07) ώστε να μη χάνεται όταν κλείνει η εφαρμογή — ακόμα και για επισκέπτες.

---

## Common Troubleshooting Issues

### Issue 1: «Client authentication failed» / `invalid_client`
- Λάθος `CLIENT_ID`, ή ο consumer δηλώθηκε **confidential** (πρέπει να είναι μη εμπιστευτικός)

### Issue 2: Η Wikimedia λέει ότι το callback / `redirect_uri` δεν ταιριάζει
- Το `REDIRECT_URI` του `auth/config.js` πρέπει να είναι **ακριβώς** ίδιο με το callback URL του consumer (και η τελική `/`)

### Issue 3: Μετά την έγκριση ο browser μένει στη σελίδα-γέφυρα και δεν γυρίζει στην εφαρμογή
- Πατήστε το κουμπί «Άνοιγμα της εφαρμογής» (κάποιοι browsers ζητούν "πάτημα" χρήστη)
- Η σελίδα γράφει «Μη έγκυρο αίτημα»: το `state` δεν περιέχει διεύθυνση `exp://…` — ελέγξτε το `login()`

### Issue 4: «Λάθος state — πιθανή επίθεση CSRF»
- Ξεκινήσατε δύο συνδέσεις ταυτόχρονα, ή η εφαρμογή ξαναφορτώθηκε (reload) ενώ ήσασταν στη σελίδα σύνδεσης. Ξαναδοκιμάστε

### Issue 5: Μετά από ώρες, το Προφίλ δείχνει σφάλμα `HTTP 401` / `403`
- Το access token έληξε και δεν ανανεώθηκε: όλα τα αιτήματα πρέπει να παίρνουν token από το `getAccessToken()`, όχι από αποθηκευμένη μεταβλητή

### Issue 6: Σφάλμα του `expo-secure-store` στον browser
- Δεν υποστηρίζεται στο web — δοκιμή σε κινητό

### Issue 7: `permissiondenied` / `mwoauth-invalid-authorization` στο `action=options`
- Ο consumer δεν έχει το δικαίωμα `editmyoptions`, ή συνδεθήκατε με λογαριασμό που δεν είναι ο δημιουργός ενός **μη εγκεκριμένου** consumer

---

## Checklist

**OAuth**:
- [ ] Consumer στη Wikimedia: OAuth 2.0, **μη εμπιστευτικός**, μόνο τα απαραίτητα δικαιώματα
- [ ] Σύνδεση με PKCE (`S256`) και έλεγχος `state`
- [ ] Κανένα secret / token στον κώδικα ή στο GitHub

**Tokens**:
- [ ] Tokens στο `expo-secure-store` — όχι στο AsyncStorage
- [ ] Η σύνδεση "επιζεί" όταν κλείνει η εφαρμογή
- [ ] Ανανέωση με το refresh token πριν λήξει το access token
- [ ] Αποσύνδεση σβήνει τα tokens· ανάκληση από τη Wikimedia → οθόνη σύνδεσης

**Οθόνες**:
- [ ] Σύνδεση με Wikimedia, «Συνέχεια ως επισκέπτης», μέλη ομάδας με ΑΜ
- [ ] Προφίλ: όνομα χρήστη Wikimedia, πλήθος συλλεγμένων POIs
- [ ] (Προαιρετικά) Συγχρονισμός προόδου με `action=options`

---
