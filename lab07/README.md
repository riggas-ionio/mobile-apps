# React Native Lab Exercises 7
## Εργαστηριακές Ασκήσεις: Wikimedia APIs & Cache

**Προαπαιτούμενα**: Ολοκληρωμένο το [Lab 06](../lab06/README.md) — το project `~/ReactNativeLab/poiapp` με χάρτη, θέση χρήστη, λίστα "Κοντά μου" και check-in.

**Στόχοι του εργαστηρίου**:
- ✅ Ερωτήματα **SPARQL** στο Wikidata Query Service (WDQS)
- ✅ **Action API** του Wikidata (`wbgetentities`) και του Commons, **REST API** της Wikipedia
- ✅ **Καλή συμπεριφορά** απέναντι σε κοινόχρηστες υποδομές: User-Agent, HTTP 429, όχι παράλληλα ερωτήματα
- ✅ **Cache** με χρόνο λήξης (TTL) στο **AsyncStorage**, κλειδί "κελί θέσης + κατηγορία"
- ✅ Λειτουργία **χωρίς σύνδεση** (offline)
- ✅ Slider φωτογραφιών με **αναφορά δημιουργού & άδειας**

Τελικό αποτέλεσμα: τα 12 "γραμμένα με το χέρι" POIs του Lab 06 αντικαθίστανται από **πραγματικά** δεδομένα γύρω από τη θέση σας: αρχική οθόνη με κατηγορίες και πλήθη, χάρτης & λίστα με τα POIs της κατηγορίας, οθόνη POI με φωτογραφίες, κείμενο από τη Wikipedia και check-in.

---

## Άσκηση 0: Εγκατάσταση

```bash
cd ~/ReactNativeLab/poiapp
npx expo install @react-native-async-storage/async-storage
npx expo start
```

Αν κάνατε την προαιρετική Άσκηση 7 (Leaflet) του Lab 06, αφαιρέστε προσωρινά το tab `Leaflet` από το `App.js` — χρησιμοποιεί τα στατικά `POIS` που θα σβήσουμε.

---

## Θεωρία: Τα APIs της Wikimedia

| API | Τι δίνει | Παράδειγμα |
|---|---|---|
| **WDQS** (SPARQL) `query.wikidata.org/sparql` | Ερωτήματα σε **όλο** το γράφο του Wikidata: "όλα τα μουσεία σε 3 km" | Ερωτήματα Α & Β |
| **Action API** `www.wikidata.org/w/api.php` | Ένα ή περισσότερα **αντικείμενα** με όλα τα στοιχεία τους | `action=wbgetentities&ids=Q606185` |
| **Action API** `commons.wikimedia.org/w/api.php` | Αρχεία, κατηγορίες, **δημιουργός & άδεια** φωτογραφιών | `prop=imageinfo&iiprop=extmetadata` |
| **REST API** `el.wikipedia.org/api/rest_v1` | **Σύνοψη** λήμματος (πρώτη παράγραφος) | `/page/summary/{title}` |

**Κανόνες καλής συμπεριφοράς** — οι servers είναι **κοινόχρηστοι** και χρηματοδοτούνται από δωρεές:
1. **User-Agent** που λέει ποια εφαρμογή είστε και πώς να σας βρουν. Χωρίς αυτό: **HTTP 403**
2. **Cache**: δεν ζητάμε ξανά κάτι που ήδη έχουμε
3. **Όχι παράλληλα** ερωτήματα στο WDQS — ένα-ένα
4. **HTTP 429** ("Too Many Requests"): περιμένουμε όσο λέει το header **`Retry-After`** και μόνο μετά ξαναδοκιμάζουμε

<div class="exercise">

**Πριν γράψετε κώδικα**: Ανοίξτε το [query.wikidata.org](https://query.wikidata.org), επικολλήστε το παρακάτω ερώτημα (Ερώτημα Α) και πατήστε ▶. Μετά αλλάξτε το `"3"` σε `"1"` — τι αλλάζει;

</div>

```sparql
SELECT ?cat (COUNT(DISTINCT ?item) AS ?n) WHERE {
  VALUES ?cat { wd:Q33506 wd:Q16970 wd:Q4989906 wd:Q174782 wd:Q57821 wd:Q839954 }
  SERVICE wikibase:around {
    ?item wdt:P625 ?coord .
    bd:serviceParam wikibase:center "Point(19.92 39.62)"^^geo:wktLiteral ;
                    wikibase:radius "3" .
  }
  ?item wdt:P31/wdt:P279* ?cat .
}
GROUP BY ?cat
```

| Κομμάτι | Σημασία |
|---|---|
| `wdt:P625` | "συντεταγμένες" |
| `SERVICE wikibase:around` | όσα αντικείμενα έχουν συντεταγμένες σε ακτίνα `radius` km από το `center` |
| `"Point(19.92 39.62)"` | **WKT: πρώτα longitude, μετά latitude!** |
| `wdt:P31/wdt:P279*` | "είναι στιγμιότυπο (P31) μιας κλάσης ή οποιασδήποτε **υποκλάσης** της (P279*)" — έτσι ένα αρχαιολογικό μουσείο μετράει στα μουσεία |
| `COUNT ... GROUP BY ?cat` | ένα πλήθος ανά κατηγορία |

---

## Άσκηση 1: Ένα σημείο για όλα τα αιτήματα

<div class="exercise">

**Στόχος**: Όλα τα αιτήματα προς τη Wikimedia περνούν από **μία** συνάρτηση που εφαρμόζει τους κανόνες

**Βήματα**:
1. Αντικαταστήστε το `utils/wikimedia.js` του Lab 06 με το παρακάτω (κρατάει και το `commonsImage`)
2. Αλλάξτε το `USER_AGENT` ώστε να περιέχει το όνομα της ομάδας σας ή το GitHub σας
3. Μελετήστε το `sparql()`: πώς εξασφαλίζει ότι δύο ερωτήματα **δεν** τρέχουν ταυτόχρονα;

</div>

```js
// utils/wikimedia.js
// Ένα σημείο για ΟΛΑ τα αιτήματα προς τη Wikimedia: User-Agent, HTTP 429, σειριακά SPARQL
export const USER_AGENT = 'IonioPOI-lab07/1.0 (https://github.com/riggas-ionio/mobile-apps)';

// Στο web ο browser δεν επιτρέπει αλλαγή του User-Agent — γι' αυτό στέλνουμε και Api-User-Agent
const UA_HEADERS = { 'User-Agent': USER_AGENT, 'Api-User-Agent': USER_AGENT };

const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));

export async function wmFetchJson(url, { headers = {}, retries = 2 } = {}) {
  const res = await fetch(url, {
    headers: { ...UA_HEADERS, Accept: 'application/json', ...headers },
  });
  if (res.status === 429 && retries > 0) {
    // "Πολλά αιτήματα": περιμένουμε όσο μας λέει ο server και ξαναδοκιμάζουμε
    const seconds = Number(res.headers.get('Retry-After')) || 5;
    await sleep(seconds * 1000);
    return wmFetchJson(url, { headers, retries: retries - 1 });
  }
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

// Τα ερωτήματα SPARQL εκτελούνται ΕΝΑ-ΕΝΑ: το επόμενο ξεκινά όταν τελειώσει το προηγούμενο
let sparqlQueue = Promise.resolve();

export function sparql(query) {
  const url = 'https://query.wikidata.org/sparql?format=json&query=' + encodeURIComponent(query);
  const run = () => wmFetchJson(url, { headers: { Accept: 'application/sparql-results+json' } });
  const result = sparqlQueue.then(run, run);
  sparqlQueue = result.catch(() => {}); // ένα αποτυχημένο ερώτημα δεν "κολλάει" την ουρά
  return result;
}

// Φωτογραφία από το Commons σε συγκεκριμένο πλάτος (Lab 06)
export function commonsImage(fileName, width = 500) {
  return {
    uri: `https://commons.wikimedia.org/wiki/Special:FilePath/${encodeURIComponent(fileName)}?width=${width}`,
    headers: { 'User-Agent': USER_AGENT },
  };
}

