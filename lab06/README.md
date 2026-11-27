# React Native Lab Exercises 6
## Εργαστηριακές Ασκήσεις: Θέση χρήστη & Χάρτες

**Προαπαιτούμενα**: Ολοκληρωμένο το [Lab 05](../lab05/README.md) — React Navigation (stack & tabs), Context & `useReducer`.

**Στόχοι του εργαστηρίου**:
- ✅ Χάρτης με **`react-native-maps`** και **markers** (pins)
- ✅ Θέση χρήστη με **`expo-location`**: άδεια, παρακολούθηση θέσης, εναλλακτική όταν ο χρήστης αρνηθεί
- ✅ **Απόσταση** μεταξύ σημείων (τύπος haversine) και **ταξινόμηση** κατά απόσταση
- ✅ **Κάρτα προεπισκόπησης** στο tap ενός pin
- ✅ **Check-in** μόνο σε απόσταση ≤100 m και **προσομοίωση θέσης** για δοκιμές
- ✅ (Προαιρετικά) Ο ίδιος χάρτης με **Leaflet + OpenStreetMap** μέσα σε `WebView`

Τελικό αποτέλεσμα: η εφαρμογή **poiapp** με σημεία ενδιαφέροντος (POIs) της πόλης της Κέρκυρας σε χάρτη και σε λίστα "Κοντά μου", οθόνη λεπτομερειών και κουμπί **«Είμαι εδώ!»** που "συλλέγει" ένα POI όταν βρίσκεστε δίπλα του.

<div class="tip">

**Από πού έρχονται τα δεδομένα;** Τα 12 POIs αυτού του εργαστηρίου είναι **πραγματικά** αντικείμενα του **Wikidata** (Q-ID, συντεταγμένες από το P625, φωτογραφία από το P18), γραμμένα "με το χέρι" σε ένα αρχείο. Στο **Lab 07** θα τα φέρνουμε **live** από τα APIs της Wikimedia — γι' αυτό τα κρατάμε από την αρχή σε ξεχωριστό module.

</div>

---

## Άσκηση 0: Νέο project & εγκατάσταση

```bash
cd ~/ReactNativeLab
npx create-expo-app@latest poiapp --template blank
cd poiapp

npx expo install react-native-maps expo-location @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs react-native-screens react-native-safe-area-context @expo/vector-icons

npx expo start
```

| Package | Ρόλος |
|---|---|
| `react-native-maps` | Component `MapView` & `Marker` — Apple Maps (iOS), Google Maps (Android) |
| `expo-location` | Άδεια θέσης, τρέχουσα θέση, παρακολούθηση θέσης |
| `@react-navigation/*`, `react-native-screens`, `react-native-safe-area-context`, `@expo/vector-icons` | Navigation — όπως στο Lab 05 |

<div class="tip">

**Χρειάζεται API key;** **Όχι**, όσο δουλεύετε με το **Expo Go**: το `react-native-maps` περιλαμβάνεται ήδη στο Expo Go, στο iOS χρησιμοποιεί Apple Maps (ποτέ key) και στο Android το Expo Go έχει ήδη δικό του Google Maps key. Key χρειάζεται **μόνο** αν φτιάξετε δικό σας APK — δείτε τις διαφάνειες, ενότητα «Google Maps API key».  
**Web**: Το `react-native-maps` **δεν** υποστηρίζει web. Δοκιμάστε σε κινητό με Expo Go (QR code) ή σε emulator / simulator, όχι με `w`.

</div>

---

## Θεωρία: Συντεταγμένες, ακρίβεια & θέση

**Συντεταγμένες (WGS84)**: γεωγραφικό πλάτος **latitude** (-90…90, Βορράς/Νότος) και μήκος **longitude** (-180…180, Ανατολή/Δύση). Το κέντρο της Κέρκυρας: `{ latitude: 39.6243, longitude: 19.9197 }`.

| Δεκαδικά | Ακρίβεια (περίπου) | Χρήση |
|---|---|---|
| 2 (`39.62`) | ~1,1 km | "Γειτονιά" — αρκετό για cache ανά περιοχή (Lab 07) |
| 4 (`39.6243`) | ~11 m | Κτίριο |
| 5 (`39.62431`) | ~1,1 m | Πόρτα — το όριο του GPS ενός κινητού |

<div class="tip">

**Προσοχή στη σειρά!** Το `react-native-maps` και το Leaflet θέλουν **(lat, lon)**, αλλά το WKT / GeoJSON του Wikidata γράφει `Point(19.9197 39.6243)` δηλαδή **(lon, lat)**. Αν τα pins σας βρεθούν στη Σομαλία, αντιστρέψατε τη σειρά.

</div>

**Θέση χρήστη με `expo-location`**:

