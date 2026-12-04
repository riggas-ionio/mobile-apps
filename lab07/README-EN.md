# React Native Lab Exercises 7
## Lab Exercises: Wikimedia APIs & Cache

**Prerequisites**: Completed [Lab 06](../lab06/README-EN.md) — the `~/ReactNativeLab/poiapp` project with a map, user location, "Nearby" list and check-in.

**Lab goals**:
- ✅ **SPARQL** queries on the Wikidata Query Service (WDQS)
- ✅ The Wikidata (`wbgetentities`) and Commons **Action API**, the Wikipedia **REST API**
- ✅ **Good behaviour** towards shared infrastructure: User-Agent, HTTP 429, no parallel queries
- ✅ A **cache** with an expiry time (TTL) in **AsyncStorage**, keyed by "location cell + category"
- ✅ **Offline** operation
- ✅ A photo slider with **author & licence attribution**

Final result: the 12 "hand-written" POIs of Lab 06 are replaced by **real** data around your location: a home screen with categories and counts, a map & list with the category's POIs, and a POI screen with photos, text from Wikipedia and check-in.

---

## Exercise 0: Installation

```bash
cd ~/ReactNativeLab/poiapp
npx expo install @react-native-async-storage/async-storage
npx expo start
```

If you did the optional Exercise 7 (Leaflet) of Lab 06, temporarily remove the `Leaflet` tab from `App.js` — it uses the static `POIS` that we are about to delete.

---

## Theory: The Wikimedia APIs

| API | What it gives | Example |
|---|---|---|
| **WDQS** (SPARQL) `query.wikidata.org/sparql` | Queries over the **whole** Wikidata graph: "all museums within 3 km" | Queries A & B |
| **Action API** `www.wikidata.org/w/api.php` | One or more **items** with all their data | `action=wbgetentities&ids=Q606185` |
| **Action API** `commons.wikimedia.org/w/api.php` | Files, categories, photo **author & licence** | `prop=imageinfo&iiprop=extmetadata` |
| **REST API** `en.wikipedia.org/api/rest_v1` | Article **summary** (first paragraph) | `/page/summary/{title}` |

**Rules of good behaviour** — the servers are **shared** and funded by donations:
1. A **User-Agent** that says which app you are and how to reach you. Without it: **HTTP 403**
2. **Cache**: don't ask again for something you already have
3. **No parallel** queries to WDQS — one at a time
4. **HTTP 429** ("Too Many Requests"): wait as long as the **`Retry-After`** header says, and only then retry

<div class="exercise">

**Before writing code**: Open [query.wikidata.org](https://query.wikidata.org), paste the query below (Query A) and press ▶. Then change `"3"` to `"1"` — what changes?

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

| Part | Meaning |
|---|---|
| `wdt:P625` | "coordinates" |
| `SERVICE wikibase:around` | items with coordinates within `radius` km of `center` |
| `"Point(19.92 39.62)"` | **WKT: longitude first, then latitude!** |
| `wdt:P31/wdt:P279*` | "is an instance (P31) of a class or of any of its **subclasses** (P279*)" — so an archaeological museum counts as a museum |
| `COUNT ... GROUP BY ?cat` | one count per category |

---

## Exercise 1: One place for all requests

<div class="exercise">

**Goal**: All requests to Wikimedia go through **one** function that applies the rules

**Steps**:
1. Replace Lab 06's `utils/wikimedia.js` with the one below (it keeps `commonsImage`)
2. Change `USER_AGENT` so that it contains your team's name or your GitHub
3. Study `sparql()`: how does it make sure that two queries do **not** run at the same time?

</div>

```js
// utils/wikimedia.js
// One place for ALL requests to Wikimedia: User-Agent, HTTP 429, sequential SPARQL
export const USER_AGENT = 'IonioPOI-lab07/1.0 (https://github.com/riggas-ionio/mobile-apps)';

// On the web the browser doesn't allow changing User-Agent — so we also send Api-User-Agent
const UA_HEADERS = { 'User-Agent': USER_AGENT, 'Api-User-Agent': USER_AGENT };

const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));

export async function wmFetchJson(url, { headers = {}, retries = 2 } = {}) {
  const res = await fetch(url, {
    headers: { ...UA_HEADERS, Accept: 'application/json', ...headers },
  });
  if (res.status === 429 && retries > 0) {
    // "Too many requests": wait as long as the server tells us, then retry
    const seconds = Number(res.headers.get('Retry-After')) || 5;
    await sleep(seconds * 1000);
    return wmFetchJson(url, { headers, retries: retries - 1 });
  }
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

// SPARQL queries run ONE AT A TIME: the next one starts when the previous one finishes
let sparqlQueue = Promise.resolve();

export function sparql(query) {
  const url = 'https://query.wikidata.org/sparql?format=json&query=' + encodeURIComponent(query);
  const run = () => wmFetchJson(url, { headers: { Accept: 'application/sparql-results+json' } });
  const result = sparqlQueue.then(run, run);
  sparqlQueue = result.catch(() => {}); // a failed query doesn't "jam" the queue
  return result;
}

// A photo from Commons at a given width (Lab 06)
export function commonsImage(fileName, width = 500) {
  return {
    uri: `https://commons.wikimedia.org/wiki/Special:FilePath/${encodeURIComponent(fileName)}?width=${width}`,
    headers: { 'User-Agent': USER_AGENT },
  };
}

