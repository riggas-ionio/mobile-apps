# React Native Lab Exercises 6
## Lab Exercises: User Location & Maps

**Prerequisites**: Completed [Lab 05](../lab05/README-EN.md) — React Navigation (stack & tabs), Context & `useReducer`.

**Lab goals**:
- ✅ A map with **`react-native-maps`** and **markers** (pins)
- ✅ User location with **`expo-location`**: permission, location tracking, a fallback when the user refuses
- ✅ **Distance** between points (haversine formula) and **sorting** by distance
- ✅ A **preview card** when a pin is tapped
- ✅ **Check-in** only within ≤100 m, and **location simulation** for testing
- ✅ (Optional) The same map with **Leaflet + OpenStreetMap** inside a `WebView`

Final result: the **poiapp** app with points of interest (POIs) in Corfu town on a map and in a "Nearby" list, a details screen and an **"I'm here!"** button that "collects" a POI when you are next to it.

<div class="tip">

**Where does the data come from?** The 12 POIs of this lab are **real** **Wikidata** items (Q-ID, coordinates from P625, photo from P18), written "by hand" in a file. In **Lab 07** we will fetch them **live** from the Wikimedia APIs — that's why we keep them in a separate module from the start.

</div>

---

## Exercise 0: New project & installation

```bash
cd ~/ReactNativeLab
npx create-expo-app@latest poiapp --template blank
cd poiapp

npx expo install react-native-maps expo-location @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs react-native-screens react-native-safe-area-context @expo/vector-icons

npx expo start
```

| Package | Role |
|---|---|
| `react-native-maps` | `MapView` & `Marker` components — Apple Maps (iOS), Google Maps (Android) |
| `expo-location` | Location permission, current position, location tracking |
| `@react-navigation/*`, `react-native-screens`, `react-native-safe-area-context`, `@expo/vector-icons` | Navigation — as in Lab 05 |

<div class="tip">

**Do I need an API key?** **No**, as long as you work with **Expo Go**: `react-native-maps` is already included in Expo Go, on iOS it uses Apple Maps (never a key) and on Android Expo Go already has its own Google Maps key. You need a key **only** if you build your own APK — see the slides, section "Google Maps API key".  
**Web**: `react-native-maps` does **not** support web. Test on a phone with Expo Go (QR code) or on an emulator / simulator, not with `w`.

</div>

---

## Theory: Coordinates, precision & location

**Coordinates (WGS84)**: **latitude** (-90…90, North/South) and **longitude** (-180…180, East/West). The centre of Corfu town: `{ latitude: 39.6243, longitude: 19.9197 }`.

| Decimals | Precision (approx.) | Use |
|---|---|---|
| 2 (`39.62`) | ~1.1 km | "Neighbourhood" — enough for a per-area cache (Lab 07) |
| 4 (`39.6243`) | ~11 m | Building |
| 5 (`39.62431`) | ~1.1 m | Door — the limit of a phone's GPS |

<div class="tip">

**Watch the order!** `react-native-maps` and Leaflet want **(lat, lon)**, but Wikidata's WKT / GeoJSON writes `Point(19.9197 39.6243)`, i.e. **(lon, lat)**. If your pins end up in Somalia, you swapped the order.

</div>

**User location with `expo-location`**:

| Function | What it does |
|---|---|
| `requestForegroundPermissionsAsync()` | Asks for location permission while the app is open → `{ status: 'granted' \| 'denied' }` |
| `getCurrentPositionAsync({ accuracy })` | A single location reading (Promise) |
| `watchPositionAsync(options, callback)` | Continuous tracking: calls the callback on every move. Returns a subscription → `.remove()` |

Each reading has `coords.latitude`, `coords.longitude` and **`coords.accuracy`** (in metres): a phone's GPS is usually accurate to **5–50 m**, worse inside buildings and in narrow alleys.

---

## Exercise 1: Data & geometry

<div class="exercise">

**Goal**: POIs, distance and photos in their own modules