| Συνάρτηση | Τι κάνει |
|---|---|
| `requestForegroundPermissionsAsync()` | Ζητά άδεια θέσης όσο η εφαρμογή είναι ανοιχτή → `{ status: 'granted' \| 'denied' }` |
| `getCurrentPositionAsync({ accuracy })` | Μία μέτρηση θέσης (Promise) |
| `watchPositionAsync(options, callback)` | Συνεχής παρακολούθηση: καλεί το callback σε κάθε μετακίνηση. Επιστρέφει subscription → `.remove()` |

Κάθε μέτρηση έχει `coords.latitude`, `coords.longitude` και **`coords.accuracy`** (σε μέτρα): το GPS ενός κινητού έχει συνήθως ακρίβεια **5–50 m**, χειρότερη μέσα σε κτίρια και σε στενά δρομάκια.

---

## Άσκηση 1: Δεδομένα & γεωμετρία

<div class="exercise">

**Στόχος**: Τα POIs, η απόσταση και οι φωτογραφίες σε δικά τους modules

**Βήματα**:
1. Δημιουργήστε τους φακέλους `data/` και `utils/`
2. Γράψτε τα τρία αρχεία παρακάτω
3. Ανοίξτε το [Q606185](https://www.wikidata.org/wiki/Q606185) στο Wikidata: βρείτε τις ιδιότητες **P625** (συντεταγμένες) και **P18** (εικόνα). Ταιριάζουν με το `data/pois.js`;

</div>

```js
// data/pois.js — πραγματικά αντικείμενα του Wikidata (στο Lab 07 θα έρχονται live)
export const CATEGORIES = {
  museum:        { label: 'Μουσεία',   qid: 'Q33506',  pin: 'violet' },
  fortification: { label: 'Οχυρώσεις', qid: 'Q57821',  pin: 'tomato' },
  square:        { label: 'Πλατείες',  qid: 'Q174782', pin: 'teal' },
  church:        { label: 'Εκκλησίες', qid: 'Q16970',  pin: 'gold' },
};

// image: όνομα αρχείου στο Wikimedia Commons (ιδιότητα P18) — null αν δεν υπάρχει
export const POIS = [
  { id: 'Q606185',    title: 'Παλαιό Φρούριο της Κέρκυρας', category: 'fortification', latitude: 39.623333, longitude: 19.929444, image: 'Kerkyrapalaiofrourio.JPG' },
  { id: 'Q603447',    title: 'Νέο Φρούριο Κέρκυρας', category: 'fortification', latitude: 39.625309, longitude: 19.916807, image: 'Corfou-ville-nouvelle citadelle.jpg' },
  { id: 'Q4785398',   title: 'Αρχαιολογικό Μουσείο Κέρκυρας', category: 'museum', latitude: 39.6188, longitude: 19.9219, image: 'Museu Arqueològic de Corfú, exterior.JPG' },
  { id: 'Q495148',    title: 'Μουσείο Ασιατικής Τέχνης', category: 'museum', latitude: 39.625806, longitude: 19.92475, image: 'Museum of Asian art of Corfu 334.JPG' },
  { id: 'Q3330811',   title: 'Σερβικό Μουσείο Κέρκυρας', category: 'museum', latitude: 39.622125, longitude: 19.922181, image: 'Serbian Museum (Corfu) 01.jpg' },
  { id: 'Q824940',    title: 'Μον Ρεπό', category: 'museum', latitude: 39.606389, longitude: 19.926111, image: 'Corfu Mon Repos R01.jpg' },
  { id: 'Q16900398',  title: 'Σπιανάδα', category: 'square', latitude: 39.623, longitude: 19.925, image: '20140417 corfu147.JPG' },
  { id: 'Q137462229', title: 'Πλατεία Χρήστου Τσιριγώτη', category: 'square', latitude: 39.621391, longitude: 19.916372, image: 'Psychiatric square dendrinos street.jpg' },
  { id: 'Q75963059',  title: 'Πλατεία Σπηλίας', category: 'square', latitude: 39.626389, longitude: 19.919167, image: 'Spilias Square Corfu.jpg' },
  { id: 'Q17329340',  title: 'Μητροπολιτικός Ναός Παναγίας Σπηλαιώτισσας', category: 'church', latitude: 39.625835, longitude: 19.921283, image: '20140417 corfu291 Orthodox metropolitan cathedral of Corfu.jpg' },
  { id: 'Q125939491', title: 'Ανουντσιάτα', category: 'church', latitude: 39.623672, longitude: 19.921294, image: 'Corfu Annunziata R02.jpg' },
  { id: 'Q108690728', title: 'Holy Trinity Anglican Church', category: 'church', latitude: 39.624964, longitude: 19.922337, image: null },
];
```

```js
// utils/geo.js
const EARTH_RADIUS_M = 6371000;
const toRad = deg => (deg * Math.PI) / 180;

// Απόσταση σε μέτρα πάνω στη σφαίρα (τύπος haversine)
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
// Η Wikimedia απορρίπτει (HTTP 403) αιτήματα με "γενικό" User-Agent — π.χ. το default του Android.
// Κάθε αίτημα δηλώνει ποια εφαρμογή είναι και πού θα βρει κανείς τους δημιουργούς της.
export const USER_AGENT = 'IonioPOI-lab06/1.0 (https://github.com/riggas-ionio/mobile-apps)';

// Φωτογραφία από το Commons στο ζητούμενο πλάτος — έτοιμο source για το <Image>
export function commonsImage(fileName, width = 500) {
  return {
    uri: `https://commons.wikimedia.org/wiki/Special:FilePath/${encodeURIComponent(fileName)}?width=${width}`,
    headers: { 'User-Agent': USER_AGENT },
  };
}
```

**Δοκιμή**: Προσωρινά, στην αρχή του `App.js`:

```js
import { distanceMeters, formatDistance } from './utils/geo';
const CORFU = { latitude: 39.6243, longitude: 19.9197 };
console.log(formatDistance(distanceMeters(CORFU, { latitude: 39.623333, longitude: 19.929444 })));
// → 841 m (Παλαιό Φρούριο)
```

<div class="tip">

**Γιατί όχι απλά Πυθαγόρειο;** Μία μοίρα longitude **δεν** έχει σταθερό μήκος: στον Ισημερινό είναι ~111 km, στην Κέρκυρα (~40° Β) ~86 km, στους πόλους 0. Ο τύπος haversine υπολογίζει την απόσταση πάνω στη σφαίρα. Για αποστάσεις λίγων km η διαφορά από το "σωστό" (ελλειψοειδές) είναι αμελητέα.  
**`Special:FilePath`**: δίνει ένα αρχείο του Commons μόνο από το όνομά του, σε όποιο πλάτος ζητήσετε (`?width=`) — δεν χρειάζεται να ξέρετε τη διαδρομή `/thumb/6/6c/...`.

</div>

---

## Άσκηση 2: Ο πρώτος χάρτης

<div class="exercise">

**Στόχος**: Χάρτης πλήρους οθόνης με ένα pin ανά POI, μέσα στη δομή navigation της εφαρμογής

**Βήματα**:
1. Δημιουργήστε το `screens/MapScreen.js` και ένα προσωρινό `screens/PoiScreen.js`
2. Γράψτε το `App.js` — τα tabs είναι **μέσα** σε ένα stack, ώστε η οθόνη λεπτομερειών να ανοίγει **πάνω** από τα tabs
3. Μετακινήστε και κάντε zoom στον χάρτη. Πατήστε ένα pin: τι εμφανίζεται;

</div>

```jsx
// screens/MapScreen.js
import { StyleSheet, View } from 'react-native';
import MapView, { Marker } from 'react-native-maps';
import { CATEGORIES, POIS } from '../data/pois';