// Any Wikimedia image URL, with User-Agent (for <Image>)
export const imageSource = uri => ({ uri, headers: { 'User-Agent': USER_AGENT } });
```

<div class="tip">

**The `sparql()` "queue"**: `sparqlQueue` is always the Promise of the **last** query. Each new query "hangs" on it with `.then()`, so it starts only when the previous one finishes — even if two screens ask for data at the same moment.  
**`User-Agent` & `Api-User-Agent`**: On the phone the first is enough. In the browser, changing `User-Agent` is forbidden, which is why Wikimedia also accepts `Api-User-Agent`.

</div>

---

## Exercise 2: Queries A & B from code

<div class="exercise">

**Goal**: Functions that return **clean JavaScript objects** — not SPARQL's "raw" JSON

**Steps**:
1. Create `data/categories.js` (it replaces the `CATEGORIES` of `data/pois.js`)
2. Create an `api/` folder and `api/wikidata.js`
3. Test temporarily in `App.js`:
   ```js
   import { countByCategory, poisByCategory } from './api/wikidata';
   countByCategory({ latitude: 39.62, longitude: 19.92 }, 3).then(console.log);
   poisByCategory({ latitude: 39.62, longitude: 19.92 }, 3, 'fortification').then(console.log);
   ```
4. Open [Q12878610](https://www.wikidata.org/wiki/Q12878610) (the Catholic cathedral): why does it also appear among the **museums**?

</div>

```js
// data/categories.js — categories as Wikidata classes
export const CATEGORIES = {
  museum:        { label: 'Museums',              qid: 'Q33506',  icon: '🏛️' },
  church:        { label: 'Churches',             qid: 'Q16970',  icon: '⛪' },
  monument:      { label: 'Monuments',            qid: 'Q4989906', icon: '🗿' },
  square:        { label: 'Squares',              qid: 'Q174782', icon: '🌳' },
  fortification: { label: 'Fortifications',      qid: 'Q57821',  icon: '🏰' },
  archaeological:{ label: 'Archaeological sites', qid: 'Q839954', icon: '🏺' },
};

export const RADII_KM = [1, 3, 5];
```

```js
// api/wikidata.js — Queries A & B on the Wikidata Query Service
import { sparql } from '../utils/wikimedia';
import { CATEGORIES } from '../data/categories';

// WKT: longitude FIRST, THEN latitude!
const wkt = ({ latitude, longitude }) => `"Point(${longitude} ${latitude})"^^geo:wktLiteral`;

// "http://www.wikidata.org/entity/Q606185" → "Q606185"
const qidOf = uri => uri.split('/').pop();

// "Point(19.929444 39.623333)" → { latitude: 39.623333, longitude: 19.929444 }
function parsePoint(wktValue) {
  const [lon, lat] = wktValue.replace(/^Point\(|\)$/g, '').split(' ').map(Number);
  return { latitude: lat, longitude: lon };
}