// Οποιοδήποτε URL εικόνας της Wikimedia, με User-Agent (για το <Image>)
export const imageSource = uri => ({ uri, headers: { 'User-Agent': USER_AGENT } });
```

<div class="tip">

**Η "ουρά" του `sparql()`**: Η `sparqlQueue` είναι πάντα το Promise του **τελευταίου** ερωτήματος. Κάθε νέο ερώτημα "κρεμιέται" με `.then()` πάνω της, άρα ξεκινά μόνο όταν τελειώσει το προηγούμενο — ακόμα και αν δύο οθόνες ζητήσουν δεδομένα την ίδια στιγμή.  
**`User-Agent` & `Api-User-Agent`**: Στο κινητό αρκεί το πρώτο. Στον browser απαγορεύεται η αλλαγή του `User-Agent`, γι' αυτό η Wikimedia δέχεται και το `Api-User-Agent`.

</div>

---

## Άσκηση 2: Ερωτήματα Α & Β από τον κώδικα

<div class="exercise">

**Στόχος**: Συναρτήσεις που επιστρέφουν **καθαρά JavaScript αντικείμενα** — όχι το "ακατέργαστο" JSON του SPARQL

**Βήματα**:
1. Δημιουργήστε το `data/categories.js` (αντικαθιστά τα `CATEGORIES` του `data/pois.js`)
2. Δημιουργήστε φάκελο `api/` και το `api/wikidata.js`
3. Δοκιμάστε προσωρινά στο `App.js`:
   ```js
   import { countByCategory, poisByCategory } from './api/wikidata';
   countByCategory({ latitude: 39.62, longitude: 19.92 }, 3).then(console.log);
   poisByCategory({ latitude: 39.62, longitude: 19.92 }, 3, 'fortification').then(console.log);
   ```
4. Ανοίξτε το [Q12878610](https://www.wikidata.org/wiki/Q12878610) (καθολικός καθεδρικός ναός): γιατί εμφανίζεται και στα **μουσεία**;

</div>

```js
// data/categories.js — οι κατηγορίες ως κλάσεις του Wikidata
export const CATEGORIES = {
  museum:        { label: 'Μουσεία',             qid: 'Q33506',  icon: '🏛️' },
  church:        { label: 'Εκκλησίες',           qid: 'Q16970',  icon: '⛪' },
  monument:      { label: 'Μνημεία',             qid: 'Q4989906', icon: '🗿' },
  square:        { label: 'Πλατείες',            qid: 'Q174782', icon: '🌳' },
  fortification: { label: 'Οχυρώσεις',          qid: 'Q57821',  icon: '🏰' },
  archaeological:{ label: 'Αρχαιολογικοί χώροι', qid: 'Q839954', icon: '🏺' },
};

export const RADII_KM = [1, 3, 5];
```

```js
// api/wikidata.js — Ερωτήματα Α & Β στο Wikidata Query Service
import { sparql } from '../utils/wikimedia';
import { CATEGORIES } from '../data/categories';

// WKT: ΠΡΩΤΑ longitude, ΜΕΤΑ latitude!
const wkt = ({ latitude, longitude }) => `"Point(${longitude} ${latitude})"^^geo:wktLiteral`;

// "http://www.wikidata.org/entity/Q606185" → "Q606185"
const qidOf = uri => uri.split('/').pop();

// "Point(19.929444 39.623333)" → { latitude: 39.623333, longitude: 19.929444 }
function parsePoint(wktValue) {
  const [lon, lat] = wktValue.replace(/^Point\(|\)$/g, '').split(' ').map(Number);
  return { latitude: lat, longitude: lon };
}

// Ερώτημα Α: πόσα POIs έχει κάθε κατηγορία γύρω από ένα σημείο
export async function countByCategory(center, radiusKm) {
  const values = Object.values(CATEGORIES).map(c => `wd:${c.qid}`).join(' ');
  const query = `
SELECT ?cat (COUNT(DISTINCT ?item) AS ?n) WHERE {
  VALUES ?cat { ${values} }
  SERVICE wikibase:around {
    ?item wdt:P625 ?coord .
    bd:serviceParam wikibase:center ${wkt(center)} ;
                    wikibase:radius "${radiusKm}" .
  }
  ?item wdt:P31/wdt:P279* ?cat .
}
GROUP BY ?cat`;
  const json = await sparql(query);

  const byQid = {};
  for (const b of json.results.bindings) byQid[qidOf(b.cat.value)] = Number(b.n.value);

  // { museum: 13, church: 31, ... } — 0 για όσες κατηγορίες δεν επέστρεψαν τίποτα
  const counts = {};
  for (const [key, cat] of Object.entries(CATEGORIES)) counts[key] = byQid[cat.qid] ?? 0;
  return counts;
}