const CORFU_REGION = {
  latitude: 39.6205,
  longitude: 19.9225,
  latitudeDelta: 0.035,  // πόσο "ύψος" χάρτη φαίνεται, σε μοίρες → zoom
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
// screens/PoiScreen.js — προσωρινό, θα το ολοκληρώσουμε στην Άσκηση 5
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
          title: 'Χάρτης',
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

**Stack γύρω από tabs** (αντίστροφα από το Lab 05): εκεί κάθε tab είχε το δικό του stack. Εδώ η οθόνη `Poi` ανοίγει από **δύο** tabs (Χάρτης & Λίστα, Άσκηση 5) και καλύπτει το tab bar — γι' αυτό είναι στο εξωτερικό stack.  
**`pinColor` στο Android**: το Google Maps κρατάει μόνο την **απόχρωση** (hue). Χρησιμοποιήστε ονόματα όπως `red`, `tomato`, `orange`, `gold`, `yellow`, `green`, `teal`, `aqua`, `blue`, `violet`, `purple` — όχι αποχρώσεις του γκρι.

</div>

**Ερωτήσεις**:
1. Τι αλλάζει αν βάλετε `latitudeDelta: 0.005`; Και `0.5`;
2. Γιατί το `MapView` έχει `style={StyleSheet.absoluteFill}` και όχι `flex: 1`; (Υπόδειξη: τι θα θέλουμε να ζωγραφίσουμε **πάνω** από τον χάρτη στις επόμενες ασκήσεις;)

---

## Άσκηση 3: Η θέση του χρήστη

<div class="exercise">

**Στόχος**: Ένα `LocationContext` που δίνει σε όλη την εφαρμογή την τρέχουσα θέση — από το GPS, από σημείο που διάλεξε ο χρήστης, ή την προεπιλογή (κέντρο Κέρκυρας)

**Βήματα**:
1. Δημιουργήστε το `context/LocationContext.js` (παρακάτω)
2. Στο `App.js` τυλίξτε το `NavigationContainer` με `<LocationProvider>`
3. Ενημερώστε το `MapScreen` (παρακάτω): μπλε κουκκίδα θέσης, **long press** για επιλογή σημείου, banner με την πηγή της θέσης
4. Ανοίξτε την εφαρμογή: σας ζητήθηκε άδεια; Δοκιμάστε **«Να μην επιτρέπεται»** (Don't allow) — η εφαρμογή πρέπει να συνεχίζει να λειτουργεί

</div>

```jsx
// context/LocationContext.js
import { createContext, useContext, useEffect, useMemo, useState } from 'react';
import * as Location from 'expo-location';

export const CORFU = { latitude: 39.6243, longitude: 19.9197 };

const LocationContext = createContext(null);

export function LocationProvider({ children }) {
  const [gps, setGps] = useState(null);             // τελευταία θέση από το GPS
  const [manual, setManual] = useState(null);       // σημείο που διάλεξε ο χρήστης
  const [permission, setPermission] = useState(null); // 'granted' | 'denied' | null

  useEffect(() => {
    let subscription = null;
    let cancelled = false;

    (async () => {
      const { status } = await Location.requestForegroundPermissionsAsync();
      if (cancelled) return;
      setPermission(status);
      if (status !== 'granted') return; // χωρίς άδεια: μένουμε στην προεπιλογή

      subscription = await Location.watchPositionAsync(
        { accuracy: Location.Accuracy.Balanced, distanceInterval: 10 }, // νέα τιμή ανά ≥10 m
        loc => setGps({
          latitude: loc.coords.latitude,
          longitude: loc.coords.longitude,
          accuracy: loc.coords.accuracy,
        })
      );
      if (cancelled) subscription.remove(); // το component έφυγε όσο περιμέναμε
    })();

    // cleanup: σταματάμε την παρακολούθηση — αλλιώς το GPS μένει αναμμένο
    return () => {
      cancelled = true;
      subscription?.remove();
    };
  }, []);

  // Προτεραιότητα: επιλογή χρήστη → GPS → κέντρο Κέρκυρας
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
  if (!ctx) throw new Error('useLocation πρέπει να χρησιμοποιείται μέσα σε LocationProvider');
  return ctx;
}
```

```jsx
// screens/MapScreen.js — προσθήκες
import { StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { useLocation } from '../context/LocationContext';
// ...

const SOURCE_LABEL = {
  gps: '📡 Θέση από GPS',
  manual: '👆 Επιλεγμένη θέση (long press στον χάρτη)',
  default: '🏛️ Προεπιλογή: κέντρο Κέρκυρας',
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
        {/* ...τα Marker των POIs όπως πριν... */}
        {source === 'manual' && (
          <Marker coordinate={coords} pinColor="blue" title="Επιλεγμένη θέση" />
        )}
      </MapView>

      <View style={styles.banner}>
        <Text style={styles.bannerText}>{SOURCE_LABEL[source]}</Text>
        {source === 'manual' && (
          <TouchableOpacity onPress={followGps}>
            <Text style={styles.bannerLink}>Επιστροφή στο GPS</Text>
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

**Γιατί όλη αυτή η "τελετή" στο `useEffect`;** Το `watchPositionAsync` επιστρέφει subscription **ασύγχρονα**. Αν ο χρήστης φύγει από την οθόνη πριν αυτό ολοκληρωθεί, η cleanup έχει ήδη τρέξει — το `cancelled` μάς λέει να κλείσουμε αμέσως τη subscription που μόλις πήραμε. Το ίδιο pattern με το `useFetch` του Lab 04.  
**Derived state**: τα `coords` και `source` **δεν** είναι state — υπολογίζονται σε κάθε render από τα `manual` / `gps`. Ένα state λιγότερο, ένα bug λιγότερο.  
**Ιδιωτικότητα**: η θέση μένει στη συσκευή. Ζητάμε **μόνο** foreground άδεια — background χρειάζεται μόνο για εφαρμογές τύπου navigation / fitness.

</div>

**Ερωτήσεις**:
1. Αφαιρέστε προσωρινά το `return () => {...}` του `useEffect`. Τι πρόβλημα θα δημιουργούσε αυτό σε μια πραγματική εφαρμογή;
2. Αρνηθήκατε την άδεια — πώς τη δίνετε τώρα; (Υπόδειξη: Ρυθμίσεις συσκευής → Expo Go → Τοποθεσία.) Γιατί η εφαρμογή **δεν** μπορεί να σας ξαναρωτήσει;

---

## Άσκηση 4: Κάρτα προεπισκόπησης στο tap ενός pin

<div class="exercise">

**Στόχος**: Στο tap ενός pin εμφανίζεται στο κάτω μέρος του χάρτη μια κάρτα με φωτογραφία, τίτλο, κατηγορία και απόσταση

**Βήματα**:
1. Δημιουργήστε τα `components/PoiImage.js` και `components/PoiCard.js`
2. Στο `MapScreen`: state `selected`, `onPress` στα markers, και η κάρτα (παρακάτω, το πλήρες αρχείο)
3. Αφαιρέστε τα `title` / `description` από τα markers — τη δουλειά τους την κάνει πλέον η κάρτα
4. Πατήστε ένα pin, μετά ένα άλλο, μετά το ✕. Πατήστε «Λεπτομέρειες»

</div>

```jsx
// components/PoiImage.js — φωτογραφία από το Commons ή placeholder αν δεν υπάρχει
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
          <Text style={styles.link}>Λεπτομέρειες →</Text>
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
<summary>Ενδεικτική λύση (MapScreen.js — πλήρες)</summary>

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
  gps: '📡 Θέση από GPS',
  manual: '👆 Επιλεγμένη θέση (long press στον χάρτη)',
  default: '🏛️ Προεπιλογή: κέντρο Κέρκυρας',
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
          <Marker coordinate={coords} pinColor="blue" title="Επιλεγμένη θέση" />
        )}
      </MapView>

      <View style={styles.banner}>
        <Text style={styles.bannerText}>{SOURCE_LABEL[source]}</Text>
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