// Query A: how many POIs each category has around a point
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

  // { museum: 13, church: 31, ... } — 0 for categories that returned nothing
  const counts = {};
  for (const [key, cat] of Object.entries(CATEGORIES)) counts[key] = byQid[cat.qid] ?? 0;
  return counts;
}

// Query B: the POIs of a category
export async function poisByCategory(center, radiusKm, categoryKey) {
  const query = `
SELECT DISTINCT ?item ?label ?desc ?coord ?image ?enwiki WHERE {
  SERVICE wikibase:around {
    ?item wdt:P625 ?coord .
    bd:serviceParam wikibase:center ${wkt(center)} ;
                    wikibase:radius "${radiusKm}" .
  }
  ?item wdt:P31/wdt:P279* wd:${CATEGORIES[categoryKey].qid} .
  OPTIONAL { ?item wdt:P18 ?image }
  OPTIONAL { ?enwiki schema:about ?item ; schema:isPartOf <https://en.wikipedia.org/> }
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en,el,mul" .
    ?item rdfs:label ?label ; schema:description ?desc .
  }
}
LIMIT 100`;
  const json = await sparql(query);

  // An item with 2 photos or 2 coordinates returns 2 rows → keep the first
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
      wikipedia: b.enwiki ? decodeURIComponent(b.enwiki.value.split('/').pop()) : null,
    });
  }
  return [...byId.values()];
}
```

<div class="tip">

**SPARQL's JSON**: `{ results: { bindings: [ { item: { type: 'uri', value: 'http://www.wikidata.org/entity/Q606185' }, coord: { value: 'Point(19.929 39.623)' }, ... } ] } }` — each value is an object with `value`. `OPTIONAL` variables may be **missing** → `b.image?.value`.  
**Duplicates**: an item with 2 photos (P18) returns **2 rows**. The `Map` keeps one per Q-ID.  
**Volunteer data**: Some items are in "odd" categories (a church that is **also** a museum). The app does **not** "fix" the data — it shows it as it is.

</div>

---

## Exercise 3: A cache with TTL

<div class="exercise">

**Goal**: Each result is stored on the device for 24 hours, with a key that describes **what** we asked for

**Steps**:
1. Create `utils/cache.js` and `hooks/useCached.js`
2. Think: what keys will we have? (Hint: `counts:39.62,19.92:3`, `pois:39.62,19.92:3:museum`, `poi:Q606185`)

</div>

```js
// utils/cache.js — a cache with TTL on top of AsyncStorage
import AsyncStorage from '@react-native-async-storage/async-storage';

export const DAY_MS = 24 * 60 * 60 * 1000;

// Location "cell": lat/lon rounded to 2 decimals (~1 km)
export const cellOf = ({ latitude, longitude }) => `${latitude.toFixed(2)},${longitude.toFixed(2)}`;

// The cell's centre — this is what we send to the API, not the user's exact location
export function cellCenter(cell) {
  const [latitude, longitude] = cell.split(',').map(Number);
  return { latitude, longitude };
}

// Returns { data, source } with source: 'cache' | 'network' | 'stale'
export async function cached(key, ttlMs, fetcher) {
  const raw = await AsyncStorage.getItem(key);
  const entry = raw ? JSON.parse(raw) : null;

  if (entry && Date.now() - entry.savedAt < ttlMs) {
    return { data: entry.data, source: 'cache' }; // fresh: no network request
  }

  try {
    const data = await fetcher();
    await AsyncStorage.setItem(key, JSON.stringify({ savedAt: Date.now(), data }));
    return { data, source: 'network' };
  } catch (err) {
    // Offline: old data is better than no data
    if (entry) return { data: entry.data, source: 'stale' };
    throw err;
  }
}

// For testing: deletes EVERYTHING stored
export const clearCache = () => AsyncStorage.clear();
```

```js
// hooks/useCached.js — like Lab 04's useFetch, but with a cache
import { useEffect, useState } from 'react';
import { cached, DAY_MS } from '../utils/cache';