// Ερώτημα Β: τα POIs μιας κατηγορίας
export async function poisByCategory(center, radiusKm, categoryKey) {
  const query = `
SELECT DISTINCT ?item ?label ?desc ?coord ?image ?elwiki WHERE {
  SERVICE wikibase:around {
    ?item wdt:P625 ?coord .
    bd:serviceParam wikibase:center ${wkt(center)} ;
                    wikibase:radius "${radiusKm}" .
  }
  ?item wdt:P31/wdt:P279* wd:${CATEGORIES[categoryKey].qid} .
  OPTIONAL { ?item wdt:P18 ?image }
  OPTIONAL { ?elwiki schema:about ?item ; schema:isPartOf <https://el.wikipedia.org/> }
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "el,en,mul" .
    ?item rdfs:label ?label ; schema:description ?desc .
  }
}
LIMIT 100`;
  const json = await sparql(query);

  // Ένα αντικείμενο με 2 φωτογραφίες ή 2 συντεταγμένες επιστρέφει 2 γραμμές → κρατάμε την πρώτη
  const byId = new Map();
  for (const b of json.results.bindings) {
    const id = qidOf(b.item.value);
    if (byId.has(id)) continue;
    byId.set(id, {
      id,
      category: categoryKey,
      title: b.label.value,
      description: b.desc?.value ?? '',
      ...parsePoint(b.coord.value),
      // ".../Special:FilePath/Kerkyrapalaiofrourio.JPG" → "Kerkyrapalaiofrourio.JPG"
      image: b.image ? decodeURIComponent(b.image.value.split('/').pop()) : null,
      wikipedia: b.elwiki ? decodeURIComponent(b.elwiki.value.split('/').pop()) : null,
    });
  }
  return [...byId.values()];
}
```

<div class="tip">

**Το JSON του SPARQL**: `{ results: { bindings: [ { item: { type: 'uri', value: 'http://www.wikidata.org/entity/Q606185' }, coord: { value: 'Point(19.929 39.623)' }, ... } ] } }` — κάθε τιμή είναι αντικείμενο με `value`. Οι `OPTIONAL` μεταβλητές μπορεί να **λείπουν** → `b.image?.value`.  
**Διπλότυπα**: ένα αντικείμενο με 2 φωτογραφίες (P18) επιστρέφει **2 γραμμές**. Το `Map` κρατάει μία ανά Q-ID.  
**Δεδομένα από εθελοντές**: Μερικά αντικείμενα είναι σε "περίεργες" κατηγορίες (μια εκκλησία που είναι **και** μουσείο). Η εφαρμογή **δεν** "διορθώνει" τα δεδομένα — τα δείχνει όπως είναι.

</div>

---

## Άσκηση 3: Cache με TTL

<div class="exercise">

**Στόχος**: Κάθε αποτέλεσμα αποθηκεύεται στη συσκευή για 24 ώρες, με κλειδί που περιγράφει **τι** ζητήσαμε

**Βήματα**:
1. Δημιουργήστε το `utils/cache.js` και το `hooks/useCached.js`
2. Σκεφτείτε: ποια κλειδιά θα έχουμε; (Υπόδειξη: `counts:39.62,19.92:3`, `pois:39.62,19.92:3:museum`, `poi:Q606185`)

</div>

```js
// utils/cache.js — cache με TTL πάνω στο AsyncStorage
import AsyncStorage from '@react-native-async-storage/async-storage';

export const DAY_MS = 24 * 60 * 60 * 1000;

// "Κελί" θέσης: lat/lon στρογγυλεμένα στα 2 δεκαδικά (~1 km)
export const cellOf = ({ latitude, longitude }) => `${latitude.toFixed(2)},${longitude.toFixed(2)}`;

// Το κέντρο του κελιού — αυτό στέλνουμε στο API, όχι την ακριβή θέση του χρήστη
export function cellCenter(cell) {
  const [latitude, longitude] = cell.split(',').map(Number);
  return { latitude, longitude };
}

// Επιστρέφει { data, source } με source: 'cache' | 'network' | 'stale'
export async function cached(key, ttlMs, fetcher) {
  const raw = await AsyncStorage.getItem(key);
  const entry = raw ? JSON.parse(raw) : null;

  if (entry && Date.now() - entry.savedAt < ttlMs) {
    return { data: entry.data, source: 'cache' }; // φρέσκο: κανένα αίτημα στο δίκτυο
  }

  try {
    const data = await fetcher();
    await AsyncStorage.setItem(key, JSON.stringify({ savedAt: Date.now(), data }));
    return { data, source: 'network' };
  } catch (err) {
    // Χωρίς σύνδεση: παλιά δεδομένα είναι καλύτερα από καθόλου δεδομένα
    if (entry) return { data: entry.data, source: 'stale' };
    throw err;
  }
}

// Για δοκιμές: σβήνει ΟΛΑ τα αποθηκευμένα
export const clearCache = () => AsyncStorage.clear();
```

```js
// hooks/useCached.js — όπως το useFetch του Lab 04, αλλά με cache
import { useEffect, useState } from 'react';
import { cached, DAY_MS } from '../utils/cache';

// key: μοναδικό κλειδί του αποτελέσματος — όταν αλλάζει, ξαναφορτώνουμε. null = τίποτα ακόμα
export function useCached(key, fetcher, ttlMs = DAY_MS) {
  const [state, setState] = useState({ data: null, source: null, loading: Boolean(key), error: null });

  useEffect(() => {
    if (!key) {
      setState({ data: null, source: null, loading: false, error: null });
      return;
    }
    let cancelled = false;
    setState(s => ({ ...s, loading: true, error: null }));

    cached(key, ttlMs, fetcher)
      .then(({ data, source }) => {
        if (!cancelled) setState({ data, source, loading: false, error: null });
      })
      .catch(err => {
        if (!cancelled) setState({ data: null, source: null, loading: false, error: err.message });
      });

    return () => { cancelled = true; };
    // Το key περιέχει ΟΛΑ όσα επηρεάζουν το αποτέλεσμα — γι' αυτό αρκεί ως εξάρτηση
  }, [key]); // eslint-disable-line react-hooks/exhaustive-deps

  return state;
}
```

<div class="tip">

**Γιατί "κελί" και όχι η ακριβής θέση;**
- Το GPS αλλάζει συνεχώς λίγα μέτρα — με την ακριβή θέση ως κλειδί, **κάθε** μετακίνηση θα ήταν νέο ερώτημα. Με 2 δεκαδικά (~1 km), νέο ερώτημα γίνεται **μόνο** όταν αλλάξει το κελί
- **Ιδιωτικότητα**: στο API στέλνουμε το **κέντρο του κελιού**, όχι το πού ακριβώς βρίσκεστε

**Τρεις πηγές** (`source`): `cache` (φρέσκο, κανένα αίτημα), `network` (μόλις ήρθε), `stale` (έληξε, αλλά δεν υπάρχει σύνδεση — δείχνουμε τα παλιά).  
**AsyncStorage** = key-value αποθήκη με **strings** (Διάλεξη 7) → `JSON.stringify` / `JSON.parse`. Δεν είναι κρυπτογραφημένη — **ποτέ** tokens εκεί (Lab 08).

</div>

---

## Άσκηση 4: Κοινά δεδομένα για όλες τις οθόνες

<div class="exercise">

**Στόχος**: Ένα `PoisContext` κρατάει ακτίνα, κατηγορία, πλήθη και POIs. Νέα **αρχική οθόνη** «Τι θέλεις να δεις κοντά σου;»

**Βήματα**:
1. Δημιουργήστε το `context/PoisContext.js`, το `components/SourceBadge.js` και το `screens/HomeScreen.js`
2. Αντικαταστήστε τα `App.js`, `screens/MapScreen.js` και `screens/ListScreen.js` (παρακάτω)
3. Στο `components/PoiCard.js` αλλάξτε το import σε `import { CATEGORIES } from '../data/categories';`
4. **Σβήστε** το `data/pois.js` — αν κάτι "σπάσει", κάπου υπάρχει ακόμα `import ... from '../data/pois'`
5. Αλλάξτε ακτίνα (1 / 3 / 5 km). Πατήστε μια κατηγορία → χάρτης. Πάτε στη λίστα. Ξαναγυρίστε στην αρχική: γιατί τώρα γράφει «📦 Από την cache»;

</div>

```js
// context/PoisContext.js — ακτίνα, κατηγορία, πλήθη & POIs για όλη την εφαρμογή
import { createContext, useContext, useMemo, useState } from 'react';
import { useLocation } from './LocationContext';
import { useCached } from '../hooks/useCached';
import { cellCenter, cellOf } from '../utils/cache';
import { distanceMeters } from '../utils/geo';
import { countByCategory, poisByCategory } from '../api/wikidata';