**Γιατί κάρτα και όχι το `<Callout>` του `react-native-maps`;** Στο Android το callout ζωγραφίζεται ως **στατική εικόνα** τη στιγμή που ανοίγει — μια φωτογραφία που δεν έχει φορτώσει ακόμα εμφανίζεται κενή. Η κάρτα είναι ένα κανονικό React Native component: φορτώνει εικόνες, έχει κουμπιά, και ίδια συμπεριφορά σε iOS & Android. (Σε πολλές γνωστές εφαρμογές χαρτών θα δείτε ακριβώς αυτό το pattern.)  
**`headers` στο `<Image>`**: Χωρίς το `User-Agent` του `utils/wikimedia.js`, στο Android οι φωτογραφίες **δεν** φορτώνουν (HTTP 403). Δοκιμάστε να το αφαιρέσετε!

</div>

**Ερωτήσεις**:
1. Το `PoiCard` καλεί το `distanceMeters(coords, poi)` — όμως το `poi` έχει και άλλα πεδία εκτός από `latitude` / `longitude`. Γιατί δουλεύει;
2. Περπατήστε (ή κάντε long press σε άλλο σημείο) με την κάρτα ανοιχτή. Ενημερώνεται η απόσταση; Ποιος μηχανισμός του React το κάνει αυτό;