**Steps**:
1. Create the folders `data/` and `utils/`
2. Write the three files below
3. Open [Q606185](https://www.wikidata.org/wiki/Q606185) on Wikidata: find the properties **P625** (coordinates) and **P18** (image). Do they match `data/pois.js`?

</div>

```js
// data/pois.js — real Wikidata items (in Lab 07 they will come live)
export const CATEGORIES = {
  museum:        { label: 'Museums',        qid: 'Q33506',  pin: 'violet' },
  fortification: { label: 'Fortifications', qid: 'Q57821',  pin: 'tomato' },
  square:        { label: 'Squares',        qid: 'Q174782', pin: 'teal' },
  church:        { label: 'Churches',       qid: 'Q16970',  pin: 'gold' },
};

// image: file name on Wikimedia Commons (property P18) — null if there is none
export const POIS = [
  { id: 'Q606185',    title: 'Old Fortress of Corfu', category: 'fortification', latitude: 39.623333, longitude: 19.929444, image: 'Kerkyrapalaiofrourio.JPG' },
  { id: 'Q603447',    title: 'Corfu New Fortress', category: 'fortification', latitude: 39.625309, longitude: 19.916807, image: 'Corfou-ville-nouvelle citadelle.jpg' },
  { id: 'Q4785398',   title: 'Archaeological Museum of Corfu', category: 'museum', latitude: 39.6188, longitude: 19.9219, image: 'Museu Arqueològic de Corfú, exterior.JPG' },
  { id: 'Q495148',    title: 'Museum of Asian Art of Corfu', category: 'museum', latitude: 39.625806, longitude: 19.92475, image: 'Museum of Asian art of Corfu 334.JPG' },
  { id: 'Q3330811',   title: 'Serbian Museum of Corfu', category: 'museum', latitude: 39.622125, longitude: 19.922181, image: 'Serbian Museum (Corfu) 01.jpg' },
  { id: 'Q824940',    title: 'Mon Repos', category: 'museum', latitude: 39.606389, longitude: 19.926111, image: 'Corfu Mon Repos R01.jpg' },
  { id: 'Q16900398',  title: 'Spianada', category: 'square', latitude: 39.623, longitude: 19.925, image: '20140417 corfu147.JPG' },
  { id: 'Q137462229', title: 'Christos Tsirigotis Square', category: 'square', latitude: 39.621391, longitude: 19.916372, image: 'Psychiatric square dendrinos street.jpg' },
  { id: 'Q75963059',  title: 'Spilia Square', category: 'square', latitude: 39.626389, longitude: 19.919167, image: 'Spilias Square Corfu.jpg' },
  { id: 'Q17329340',  title: 'Metropolitan Church of Panagia Spilaeotissa', category: 'church', latitude: 39.625835, longitude: 19.921283, image: '20140417 corfu291 Orthodox metropolitan cathedral of Corfu.jpg' },
  { id: 'Q125939491', title: 'Annunziata', category: 'church', latitude: 39.623672, longitude: 19.921294, image: 'Corfu Annunziata R02.jpg' },
  { id: 'Q108690728', title: 'Holy Trinity Anglican Church', category: 'church', latitude: 39.624964, longitude: 19.922337, image: null },
];
```

```js
// utils/geo.js
const EARTH_RADIUS_M = 6371000;
const toRad = deg => (deg * Math.PI) / 180;

// Distance in metres on the sphere (haversine formula)
export function distanceMeters(a, b) {
  const dLat = toRad(b.latitude - a.latitude);
  const dLon = toRad(b.longitude - a.longitude);
  const h =
    Math.sin(dLat / 2) ** 2 +
    Math.cos(toRad(a.latitude)) * Math.cos(toRad(b.latitude)) * Math.sin(dLon / 2) ** 2;
  return 2 * EARTH_RADIUS_M * Math.asin(Math.sqrt(h));
}

export function formatDistance(meters) {
  return meters < 1000 ? `${Math.round(meters)} m` : `${(meters / 1000).toFixed(1)} km`;
}
```

```js
// utils/wikimedia.js
// Wikimedia rejects (HTTP 403) requests with a "generic" User-Agent — e.g. Android's default.
// Every request states which app it is and where to find its authors.
export const USER_AGENT = 'IonioPOI-lab06/1.0 (https://github.com/riggas-ionio/mobile-apps)';

// A photo from Commons at the requested width — a ready-made source for <Image>
export function commonsImage(fileName, width = 500) {
  return {
    uri: `https://commons.wikimedia.org/wiki/Special:FilePath/${encodeURIComponent(fileName)}?width=${width}`,
    headers: { 'User-Agent': USER_AGENT },
  };
}
```

**Test**: Temporarily, at the top of `App.js`:

```js
import { distanceMeters, formatDistance } from './utils/geo';
const CORFU = { latitude: 39.6243, longitude: 19.9197 };
console.log(formatDistance(distanceMeters(CORFU, { latitude: 39.623333, longitude: 19.929444 })));
// → 841 m (Old Fortress)
```

<div class="tip">

**Why not plain Pythagoras?** One degree of longitude does **not** have a fixed length: at the Equator it is ~111 km, in Corfu (~40° N) ~86 km, at the poles 0. The haversine formula computes the distance on the sphere. For distances of a few km, the difference from the "exact" (ellipsoid) result is negligible.  
**`Special:FilePath`**: gives you a Commons file from its name alone, at whatever width you ask for (`?width=`) — no need to know the `/thumb/6/6c/...` path.

</div>

---

## Exercise 2: The first map

<div class="exercise">

**Goal**: A full-screen map with one pin per POI, inside the app's navigation structure

**Steps**:
1. Create `screens/MapScreen.js` and a temporary `screens/PoiScreen.js`
2. Write `App.js` — the tabs are **inside** a stack, so that the details screen opens **on top of** the tabs
3. Pan and zoom the map. Tap a pin: what appears?

</div>

```jsx
// screens/MapScreen.js
import { StyleSheet, View } from 'react-native';
import MapView, { Marker } from 'react-native-maps';
import { CATEGORIES, POIS } from '../data/pois';

