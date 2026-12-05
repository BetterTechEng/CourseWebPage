# CLAUDE.md

Instrukcje dla pracy nad stroną **QAvector.ai**, która sprzedaje kurs IT **AI-Driven QA Engineering** (AI i jakość w IT).

## Zasady nadrzędne

### 1. Każda zmiana w dwóch językach: angielskim i polskim

Zmiana treści nie jest skończona, dopóki nie działa w obu wersjach.

- **Angielski** (domyślny) jest w `index.html`.
- **Polski** jest w `js/i18n.js`, w obiekcie `PL`, pod tymi samymi kluczami.
- Elementy do tłumaczenia mają `data-i18n="klucz"` (podmieniane jest `innerHTML`) i/lub `data-i18n-attr="atrybut:klucz"` (np. `aria-label`, `alt`).
- Nowy tekst: dodaj atrybut w HTML i wpis w `PL`. Zmieniony tekst: popraw oba miejsca. Usunięty tekst: usuń też klucz z `PL`.
- Nie zagnieżdżaj elementu z `data-i18n` w innym takim elemencie, bo podmiana `innerHTML` go nadpisze.
- Teksty ustawiane ze skryptu: `t('js.…', 'English fallback')` oraz klucz `js.…` w `PL`.
- `<title>`, `description` i `og:*` mają klucze `meta.*`.
- Elementy z `data-i18n-skip` celowo nie są tłumaczone.
- Brak polskiego klucza nie daje błędu, tylko po cichu pokazuje angielski tekst, więc zawsze to sprawdzaj.
- Polski ma być naturalny, nie kalką z angielskiego. Przyjęte terminy bierz z istniejących wpisów w `PL`.
- Polski tekst bywa dłuższy: sprawdź układ w obu językach.
- `pl/index.html` i `en/index.html` to tylko przekierowania na `?lang=pl` / `?lang=en`. Nie dodawaj tam treści.

### 2. Domena: AI i Quality w IT

- Wszystkie treści, przykłady, grafiki, ikony i wezwania do działania mają dotyczyć AI i jakości oprogramowania (QA / Quality Engineering). Bez ogólnych haseł, które pasowałyby do dowolnego kursu.
- Przykłady mają być konkretne: wymagania, analiza ryzyka, przypadki testowe, dane testowe, automatyzacja regresji, raporty błędów, weryfikacja wyników AI.
- Główny przekaz: „Don’t just learn AI tools. Learn to think and work differently.”
- Zasada programu: AI przygotowuje szkic, człowiek weryfikuje, decyduje i dokumentuje. Nie przedstawiaj AI jako zastępstwa dla testera ani jako nieomylnego.
- Spójny przykład na stronie to **Lumeo**, szybko rosnący sklep internetowy przed premierą nowej platformy. Przykłady osadzaj w tym świecie.

### 3. Prawda w treściach sprzedażowych

- Nie wymyślaj opinii uczestników, logotypów klientów, certyfikatów, statystyk, ROI, biografii trenerów ani cen.
- Nie obiecuj certyfikatu, pracy ani gwarantowanych rezultatów.
- Brakujące dane zostaw jako wyraźne „wkrótce” lub zapytaj o nie.
- Przy narzędziach i logotypach firm trzecich zachowaj notę o znakach towarowych.

### 4. Spójność faktów o kursie

Terminy, czas trwania, liczba miejsc, cena, format, program i adresy e-mail powtarzają się w wielu miejscach (hero, Journey, kohorta, FAQ, cennik, formularz, `meta`). Przy zmianie faktu wyszukaj **wszystkie** wystąpienia w `index.html` i `js/i18n.js`, także zapisane słownie lub w skróconej formie (np. „1 February 2027”, „1 lut”).

Źródłem prawdy jest aktualna treść `index.html`

## Technika

- Statyczna strona: HTML, CSS i vanilla JS. Bez frameworków, bundlerów i kroku budowania.
- `index.html` ma **własny inline CSS i JS**. `css/styles.css` służy tylko `privacy.html` i `thank-you.html`, więc zmiana w nim nie wpłynie na stronę główną.
- `js/main.js` nie jest podłączony do żadnej strony.
- Ścieżki muszą być względne, żeby działały na GitHub Pages.
- Używaj istniejących zmiennych CSS (kolory, promienie, fonty) i istniejących komponentów zamiast nowych wartości.
- Zachowaj responsywność (progi m.in. 1180, 980, 720, 430 px) i dostępność: semantyczny HTML, jeden `h1`, etykiety pól, widoczny focus, obsługa klawiaturą, `alt` / `aria-label`, `prefers-reduced-motion`, działanie bez JavaScriptu (`<noscript>`).
- Nowa lub przeniesiona sekcja: sprawdź nawigację i kotwice (EN i PL).
- Rób zmiany tylko w zakresie prośby. Nie przepisuj przy okazji niezwiązanych sekcji.

## Paleta kolorów i styl

Źródłem są zmienne CSS w `:root` w `index.html`. Przy zmianie palety zaktualizuj też tę sekcję.

### Kolory bazowe