---

## Άσκηση 5: Λίστα "Κοντά μου" & οθόνη POI

<div class="exercise">

**Στόχος**: Δεύτερο tab με τα POIs ταξινομημένα κατά απόσταση, και πλήρης οθόνη λεπτομερειών

**Βήματα**:
1. Δημιουργήστε το `screens/ListScreen.js` και προσθέστε το ως δεύτερο tab (`name="List"`, `title: 'Κοντά μου'`, icon `list`)
2. Αντικαταστήστε το προσωρινό `screens/PoiScreen.js` με το πλήρες (παρακάτω)
3. Κάντε long press σε διάφορα σημεία του χάρτη και δείτε πώς αλλάζει η σειρά στη λίστα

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

  // Υπολογίζεται ξανά μόνο όταν αλλάξει η θέση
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
          {source === 'manual' ? ' (από την επιλεγμένη θέση)' : ''}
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
<summary>Ενδεικτική λύση (App.js — Tabs με δύο οθόνες)</summary>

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
          title: 'Χάρτης',
          tabBarIcon: ({ color, size }) => <Ionicons name="map" color={color} size={size} />,
        }}
      />
      <Tab.Screen
        name="List"
        component={ListScreen}
        options={{
          title: 'Κοντά μου',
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

**Ερωτήσεις**:
1. Στο `useMemo` φτιάχνουμε **νέα** αντικείμενα με `{ ...poi, distance }` αντί να γράψουμε `poi.distance = ...`. Τι θα πήγαινε στραβά με το δεύτερο; (Υπόδειξη: το `POIS` είναι κοινό για όλη την εφαρμογή.)
2. Η θέση από GPS αλλάζει κάθε ~10 m. Πόσες φορές ξαναταξινομείται η λίστα όσο **δεν** κουνιέστε;

---

## Άσκηση 6: Check-in & συλλογή

<div class="exercise">

**Στόχος**: Κουμπί **«Είμαι εδώ!»** ενεργό μόνο σε απόσταση ≤100 m. Τα POIs που έχετε επισκεφθεί γίνονται πράσινα στον χάρτη και παίρνουν ✅ στη λίστα

**Βήματα**:
1. Δημιουργήστε το `context/CollectionContext.js` — το ίδιο pattern με το `FavoritesContext` του Lab 05
2. Στο `App.js` τυλίξτε και με `<CollectionProvider>` (μέσα στο `LocationProvider`)
3. Στο `PoiScreen` προσθέστε το κουμπί check-in (παρακάτω)
4. Στο `MapScreen` αλλάξτε το `pinColor` ώστε να δείχνει **κατάσταση** αντί για κατηγορία, με τη συνάρτηση `pinColorFor`
5. Στο `ListScreen` προσθέστε ✅ δίπλα στον τίτλο των συλλεγμένων POIs
6. **Προσομοίωση θέσης**: κάντε long press **ακριβώς πάνω** σε ένα POI, ανοίξτε τις λεπτομέρειές του και πατήστε «Είμαι εδώ!»

</div>

```jsx
// context/CollectionContext.js
import { createContext, useContext, useMemo, useReducer } from 'react';

const CollectionContext = createContext(null);

// state: { [poiId]: timestamp του check-in }
function collectionReducer(state, action) {
  switch (action.type) {
    case 'CHECK_IN':
      if (state[action.payload.id]) return state; // ήδη συλλεγμένο
      return { ...state, [action.payload.id]: action.payload.at };
    case 'RESET':
      return {};
    default:
      throw new Error(`Άγνωστο action: ${action.type}`);
  }
}

export function CollectionProvider({ children }) {
  const [collected, dispatch] = useReducer(collectionReducer, {});

  const value = useMemo(
    () => ({
      collected,
      count: Object.keys(collected).length,
      isCollected: id => Boolean(collected[id]),
      // Το Date.now() καλείται εδώ, ΟΧΙ μέσα στον reducer: ο reducer πρέπει να είναι pure
      checkIn: id => dispatch({ type: 'CHECK_IN', payload: { id, at: Date.now() } }),
      reset: () => dispatch({ type: 'RESET' }),
    }),
    [collected]
  );

  return <CollectionContext.Provider value={value}>{children}</CollectionContext.Provider>;
}

export function useCollection() {
  const ctx = useContext(CollectionContext);
  if (!ctx) throw new Error('useCollection πρέπει να χρησιμοποιείται μέσα σε CollectionProvider');
  return ctx;
}
```

```js
// utils/geo.js — προσθήκες
export const CHECK_IN_RADIUS_M = 100;

// Χρώμα pin ανάλογα με την κατάσταση του POI
export function pinColorFor(poi, collected) {
  if (collected) return 'green';     // συλλεγμένο
  if (!poi.image) return 'orange';   // χρειάζεται φωτογραφία!
  return 'red';                      // δεν το έχετε επισκεφθεί ακόμα
}
```

```jsx
// screens/PoiScreen.js — προσθήκες
import { Linking, ScrollView, StyleSheet, Text, TouchableOpacity, View } from 'react-native';
import { CHECK_IN_RADIUS_M, distanceMeters, formatDistance } from '../utils/geo';
import { useCollection } from '../context/CollectionContext';

// ...μέσα στο PoiScreen, μετά το const distance = ...
const { isCollected, checkIn } = useCollection();
const collected = isCollected(poi.id);
const inRange = distance <= CHECK_IN_RADIUS_M;

// ...στο JSX, μετά το link του Wikidata
{collected ? (
  <Text style={styles.done}>✅ Το έχετε συλλέξει!</Text>
) : (
  <TouchableOpacity
    style={[styles.button, !inRange && styles.buttonDisabled]}
    disabled={!inRange}
    onPress={() => checkIn(poi.id)}
  >
    <Text style={styles.buttonText}>
      {inRange
        ? '📍 Είμαι εδώ!'
        : `Πλησιάστε ${formatDistance(distance - CHECK_IN_RADIUS_M)} ακόμα`}
    </Text>
  </TouchableOpacity>
)}

// επιπλέον styles
button: { backgroundColor: '#27ae60', padding: 15, borderRadius: 10, alignItems: 'center', marginTop: 20 },
buttonDisabled: { backgroundColor: '#bdc3c7' },
buttonText: { color: 'white', fontSize: 16, fontWeight: 'bold' },
done: { fontSize: 18, color: '#27ae60', fontWeight: 'bold', textAlign: 'center', marginTop: 20 },
```

```jsx
// screens/MapScreen.js — αλλαγές
import { useCollection } from '../context/CollectionContext';
import { pinColorFor } from '../utils/geo';
// ...
const { isCollected } = useCollection();
// ...
pinColor={pinColorFor(poi, isCollected(poi.id))}
```

<details>
<summary>Ενδεικτική λύση (ListScreen — ✅ στα συλλεγμένα)</summary>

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

**Προσομοίωση θέσης** — για να δοκιμάσετε check-in χωρίς να περπατήσετε ως το Παλαιό Φρούριο:
- **Μέσα στην εφαρμογή** (σε κάθε συσκευή): long press στον χάρτη — αυτό φτιάξαμε στην Άσκηση 3
- **iOS Simulator**: Features → Location → Custom Location…
- **Android Emulator**: ⋮ (Extended controls) → Location → επιλογή σημείου → Set location

**Ακρίβεια GPS vs 100 m**: με ακρίβεια ±30 m, κάποιος στα 90 m μπορεί να "φαίνεται" στα 120 m. Γι' αυτό η ακτίνα του check-in **δεν** πρέπει να είναι πολύ μικρή (π.χ. 10 m) — και καλό είναι να δείχνετε το `accuracy` στον χρήστη.

</div>

**Ερωτήσεις**:
1. Κάντε check-in, μετά κλείστε και ξανανοίξτε την εφαρμογή. Τι έγινε η συλλογή σας; Τι θα χρειαζόταν για να "επιζήσει"; (Υπόδειξη: Διάλεξη 7 — AsyncStorage.)
2. Το Holy Trinity Anglican Church είναι πορτοκαλί. Γιατί; Πού στο Wikidata θα έπρεπε να προστεθεί κάτι ώστε να γίνει κόκκινο;

---

## Άσκηση 7 (προαιρετική): Leaflet + OpenStreetMap σε WebView

<div class="exercise">

**Στόχος**: Ο ίδιος χάρτης με **Leaflet** και χάρτες του **OpenStreetMap**, μέσα σε ένα `WebView`. Χωρίς Google, χωρίς Apple, χωρίς key — ακόμα και σε δικό σας APK

**Βήματα**:
1. `npx expo install react-native-webview`
2. Δημιουργήστε το `screens/LeafletScreen.js` (παρακάτω) και προσθέστε το ως τρίτο tab (`title: 'Leaflet'`, icon `globe`)
3. Πατήστε ένα pin: εμφανίζεται η **ίδια** `PoiCard` με το `react-native-maps`
4. Συγκρίνετε τους δύο χάρτες: ομαλότητα στο zoom, χρόνος φόρτωσης, εμφάνιση

</div>

```jsx
// screens/LeafletScreen.js
import { useMemo, useState } from 'react';
import { StyleSheet, View } from 'react-native';
import { WebView } from 'react-native-webview';
import { POIS } from '../data/pois';
import { CORFU } from '../context/LocationContext';
import PoiCard from '../components/PoiCard';

// Μια ολόκληρη σελίδα HTML σε ένα string. Τρέχει μέσα στον browser του WebView.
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
        // web → React Native: στέλνουμε το id του POI ως μήνυμα
        .on('click', () => window.ReactNativeWebView.postMessage(p.id));
    });
  </script>
</body>
</html>`;

export default function LeafletScreen({ navigation }) {
  const [selected, setSelected] = useState(null);

  // useMemo: ίδιο source σε κάθε render — αλλιώς το WebView ξαναφορτώνει όλη τη σελίδα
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

**Δύο κόσμοι**: Η σελίδα του Leaflet και η εφαρμογή React Native **δεν** μοιράζονται μεταβλητές. Επικοινωνούν με **μηνύματα**: web → RN με `window.ReactNativeWebView.postMessage(string)` και `onMessage`, RN → web με `webViewRef.current.injectJavaScript('...')`.  
**Κανόνες του OpenStreetMap**: οι tile servers του OSM είναι δωρεάν αλλά **κοινόχρηστοι**: υποχρεωτική η αναφορά «© OpenStreetMap contributors», όχι μαζικό κατέβασμα tiles, όχι offline αποθήκευση. Για μια τάξη, άνετα εντός ορίων.  
**Offline**: Το Leaflet φορτώνεται από το `unpkg.com` — χωρίς σύνδεση ο χάρτης μένει κενός.

</div>

**Ερωτήσεις**:
1. Συλλέξτε ένα POI (Άσκηση 6). Γίνεται πράσινο το pin στο Leaflet; Γιατί όχι; Τι θα χρειαζόταν; (Υπόδειξη: `injectJavaScript`, ή `key` στο `WebView`.)
2. Ποιο από τα δύο θα διαλέγατε για την εργασία του μαθήματος και γιατί;

---

## 🎯 Bonus Challenge A: Κουμπί «Κέντρο σε μένα»

Προσθέστε στο `MapScreen` ένα στρογγυλό κουμπί κάτω δεξιά που μετακινεί τον χάρτη στην τρέχουσα θέση:
- `const mapRef = useRef(null);` και `<MapView ref={mapRef} ...>`
- `mapRef.current.animateToRegion({ ...coords, latitudeDelta: 0.01, longitudeDelta: 0.01 }, 500)`
- Προσέξτε να μην κρύβεται από την `PoiCard`

## 🎯 Bonus Challenge B: Φίλτρο κατηγοριών

Οριζόντια σειρά από "chips" πάνω από τη λίστα (και τον χάρτη), ένα ανά κατηγορία, με το πλήθος των POIs της: `Μουσεία (4)`. Tap → εμφανίζονται μόνο τα POIs αυτής της κατηγορίας. Είναι **derived state** — θυμηθείτε το φίλτρο αναζήτησης του Lab 04.

## 🎯 Bonus Challenge C: Ένδειξη ακρίβειας

Στο banner του χάρτη δείξτε την ακρίβεια του GPS (`± 12 m`) από το `accuracy` του `useLocation()`. Αν η ακρίβεια είναι χειρότερη από 50 m, δείξτε προειδοποίηση στο κουμπί check-in.

---

## Common Troubleshooting Issues

### Issue 1: Λευκή / κενή οθόνη στη θέση του χάρτη
- Το `MapView` δεν έχει μέγεθος: χρειάζεται `style={StyleSheet.absoluteFill}` ή `flex: 1` **και** ο γονέας του `flex: 1`
- Τρέχετε στο web (`w`) — το `react-native-maps` δεν υποστηρίζει web

### Issue 2: Οι φωτογραφίες δεν εμφανίζονται στο Android (αλλά στο iOS ναι)
- Λείπει το `User-Agent` header: χρησιμοποιήστε το `commonsImage()` του `utils/wikimedia.js` και όχι σκέτο `{ uri }`

### Issue 3: Η εφαρμογή δεν ζητάει πια άδεια θέσης
- Την αρνηθήκατε μία φορά και το σύστημα θυμάται την απάντηση. Ρυθμίσεις συσκευής → Expo Go → Τοποθεσία

### Issue 4: Η θέση δεν αλλάζει ποτέ / μένει στο κέντρο της Κέρκυρας
- Δεν δόθηκε άδεια (δείτε το `permission`), ή η τοποθεσία της συσκευής είναι απενεργοποιημένη
- Σε emulator ορίστε θέση από τα Extended controls / Features → Location
- Μέσα σε κτίρια το GPS μπορεί να αργήσει πολύ να βρει θέση — δοκιμάστε κοντά σε παράθυρο

### Issue 5: Τα pins εμφανίζονται σε λάθος σημείο (π.χ. στον Ινδικό Ωκεανό)
- Αντιστρέψατε `latitude` και `longitude`. Το Wikidata γράφει `Point(lon lat)`!

### Issue 6: «useLocation πρέπει να χρησιμοποιείται μέσα σε LocationProvider»
- Ο `LocationProvider` πρέπει να τυλίγει **όλο** το `NavigationContainer`

### Issue 7: Το WebView του Leaflet ξαναφορτώνει συνέχεια
- Το `source` φτιάχνεται ξανά σε κάθε render — βάλτε το σε `useMemo` (ή έξω από το component)

---

## Checklist

**Χάρτης**:
- [ ] Χάρτης πλήρους οθόνης με 12 pins στην Κέρκυρα
- [ ] Tap σε pin → κάρτα με φωτογραφία, κατηγορία, απόσταση· «Λεπτομέρειες» ανοίγει την οθόνη POI
- [ ] Το Holy Trinity δείχνει placeholder 📷 αντί για φωτογραφία
- [ ] Χρώματα pins: πράσινο (συλλεγμένο), πορτοκαλί (χωρίς φωτογραφία), κόκκινο (υπόλοιπα)

**Θέση**:
- [ ] Η εφαρμογή ζητά άδεια· αν την αρνηθείτε, λειτουργεί με το κέντρο της Κέρκυρας
- [ ] Μπλε κουκκίδα στη θέση σας (όταν υπάρχει GPS)
- [ ] Long press στον χάρτη ορίζει θέση· «Επιστροφή στο GPS» την ακυρώνει
- [ ] Η λίστα "Κοντά μου" ταξινομείται κατά απόσταση και ενημερώνεται όταν αλλάζει η θέση

**Check-in**:
- [ ] «Είμαι εδώ!» ενεργό μόνο σε ≤100 m, αλλιώς δείχνει πόσο πρέπει να πλησιάσετε
- [ ] Μετά το check-in: ✅ στην οθόνη POI και στη λίστα, πράσινο pin
- [ ] (Προαιρετικά) Ο ίδιος χάρτης με Leaflet + OSM σε WebView

**Code Quality**:
- [ ] Δομή φακέλων: `data/`, `utils/`, `context/`, `components/`, `screens/`
- [ ] Η παρακολούθηση θέσης σταματά στο cleanup του `useEffect`
- [ ] No console errors / warnings

---