// key: unique key of the result — when it changes, we reload. null = nothing yet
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
    // The key contains EVERYTHING that affects the result — so it is enough as a dependency
  }, [key]); // eslint-disable-line react-hooks/exhaustive-deps

  return state;
}
```

<div class="tip">

**Why a "cell" and not the exact location?**
- GPS keeps changing by a few metres — with the exact location as the key, **every** move would be a new query. With 2 decimals (~1 km), a new query happens **only** when the cell changes
- **Privacy**: we send the API the **cell's centre**, not exactly where you are

**Three sources** (`source`): `cache` (fresh, no request), `network` (just arrived), `stale` (expired, but there is no connection — we show the old data).  
**AsyncStorage** = a key-value store of **strings** (Lecture 7) → `JSON.stringify` / `JSON.parse`. It is not encrypted — **never** put tokens there (Lab 08).

</div>

---

## Exercise 4: Shared data for all screens

<div class="exercise">

**Goal**: A `PoisContext` holds the radius, category, counts and POIs. A new **home screen**: "What would you like to see nearby?"

**Steps**:
1. Create `context/PoisContext.js`, `components/SourceBadge.js` and `screens/HomeScreen.js`
2. Replace `App.js`, `screens/MapScreen.js` and `screens/ListScreen.js` (below)
3. In `components/PoiCard.js`, change the import to `import { CATEGORIES } from '../data/categories';`
4. **Delete** `data/pois.js` — if something "breaks", there is still an `import ... from '../data/pois'` somewhere
5. Change the radius (1 / 3 / 5 km). Tap a category → map. Go to the list. Go back to Home: why does it now say "📦 From the cache"?

</div>

```js
// context/PoisContext.js — radius, category, counts & POIs for the whole app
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

  // A new query ONLY when the cell changes — not on every move of a few metres
  const cell = cellOf(coords);

  const counts = useCached(
    `counts:${cell}:${radiusKm}`,
    () => countByCategory(cellCenter(cell), radiusKm)
  );

  const poisQuery = useCached(
    category ? `pois:${cell}:${radiusKm}:${category}` : null,
    () => poisByCategory(cellCenter(cell), radiusKm, category)
  );

  // Distance is computed locally from the EXACT location — no new request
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
  if (!ctx) throw new Error('usePois must be used within a PoisProvider');
  return ctx;
}
```

```js
// components/SourceBadge.js — where the data came from
import { StyleSheet, Text } from 'react-native';