const PoisContext = createContext(null);

export function PoisProvider({ children }) {
  const { coords } = useLocation();
  const [radiusKm, setRadiusKm] = useState(3);
  const [category, setCategory] = useState(null);

  // Νέο ερώτημα ΜΟΝΟ όταν αλλάξει το κελί — όχι σε κάθε μετακίνηση λίγων μέτρων
  const cell = cellOf(coords);

  const counts = useCached(
    `counts:${cell}:${radiusKm}`,
    () => countByCategory(cellCenter(cell), radiusKm)
  );

  const poisQuery = useCached(
    category ? `pois:${cell}:${radiusKm}:${category}` : null,
    () => poisByCategory(cellCenter(cell), radiusKm, category)
  );

  // Η απόσταση υπολογίζεται τοπικά από την ΑΚΡΙΒΗ θέση — χωρίς νέο αίτημα
  const pois = useMemo(
    () =>
      (poisQuery.data ?? [])
        .map(poi => ({ ...poi, distance: distanceMeters(coords, poi) }))
        .sort((a, b) => a.distance - b.distance),
    [poisQuery.data, coords]
  );

  const value = useMemo(
    () => ({ radiusKm, setRadiusKm, category, setCategory, cell, counts, pois, poisQuery }),
    [radiusKm, category, cell, counts, pois, poisQuery]
  );

  return <PoisContext.Provider value={value}>{children}</PoisContext.Provider>;
}

export function usePois() {
  const ctx = useContext(PoisContext);
  if (!ctx) throw new Error('usePois πρέπει να χρησιμοποιείται μέσα σε PoisProvider');
  return ctx;
}
```

```js
// components/SourceBadge.js — από πού ήρθαν τα δεδομένα
import { StyleSheet, Text } from 'react-native';

const LABELS = {
  network: '🌐 Live από τη Wikimedia',
  cache: '📦 Από την cache',
  stale: '⚠️ Χωρίς σύνδεση — αποθηκευμένα δεδομένα',
};

export default function SourceBadge({ source }) {
  if (!source) return null;
  return <Text style={[styles.badge, source === 'stale' && styles.stale]}>{LABELS[source]}</Text>;
}

const styles = StyleSheet.create({
  badge: { fontSize: 12, color: '#7f8c8d', marginVertical: 4 },
  stale: { color: '#d35400', fontWeight: 'bold' },
});
```

```jsx
// screens/HomeScreen.js — «Τι θέλεις να δεις κοντά σου;»
import { ActivityIndicator, ScrollView, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { CATEGORIES, RADII_KM } from '../data/categories';
import { usePois } from '../context/PoisContext';
import { useLocation } from '../context/LocationContext';
import SourceBadge from '../components/SourceBadge';

export default function HomeScreen({ navigation }) {
  const { coords, source } = useLocation();
  const { radiusKm, setRadiusKm, setCategory, counts } = usePois();

  // Κουμπιά ΜΟΝΟ για κατηγορίες με αποτελέσματα, με τη μεγαλύτερη πρώτη
  const available = Object.entries(counts.data ?? {})
    .filter(([, n]) => n > 0)
    .sort(([, a], [, b]) => b - a);

  const open = key => {
    setCategory(key);
    navigation.navigate('Map');
  };

  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.title}>Τι θέλεις να δεις κοντά σου;</Text>
      <Text style={styles.location}>
        📍 {coords.latitude.toFixed(4)}, {coords.longitude.toFixed(4)} ({source})
      </Text>

      <View style={styles.radii}>
        {RADII_KM.map(r => (
          <TouchableOpacity
            key={r}
            style={[styles.radius, r === radiusKm && styles.radiusActive]}
            onPress={() => setRadiusKm(r)}
          >
            <Text style={[styles.radiusText, r === radiusKm && styles.radiusTextActive]}>{r} km</Text>
          </TouchableOpacity>
        ))}
      </View>

      <SourceBadge source={counts.source} />
      {counts.loading && <ActivityIndicator size="large" color="#3498db" style={styles.spinner} />}
      {counts.error && <Text style={styles.error}>Σφάλμα: {counts.error}</Text>}
      {!counts.loading && counts.data && available.length === 0 && (
        <Text style={styles.empty}>Δεν βρέθηκαν σημεία ενδιαφέροντος σε {radiusKm} km.</Text>
      )}

      {available.map(([key, n]) => (
        <TouchableOpacity key={key} style={styles.category} onPress={() => open(key)}>
          <Text style={styles.categoryText}>
            {CATEGORIES[key].icon}  {CATEGORIES[key].label}
          </Text>
          <Text style={styles.count}>{n}</Text>
        </TouchableOpacity>
      ))}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { padding: 20 },
  title: { fontSize: 24, fontWeight: 'bold', color: '#2c3e50' },
  location: { fontSize: 13, color: '#7f8c8d', marginTop: 6 },
  radii: { flexDirection: 'row', marginVertical: 15 },
  radius: { paddingHorizontal: 18, paddingVertical: 8, borderRadius: 20, borderWidth: 1, borderColor: '#3498db', marginRight: 10 },
  radiusActive: { backgroundColor: '#3498db' },
  radiusText: { color: '#3498db', fontWeight: 'bold' },
  radiusTextActive: { color: 'white' },
  spinner: { marginTop: 30 },
  error: { color: '#e74c3c', marginTop: 20 },
  empty: { color: '#7f8c8d', marginTop: 20 },
  category: {
    flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center',
    backgroundColor: 'white', borderRadius: 12, padding: 18, marginTop: 10,
  },
  categoryText: { fontSize: 17, color: '#2c3e50' },
  count: { fontSize: 17, fontWeight: 'bold', color: '#3498db' },
});
```

<details>
<summary>App.js (πλήρες)</summary>

```jsx
// App.js
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { Ionicons } from '@expo/vector-icons';
import HomeScreen from './screens/HomeScreen';
import MapScreen from './screens/MapScreen';
import ListScreen from './screens/ListScreen';
import PoiScreen from './screens/PoiScreen';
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
    </Tab.Navigator>
  );
}

