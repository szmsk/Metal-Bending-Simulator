# FalconBEND — Symulator 3D Gięcia Blach i Detekcji Kolizji

**FalconBEND** to przeglądarkowy symulator 3D gięcia blach na prasie krawędziowej **Ermaksan Power-Bend Falcon 4100-175**. Aplikacja służy do ręcznej weryfikacji wykonalności sekwencji gięcia, obliczania sprężynowania ($\Delta\alpha$) oraz przestrzennej detekcji kolizji brył pryzmatycznych — bez automatycznej optymalizacji kolejności i bez narzucanych sugestii.

---

## Najważniejsze funkcje

### Symulacja 3D i obsługa widoku
- **Interaktywna scena 3D (Three.js)** z pełnym modelem poglądowym prasy, stempla, matrycy, zderzaka tylnego i deformowanej blachy z płynnymi łukami gięcia.
- **Linie gięcia na blasze** rysowane przerywaną linią przez szerokość detalu jeszcze przed wykonaniem zagięcia (aktywna linia wyróżniona kolorem).
- **Przycisk „Powrót” i „Zapisz widok”** — szybki powrót do kadru roboczego (prostopadle do profilu przed przednim licem blachy, na 80% skoku) lub zapisanie własnej pozycji kamery w `localStorage`.
- **Regulacja czułości kamery (20–100%)** zapisywana lokalnie w przeglądarce; swobodny obrót (LPM), przesuwanie (PPM) i zbliżenie (kółko myszy).
- **Kamera aktywna po kolizji** — wykrycie kontaktu zatrzymuje wyłącznie animację gięcia na dokładnej klatce kolizji, pozostawiając pełną swobodę oględzin 3D, ręcznego przesuwania suwaka skoku i zmiany kroku.

### Przestrzenna detekcja kolizji 3D (XY × Z)
- Sprawdza przecięcia wielokątnych przekrojów w płaszczyźnie **X/Y** przy jednoczesnym nakładaniu zakresów na osi **Z** dla:
  - ramion i łuków blachy (z uwzględnieniem jej szerokości i przesunięcia Z),
  - stempla oraz matrycy (w tym narzędzi segmentowanych w formacie `startZ;koniecZ`),
  - belki górnej, uchwytu stempla, obsady matrycy i stołu dolnego,
  - oddzielnych palców zderzaka tylnego i ich belki,
  - bocznych stojaków ramy C prasy,
  - samokolizji nieprzylegających ramion blachy.
- **Kontynuacja ruchu aż do kontaktu**: ostrzeżenia o małym prześwicie (domyślny próg diagnostyczny `< 8 mm`) są raportowane, lecz **nie przerywają** animacji. Zatrzymanie następuje dopiero przy numerycznym kontakcie ($\le 0{,}01\text{ mm}$) lub przecięciu obrysów.
- **Adaptacyjne próbkowanie skoku + wyszukiwanie połówkowe** (14 podziałów przedziału) doprecyzowuje moment pierwszego kontaktu bez przeskakiwania przeszkody pomiędzy klatkami.
- **Kontrola pokrycia w osi Z** — brak pełnego podparcia detalu przez segmenty stempla lub matrycy unieważnia ocenę wykonalności.

### Obliczenia gięcia i sprężynowania
- **Konwencja kątów IronCAD / CNC**: użytkownik podaje kąt zawarty między ramionami ($30^\circ\text{–}175^\circ$, gdzie $180^\circ$ = blacha płaska, $90^\circ$ = kąt prosty, $127^\circ$ = kąt rozwarty) oraz kierunek gięcia (`↑` / `↓`).
- **Model sprężysto-plastyczny**: obliczenia sprężynowania $\Delta\alpha$ (wzór Gardinera + umocnienie Hollomona + korekta dla gięcia w powietrzu w rowku V), kąta przeregulowania CNC, efektywnego promienia wewnętrznego, współczynnika $K$ (z możliwością ręcznej korekty), naddatku/odliczenia gięcia (BA / BD) oraz siły gięcia w kN.
- **Kontrola limitów prasy**: ostrzeganie o przekroczeniu maksymalnego nacisku prasy ($1717\text{ kN}$) oraz wysięgu zderzaka tylnego ($800\text{ mm}$).
- **Wygodne wprowadzanie z klawiatury** (obsługa separatorów `.` i `,`, swobodna edycja segmentów, kolejności kroków i obrotu detalu o $180^\circ$ w poziomie).
- **Edytor własnego obrysu 2D narzędzi** — możliwość wpisania zmierzonych współrzędnych konturu stempla lub matrycy (`x y` lub JSON `[[x, y], ...]`).

---

## Skonfigurowana maszyna, narzędzia i materiały

### Prasa krawędziowa: Ermaksan Power-Bend Falcon 4100-175
| Parametr | Wartość |
|---|---|
| Długość gięcia | 4100 mm |
| Rozstaw między kolumnami | 3600 mm |
| Maksymalny nacisk | 175 t (1717 kN) |
| Skok suwaka / otwarcie (daylight) | 275 mm / 550 mm |
| Głębokość gardzieli C | 410 mm |
| Maksymalny wysięg zderzaka (oś X) | 800 mm |
| Szerokość stołu dolnego | 90 mm |
| System mocowania / sterowanie | Promecam / Europejski (R1), Delem DA-66T / ESA S640 |