const CORFU_REGION = {
  latitude: 39.6205,
  longitude: 19.9225,
  latitudeDelta: 0.035,  // how much map "height" is visible, in degrees → zoom
  longitudeDelta: 0.035,
};

export default function MapScreen() {
  return (
    <View style={styles.container}>
      <MapView style={StyleSheet.absoluteFill} initialRegion={CORFU_REGION}>
        {POIS.map(poi => (
          <Marker
            key={poi.id}
            coordinate={{ latitude: poi.latitude, longitude: poi.longitude }}
            title={poi.title}
            description={CATEGORIES[poi.category].label}
            pinColor={CATEGORIES[poi.category].pin}
          />
        ))}
      </MapView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
});
```

```jsx
// screens/PoiScreen.js — temporary, we will complete it in Exercise 5
import { StyleSheet, Text, View } from 'react-native';
import { POIS } from '../data/pois';

export default function PoiScreen({ route }) {
  const poi = POIS.find(p => p.id === route.params.id);
  return (
    <View style={styles.container}>
      <Text>{poi.title}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, alignItems: 'center', justifyContent: 'center' },
});
```

```jsx
// App.js
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { Ionicons } from '@expo/vector-icons';
import MapScreen from './screens/MapScreen';
import PoiScreen from './screens/PoiScreen';
import { POIS } from './data/pois';

const Stack = createNativeStackNavigator();
const Tab = createBottomTabNavigator();

function Tabs() {
  return (
    <Tab.Navigator>
      <Tab.Screen
        name="Map"
        component={MapScreen}
        options={{
          title: 'Map',
          tabBarIcon: ({ color, size }) => <Ionicons name="map" color={color} size={size} />,
        }}
      />
    </Tab.Navigator>
  );
}

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Tabs" component={Tabs} options={{ headerShown: false }} />
        <Stack.Screen
          name="Poi"
          component={PoiScreen}
          options={({ route }) => ({
            title: POIS.find(p => p.id === route.params.id)?.title ?? 'POI',
          })}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

<div class="tip">

**A stack around the tabs** (the reverse of Lab 05): there, each tab had its own stack. Here the `Poi` screen opens from **two** tabs (Map & List, Exercise 5) and covers the tab bar — that's why it lives in the outer stack.  
**`pinColor` on Android**: Google Maps keeps only the **hue**. Use names like `red`, `tomato`, `orange`, `gold`, `yellow`, `green`, `teal`, `aqua`, `blue`, `violet`, `purple` — not shades of grey.

</div>

**Questions**:
1. What changes if you set `latitudeDelta: 0.005`? And `0.5`?
2. Why does `MapView` have `style={StyleSheet.absoluteFill}` and not `flex: 1`? (Hint: what will we want to draw **on top of** the map in the next exercises?)

---

## Exercise 3: The user's location

<div class="exercise">

**Goal**: A `LocationContext` that gives the whole app the current location — from GPS, from a point the user picked, or the default (Corfu town centre)

**Steps**:
1. Create `context/LocationContext.js` (below)
2. In `App.js`, wrap the `NavigationContainer` with `<LocationProvider>`
3. Update `MapScreen` (below): blue location dot, **long press** to pick a point, a banner showing the location source
4. Open the app: were you asked for permission? Try **"Don't allow"** — the app must keep working

</div>

```jsx
// context/LocationContext.js
import { createContext, useContext, useEffect, useMemo, useState } from 'react';
import * as Location from 'expo-location';

export const CORFU = { latitude: 39.6243, longitude: 19.9197 };

const LocationContext = createContext(null);

export function LocationProvider({ children }) {
  const [gps, setGps] = useState(null);             // latest GPS location
  const [manual, setManual] = useState(null);       // point picked by the user
  const [permission, setPermission] = useState(null); // 'granted' | 'denied' | null

  useEffect(() => {
    let subscription = null;
    let cancelled = false;

    (async () => {
      const { status } = await Location.requestForegroundPermissionsAsync();
      if (cancelled) return;
      setPermission(status);
      if (status !== 'granted') return; // no permission: we stay on the default

      subscription = await Location.watchPositionAsync(
        { accuracy: Location.Accuracy.Balanced, distanceInterval: 10 }, // new value every ≥10 m
        loc => setGps({
          latitude: loc.coords.latitude,
          longitude: loc.coords.longitude,
          accuracy: loc.coords.accuracy,
        })
      );
      if (cancelled) subscription.remove(); // the component left while we were waiting
    })();

    // cleanup: stop tracking — otherwise the GPS stays on
    return () => {
      cancelled = true;
      subscription?.remove();
    };
  }, []);

  // Priority: user's choice → GPS → Corfu town centre
  const coords = manual ?? gps ?? CORFU;
  const source = manual ? 'manual' : gps ? 'gps' : 'default';

  const value = useMemo(
    () => ({
      coords,
      source,
      permission,
      accuracy: gps?.accuracy ?? null,
      setManualLocation: setManual,
      followGps: () => setManual(null),
    }),
    [coords, source, permission, gps]
  );

  return <LocationContext.Provider value={value}>{children}</LocationContext.Provider>;
}

export function useLocation() {
  const ctx = useContext(LocationContext);
  if (!ctx) throw new Error('useLocation must be used within a LocationProvider');
  return ctx;
}
```