const LABELS = {
  network: '🌐 Live from Wikimedia',
  cache: '📦 From the cache',
  stale: '⚠️ Offline — stored data',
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
// screens/HomeScreen.js — "What would you like to see nearby?"
import { ActivityIndicator, ScrollView, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { CATEGORIES, RADII_KM } from '../data/categories';
import { usePois } from '../context/PoisContext';
import { useLocation } from '../context/LocationContext';
import SourceBadge from '../components/SourceBadge';

export default function HomeScreen({ navigation }) {
  const { coords, source } = useLocation();
  const { radiusKm, setRadiusKm, setCategory, counts } = usePois();

  // Buttons ONLY for categories with results, largest first
  const available = Object.entries(counts.data ?? {})
    .filter(([, n]) => n > 0)
    .sort(([, a], [, b]) => b - a);

  const open = key => {
    setCategory(key);
    navigation.navigate('Map');
  };

  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.title}>What would you like to see nearby?</Text>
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
      {counts.error && <Text style={styles.error}>Error: {counts.error}</Text>}
      {!counts.loading && counts.data && available.length === 0 && (
        <Text style={styles.empty}>No points of interest found within {radiusKm} km.</Text>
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
<summary>App.js (full)</summary>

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
      <Tab.Screen name="Home" component={HomeScreen} options={{ title: 'Home', tabBarIcon: icon('home') }} />
      <Tab.Screen name="Map" component={MapScreen} options={{ title: 'Map', tabBarIcon: icon('map') }} />
      <Tab.Screen name="List" component={ListScreen} options={{ title: 'Nearby', tabBarIcon: icon('list') }} />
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
<summary>MapScreen.js (full)</summary>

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
  gps: '📡 Location from GPS',
  manual: '👆 Picked location (long press on the map)',
  default: '🏛️ Default: Corfu town centre',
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
          <Marker coordinate={coords} pinColor="blue" title="Picked location" />
        )}
      </MapView>

      <View style={styles.banner}>
        <View style={styles.bannerInfo}>
          <Text style={styles.bannerText}>{SOURCE_LABEL[source]}</Text>
          <Text style={styles.bannerText}>
            {category
              ? `${CATEGORIES[category].icon} ${CATEGORIES[category].label}: ${pois.length}`
              : 'Pick a category on Home'}
          </Text>
        </View>
        {poisQuery.loading && <ActivityIndicator color="#3498db" />}
        {source === 'manual' && (
          <TouchableOpacity onPress={followGps}>
            <Text style={styles.bannerLink}>Back to GPS</Text>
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
<summary>ListScreen.js (full)</summary>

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
  const { pois, poisQuery } = usePois(); // already sorted by distance

  return (
    <FlatList
      data={pois}
      keyExtractor={item => item.id}
      contentContainerStyle={styles.list}
      ListHeaderComponent={<SourceBadge source={poisQuery.source} />}
      ListEmptyComponent={
        <Text style={styles.empty}>
          {poisQuery.loading ? 'Loading...' : 'Pick a category on Home'}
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

**The order of Providers matters**: `PoisProvider` uses `useLocation()`, so it must be **inside** `LocationProvider`.  
**Distance**: WDQS gives us POIs around the **cell's centre**. We compute the distance from the **exact** location locally with Lab 06's `distanceMeters` — no request at all.

</div>

**Questions**:
1. Long press a point ~200 m away. Was there a new query? And at a point ~2 km away?
2. You are at the edge of a cell and ask for a 1 km radius. Which POIs might you **miss**? How would you fix it? (Hint: query radius vs display radius.)

---

## Exercise 5: Full POI view

<div class="exercise">

**Goal**: The POI screen fetches from **three** APIs: data from Wikidata, text from Wikipedia, photos (with author & licence) from Commons

**Steps**:
1. Create `api/details.js` and `components/PhotoSlider.js`
2. Replace `screens/PoiScreen.js`
3. Open a POI with photos and one without (try Squares or Monuments). Swipe the slider
4. Tap the author line under the photo — where does it take you?

</div>

```js
// api/details.js — everything the POI screen needs: Wikidata + Wikipedia + Commons
import { wmFetchJson } from '../utils/wikimedia';

const WIKIDATA_API = 'https://www.wikidata.org/w/api.php';
const COMMONS_API = 'https://commons.wikimedia.org/w/api.php';

// origin=* : only needed in the browser (CORS) — harmless on the phone
const query = params =>
  new URLSearchParams({ format: 'json', formatversion: '2', origin: '*', ...params }).toString();

// The values of a property (e.g. 'P18') of a Wikidata item
export const claimValues = (entity, prop) =>
  (entity.claims?.[prop] ?? []).map(c => c.mainsnak.datavalue?.value).filter(Boolean);

const stripHtml = html => (html ?? '').replace(/<[^>]+>/g, '').replace(/\s+/g, ' ').trim();

export async function fetchEntity(id) {
  const json = await wmFetchJson(`${WIKIDATA_API}?${query({
    action: 'wbgetentities',
    ids: id,
    props: 'labels|descriptions|claims|sitelinks',
    languages: 'en|el',
    sitefilter: 'elwiki|enwiki',
  })}`);
  return json.entities[id];
}

// Article summary from the Wikipedia REST API
export async function fetchSummary(lang, title) {
  const json = await wmFetchJson(
    `https://${lang}.wikipedia.org/api/rest_v1/page/summary/${encodeURIComponent(title.replaceAll(' ', '_'))}`
  );
  return { extract: json.extract, url: json.content_urls?.mobile?.page ?? json.content_urls?.desktop?.page };
}

// Up to `limit` files from a Commons category (property P373)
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

// URL at 800px width + author & licence of each photo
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
        artist: stripHtml(info.extmetadata?.Artist?.value) || 'Unknown author',
        license: info.extmetadata?.LicenseShortName?.value ?? '',
      };
    });
}