| Grupa | Zmienne i wartości |
|---|---|
| Granat (ciemne tła) | `--navy-950` #0B1220, `--navy-900` #111C2E |
| Tekst i neutralne | `--ink-900` #0F172A, `--slate-800` #1E293B, `--slate-700` #334155, `--slate-600` #475569, `--slate-500` #64748B, `--slate-400` #94A3B8, `--slate-300` #CBD5E1, `--slate-200` #E2E8F0, `--slate-100` #F1F5F9, `--neutral-50` #F8FAFC, `--white` #FFFFFF |
| Limonka (marka, główne CTA) | `--lime-400` #A3E635, `--lime-500` #84CC16, `--lime-600` #65A30D |
| Niebieski (akcent, linki, focus) | `--blue-800` #1E40AF, `--blue-700` #1D4ED8, `--blue-600` #2563EB, `--blue-400` #60A5FA, `--blue-300` #93C5FD, `--blue-200` #BFDBFE, `--blue-100` #DBEAFE, `--blue-50` #EFF6FF |
| Sukces | `--green-700` #15803D, `--green-300` #86EFAC, `--green-50` #F0FDF4 |
| Ostrzeżenie | `--amber-800` #92400E, `--amber-700` #B45309, `--amber-300` #FCD34D, `--amber-50` #FFFBEB |
| Błąd | `--red-700` #B91C1C, `--red-300` #FCA5A5, `--red-50` #FEF2F2 |

### Role kolorów

W komponentach używaj zmiennych semantycznych, nie bazowych. Dzięki temu element działa na jasnym i ciemnym tle.

| Rola | Zmienna | Jasne tło | Ciemne tło |
|---|---|---|---|
| Tło strony | `--background-primary` | neutral-50 | navy-950 |
| Karty | `--surface-primary` | white | slate-800 |
| Tekst główny | `--text-primary` | ink-900 | neutral-50 |
| Tekst pomocniczy | `--text-secondary` | slate-600 | slate-300 |
| Obramowania | `--border-default` | slate-300 | slate-700 |
| Główny przycisk | `--action-primary` / `--action-primary-text` | lime-400 / navy-950 | lime-400 / navy-950 |
| Akcent | `--accent` | blue-600 | blue-400 |
| Linki | `--link-default` | blue-600 | blue-400 |
| Focus | `--focus-ring` | blue-600 | blue-400 |
| Statusy | `--status-success`, `--status-warning`, `--status-error`, `--status-info` (+ `-bg`, `-border`) | odcienie z tabeli wyżej | osobne, jaśniejsze wartości |

Ciemny wariant włączają m.in. klasy `.header`, `.hero`, `.dark` i `.closing`.

### Zasady użycia

- Limonka to kolor marki: główne przyciski (zawsze z granatowym tekstem) i kreska pod nagłówkami sekcji. Nie używaj jej jako koloru tekstu na jasnym tle, bo kontrast jest za słaby.
- Niebieski służy do linków, akcentów, ikon i focusu.
- Zielony, bursztynowy i czerwony oznaczają tylko statusy, nie dekorację.
- Nie dodawaj nowych kolorów ani wartości hex w komponentach. Wyjątek: flagi języków i logotypy firm trzecich w ich barwach.

### Typografia i kształty

- Nagłówki: `--display` (Space Grotesk). Tekst: `--body` (DM Sans). Etykiety i kod: `--mono` (IBM Plex Mono).
- Zaokrąglenia: `--radius-xs` 6px, `--radius-sm` 8px, `--radius-md` 10px, `--radius-lg` 14px, `--radius-xl` 20px.
- Nagłówek sekcji: `h2.section-id` (duża nazwa z limonkową kreską), pod nim podtytuł `p.section-sub`. Wyśrodkowany we wszystkich sekcjach oprócz Rezerwacji, bez numeracji.

`css/styles.css` (podstrony `privacy.html` i `thank-you.html`) ma własne zmienne. Nie zakładaj, że są zgodne z tą paletą.

## Bezpieczeństwo, prywatność, publikacja

- Merge do `main` automatycznie publikuje stronę (`.github/workflows/static.yml`).
- Workflow wysyła **całe repozytorium**, więc każdy śledzony plik (także `specs/`, `prompts/` i ten) jest publicznie dostępny. Nie dodawaj sekretów, danych osobowych, notatek wewnętrznych ani archiwów.
- `specs/trainer/` zawiera poufne klucze odpowiedzi i jest w `.gitignore`. Nie commituj ich i nie cytuj na stronie.
- Formularz korzysta z Web3Forms. `access_key` to publiczny klucz formularza. Nigdy nie wstawiaj do kodu kluczy API dostawców AI ani innych sekretów.
- Nie wysyłaj testowych zgłoszeń przez prawdziwy formularz bez zgody.
- Nowe pola formularza, analityka lub usługi zewnętrzne wymagają aktualizacji noty o prywatności (w obu językach).
- `privacy.html` i `thank-you.html` są tylko po angielsku i mają niewypełnione miejsca w `[nawiasach]`. Strona główna do nich nie linkuje (ma własną notę `#privacy-details`). Przy ich zmianie lub podlinkowaniu trzeba dodać polską wersję.

## Git

- Nie pracuj bezpośrednio na `main`: osobny branch (`feature/<opis>`) i Pull Request.
- Commit i push tylko na prośbę.
- Opisy commitów po angielsku, krótko i w trybie rozkazującym, jak w historii repozytorium.

## Weryfikacja przed zakończeniem

1. Uruchom lokalnie: `python -m http.server 8765` i otwórz `http://localhost:8765/?lang=en` oraz `?lang=pl`.
2. W konsoli przeglądarki `i18n.missing()` powinno zwrócić `[]`, a `i18n.unused()` nie powinno pokazywać kluczy po usuniętych treściach. `missing()` nie sprawdza kluczy `js.*` i `meta.*`, więc sprawdź je ręcznie.
3. Sprawdź desktop i telefon w obu językach oraz przełącznik języka.
4. Sprawdź, czy nie ma błędów w konsoli, a linki i kotwice działają.
5. W podsumowaniu napisz, co zmieniono w EN i w PL, i czego nie dało się sprawdzić.