```jsx
// screens/MapScreen.js — additions
import { StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { useLocation } from '../context/LocationContext';
// ...

const SOURCE_LABEL = {
  gps: '📡 Location from GPS',
  manual: '👆 Picked location (long press on the map)',
  default: '🏛️ Default: Corfu town centre',
};

export default function MapScreen() {
  const { coords, source, setManualLocation, followGps } = useLocation();

  return (
    <View style={styles.container}>
      <MapView
        style={StyleSheet.absoluteFill}
        initialRegion={CORFU_REGION}
        showsUserLocation={source === 'gps'}
        onLongPress={e => setManualLocation(e.nativeEvent.coordinate)}
      >
        {/* ...the POI Markers as before... */}
        {source === 'manual' && (
          <Marker coordinate={coords} pinColor="blue" title="Picked location" />
        )}
      </MapView>

      <View style={styles.banner}>
        <Text style={styles.bannerText}>{SOURCE_LABEL[source]}</Text>
        {source === 'manual' && (
          <TouchableOpacity onPress={followGps}>
            <Text style={styles.bannerLink}>Back to GPS</Text>
          </TouchableOpacity>
        )}
      </View>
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
  bannerText: { fontSize: 13, color: '#2c3e50', flexShrink: 1 },
  bannerLink: { fontSize: 13, color: '#3498db', fontWeight: 'bold', marginLeft: 10 },
});
```

<div class="tip">

**Why all this "ceremony" in `useEffect`?** `watchPositionAsync` returns its subscription **asynchronously**. If the user leaves the screen before it completes, the cleanup has already run — `cancelled` tells us to close the subscription we just got right away. Same pattern as Lab 04's `useFetch`.  
**Derived state**: `coords` and `source` are **not** state — they are computed on every render from `manual` / `gps`. One state less, one bug less.  
**Privacy**: the location stays on the device. We ask **only** for foreground permission — background permission is needed only for navigation / fitness-type apps.

</div>

**Questions**:
1. Temporarily remove the `return () => {...}` of the `useEffect`. What problem would this cause in a real app?
2. You refused the permission — how do you grant it now? (Hint: device Settings → Expo Go → Location.) Why can't the app ask you again?

---

## Exercise 4: Preview card when a pin is tapped

<div class="exercise">

**Goal**: Tapping a pin shows a card at the bottom of the map with a photo, title, category and distance

**Steps**:
1. Create `components/PoiImage.js` and `components/PoiCard.js`
2. In `MapScreen`: a `selected` state, `onPress` on the markers, and the card (below, the full file)
3. Remove `title` / `description` from the markers — the card now does their job
4. Tap a pin, then another one, then ✕. Tap "Details"

</div>

```jsx
// components/PoiImage.js — photo from Commons, or a placeholder if there is none
import { Image, StyleSheet, Text, View } from 'react-native';
import { commonsImage } from '../utils/wikimedia';

export default function PoiImage({ file, width = 500, style }) {
  if (!file) {
    return (
      <View style={[style, styles.placeholder]}>
        <Text style={styles.icon}>📷</Text>
      </View>
    );
  }
  return <Image source={commonsImage(file, width)} style={style} />;
}

const styles = StyleSheet.create({
  placeholder: { backgroundColor: '#ecf0f1', alignItems: 'center', justifyContent: 'center' },
  icon: { fontSize: 28 },
});
```

```jsx
// components/PoiCard.js
import { StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import PoiImage from './PoiImage';
import { CATEGORIES } from '../data/pois';
import { distanceMeters, formatDistance } from '../utils/geo';
import { useLocation } from '../context/LocationContext';

export default function PoiCard({ poi, onOpen, onClose }) {
  const { coords } = useLocation();
  const distance = distanceMeters(coords, poi);

  return (
    <View style={styles.card}>
      <PoiImage file={poi.image} width={300} style={styles.photo} />
      <View style={styles.info}>
        <Text style={styles.tag}>{CATEGORIES[poi.category].label}</Text>
        <Text style={styles.title} numberOfLines={2}>{poi.title}</Text>
        <Text style={styles.distance}>🚶 {formatDistance(distance)}</Text>
        <TouchableOpacity onPress={onOpen}>
          <Text style={styles.link}>Details →</Text>
        </TouchableOpacity>
      </View>
      <TouchableOpacity onPress={onClose} style={styles.close} hitSlop={10}>
        <Text style={styles.closeText}>✕</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    position: 'absolute', left: 10, right: 10, bottom: 10,
    flexDirection: 'row', backgroundColor: 'white', borderRadius: 12, padding: 10,
    shadowColor: '#000', shadowOpacity: 0.2, shadowRadius: 6, shadowOffset: { width: 0, height: 2 },
    elevation: 5,
  },
  photo: { width: 90, height: 90, borderRadius: 8 },
  info: { flex: 1, marginLeft: 12, justifyContent: 'space-between' },
  tag: { alignSelf: 'flex-start', backgroundColor: '#eaf2fb', color: '#2980b9', fontSize: 11, paddingHorizontal: 8, paddingVertical: 2, borderRadius: 10 },
  title: { fontSize: 15, fontWeight: 'bold', color: '#2c3e50', marginRight: 16 },
  distance: { fontSize: 13, color: '#7f8c8d' },
  link: { fontSize: 14, color: '#3498db', fontWeight: 'bold' },
  close: { position: 'absolute', top: 6, right: 10 },
  closeText: { fontSize: 16, color: '#95a5a6' },
});
```