// Everything the POI screen needs, in ONE object (so it is cached as a whole)
export async function fetchPoiDetails(id, maxPhotos = 5) {
  const entity = await fetchEntity(id);

  const coords = claimValues(entity, 'P625')[0];
  const mainImages = claimValues(entity, 'P18');           // the "official" photo first
  const commonsCategory = claimValues(entity, 'P373')[0];  // e.g. "Palaio Frourio (Corfu)"

  let files = [...mainImages];
  if (commonsCategory && files.length < maxPhotos) {
    files = [...files, ...(await categoryFiles(commonsCategory, maxPhotos))];
  }
  files = [...new Set(files)].slice(0, maxPhotos);

  // Article: English Wikipedia first, otherwise Greek
  const site = entity.sitelinks?.enwiki ? 'en' : entity.sitelinks?.elwiki ? 'el' : null;
  const [photos, summary] = await Promise.all([
    imagesInfo(files),
    site ? fetchSummary(site, entity.sitelinks[`${site}wiki`].title) : null,
  ]);

  return {
    id,
    title: entity.labels?.en?.value ?? entity.labels?.el?.value ?? id,
    description: entity.descriptions?.en?.value ?? entity.descriptions?.el?.value ?? '',
    latitude: coords?.latitude,
    longitude: coords?.longitude,
    photos,
    summary: summary && { ...summary, lang: site },
  };
}
```

```jsx
// components/PhotoSlider.js — horizontal photo slider with author & licence
import { useState } from 'react';
import { FlatList, Image, Linking, StyleSheet, Text, View, useWindowDimensions } from 'react-native';
import { imageSource } from '../utils/wikimedia';