### Biblioteka narzędzi
- **Stemple górne (Rolleri, typ R1 / Promecam):**
  - `PS.135.85.R08` — prosty, $H_{\text{rob}} = 105\text{ mm}$ ($135\text{ mm}$ całkowita), $85^\circ$, $R0{,}8$, maks. $1000\text{ kN/m}$.
  - `TOP.175.60.R5` — prosty ciężki, $H_{\text{rob}} = 145\text{ mm}$ ($175\text{ mm}$ całkowita), $60^\circ$, $R5$, maks. $1600\text{ kN/m}$.
- **Matryce dolne:**
  - `Rolleri M.460.R` (blok 4V, $60 \times 60\text{ mm}$, $85^\circ$, maks. $800\text{ kN/m}$) — konfiguracje **V16** ($R2$), **V22** ($R2$), **V35** ($R2$) oraz **V50** ($R3$).
  - `V80 / 85°` ($R6$, maks. $1200\text{ kN/m}$) — do grubych blach $8\text{–}10\text{ mm}$.

> **Uwaga:** Domyślne przekroje 2D stempli, matryc i korpusu są profilami **orientacyjnymi** (niepochodzącymi z plików DXF producenta). W zakładce **Narzędzia i Prasa** można wprowadzić własny zmierzony obrys 2D narzędzia oraz konfigurację segmentów w osi Z.

### Materiały i gotowe szablony detali
- **Gatunki blach:** stal czarna `DC01 / S235JR`, stal konstrukcyjna `S355MC`, stal nierdzewna `1.4301 (AISI 304)`, aluminium `EN AW-5754 H111`, aluminium `EN AW-6061 T6`, miedź `Cu-ETP`.
- **Przykładowe profile:** m.in. profil CAD `35×45×120×53 mm` ($90^\circ / 90^\circ / 127^\circ$, $t = 4\text{ mm}$), profil kontrolny C `50×80×50 mm`, kanał C z kołnierzem powrotnym, profil Z, wspornik 5-gięciowy, korytko `Al-6061 T6` oraz kaseta elewacyjna `2500 mm`.

---

## Uruchomienie

### 1. Windows 10/11 (x64) — bez terminala (`FalconBEND.exe`)
Najprostszy sposób uruchamiania lokalnego za pomocą wbudowanego launchera w Go:

1. Rozpakuj całe archiwum projektu do zwykłego folderu (np. `C:\FalconBEND`).
2. Uruchom **`FalconBEND.exe`** dwuklikiem. Program otworzy się automatycznie w przeglądarce pod adresem `http://127.0.0.1:45971/` (zakres zapasowy portów: `45971–45979`).
3. **Pierwsze uruchomienie:** jeśli brak gotowego folderu `dist/` lub zmieniły się pliki źródłowe (weryfikowane sumą SHA-256 w `.falcon-build-hash.txt`), launcher automatycznie wykona `npm install` i `npm run build` w tle, wyświetlając postęp w przeglądarce. Wymaga to jednorazowo zainstalowanego **Node.js LTS** (z `npm`) oraz dostępu do internetu.
4. **Kolejne uruchomienia:** aplikacja startuje od razu w trybie offline bez użycia `npm` i bez okna konsoli.
5. **Zamykanie serwera:** zamknięcie karty przeglądarki nie zatrzymuje procesu w tle — użyj skryptu **`Zamknij_FalconBEND.vbs`** (lub wywołaj `FalconBEND.exe --stop`).

> Serwer lokalny nasłuchuje wyłącznie na interfejsie pętli zwrotnej (`127.0.0.1`), nie wystawiając aplikacji w sieci lokalnej. Stały port pozwala zachować zapisane w przeglądarce ustawienia kamery i widoku.

### 2. Tryb deweloperski (Node.js 22+)
W katalogu głównym repozytorium:

```bash
npm install
npm run dev
```

Aplikacja uruchomi się pod adresem `http://localhost:3000`. Do lokalnej symulacji nie jest wymagany żaden klucz API.

#### Dostępne skrypty i testy
```bash
npm run lint                                # kontrola typów TypeScript (tsc --noEmit)
npm test                                    # testy jednostkowe silnika (tsx --test tests/*.test.ts)
node --test tests/dependencyConfig.test.mjs # weryfikacja spójności wersji zależności (bez npm)
npm run build                               # produkcyjny build aplikacji (dist/)
```

Testy lokalnego launchera w Go (katalog `launcher/`):
```bash
go test ./...
```

---

## Struktura projektu