<details>
<summary>Sample solution (MapScreen.js — full)</summary>

```jsx
// screens/MapScreen.js
import { useState } from 'react';
import { StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import MapView, { Marker } from 'react-native-maps';
import { CATEGORIES, POIS } from '../data/pois';
import { useLocation } from '../context/LocationContext';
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
  const [selected, setSelected] = useState(null);

  return (
    <View style={styles.container}>
      <MapView
        style={StyleSheet.absoluteFill}
        initialRegion={CORFU_REGION}
        showsUserLocation={source === 'gps'}
        onLongPress={e => setManualLocation(e.nativeEvent.coordinate)}
      >
        {POIS.map(poi => (
          <Marker
            key={poi.id}
            coordinate={{ latitude: poi.latitude, longitude: poi.longitude }}
            pinColor={CATEGORIES[poi.category].pin}
            onPress={() => setSelected(poi)}
          />
        ))}
        {source === 'manual' && (
          <Marker coordinate={coords} pinColor="blue" title="Picked location" />
        )}
      </MapView>

      <View style={styles.banner}>
        <Text style={styles.bannerText}>{SOURCE_LABEL[source]}</Text>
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
          onOpen={() => navigation.navigate('Poi', { id: selected.id })}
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
  bannerText: { fontSize: 13, color: '#2c3e50', flexShrink: 1 },
  bannerLink: { fontSize: 13, color: '#3498db', fontWeight: 'bold', marginLeft: 10 },
});
```

</details>

<div class="tip">