export default function App() {
  return (
    <LocationProvider>
      <PoisProvider>
        <CollectionProvider>
          <NavigationContainer>
            <Stack.Navigator>
              <Stack.Screen name="Tabs" component={Tabs} options={{ headerShown: false }} />
              <Stack.Screen
                name="Poi"
                component={PoiScreen}
                options={({ route }) => ({ title: route.params.title ?? 'POI' })}
              />
            </Stack.Navigator>
          </NavigationContainer>
        </CollectionProvider>
      </PoisProvider>
    </LocationProvider>
  );
}
```

</details>

<details>
<summary>MapScreen.js (πλήρες)</summary>

```jsx
// screens/MapScreen.js
import { useState } from 'react';
import { ActivityIndicator, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import MapView, { Marker } from 'react-native-maps';
import { CATEGORIES } from '../data/categories';
import { useLocation } from '../context/LocationContext';
import { useCollection } from '../context/CollectionContext';
import { usePois } from '../context/PoisContext';
import { pinColorFor } from '../utils/geo';
import PoiCard from '../components/PoiCard';

const CORFU_REGION = {
  latitude: 39.6205,
  longitude: 19.9225,
  latitudeDelta: 0.035,
  longitudeDelta: 0.035,
};

const SOURCE_LABEL = {
  gps: '📡 Θέση από GPS',
  manual: '👆 Επιλεγμένη θέση (long press στον χάρτη)',
  default: '🏛️ Προεπιλογή: κέντρο Κέρκυρας',
};

export default function MapScreen({ navigation }) {
  const { coords, source, setManualLocation, followGps } = useLocation();
  const { isCollected } = useCollection();
  const { category, pois, poisQuery } = usePois();
  const [selected, setSelected] = useState(null);

  return (
    <View style={styles.container}>
      <MapView
        style={StyleSheet.absoluteFill}
        initialRegion={CORFU_REGION}
        showsUserLocation={source === 'gps'}
        onLongPress={e => setManualLocation(e.nativeEvent.coordinate)}
      >
        {pois.map(poi => (
          <Marker
            key={poi.id}
            coordinate={{ latitude: poi.latitude, longitude: poi.longitude }}
            pinColor={pinColorFor(poi, isCollected(poi.id))}
            onPress={() => setSelected(poi)}
          />
        ))}
        {source === 'manual' && (
          <Marker coordinate={coords} pinColor="blue" title="Επιλεγμένη θέση" />
        )}
      </MapView>

      <View style={styles.banner}>
        <View style={styles.bannerInfo}>
          <Text style={styles.bannerText}>{SOURCE_LABEL[source]}</Text>
          <Text style={styles.bannerText}>
            {category
              ? `${CATEGORIES[category].icon} ${CATEGORIES[category].label}: ${pois.length}`
              : 'Διαλέξτε κατηγορία στην Αρχική'}
          </Text>
        </View>
        {poisQuery.loading && <ActivityIndicator color="#3498db" />}
        {source === 'manual' && (
          <TouchableOpacity onPress={followGps}>
            <Text style={styles.bannerLink}>Επιστροφή στο GPS</Text>
          </TouchableOpacity>
        )}
      </View>

      {selected && (
        <PoiCard
          poi={selected}
          onClose={() => setSelected(null)}
          onOpen={() => navigation.navigate('Poi', { id: selected.id, title: selected.title })}
        />
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
  banner: {
    position: 'absolute', top: 10, left: 10, right: 10,
    backgroundColor: 'rgba(255,255,255,0.95)', borderRadius: 8, padding: 10,
    flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center',
  },
  bannerInfo: { flexShrink: 1 },
  bannerText: { fontSize: 13, color: '#2c3e50' },
  bannerLink: { fontSize: 13, color: '#3498db', fontWeight: 'bold', marginLeft: 10 },
});
```

</details>

<details>
<summary>ListScreen.js (πλήρες)</summary>

```jsx
// screens/ListScreen.js
import { FlatList, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { CATEGORIES } from '../data/categories';
import { formatDistance } from '../utils/geo';
import { useCollection } from '../context/CollectionContext';
import { usePois } from '../context/PoisContext';
import PoiImage from '../components/PoiImage';
import SourceBadge from '../components/SourceBadge';

export default function ListScreen({ navigation }) {
  const { isCollected } = useCollection();
  const { pois, poisQuery } = usePois(); // ήδη ταξινομημένα κατά απόσταση

  return (
    <FlatList
      data={pois}
      keyExtractor={item => item.id}
      contentContainerStyle={styles.list}
      ListHeaderComponent={<SourceBadge source={poisQuery.source} />}
      ListEmptyComponent={
        <Text style={styles.empty}>
          {poisQuery.loading ? 'Φόρτωση...' : 'Διαλέξτε κατηγορία στην Αρχική'}
        </Text>
      }
      renderItem={({ item }) => (
        <TouchableOpacity
          style={styles.row}
          onPress={() => navigation.navigate('Poi', { id: item.id, title: item.title })}
        >
          <PoiImage file={item.image} width={120} style={styles.thumb} />
          <View style={styles.info}>
            <Text style={styles.title} numberOfLines={2}>
              {isCollected(item.id) ? '✅ ' : ''}{item.title}
            </Text>
            <Text style={styles.tag}>{CATEGORIES[item.category].label}</Text>
          </View>
          <Text style={styles.distance}>{formatDistance(item.distance)}</Text>
        </TouchableOpacity>
      )}
    />
  );
}

const styles = StyleSheet.create({
  list: { padding: 10 },
  empty: { textAlign: 'center', color: '#7f8c8d', marginTop: 40 },
  row: {
    flexDirection: 'row', alignItems: 'center', backgroundColor: 'white',
    borderRadius: 10, padding: 8, marginBottom: 8,
  },
  thumb: { width: 56, height: 56, borderRadius: 6 },
  info: { flex: 1, marginHorizontal: 10 },
  title: { fontSize: 15, fontWeight: 'bold', color: '#2c3e50' },
  tag: { fontSize: 12, color: '#7f8c8d', marginTop: 2 },
  distance: { fontSize: 14, fontWeight: 'bold', color: '#3498db' },
});
```

</details>

<div class="tip">

**Η σειρά των Providers μετράει**: ο `PoisProvider` χρησιμοποιεί το `useLocation()`, άρα πρέπει να είναι **μέσα** στον `LocationProvider`.  
**Η απόσταση**: Το WDQS μάς δίνει POIs γύρω από το **κέντρο του κελιού**. Την απόσταση από την **ακριβή** θέση την υπολογίζουμε τοπικά με το `distanceMeters` του Lab 06 — χωρίς κανένα αίτημα.

</div>

**Ερωτήσεις**:
1. Κάντε long press σε σημείο ~200 m μακριά. Έγινε νέο ερώτημα; Και σε σημείο ~2 km μακριά;
2. Βρίσκεστε στην άκρη ενός κελιού και ζητάτε ακτίνα 1 km. Ποια POIs μπορεί να **χάσετε**; Πώς θα το διορθώνατε; (Υπόδειξη: ακτίνα ερωτήματος vs ακτίνα εμφάνισης.)

---

## Άσκηση 5: Πλήρης προβολή POI

<div class="exercise">

**Στόχος**: Η οθόνη POI φέρνει από **τρία** APIs: στοιχεία από το Wikidata, κείμενο από τη Wikipedia, φωτογραφίες (με δημιουργό & άδεια) από το Commons

**Βήματα**:
1. Δημιουργήστε το `api/details.js` και το `components/PhotoSlider.js`
2. Αντικαταστήστε το `screens/PoiScreen.js`
3. Ανοίξτε ένα POI με φωτογραφίες και ένα χωρίς (δοκιμάστε στις Πλατείες ή στα Μνημεία). Σύρετε το slider
4. Πατήστε στη γραμμή του δημιουργού κάτω από τη φωτογραφία — πού σας πηγαίνει;

</div>

```js
// api/details.js — όλα τα στοιχεία της οθόνης POI: Wikidata + Wikipedia + Commons
import { wmFetchJson } from '../utils/wikimedia';

const WIKIDATA_API = 'https://www.wikidata.org/w/api.php';
const COMMONS_API = 'https://commons.wikimedia.org/w/api.php';

// origin=* : χρειάζεται μόνο για τον browser (CORS) — στο κινητό δεν πειράζει
const query = params =>
  new URLSearchParams({ format: 'json', formatversion: '2', origin: '*', ...params }).toString();

// Οι τιμές μιας ιδιότητας (π.χ. 'P18') ενός αντικειμένου του Wikidata
export const claimValues = (entity, prop) =>
  (entity.claims?.[prop] ?? []).map(c => c.mainsnak.datavalue?.value).filter(Boolean);

const stripHtml = html => (html ?? '').replace(/<[^>]+>/g, '').replace(/\s+/g, ' ').trim();

export async function fetchEntity(id) {
  const json = await wmFetchJson(`${WIKIDATA_API}?${query({
    action: 'wbgetentities',
    ids: id,
    props: 'labels|descriptions|claims|sitelinks',
    languages: 'el|en',
    sitefilter: 'elwiki|enwiki',
  })}`);
  return json.entities[id];
}

// Σύνοψη λήμματος από το REST API της Wikipedia
export async function fetchSummary(lang, title) {
  const json = await wmFetchJson(
    `https://${lang}.wikipedia.org/api/rest_v1/page/summary/${encodeURIComponent(title.replaceAll(' ', '_'))}`
  );
  return { extract: json.extract, url: json.content_urls?.mobile?.page ?? json.content_urls?.desktop?.page };
}

// Έως `limit` αρχεία από μια κατηγορία του Commons (ιδιότητα P373)
async function categoryFiles(category, limit) {
  const json = await wmFetchJson(`${COMMONS_API}?${query({
    action: 'query',
    list: 'categorymembers',
    cmtitle: `Category:${category}`,
    cmtype: 'file',
    cmlimit: String(limit),
  })}`);
  return json.query.categorymembers.map(m => m.title.replace(/^File:/, ''));
}

// URL σε πλάτος 800px + δημιουργός & άδεια κάθε φωτογραφίας
async function imagesInfo(files) {
  if (files.length === 0) return [];
  const json = await wmFetchJson(`${COMMONS_API}?${query({
    action: 'query',
    titles: files.map(f => `File:${f}`).join('|'),
    prop: 'imageinfo',
    iiprop: 'url|extmetadata',
    iiurlwidth: '800',
    iiextmetadatafilter: 'Artist|LicenseShortName',
  })}`);
  return json.query.pages
    .filter(p => p.imageinfo)
    .map(p => {
      const info = p.imageinfo[0];
      return {
        file: p.title.replace(/^File:/, ''),
        url: info.thumburl,
        pageUrl: info.descriptionurl,
        artist: stripHtml(info.extmetadata?.Artist?.value) || 'Άγνωστος δημιουργός',
        license: info.extmetadata?.LicenseShortName?.value ?? '',
      };
    });
}

// Ό,τι χρειάζεται η οθόνη POI, σε ΕΝΑ αντικείμενο (ώστε να αποθηκεύεται ολόκληρο στην cache)
export async function fetchPoiDetails(id, maxPhotos = 5) {
  const entity = await fetchEntity(id);

  const coords = claimValues(entity, 'P625')[0];
  const mainImages = claimValues(entity, 'P18');           // η "επίσημη" φωτογραφία πρώτη
  const commonsCategory = claimValues(entity, 'P373')[0];  // π.χ. "Palaio Frourio (Corfu)"

  let files = [...mainImages];
  if (commonsCategory && files.length < maxPhotos) {
    files = [...files, ...(await categoryFiles(commonsCategory, maxPhotos))];
  }
  files = [...new Set(files)].slice(0, maxPhotos);

  // Λήμμα: πρώτα ελληνική Wikipedia, αλλιώς αγγλική
  const site = entity.sitelinks?.elwiki ? 'el' : entity.sitelinks?.enwiki ? 'en' : null;
  const [photos, summary] = await Promise.all([
    imagesInfo(files),
    site ? fetchSummary(site, entity.sitelinks[`${site}wiki`].title) : null,
  ]);

  return {
    id,
    title: entity.labels?.el?.value ?? entity.labels?.en?.value ?? id,
    description: entity.descriptions?.el?.value ?? entity.descriptions?.en?.value ?? '',
    latitude: coords?.latitude,
    longitude: coords?.longitude,
    photos,
    summary: summary && { ...summary, lang: site },
  };
}
```

```jsx
// components/PhotoSlider.js — οριζόντιο slider φωτογραφιών με δημιουργό & άδεια
import { useState } from 'react';
import { FlatList, Image, Linking, StyleSheet, Text, View, useWindowDimensions } from 'react-native';
import { imageSource } from '../utils/wikimedia';

export default function PhotoSlider({ photos }) {
  const { width } = useWindowDimensions();
  const [index, setIndex] = useState(0);

  if (photos.length === 0) {
    return (
      <View style={[styles.placeholder, { width }]}>
        <Text style={styles.placeholderText}>📷 Δεν υπάρχει φωτογραφία — μπορείτε να προσθέσετε μία!</Text>
      </View>
    );
  }

  const current = photos[index];
  return (
    <View>
      <FlatList
        data={photos}
        keyExtractor={p => p.file}
        horizontal
        pagingEnabled                      // "κουμπώνει" ανά σελίδα
        showsHorizontalScrollIndicator={false}
        onMomentumScrollEnd={e => setIndex(Math.round(e.nativeEvent.contentOffset.x / width))}
        renderItem={({ item }) => (
          <Image source={imageSource(item.url)} style={{ width, height: 260 }} resizeMode="cover" />
        )}
      />
      <Text style={styles.dots}>{photos.map((_, i) => (i === index ? '●' : '○')).join(' ')}</Text>
      {/* Αναφορά πηγής: ΥΠΟΧΡΕΩΤΙΚΗ για τις άδειες CC */}
      <Text style={styles.credit} onPress={() => Linking.openURL(current.pageUrl)} numberOfLines={2}>
        📷 {current.artist} · {current.license} · Wikimedia Commons
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  placeholder: { height: 200, backgroundColor: '#ecf0f1', alignItems: 'center', justifyContent: 'center', padding: 20 },
  placeholderText: { color: '#7f8c8d', textAlign: 'center' },
  dots: { textAlign: 'center', color: '#3498db', marginTop: 6 },
  credit: { fontSize: 11, color: '#7f8c8d', paddingHorizontal: 20, marginTop: 4 },
});
```

```jsx
// screens/PoiScreen.js
import { ActivityIndicator, Linking, ScrollView, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { CATEGORIES } from '../data/categories';
import { CHECK_IN_RADIUS_M, distanceMeters, formatDistance } from '../utils/geo';
import { useLocation } from '../context/LocationContext';
import { useCollection } from '../context/CollectionContext';
import { usePois } from '../context/PoisContext';
import { useCached } from '../hooks/useCached';
import { fetchPoiDetails } from '../api/details';
import PhotoSlider from '../components/PhotoSlider';
import SourceBadge from '../components/SourceBadge';

export default function PoiScreen({ route }) {
  const { id } = route.params;
  const { coords, source: locationSource } = useLocation();
  const { isCollected, checkIn } = useCollection();
  const { category } = usePois();
  const { data: poi, source, loading, error } = useCached(`poi:${id}`, () => fetchPoiDetails(id));

  if (loading) return <ActivityIndicator size="large" color="#3498db" style={styles.center} />;
  if (error) return <Text style={[styles.center, styles.error]}>Σφάλμα: {error}</Text>;
  if (!poi) return null;

  const distance = distanceMeters(coords, poi);
  const collected = isCollected(id);
  const inRange = distance <= CHECK_IN_RADIUS_M;

  return (
    <ScrollView>
      <PhotoSlider photos={poi.photos} />
      <View style={styles.body}>
        {category && <Text style={styles.tag}>{CATEGORIES[category].label}</Text>}
        <Text style={styles.title}>{poi.title}</Text>
        {poi.description ? <Text style={styles.description}>{poi.description}</Text> : null}
        <Text style={styles.meta}>📍 {poi.latitude.toFixed(5)}, {poi.longitude.toFixed(5)}</Text>
        <Text style={styles.meta}>
          🚶 {formatDistance(distance)}
          {locationSource === 'manual' ? ' (από την επιλεγμένη θέση)' : ''}
        </Text>

        {collected ? (
          <Text style={styles.done}>✅ Το έχετε συλλέξει!</Text>
        ) : (
          <TouchableOpacity
            style={[styles.button, !inRange && styles.buttonDisabled]}
            disabled={!inRange}
            onPress={() => checkIn(id)}
          >
            <Text style={styles.buttonText}>
              {inRange
                ? '📍 Είμαι εδώ!'
                : `Πλησιάστε ${formatDistance(distance - CHECK_IN_RADIUS_M)} ακόμα`}
            </Text>
          </TouchableOpacity>
        )}

        {poi.summary && (
          <>
            <Text style={styles.extract}>{poi.summary.extract}</Text>
            <Text style={styles.link} onPress={() => Linking.openURL(poi.summary.url)}>
              Συνέχεια στη Wikipedia →
            </Text>
            <Text style={styles.license}>
              Κείμενο από τη Wikipedia ({poi.summary.lang}), άδεια CC BY-SA 4.0
            </Text>
          </>
        )}
        <Text style={styles.link} onPress={() => Linking.openURL(`https://www.wikidata.org/wiki/${id}`)}>
          Wikidata: {id}
        </Text>
        <SourceBadge source={source} />
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  center: { marginTop: 60, textAlign: 'center' },
  error: { color: '#e74c3c' },
  body: { padding: 20 },
  tag: { alignSelf: 'flex-start', backgroundColor: '#eaf2fb', color: '#2980b9', fontSize: 12, paddingHorizontal: 10, paddingVertical: 3, borderRadius: 12 },
  title: { fontSize: 24, fontWeight: 'bold', color: '#2c3e50', marginTop: 10 },
  description: { fontSize: 15, color: '#7f8c8d', fontStyle: 'italic', marginBottom: 10 },
  meta: { fontSize: 15, color: '#555', marginBottom: 6 },
  extract: { fontSize: 15, lineHeight: 22, color: '#2c3e50', marginTop: 20 },
  link: { fontSize: 15, color: '#3498db', marginTop: 8 },
  license: { fontSize: 11, color: '#95a5a6', marginTop: 4 },
  button: { backgroundColor: '#27ae60', padding: 15, borderRadius: 10, alignItems: 'center', marginTop: 15 },
  buttonDisabled: { backgroundColor: '#bdc3c7' },
  buttonText: { color: 'white', fontSize: 16, fontWeight: 'bold' },
  done: { fontSize: 18, color: '#27ae60', fontWeight: 'bold', textAlign: 'center', marginTop: 15 },
});
```

<div class="tip">

**`claimValues(entity, 'P18')`**: Το `wbgetentities` επιστρέφει κάθε ιδιότητα ως **λίστα** δηλώσεων (claims) — ένα αντικείμενο μπορεί να έχει πολλές φωτογραφίες, πολλούς αρχιτέκτονες, πολλές ημερομηνίες. Η τιμή βρίσκεται στο `claim.mainsnak.datavalue.value`.  
**`Promise.all`**: Οι φωτογραφίες και η σύνοψη δεν εξαρτώνται η μία από την άλλη → ζητούνται **ταυτόχρονα**. (Τα Action / REST APIs αντέχουν λίγα παράλληλα αιτήματα — μόνο το WDQS θέλει σειρά.)  
**Αναφορά πηγών**: Οι φωτογραφίες του Commons και τα κείμενα της Wikipedia έχουν άδειες **Creative Commons** — η αναφορά δημιουργού και άδειας είναι **υποχρέωση**, όχι ευγένεια.

</div>

**Ερωτήσεις**:
1. Ανοίξτε το ίδιο POI δύο φορές. Πόσα αιτήματα έγιναν τη δεύτερη φορά;
2. Στο `fetchPoiDetails` θα μπορούσαμε να ζητήσουμε **και** το `P571` (έτος ίδρυσης). Πού θα το βρίσκατε στο `entity`; (Θα το χρειαστείτε για τα κουίζ της εργασίας!)

---

## Άσκηση 6: Offline

<div class="exercise">

**Στόχος**: Η εφαρμογή λειτουργεί και χωρίς σύνδεση, με ό,τι έχει ήδη αποθηκεύσει

**Βήματα**:
1. Με σύνδεση: ανοίξτε την αρχική, μία κατηγορία και δύο POIs
2. Ενεργοποιήστε **λειτουργία πτήσης** στο κινητό
3. Ξανανοίξτε τα ίδια: τι βλέπετε; Ανοίξτε ένα POI που **δεν** είχατε ανοίξει: τι βλέπετε;
4. Για να δοκιμάσετε τη λήξη (stale) χωρίς να περιμένετε 24 ώρες: αλλάξτε προσωρινά το `DAY_MS` σε `60 * 1000` (1 λεπτό)

</div>

<div class="tip">

**Οι φωτογραφίες** δεν περνάνε από το δικό μας cache: το `<Image>` έχει τη δική του (περιορισμένη) cache. Χωρίς σύνδεση, κάποιες φωτογραφίες ίσως δεν εμφανιστούν — το κείμενο και τα POIs όμως ναι.  
**Ο χάρτης** (tiles της Apple / Google) επίσης χρειάζεται σύνδεση για περιοχές που δεν έχετε ήδη δει.

</div>

---

## 🎯 Bonus Challenge A: Pull to refresh

Στη λίστα "Κοντά μου" προσθέστε `onRefresh` / `refreshing` στο `FlatList` (θυμηθείτε το Lab 04) που φέρνει **φρέσκα** δεδομένα παρακάμπτοντας την cache. (Υπόδειξη: ένας μετρητής `refreshCount` μέσα στο κλειδί, ή ένα `ttlMs` = 0.)

## 🎯 Bonus Challenge B: Ο χάρτης "πηγαίνει" στα POIs

Όταν φορτώνουν τα POIs μιας κατηγορίας, μετακινήστε τον χάρτη ώστε να χωράνε όλα: `mapRef.current.fitToCoordinates(pois, { edgePadding: { top: 80, right: 40, bottom: 140, left: 40 } })`.

## 🎯 Bonus Challenge C: Χωρίς SPARQL

Υλοποιήστε το `poisByCategory` με το Action API: `action=query&list=geosearch&gscoord=39.62|19.92&gsradius=3000&gslimit=100` στο `www.wikidata.org`, μετά `wbgetentities` σε ομάδες των 50 ids και φιλτράρισμα με το P31 στον κώδικα. Τι χάνετε σε σχέση με το `wdt:P31/wdt:P279*`;

---

## Common Troubleshooting Issues

### Issue 1: `HTTP 403` από τη Wikimedia
- Λείπει ή είναι "γενικό" το `User-Agent`. Όλα τα αιτήματα πρέπει να περνούν από το `wmFetchJson()`

### Issue 2: `HTTP 429`
- Πάρα πολλά αιτήματα. Το `wmFetchJson` περιμένει και ξαναδοκιμάζει — αν συνεχίζει, μάλλον κάποιο `useEffect` ζητάει δεδομένα σε **κάθε** render (λείπουν ή είναι λάθος οι εξαρτήσεις)

### Issue 3: Το ερώτημα SPARQL αποτυγχάνει με `HTTP 400`
- Συντακτικό λάθος στο ερώτημα. Αντιγράψτε το (`console.log(query)`) και τρέξτε το στο [query.wikidata.org](https://query.wikidata.org) — εκεί τα μηνύματα λάθους είναι πολύ πιο κατανοητά

### Issue 4: Κανένα POI / όλα στη λάθος περιοχή
- `Point(lat lon)` αντί για `Point(lon lat)` στο WKT

### Issue 5: Βλέπω πάντα τα ίδια (παλιά) δεδομένα
- Η cache κάνει τη δουλειά της! Για δοκιμές: `import { clearCache } from './utils/cache'; clearCache();` μία φορά

### Issue 6: «usePois πρέπει να χρησιμοποιείται μέσα σε PoisProvider»
- Ο `PoisProvider` πρέπει να είναι μέσα στον `LocationProvider` και να τυλίγει το `NavigationContainer`

### Issue 7: Οι φωτογραφίες του slider δεν εμφανίζονται στο Android
- Χρησιμοποιήστε `imageSource(url)` (με User-Agent), όχι σκέτο `{ uri: url }`

---

## Checklist

**APIs**:
- [ ] Όλα τα αιτήματα περνούν από το `wmFetchJson()` με User-Agent της ομάδας σας
- [ ] Τα ερωτήματα SPARQL εκτελούνται ένα-ένα· το HTTP 429 περιμένει όσο λέει το `Retry-After`
- [ ] Αρχική: ακτίνα 1 / 3 / 5 km, κουμπιά μόνο για κατηγορίες με αποτελέσματα, με πλήθος
- [ ] Χάρτης & λίστα με τα POIs της κατηγορίας, χωρίς διπλότυπα

**Οθόνη POI**:
- [ ] Slider ≥3 φωτογραφιών όπου υπάρχουν, η πρώτη από το P18
- [ ] Δημιουργός & άδεια κάθε φωτογραφίας, σύνδεσμος στο Commons
- [ ] Κείμενο από τη Wikipedia με σύνδεσμο & άδεια CC BY-SA
- [ ] Check-in ≤100 m (από το Lab 06)

**Cache & offline**:
- [ ] Κλειδιά "κελί + ακτίνα + κατηγορία", TTL 24 ώρες
- [ ] Νέο ερώτημα μόνο όταν αλλάξει το κελί
- [ ] Σε λειτουργία πτήσης εμφανίζονται τα αποθηκευμένα, με ένδειξη ⚠️

---