export default function PhotoSlider({ photos }) {
  const { width } = useWindowDimensions();
  const [index, setIndex] = useState(0);

  if (photos.length === 0) {
    return (
      <View style={[styles.placeholder, { width }]}>
        <Text style={styles.placeholderText}>📷 No photo yet — you could add one!</Text>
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
        pagingEnabled                      // "snaps" page by page
        showsHorizontalScrollIndicator={false}
        onMomentumScrollEnd={e => setIndex(Math.round(e.nativeEvent.contentOffset.x / width))}
        renderItem={({ item }) => (
          <Image source={imageSource(item.url)} style={{ width, height: 260 }} resizeMode="cover" />
        )}
      />
      <Text style={styles.dots}>{photos.map((_, i) => (i === index ? '●' : '○')).join(' ')}</Text>
      {/* Attribution: MANDATORY for CC licences */}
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
  if (error) return <Text style={[styles.center, styles.error]}>Error: {error}</Text>;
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
          {locationSource === 'manual' ? ' (from the picked location)' : ''}
        </Text>

        {collected ? (
          <Text style={styles.done}>✅ You have collected it!</Text>
        ) : (
          <TouchableOpacity
            style={[styles.button, !inRange && styles.buttonDisabled]}
            disabled={!inRange}
            onPress={() => checkIn(id)}
          >
            <Text style={styles.buttonText}>
              {inRange
                ? "📍 I'm here!"
                : `Get ${formatDistance(distance - CHECK_IN_RADIUS_M)} closer`}
            </Text>
          </TouchableOpacity>
        )}

        {poi.summary && (
          <>
            <Text style={styles.extract}>{poi.summary.extract}</Text>
            <Text style={styles.link} onPress={() => Linking.openURL(poi.summary.url)}>
              Continue on Wikipedia →
            </Text>
            <Text style={styles.license}>
              Text from Wikipedia ({poi.summary.lang}), licensed CC BY-SA 4.0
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

**`claimValues(entity, 'P18')`**: `wbgetentities` returns each property as a **list** of statements (claims) — an item may have many photos, many architects, many dates. The value is at `claim.mainsnak.datavalue.value`.  
**`Promise.all`**: The photos and the summary don't depend on each other → they are requested **at the same time**. (The Action / REST APIs can take a few parallel requests — only WDQS needs them in sequence.)  
**Attribution**: Commons photos and Wikipedia texts are under **Creative Commons** licences — crediting the author and licence is an **obligation**, not a courtesy.

</div>

**Questions**:
1. Open the same POI twice. How many requests were made the second time?
2. In `fetchPoiDetails` we could also ask for `P571` (inception year). Where would you find it in `entity`? (You'll need it for the assignment's quizzes!)

---

## Exercise 6: Offline

<div class="exercise">

**Goal**: The app works without a connection, with whatever it has already stored

**Steps**:
1. With a connection: open Home, one category and two POIs
2. Turn on **airplane mode** on the phone
3. Reopen the same ones: what do you see? Open a POI you had **not** opened: what do you see?
4. To test expiry (stale) without waiting 24 hours: temporarily change `DAY_MS` to `60 * 1000` (1 minute)

</div>

<div class="tip">

**Photos** don't go through our cache: `<Image>` has its own (limited) cache. Offline, some photos may not show — but the text and the POIs will.  
**The map** (Apple / Google tiles) also needs a connection for areas you haven't already seen.

</div>

---

## 🎯 Bonus Challenge A: Pull to refresh

In the "Nearby" list, add `onRefresh` / `refreshing` to the `FlatList` (remember Lab 04) that fetches **fresh** data, bypassing the cache. (Hint: a `refreshCount` counter inside the key, or a `ttlMs` of 0.)

## 🎯 Bonus Challenge B: The map "goes" to the POIs

When a category's POIs load, move the map so they all fit: `mapRef.current.fitToCoordinates(pois, { edgePadding: { top: 80, right: 40, bottom: 140, left: 40 } })`.

## 🎯 Bonus Challenge C: Without SPARQL

Implement `poisByCategory` with the Action API: `action=query&list=geosearch&gscoord=39.62|19.92&gsradius=3000&gslimit=100` on `www.wikidata.org`, then `wbgetentities` in batches of 50 ids and filtering by P31 in code. What do you lose compared to `wdt:P31/wdt:P279*`?

---

## Common Troubleshooting Issues

### Issue 1: `HTTP 403` from Wikimedia
- The `User-Agent` is missing or "generic". All requests must go through `wmFetchJson()`

### Issue 2: `HTTP 429`
- Too many requests. `wmFetchJson` waits and retries — if it keeps happening, some `useEffect` is probably requesting data on **every** render (missing or wrong dependencies)

### Issue 3: The SPARQL query fails with `HTTP 400`
- A syntax error in the query. Copy it (`console.log(query)`) and run it on [query.wikidata.org](https://query.wikidata.org) — the error messages there are much clearer

### Issue 4: No POIs / all in the wrong area
- `Point(lat lon)` instead of `Point(lon lat)` in the WKT

### Issue 5: I always see the same (old) data
- The cache is doing its job! For testing: `import { clearCache } from './utils/cache'; clearCache();` once

### Issue 6: "usePois must be used within a PoisProvider"
- `PoisProvider` must be inside `LocationProvider` and wrap the `NavigationContainer`

### Issue 7: Slider photos don't show on Android
- Use `imageSource(url)` (with User-Agent), not a bare `{ uri: url }`

---

## Checklist

**APIs**:
- [ ] All requests go through `wmFetchJson()` with your team's User-Agent
- [ ] SPARQL queries run one at a time; HTTP 429 waits as long as `Retry-After` says
- [ ] Home: radius 1 / 3 / 5 km, buttons only for categories with results, with counts
- [ ] Map & list with the category's POIs, no duplicates

**POI screen**:
- [ ] A slider of ≥3 photos where available, the first from P18
- [ ] Author & licence of each photo, link to Commons
- [ ] Text from Wikipedia with a link & CC BY-SA licence
- [ ] Check-in ≤100 m (from Lab 06)

**Cache & offline**:
- [ ] Keys "cell + radius + category", TTL 24 hours
- [ ] A new query only when the cell changes
- [ ] In airplane mode the stored data is shown, with a ⚠️ indicator

---