**Why a card and not `react-native-maps`'s `<Callout>`?** On Android the callout is drawn as a **static image** the moment it opens — a photo that hasn't loaded yet shows up blank. The card is an ordinary React Native component: it loads images, has buttons, and behaves the same on iOS & Android. (You'll see exactly this pattern in many well-known map apps.)  
**`headers` on `<Image>`**: Without the `User-Agent` from `utils/wikimedia.js`, photos do **not** load on Android (HTTP 403). Try removing it!

</div>

**Questions**:
1. `PoiCard` calls `distanceMeters(coords, poi)` — but `poi` has other fields besides `latitude` / `longitude`. Why does it work?
2. Walk around (or long press another point) with the card open. Does the distance update? Which React mechanism does that?

---

## Exercise 5: "Nearby" list & POI screen

<div class="exercise">

**Goal**: A second tab with the POIs sorted by distance, and a full details screen

**Steps**:
1. Create `screens/ListScreen.js` and add it as the second tab (`name="List"`, `title: 'Nearby'`, icon `list`)
2. Replace the temporary `screens/PoiScreen.js` with the full one (below)
3. Long press different points on the map and watch the order of the list change

</div>

```jsx
// screens/ListScreen.js
import { useMemo } from 'react';
import { FlatList, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { CATEGORIES, POIS } from '../data/pois';
import { distanceMeters, formatDistance } from '../utils/geo';
import { useLocation } from '../context/LocationContext';
import PoiImage from '../components/PoiImage';

export default function ListScreen({ navigation }) {
  const { coords } = useLocation();

  // Recomputed only when the location changes
  const sorted = useMemo(
    () =>
      POIS.map(poi => ({ ...poi, distance: distanceMeters(coords, poi) }))
        .sort((a, b) => a.distance - b.distance),
    [coords]
  );

  return (
    <FlatList
      data={sorted}
      keyExtractor={item => item.id}
      contentContainerStyle={styles.list}
      renderItem={({ item }) => (
        <TouchableOpacity
          style={styles.row}
          onPress={() => navigation.navigate('Poi', { id: item.id })}
        >
          <PoiImage file={item.image} width={120} style={styles.thumb} />
          <View style={styles.info}>
            <Text style={styles.title} numberOfLines={2}>{item.title}</Text>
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

```jsx
// screens/PoiScreen.js
import { Linking, ScrollView, StyleSheet, Text, View } from 'react-native';
import { CATEGORIES, POIS } from '../data/pois';
import { distanceMeters, formatDistance } from '../utils/geo';
import { useLocation } from '../context/LocationContext';
import PoiImage from '../components/PoiImage';

export default function PoiScreen({ route }) {
  const poi = POIS.find(p => p.id === route.params.id);
  const { coords, source } = useLocation();
  const distance = distanceMeters(coords, poi);

  return (
    <ScrollView>
      <PoiImage file={poi.image} width={1000} style={styles.photo} />
      <View style={styles.body}>
        <Text style={styles.tag}>{CATEGORIES[poi.category].label}</Text>
        <Text style={styles.title}>{poi.title}</Text>
        <Text style={styles.meta}>📍 {poi.latitude.toFixed(5)}, {poi.longitude.toFixed(5)}</Text>
        <Text style={styles.meta}>
          🚶 {formatDistance(distance)}
          {source === 'manual' ? ' (from the picked location)' : ''}
        </Text>
        <Text
          style={styles.link}
          onPress={() => Linking.openURL(`https://www.wikidata.org/wiki/${poi.id}`)}
        >
          Wikidata: {poi.id}
        </Text>
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  photo: { width: '100%', height: 250 },
  body: { padding: 20 },
  tag: { alignSelf: 'flex-start', backgroundColor: '#eaf2fb', color: '#2980b9', fontSize: 12, paddingHorizontal: 10, paddingVertical: 3, borderRadius: 12 },
  title: { fontSize: 24, fontWeight: 'bold', color: '#2c3e50', marginVertical: 10 },
  meta: { fontSize: 15, color: '#555', marginBottom: 6 },
  link: { fontSize: 15, color: '#3498db', marginTop: 6 },
});
```

<details>
<summary>Sample solution (App.js — Tabs with two screens)</summary>

```jsx
// App.js
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { Ionicons } from '@expo/vector-icons';
import MapScreen from './screens/MapScreen';
import ListScreen from './screens/ListScreen';
import PoiScreen from './screens/PoiScreen';
import { LocationProvider } from './context/LocationContext';
import { POIS } from './data/pois';

const Stack = createNativeStackNavigator();
const Tab = createBottomTabNavigator();

function Tabs() {
  return (
    <Tab.Navigator>
      <Tab.Screen
        name="Map"
        component={MapScreen}
        options={{
          title: 'Map',
          tabBarIcon: ({ color, size }) => <Ionicons name="map" color={color} size={size} />,
        }}
      />
      <Tab.Screen
        name="List"
        component={ListScreen}
        options={{
          title: 'Nearby',
          tabBarIcon: ({ color, size }) => <Ionicons name="list" color={color} size={size} />,
        }}
      />
    </Tab.Navigator>
  );
}

export default function App() {
  return (
    <LocationProvider>
      <NavigationContainer>
        <Stack.Navigator>
          <Stack.Screen name="Tabs" component={Tabs} options={{ headerShown: false }} />
          <Stack.Screen
            name="Poi"
            component={PoiScreen}
            options={({ route }) => ({
              title: POIS.find(p => p.id === route.params.id)?.title ?? 'POI',
            })}
          />
        </Stack.Navigator>
      </NavigationContainer>
    </LocationProvider>
  );
}
```

</details>

**Questions**:
1. In `useMemo` we create **new** objects with `{ ...poi, distance }` instead of writing `poi.distance = ...`. What would go wrong with the latter? (Hint: `POIS` is shared by the whole app.)
2. The GPS location changes every ~10 m. How many times is the list re-sorted while you are **not** moving?

---

## Exercise 6: Check-in & collection

<div class="exercise">

**Goal**: An **"I'm here!"** button, enabled only within ≤100 m. POIs you have visited turn green on the map and get a ✅ in the list

**Steps**:
1. Create `context/CollectionContext.js` — the same pattern as Lab 05's `FavoritesContext`
2. In `App.js`, also wrap with `<CollectionProvider>` (inside the `LocationProvider`)
3. In `PoiScreen`, add the check-in button (below)
4. In `MapScreen`, change `pinColor` to show **status** instead of category, using the `pinColorFor` function
5. In `ListScreen`, add a ✅ next to the title of collected POIs
6. **Location simulation**: long press **exactly on** a POI, open its details and tap "I'm here!"

</div>

```jsx
// context/CollectionContext.js
import { createContext, useContext, useMemo, useReducer } from 'react';

const CollectionContext = createContext(null);

// state: { [poiId]: check-in timestamp }
function collectionReducer(state, action) {
  switch (action.type) {
    case 'CHECK_IN':
      if (state[action.payload.id]) return state; // already collected
      return { ...state, [action.payload.id]: action.payload.at };
    case 'RESET':
      return {};
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

export function CollectionProvider({ children }) {
  const [collected, dispatch] = useReducer(collectionReducer, {});

  const value = useMemo(
    () => ({
      collected,
      count: Object.keys(collected).length,
      isCollected: id => Boolean(collected[id]),
      // Date.now() is called here, NOT inside the reducer: the reducer must be pure
      checkIn: id => dispatch({ type: 'CHECK_IN', payload: { id, at: Date.now() } }),
      reset: () => dispatch({ type: 'RESET' }),
    }),
    [collected]
  );

  return <CollectionContext.Provider value={value}>{children}</CollectionContext.Provider>;
}

export function useCollection() {
  const ctx = useContext(CollectionContext);
  if (!ctx) throw new Error('useCollection must be used within a CollectionProvider');
  return ctx;
}
```

```js
// utils/geo.js — additions
export const CHECK_IN_RADIUS_M = 100;

// Pin colour depending on the POI's status
export function pinColorFor(poi, collected) {
  if (collected) return 'green';     // collected
  if (!poi.image) return 'orange';   // needs a photo!
  return 'red';                      // not visited yet
}
```

```jsx
// screens/PoiScreen.js — additions
import { Linking, ScrollView, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { CHECK_IN_RADIUS_M, distanceMeters, formatDistance } from '../utils/geo';
import { useCollection } from '../context/CollectionContext';

// ...inside PoiScreen, after const distance = ...
const { isCollected, checkIn } = useCollection();
const collected = isCollected(poi.id);
const inRange = distance <= CHECK_IN_RADIUS_M;

// ...in the JSX, after the Wikidata link
{collected ? (
  <Text style={styles.done}>✅ You have collected it!</Text>
) : (
  <TouchableOpacity
    style={[styles.button, !inRange && styles.buttonDisabled]}
    disabled={!inRange}
    onPress={() => checkIn(poi.id)}
  >
    <Text style={styles.buttonText}>
      {inRange
        ? "📍 I'm here!"
        : `Get ${formatDistance(distance - CHECK_IN_RADIUS_M)} closer`}
    </Text>
  </TouchableOpacity>
)}

// extra styles
button: { backgroundColor: '#27ae60', padding: 15, borderRadius: 10, alignItems: 'center', marginTop: 20 },
buttonDisabled: { backgroundColor: '#bdc3c7' },
buttonText: { color: 'white', fontSize: 16, fontWeight: 'bold' },
done: { fontSize: 18, color: '#27ae60', fontWeight: 'bold', textAlign: 'center', marginTop: 20 },
```

```jsx
// screens/MapScreen.js — changes
import { useCollection } from '../context/CollectionContext';
import { pinColorFor } from '../utils/geo';
// ...
const { isCollected } = useCollection();
// ...
pinColor={pinColorFor(poi, isCollected(poi.id))}
```

<details>
<summary>Sample solution (ListScreen — ✅ on collected POIs)</summary>

```jsx
import { useCollection } from '../context/CollectionContext';
// ...
const { isCollected } = useCollection();
// ...
<Text style={styles.title} numberOfLines={2}>
  {isCollected(item.id) ? '✅ ' : ''}{item.title}
</Text>
```

</details>

<div class="tip">

**Location simulation** — to test check-in without walking to the Old Fortress:
- **Inside the app** (on any device): long press on the map — we built this in Exercise 3
- **iOS Simulator**: Features → Location → Custom Location…
- **Android Emulator**: ⋮ (Extended controls) → Location → pick a point → Set location

**GPS accuracy vs 100 m**: with ±30 m accuracy, someone at 90 m may "appear" to be at 120 m. That's why the check-in radius should **not** be too small (e.g. 10 m) — and it's a good idea to show the `accuracy` to the user.

</div>

**Questions**:
1. Check in, then close and reopen the app. What happened to your collection? What would it take for it to "survive"? (Hint: Lecture 7 — AsyncStorage.)
2. Holy Trinity Anglican Church is orange. Why? Where on Wikidata would something need to be added for it to turn red?

---

## Exercise 7 (optional): Leaflet + OpenStreetMap in a WebView

<div class="exercise">

**Goal**: The same map with **Leaflet** and **OpenStreetMap** maps, inside a `WebView`. No Google, no Apple, no key — even in your own APK

**Steps**:
1. `npx expo install react-native-webview`
2. Create `screens/LeafletScreen.js` (below) and add it as a third tab (`title: 'Leaflet'`, icon `globe`)
3. Tap a pin: the **same** `PoiCard` as with `react-native-maps` appears
4. Compare the two maps: smoothness when zooming, load time, look

</div>

```jsx
// screens/LeafletScreen.js
import { useMemo, useState } from 'react';
import { StyleSheet, View } from 'react-native';
import { WebView } from 'react-native-webview';
import { POIS } from '../data/pois';
import { CORFU } from '../context/LocationContext';
import PoiCard from '../components/PoiCard';

// A whole HTML page in a string. It runs inside the WebView's browser.
const leafletHtml = (pois, center) => `<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <style>html, body, #map { height: 100%; margin: 0; }</style>
</head>
<body>
  <div id="map"></div>
  <script>
    const map = L.map('map').setView([${center.latitude}, ${center.longitude}], 15);
    L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
    }).addTo(map);

    const pois = ${JSON.stringify(pois)};
    pois.forEach(p => {
      L.marker([p.latitude, p.longitude])
        .addTo(map)
        // web → React Native: send the POI's id as a message
        .on('click', () => window.ReactNativeWebView.postMessage(p.id));
    });
  </script>
</body>
</html>`;

export default function LeafletScreen({ navigation }) {
  const [selected, setSelected] = useState(null);

  // useMemo: the same source on every render — otherwise the WebView reloads the whole page
  const source = useMemo(() => ({ html: leafletHtml(POIS, CORFU) }), []);

  return (
    <View style={styles.container}>
      <WebView
        source={source}
        originWhitelist={['*']}
        onMessage={e => setSelected(POIS.find(p => p.id === e.nativeEvent.data))}
      />
      {selected && (
        <PoiCard
          poi={selected}
          onClose={() => setSelected(null)}
          onOpen={() => navigation.navigate('Poi', { id: selected.id })}
        />
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
});
```

<div class="tip">

**Two worlds**: The Leaflet page and the React Native app do **not** share variables. They communicate with **messages**: web → RN with `window.ReactNativeWebView.postMessage(string)` and `onMessage`, RN → web with `webViewRef.current.injectJavaScript('...')`.  
**OpenStreetMap rules**: OSM's tile servers are free but **shared**: the "© OpenStreetMap contributors" credit is mandatory, no bulk tile downloading, no offline storage. A class is comfortably within the limits.  
**Offline**: Leaflet is loaded from `unpkg.com` — without a connection the map stays blank.

</div>

**Questions**:
1. Collect a POI (Exercise 6). Does its pin turn green in Leaflet? Why not? What would it take? (Hint: `injectJavaScript`, or a `key` on the `WebView`.)
2. Which of the two would you choose for the course assignment, and why?

---

## 🎯 Bonus Challenge A: "Centre on me" button

Add a round button at the bottom right of `MapScreen` that moves the map to the current location:
- `const mapRef = useRef(null);` and `<MapView ref={mapRef} ...>`
- `mapRef.current.animateToRegion({ ...coords, latitudeDelta: 0.01, longitudeDelta: 0.01 }, 500)`
- Make sure the `PoiCard` doesn't hide it

## 🎯 Bonus Challenge B: Category filter

A horizontal row of "chips" above the list (and the map), one per category, with its number of POIs: `Museums (4)`. Tap → only the POIs of that category are shown. It's **derived state** — remember Lab 04's search filter.

## 🎯 Bonus Challenge C: Accuracy indicator

In the map banner, show the GPS accuracy (`± 12 m`) from `useLocation()`'s `accuracy`. If the accuracy is worse than 50 m, show a warning on the check-in button.

---

## Common Troubleshooting Issues

### Issue 1: White / blank screen where the map should be
- `MapView` has no size: it needs `style={StyleSheet.absoluteFill}` or `flex: 1` **and** its parent needs `flex: 1`
- You are running on web (`w`) — `react-native-maps` does not support web

### Issue 2: Photos don't show on Android (but do on iOS)
- The `User-Agent` header is missing: use `commonsImage()` from `utils/wikimedia.js`, not a bare `{ uri }`

### Issue 3: The app no longer asks for location permission
- You refused it once and the system remembers the answer. Device Settings → Expo Go → Location

### Issue 4: The location never changes / stays at the Corfu town centre
- Permission was not granted (check `permission`), or the device's location is turned off
- On an emulator, set a location from Extended controls / Features → Location
- Inside buildings the GPS may take a long time to get a fix — try near a window

### Issue 5: Pins appear in the wrong place (e.g. in the Indian Ocean)
- You swapped `latitude` and `longitude`. Wikidata writes `Point(lon lat)`!

### Issue 6: "useLocation must be used within a LocationProvider"
- The `LocationProvider` must wrap the **whole** `NavigationContainer`

### Issue 7: The Leaflet WebView keeps reloading
- `source` is re-created on every render — put it in `useMemo` (or outside the component)

---

## Checklist

**Map**:
- [ ] Full-screen map with 12 pins in Corfu
- [ ] Tap on a pin → card with photo, category, distance; "Details" opens the POI screen
- [ ] Holy Trinity shows a 📷 placeholder instead of a photo
- [ ] Pin colours: green (collected), orange (no photo), red (the rest)

**Location**:
- [ ] The app asks for permission; if you refuse, it works with the Corfu town centre
- [ ] Blue dot at your location (when GPS is available)
- [ ] Long press on the map sets a location; "Back to GPS" cancels it
- [ ] The "Nearby" list is sorted by distance and updates when the location changes

**Check-in**:
- [ ] "I'm here!" enabled only within ≤100 m, otherwise it shows how much closer you need to get
- [ ] After check-in: ✅ on the POI screen and in the list, green pin
- [ ] (Optional) The same map with Leaflet + OSM in a WebView

**Code Quality**:
- [ ] Folder structure: `data/`, `utils/`, `context/`, `components/`, `screens/`
- [ ] Location tracking stops in the `useEffect` cleanup
- [ ] No console errors / warnings

---
