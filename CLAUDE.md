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
- Nowa lub przeniesiona sekcja: sprawdź nawigację, kotwice i numerację `section-id` (EN i PL).
- Rób zmiany tylko w zakresie prośby. Nie przepisuj przy okazji niezwiązanych sekcji.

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
