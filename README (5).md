[README (5).md](https://github.com/user-attachments/files/36731342/README.5.md)
# SecPass — analizator i generator haseł

**Demo na żywo:** https://adrianmalysa49-code.github.io/analizator-hasla/

Aplikacja webowa do oceny siły hasła oraz generowania nowych, bezpiecznych haseł. Napisana w czystym HTML/CSS/JavaScript (jeden plik, bez bibliotek). Projekt na zajęcia z cyberbezpieczeństwa.

## Opis

Aplikacja ma dwie zakładki:

**Analiza** — szacuje odporność hasła na atak siłowy (brute-force). Po wpisaniu hasła pokazuje jego **entropię**, szacowany **czas złamania** oraz listę spełnionych i niespełnionych **kryteriów bezpieczeństwa**. Dodatkowo umożliwia sprawdzenie, czy hasło pojawiło się w znanych **wyciekach danych**, korzystając z API Have I Been Pwned w modelu k-anonimowości.

**Generator** — tworzy losowe hasło o wybranej długości i składzie znaków, z użyciem kryptograficznie bezpiecznego generatora liczb losowych. Wygenerowane hasło można skopiować albo od razu przeanalizować w pierwszej zakładce.

Kluczowa cecha: analiza entropii i generowanie haseł odbywają się **lokalnie w przeglądarce**. Hasło nie jest nigdzie wysyłane ani zapisywane — to świadoma decyzja projektowa, bo narzędzie, które przesyłałoby sprawdzane hasło na serwer, byłoby samo w sobie zagrożeniem. Sprawdzenie wycieku również nie wysyła hasła (szczegóły niżej).

## Jak uruchomić

Otwórz plik `index.html` dwuklikiem w dowolnej przeglądarce. Analiza i generator działają od razu, bez instalacji. Sprawdzanie wycieku wymaga uruchomienia przez HTTPS (GitHub Pages / Vercel) lub na localhost — patrz uwaga techniczna niżej.

## Jak to działa

### Entropia

Entropia hasła (w bitach) to miara jego nieprzewidywalności. Liczona jest wzorem:

```
E = L × log₂(N)
```

gdzie:
- `L` — długość hasła (liczba znaków),
- `N` — rozmiar puli znaków, z której hasło mogło pochodzić.

Pula znaków `N` zależy od użytych typów znaków:

| Typ znaku           | Dodaje do puli |
|---------------------|----------------|
| małe litery (a–z)   | 26             |
| wielkie litery (A–Z)| 26             |
| cyfry (0–9)         | 10             |
| znaki specjalne     | 33             |

Przykład: hasło `Kot@2026!` ma długość 9 i używa małych liter, wielkich liter, cyfr oraz znaków specjalnych, więc `N = 26 + 26 + 10 + 33 = 95`, a entropia to `9 × log₂(95) ≈ 59,1 bita`.

To jednak tylko **górne oszacowanie** — zakłada, że hasło jest w pełni losowe. Dlatego aplikacja nie poprzestaje na tym wzorze, lecz dodatkowo wykrywa wzorce (patrz niżej).

### Inteligentna analiza (wykrywanie wzorców)

Prosty wzór `L × log₂(N)` zawyża siłę haseł zbudowanych z przewidywalnych elementów. `Kraków2024!` ma według wzoru ~72 bity, ale realnie pada w sekundy, bo atakujący nie zgaduje znak po znaku — używa słowników i typowych wzorców. Aby to odwzorować, aplikacja analizuje hasło pod kątem:

- **słów ze słownika** — w tym polskich (`haslo`, `kochanie`, miasta, popularne imiona) oraz najczęstszych haseł świata,
- **leetspeak** — podmian typu `@→a`, `0→o`, `1→i`, `5→s` (np. `P@ssw0rd` jest rozpoznawane jako `password`),
- **polskich znaków diakrytycznych** — `ó→o`, `ł→l`, `ą→a`… (np. `Kraków` = `krakow`),
- **dat i lat** (`1990`, `2024`),
- **układów klawiatury** (`qwerty`, `qazwsx`),
- **sekwencji** (`123`, `abc`) i **powtórzeń** (`aaaa`, `abab`).

Dla każdego rozpoznanego fragmentu aplikacja szacuje, ilu prób potrzebuje atak słownikowy (np. słowo z rankingu popularności, rok ≈ 100–120 prób). Następnie **programowaniem dynamicznym** znajduje najtańsze (najbardziej prawdopodobne) wytłumaczenie całego hasła — podział na fragmenty dający najmniejszą liczbę prób. Fragmenty, których nie da się przypisać do żadnego wzorca, są liczone klasycznie (brute-force, `N` prób na znak). To ta sama idea co w bibliotece **zxcvbn**, napisana tu od zera, bez zewnętrznych zależności.

Wynik analizy to łączna **liczba prób** (`guesses`); entropia pokazywana w aplikacji to `log₂(guesses)`, a ramka „Co osłabia to hasło" wypisuje konkretne wykryte słabości.

### Czas złamania

Czas łamania liczony jest z realnej liczby prób wyznaczonej powyżej, nie z samego `N^L`:

```
czas = guesses / (próby na sekundę)
```

Aplikacja przyjmuje **10 miliardów prób na sekundę** — wartość realistyczna dla ataku offline na słabo zabezpieczony skrót (np. MD5 lub SHA-1 na GPU). To założenie pesymistyczne, czyli „gorszy przypadek" dla obrońcy.

### Scenariusze ataku

Ponieważ czas łamania zależy nie tylko od hasła, ale i od tego, **jak** jest przechowywane, aplikacja pokazuje ten sam wynik (liczbę prób) w czterech scenariuszach o różnej prędkości atakującego:

| Scenariusz | Prędkość | Co to znaczy |
|------------|----------|--------------|
| Atak online z limitem prób | ~10/s | serwer blokuje po kilku błędach |
| Offline, wolny skrót (bcrypt / Argon2) | ~1 tys./s | hasło wyciekło, ale było dobrze zahaszowane |
| Offline, szybki skrót (MD5 / SHA-1) | ~10 mld/s | wyciek + słaby algorytm, 1 GPU |
| Duża farma GPU | ~1 bln/s | zasoby na skalę przemysłową |

Wniosek, który z tego płynie: **sposób przechowywania hasła bywa równie ważny jak samo hasło**. To samo hasło pada „natychmiast" przy szybkim skrócie, a przy bcrypt/Argon2 może być bezpieczne przez lata — dlatego serwisy powinny używać wolnych funkcji haszujących.

### Progi oceny

| Entropia       | Ocena          |
|----------------|----------------|
| < 28 bitów     | bardzo słabe   |
| 28–40 bitów    | słabe          |
| 40–60 bitów    | umiarkowane    |
| 60–80 bitów    | silne          |
| > 80 bitów     | bardzo silne   |

### Sprawdzanie wycieku (model k-anonimowości)

Samo wymyślenie silnego hasła nie wystarcza — jeśli hasło wyciekło już w jakimś naruszeniu danych, trafia do słowników używanych przez atakujących, niezależnie od jego entropii. Aplikacja sprawdza to przez publiczne API [Have I Been Pwned](https://haveibeenpwned.com/Passwords).

Problem: jak zapytać serwer „czy znasz moje hasło?", nie ujawniając mu hasła? Rozwiązaniem jest **k-anonimowość**:

1. Hasło jest haszowane **lokalnie** w przeglądarce algorytmem SHA-1 (`crypto.subtle.digest`).
2. Do serwera wysyłane jest tylko **pierwszych 5 znaków** skrótu (tzw. prefiks).
3. Serwer odsyła **wszystkie** końcówki skrótów zaczynających się tym prefiksem (zwykle kilkaset) wraz z liczbą wystąpień w wyciekach.
4. Porównanie reszty skrótu z tą listą odbywa się **u klienta**.

Dzięki temu serwer nigdy nie wie, które konkretnie hasło sprawdzasz — widzi tylko prefiks pasujący do setek różnych haseł. Pełne hasło ani pełny skrót nie opuszczają przeglądarki.

> **Uwaga techniczna:** ta funkcja wymaga **bezpiecznego kontekstu** (HTTPS lub localhost), ponieważ Web Crypto API nie działa przy otwarciu pliku przez `file://`. Dlatego do pełnego działania projekt należy uruchomić na GitHub Pages lub Vercel. Analiza entropii działa niezależnie, również offline.

### Generator haseł

Generator ma dwa tryby: **znaki losowe** oraz **fraza ze słów**. Tryb znaków tworzy hasło o długości ustawionej suwakiem (6–40 znaków) z zaznaczonych typów znaków: małe litery, wielkie litery, cyfry, znaki specjalne.

Najważniejsza decyzja projektowa to źródło losowości. Hasła powstają z użyciem **`crypto.getRandomValues`** — kryptograficznie bezpiecznego generatora liczb losowych (CSPRNG) wbudowanego w przeglądarkę. Celowo **nie** użyto `Math.random()`, ponieważ jego wyniki są przewidywalne i nie nadają się do zastosowań bezpieczeństwa — przy znajomości kilku wyników można odtworzyć stan generatora i przewidzieć kolejne.

Dodatkowe szczegóły implementacji:

- **Brak obciążenia modulo (modulo bias):** zamiast prostego `losowa_liczba % N` zastosowano odrzucanie wartości spoza pełnego zakresu (rejection sampling), żeby każdy znak z puli miał równe prawdopodobieństwo.
- **Gwarancja składu:** w haśle znajdzie się co najmniej jeden znak z każdego zaznaczonego zbioru.
- **Tasowanie:** pozycje znaków są mieszane algorytmem Fisher–Yates (również na bezpiecznym generatorze), żeby znaki „gwarantowane" nie trafiały zawsze na początek.

#### Tryb frazy (diceware)

Drugi tryb generuje **hasło-frazę** złożone z losowych słów, np. `Wydra-Koza-Lina-Klucz-71`. Słowa losowane są z wbudowanego **polskiego słownika** (słowa bez znaków diakrytycznych, żeby łatwo było je wpisać), tym samym bezpiecznym generatorem `crypto.getRandomValues`. Można ustawić liczbę słów (3–6), separator (`-`, `.`, `_`), wielkie pierwsze litery oraz doklejenie liczby na końcu.

Idea pochodzi z metody **diceware**: hasło-fraza jest łatwiejsza do zapamiętania niż ciąg losowych znaków, a o jej sile decyduje przede wszystkim **liczba słów**, nie ich skomplikowanie. Przy słowniku liczącym `W` słów fraza z `k` słów ma entropię `k × log₂(W)` — cztery słowa z listy ~120 to już ok. 27–28 bitów z samych słów, a dołożenie liczby i wielkich liter dodatkowo ją podnosi. Pokazuje to praktyczną zasadę: **długość bije skomplikowanie** — `Wydra-Koza-Lina-Klucz-71` jest wygodniejsze i zwykle mocniejsze niż `P@ssw0rd!`.

> Uwaga: w prawdziwym diceware używa się słowników rzędu 7776 słów (5 rzutów kostką). Tutaj lista jest krótsza i demonstracyjna, więc entropia na słowo jest niższa niż w klasycznej metodzie — to świadome uproszczenie projektu studenckiego.

## Ograniczenia i uproszczenia

- Wykrywanie wzorców znacznie poprawia realizm oceny, ale opiera się na **wbudowanym, skończonym słowniku**. Hasło oparte na rzadkim słowie lub w języku spoza słownika zostanie ocenione wyżej, niż oceniłby je atakujący dysponujący większą bazą. Prawdziwe narzędzia (np. zxcvbn) używają słowników rzędu dziesiątek tysięcy słów — tutaj lista jest celowo krótka i demonstracyjna.
- Założona prędkość ataku dotyczy słabych algorytmów skrótu. Nowoczesne funkcje haszujące hasła (**bcrypt**, **scrypt**, **Argon2**) są celowo wolne i wydłużają czas złamania o wiele rzędów wielkości.
- Analiza entropii ocenia wyłącznie strukturę hasła. Sprawdzenie wycieku (HIBP) uzupełnia ją o drugie, niezależne kryterium, ale dotyczy tylko haseł, które faktycznie trafiły do znanych baz naruszeń — brak trafienia nie jest gwarancją bezpieczeństwa.
- Wykorzystany tu SHA-1 służy wyłącznie do odpytania API HIBP. Nie jest to zalecany algorytm do *przechowywania* haseł — do tego używa się bcrypt, scrypt lub Argon2.

## Dobre praktyki (wnioski)

- Długość ma większe znaczenie niż złożoność — każdy dodatkowy znak zwiększa entropię liniowo.
- Najlepsze są długie, losowe hasła lub passphrase'y generowane przez menedżer haseł.
- Unikać słów ze słownika, dat i typowych wzorców (`qwerty`, `123456`, `admin`).

## Struktura projektu

```
.
├── index.html   # cała aplikacja (HTML + CSS + JS)
└── README.md    # ten plik
```