```text
.
├── FalconBEND.exe                  # Launcher Windows x64 (serwer lokalny + auto-build)
├── Zamknij_FalconBEND.vbs          # Skrypt zatrzymujący lokalny serwer w tle
├── README_URUCHOMIENIE.txt         # Krótka instrukcja uruchamiania dla operatora Windows
├── index.html                      # Punkt wejścia HTML
├── package.json                    # Zależności i skrypty npm
├── launcher/                       # Kod źródłowy lokalnego serwera Go (bez zewnętrznych zależności)
│   ├── main.go                     # Serwer HTTP 127.0.0.1, walidacja hasha źródeł, auto-build
│   ├── main_test.go                # Testy launchera Go
│   ├── window_windows.go           # Ukrywanie okna konsoli i otwieranie przeglądarki na Windows
│   └── window_other.go             # Implementacja dla pozostałych systemów
├── src/
│   ├── App.tsx                     # Główny układ aplikacji i stan symulacji
│   ├── types/
│   │   └── bending.ts              # Definicje typów maszyny, narzędzi, detalu i raportów
│   ├── data/
│   │   └── library.ts              # Parametry prasy Ermaksan, materiały, narzędzia Rolleri i presety
│   ├── components/
│   │   ├── LeftSequencePanel.tsx   # Konfiguracja detalu, segmentów, kątów i kolejności gięć
│   │   ├── PressBrakeViewport.tsx  # Scena 3D Three.js, telemetria, sterowanie skokiem i kamerą
│   │   ├── RightInspectorPanel.tsx # Ocena wykonalności, analiza Δα, konfiguracja prasy i narzędzi
│   │   ├── ToolProfileEditor.tsx   # Edytor własnego obrysu 2D stempla / matrycy
│   │   └── NumericField.tsx        # Pola liczbowe przystosowane do wpisywania z klawiatury
│   └── engine/
│       ├── bendingMath.ts          # Obliczenia sprężynowania Δα, K-factor, BA/BD i siły gięcia
│       ├── kinematics.ts           # Kinematyka skoku, odsadzenia gięcia i geometria łuków
│       ├── collisionEngine.ts      # Adaptacyjne próbkowanie skoku, bisekcja kontaktu i raporty
│       ├── collision3d.ts          # Przestrzenna detekcja kolizji brył pryzmatycznych (XY × Z)
│       ├── prismatic3d.ts          # Operacje na objętościach pryzmatycznych 3D
│       ├── polygon2d.ts            # Geometria i testy przecięcia wielokątów 2D
│       ├── machineLayout.ts        # Wspólny układ brył prasy, segmentów narzędzi i zderzaka
│       ├── bendMarks.ts            # Generowanie linii gięcia na powierzchni blachy
│       ├── cameraControls.ts       # Konfiguracja czułości i zapisu ustawień OrbitControls
│       ├── mainCameraView.ts       # Wyliczanie głównego kadru roboczego („Powrót”)
│       ├── frameLoop.ts            # Ujednolicona pętla renderowania (WebGL / software WebGL)
│       └── profileValidation.ts    # Parser i walidacja własnych obrysów 2D narzędzi
└── tests/                          # Zestaw testów jednostkowych silnika, kamery, pętli i specyfikacji
    ├── engine.test.ts
    ├── cchannel.test.ts
    ├── cameraView.test.ts
    ├── frameLoop.test.ts
    ├── machineNavigation.test.ts
    ├── rolleriSpecs.test.ts
    └── dependencyConfig.test.mjs
```

---

## Stos technologiczny

- **Frontend:** React 19, TypeScript, Tailwind CSS 4, Lucide React
- **Wizualizacja 3D:** Three.js (`OrbitControls`, `RoomEnvironment`, `BufferGeometryUtils`)
- **Build i testy:** Vite 8, `tsx`, wbudowany runner `node:test`
- **Launcher lokalny (Windows):** Go 1.21+ (wyłącznie biblioteka standardowa)

---

## Ograniczenia modelu i bezpieczeństwo pracy

FalconBEND jest narzędziem wspomagającym analizę technologiczną, **nie stanowi jednak certyfikowanego systemu CAM ani gwarancji bezpieczeństwa pracy na maszynie**:

1. **Bryły pryzmatyczne (XY × Z):** silnik nie importuje plików STEP/STL, nie modeluje zmiennych przekrojów wzdłuż osi Z ani 6-osiowych ruchów manipulacyjnych operatora (wkładanie/wyjmowanie detalu).
2. **Orientacyjne profile narzędzi i korpusu:** bez wprowadzenia rzeczywistych przekrojów 1:1 (np. z rysunków DXF producenta) oraz wymiarów uchwytu górnego wynik „brak kontaktu” należy traktować jako **niezweryfikowany**.
3. **Uproszczona strefa formowania:** lokalny kontakt technologiczny stempel–blacha–matryca w kieszeni rowka V jest wyłączony z raportowania kolizji, a głębokość przenikania jest szacunkiem geometrycznym (nie analizą MES).
4. **Dyskretne próbkowanie:** mimo adaptacyjnego zagęszczania kroków i bisekcji, symulacja nie daje formalnej matematycznej gwarancji wykrycia każdego krótkotrwałego zderzenia.

Przed uruchomieniem produkcji na rzeczywistej prasie krawędziowej każdą konfigurację należy zweryfikować próbnie na maszynie, zgodnie z dokumentacją producenta oraz zasadami BHP.
