# 03. Wymagania

**Projekt:** System zarządzania zleceniami napraw z modułem inteligentnych rekomendacji serwisowych (AI) dla niezależnego warsztatu samochodowego.

**Status dokumentu:** propozycja wymagań do uzgodnienia z klientem. Wartości liczbowe i szczegóły procedur nie są potwierdzonymi ustaleniami z wywiadu.

## 3.1. Wymagania funkcjonalne

<!-- Priorytet MoSCoW: M (Must), S (Should), C (Could), W (Won't – tym razem nie). Źródło: dokumentacja projektu lub wywiad; nie przypisujemy niepotwierdzonych wypowiedzi klientowi. Jedno wymaganie opisuje jedną funkcję. -->

| ID | Wymaganie (System musi/powinien…) | Aktor | Priorytet | Źródło | Historyjki |
|---|---|---|---|---|---|
| WF-01 | System musi umożliwiać Kierownikowi warsztatu dodanie Klienta wraz z jego podstawowymi danymi kontaktowymi. | Kierownik warsztatu | M | 01, 02 | US-01 |
| WF-02 | System musi umożliwiać Kierownikowi warsztatu zarejestrowanie Pojazdu przypisanego do Klienta. | Kierownik warsztatu | M | 01, 02 | US-01 |
| WF-03 | System powinien umożliwiać użytkownikowi warsztatu przeglądanie Historii napraw wybranego Pojazdu. | Kierownik warsztatu, Mechanik | S | 02 | US-02 |
| WF-04 | System musi umożliwiać Kierownikowi warsztatu utworzenie Zlecenia naprawy dla zarejestrowanego Pojazdu. | Kierownik warsztatu | M | 01, 02 | US-02 |
| WF-05 | System musi umożliwiać Kierownikowi warsztatu zapisanie Objawów usterki zgłoszonych przez Klienta. | Kierownik warsztatu | M | 01, 02 | US-02 |
| WF-06 | System musi umożliwiać Kierownikowi warsztatu przypisanie Mechanika do Zlecenia naprawy. | Kierownik warsztatu | M | 01, 02 | US-03 |
| WF-07 | System musi umożliwiać uprawnionemu użytkownikowi zmianę Statusu zlecenia zgodnie z dozwolonymi przejściami. | Kierownik warsztatu, Mechanik | M | 02, RB-11 | US-03, US-08 |
| WF-08 | System musi umożliwiać użytkownikowi warsztatu wyświetlenie listy Zleceń naprawy wraz z ich statusami. | Kierownik warsztatu, Mechanik | M | 01, 02 | US-03 |
| WF-09 | System powinien umożliwiać filtrowanie Zleceń naprawy według Statusu zlecenia. | Kierownik warsztatu, Mechanik | S | Propozycja zespołu | US-03 |
| WF-10 | System musi umożliwiać Mechanikowi zapisanie wyników Diagnozy przy Zleceniu naprawy. | Mechanik | M | 01, 02 | US-04 |
| WF-11 | System musi umożliwiać Mechanikowi przekazanie opisu Objawów usterki do Asystenta AI. | Mechanik | M | 01, 02 | US-04 |
| WF-12 | System musi wyświetlać Mechanikowi Rekomendacje serwisowe otrzymane od Asystenta AI. | Mechanik | M | 01, 02 | US-04 |
| WF-13 | System powinien umożliwiać Mechanikowi zapisanie wybranej Rekomendacji serwisowej przy Zleceniu naprawy. | Mechanik | S | 02 | US-04 |
| WF-14 | System musi umożliwiać Kierownikowi warsztatu przygotowanie Kosztorysu obejmującego planowane prace i Części zamienne wraz z kosztami. | Kierownik warsztatu | M | 01, 02 | US-05 |
| WF-15 | System musi umożliwiać Kierownikowi warsztatu udostępnienie Kosztorysu Klientowi do akceptacji online. | Kierownik warsztatu | M | 01, 02; kanał do potwierdzenia | US-05 |
| WF-16 | System musi umożliwiać Klientowi zaakceptowanie udostępnionego Kosztorysu. | Klient | M | 01, 02 | US-06 |
| WF-17 | System musi umożliwiać Klientowi odrzucenie udostępnionego Kosztorysu. | Klient | M | 02 | US-06 |
| WF-18 | System musi zapisywać decyzję Klienta o Kosztorysie wraz z datą i godziną jej podjęcia. | Klient | M | 02, RB-04 | US-06 |
| WF-19 | System musi umożliwiać Mechanikowi zapisanie Wykonanej pracy przy Zleceniu naprawy. | Mechanik | M | 01, 02 | US-07 |
| WF-20 | System powinien umożliwiać Mechanikowi zapisanie Zużytych części przy Zleceniu naprawy. | Mechanik | S | 02 | US-07 |
| WF-21 | System musi umożliwiać Mechanikowi oznaczenie Zlecenia naprawy jako GOTOWE_DO_ODBIORU. | Mechanik | M | 02 | US-08 |
| WF-22 | System musi umożliwiać Kierownikowi warsztatu oznaczenie Zlecenia naprawy jako WYDANE. | Kierownik warsztatu | M | 02 | US-08 |
| WF-23 | System powinien umożliwiać wysłanie Klientowi Powiadomienia o gotowości Pojazdu do odbioru. | Kierownik warsztatu | S | 02; kanał do potwierdzenia | US-08 |
| WF-24 | System musi umożliwiać pracownikowi warsztatu zalogowanie się na indywidualne konto. | Kierownik warsztatu, Mechanik | M | Propozycja zespołu, bezpieczeństwo | US-09 |
| WF-25 | System musi ograniczać dostęp do funkcji zgodnie z rolą zalogowanego użytkownika. | Kierownik warsztatu, Mechanik | M | Propozycja zespołu, bezpieczeństwo | US-09 |

**Uwagi:** `01` oznacza `01_wizja_i_zakres.md`, a `02` oznacza `02_slownik.md`. Powiązania ze źródłami oznaczają zgodność z założeniami dokumentacji, nie potwierdzenie przez klienta. Ostateczne priorytety wymagają uzgodnienia. Szczegóły wysyłania powiadomień oraz procedury akceptacji kosztorysu należy potwierdzić podczas wywiadu.

## 3.2. Wymagania niefunkcjonalne

<!-- Każde wymaganie MUSI być mierzalne/weryfikowalne. Kategorie jakości wg ISO/IEC 25010 (wyd. 2023; w nawiasie nazwy z wyd. 2011). Wymagania prawne to ograniczenia spoza modelu jakości. Parametry liczbowe poniżej są propozycją do uzgodnienia. -->

| ID | Kategoria | Wymaganie | Miara / sposób weryfikacji | Priorytet |
|---|---|---|---|---|
| WNF-01 | Efektywność wydajnościowa | Lista do 100 Zleceń naprawy powinna ładować się w czasie nieprzekraczającym 3 s dla co najmniej 95% żądań przy 10 równoczesnych użytkownikach. | Test obciążeniowy: co najmniej 100 żądań w określonych warunkach testowych. | M |
| WNF-02 | Bezpieczeństwo | System musi odmawiać niezalogowanemu użytkownikowi dostępu do wewnętrznych danych Klientów i Zleceń naprawy. | Test dostępu do chronionych widoków i operacji bez logowania. | M |
| WNF-03 | Zdolność interakcji (użyteczność) | Co najmniej 4 z 5 użytkowników testowych powinno samodzielnie utworzyć Zlecenie naprawy w czasie do 3 minut. | Test użyteczności z 5 użytkownikami i pomiarem czasu. | M |
| WNF-04 | Zdolność interakcji: inkluzywność (dostępność, accessibility) | Interfejs powinien spełniać WCAG 2.2 na poziomie AA. | Audyt narzędziem automatycznym i ręczna checklista. | S |
| WNF-05 | Niezawodność | W razie niedostępności Asystenta AI system musi umożliwiać zapisanie ręcznej Diagnozy bez korzystania z rekomendacji. | Test z celowo niedostępną usługą AI. | M |
| WNF-06 | Łatwość utrzymania (utrzymywalność) | Projekt musi zawierać instrukcję uruchomienia wersji testowej oraz opis konfiguracji wymaganych usług. | Osoba spoza zespołu uruchamia system na podstawie instrukcji. | S |
| WNF-07 | Ograniczenie prawne (poza ISO 25010) | Przetwarzanie danych osobowych w systemie musi być zgodne z mającymi zastosowanie wymaganiami RODO. | Przegląd zgodności z checklistą w `08_bezpieczenstwo.md`. | M |
| WNF-08 | Efektywność wydajnościowa | Zapis standardowej zmiany Zlecenia naprawy powinien trwać najwyżej 2 s dla co najmniej 95% operacji przy 10 równoczesnych użytkownikach. | Test obejmujący co najmniej 100 zapisów. | M |
| WNF-09 | Efektywność wydajnościowa | Przy dostępnej usłudze AI odpowiedź Asystenta AI powinna pojawić się w ciągu 15 s dla co najmniej 95% poprawnych zapytań testowych. | Test 100 zapytań z pomiarem czasu. | S |
| WNF-10 | Bezpieczeństwo | System musi blokować niedozwolone operacje także wtedy, gdy żądania są wysyłane z pominięciem interfejsu użytkownika. | Testy uprawnień dla Kierownika warsztatu i Mechanika. | M |
| WNF-11 | Bezpieczeństwo | Komunikacja pomiędzy przeglądarką a systemem musi korzystać z HTTPS i TLS w wersji co najmniej 1.2. | Kontrola konfiguracji i test połączenia. | M |
| WNF-12 | Integralność danych | Nieudany zapis Zlecenia naprawy nie może pozostawić częściowo zatwierdzonych zmian tej operacji. | Test błędu podczas zapisu i kontrola stanu danych. | M |

## 3.3. Historyjki użytkownika

<!-- Format: Jako <aktor> chcę <cel>, aby <korzyść>. Kryteria akceptacji w formacie Given/When/Then (Zakładając/Gdy/Wtedy). Minimum 2 scenariusze na historyjkę, w tym 1 błędny. Szacunki S/M/L to wstępna propozycja zespołu. -->

### US-01: Rejestracja klienta i pojazdu

**Jako** Kierownik warsztatu **chcę** zarejestrować Klienta i jego Pojazd, **aby** móc później utworzyć dla niego Zlecenie naprawy.

- Wymagania: WF-01, WF-02 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Poprawna rejestracja
  Zakładając że Kierownik warsztatu jest zalogowany
  Gdy zapisze poprawne dane Klienta i Pojazdu
  Wtedy system utworzy kartę Klienta i przypisany do niej Pojazd

Scenariusz: Brak wymaganych danych
  Zakładając że Kierownik warsztatu otworzył formularz rejestracji Pojazdu
  Gdy spróbuje zapisać formularz bez wymaganego identyfikatora Pojazdu
  Wtedy system wskaże brakujące pole
  I nie zapisze niekompletnego Pojazdu
```

### US-02: Utworzenie zlecenia naprawy

**Jako** Kierownik warsztatu **chcę** utworzyć Zlecenie naprawy i zapisać Objawy usterki, **aby** Mechanik wiedział, jaki problem zgłosił Klient.

- Wymagania: WF-04, WF-05; powiązane WF-03 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Utworzenie zlecenia
  Zakładając że w systemie istnieje zarejestrowany Pojazd
  Gdy Kierownik warsztatu utworzy dla niego Zlecenie naprawy i wpisze Objawy usterki
  Wtedy system zapisze Zlecenie naprawy ze statusem PRZYJETE

Scenariusz: Nieistniejący pojazd
  Zakładając że Pojazd nie jest zarejestrowany w systemie
  Gdy Kierownik warsztatu spróbuje utworzyć dla niego Zlecenie naprawy
  Wtedy system nie zapisze Zlecenia naprawy
  I poinformuje o konieczności zarejestrowania Pojazdu
```

### US-03: Przydzielenie mechanika i przegląd zleceń

**Jako** Kierownik warsztatu **chcę** przypisać Mechanika do Zlecenia naprawy, **aby** wskazać osobę odpowiedzialną za wykonanie prac.

- Wymagania: WF-06, WF-08; powiązane WF-07, WF-09 · Priorytet: M · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Przydzielenie mechanika
  Zakładając że istnieje Zlecenie naprawy ze statusem PRZYJETE
  Gdy Kierownik warsztatu wybierze Mechanika i zapisze przydział
  Wtedy system pokaże przypisanego Mechanika przy Zleceniu naprawy

Scenariusz: Brak wybranego mechanika
  Zakładając że istnieje nieprzydzielone Zlecenie naprawy
  Gdy Kierownik warsztatu spróbuje zatwierdzić pusty wybór Mechanika
  Wtedy system nie zmieni przydziału
  I wyświetli informację o konieczności wyboru Mechanika
```

### US-04: Diagnoza wspierana przez AI

**Jako** Mechanik **chcę** otrzymać propozycje możliwych przyczyn Usterki na podstawie Objawów usterki, **aby** szybciej ustalić kierunek Diagnozy.

- Wymagania: WF-10, WF-11, WF-12; powiązane WF-13 · Priorytet: M · Szacunek: L

**Kryteria akceptacji:**

```gherkin
Scenariusz: Rekomendacja AI
  Zakładając że Mechanik otworzył przypisane Zlecenie naprawy z opisanymi Objawami usterki
  Gdy poprosi Asystenta AI o rekomendację
  Wtedy system wyświetli otrzymane Rekomendacje serwisowe
  I oznaczy je jako sugestie wymagające oceny Mechanika

Scenariusz: Niedostępna usługa AI
  Zakładając że usługa Asystenta AI jest niedostępna
  Gdy Mechanik poprosi o rekomendację
  Wtedy system poinformuje o niedostępności rekomendacji
  I nadal pozwoli Mechanikowi zapisać ręczną Diagnozę
```

### US-05: Przygotowanie i udostępnienie kosztorysu

**Jako** Kierownik warsztatu **chcę** przygotować i udostępnić Kosztorys, **aby** Klient mógł podjąć decyzję o Naprawie.

- Wymagania: WF-14, WF-15 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Udostępnienie kosztorysu
  Zakładając że dla Zlecenia naprawy przygotowano Kosztorys z pozycjami i kosztami
  Gdy Kierownik warsztatu udostępni go Klientowi
  Wtedy Kosztorys otrzyma status OCZEKUJE_NA_AKCEPTACJE
  I Klient będzie mógł zapoznać się z jego treścią online

Scenariusz: Niekompletny kosztorys
  Zakładając że Kosztorys nie zawiera żadnej pozycji
  Gdy Kierownik warsztatu spróbuje udostępnić go Klientowi
  Wtedy system nie udostępni Kosztorysu
  I poinformuje o konieczności dodania pozycji
```

### US-06: Decyzja klienta o kosztorysie

**Jako** Klient **chcę** zaakceptować albo odrzucić Kosztorys online, **aby** przekazać warsztatowi swoją decyzję bez osobistej wizyty.

- Wymagania: WF-16, WF-17, WF-18 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Akceptacja kosztorysu
  Zakładając że Klient ma dostęp do Kosztorysu w statusie OCZEKUJE_NA_AKCEPTACJE
  Gdy zaakceptuje Kosztorys
  Wtedy system zapisze decyzję wraz z datą i godziną
  I Kosztorys otrzyma status ZAAKCEPTOWANY

Scenariusz: Ponowna decyzja dotycząca rozstrzygniętego kosztorysu
  Zakładając że Kosztorys ma już status ODRZUCONY
  Gdy Klient spróbuje zaakceptować tę samą wersję Kosztorysu
  Wtedy system nie zmieni zapisanej decyzji
  I poinformuje o zakończeniu możliwości jej podjęcia
```

### US-07: Dokumentowanie naprawy

**Jako** Mechanik **chcę** zapisywać Wykonane prace i Zużyte części, **aby** przebieg Naprawy był udokumentowany.

- Wymagania: WF-19, WF-20 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Zapis wykonanej pracy
  Zakładając że Zlecenie naprawy ma status W_TRAKCIE
  Gdy Mechanik wpisze opis Wykonanej pracy i zapisze go
  Wtedy system pokaże nową pozycję w Zleceniu naprawy

Scenariusz: Pusty opis pracy
  Zakładając że Mechanik otworzył formularz Wykonanej pracy
  Gdy spróbuje zapisać sam pusty opis
  Wtedy system nie utworzy wpisu
  I wskaże wymagane pole
```

### US-08: Zakończenie naprawy i wydanie pojazdu

**Jako** Kierownik warsztatu **chcę** widzieć, które Zlecenia naprawy są gotowe do odbioru, **aby** móc wydać Pojazd Klientowi.

- Wymagania: WF-21, WF-22; powiązane WF-07, WF-23 · Priorytet: M · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Wydanie pojazdu
  Zakładając że Zlecenie naprawy ma status GOTOWE_DO_ODBIORU
  Gdy Kierownik warsztatu potwierdzi wydanie Pojazdu Klientowi
  Wtedy system zmieni status Zlecenia naprawy na WYDANE

Scenariusz: Próba wydania niegotowego pojazdu
  Zakładając że Zlecenie naprawy ma status W_TRAKCIE
  Gdy Kierownik warsztatu spróbuje nadać status WYDANE
  Wtedy system odrzuci zmianę statusu
  I poinformuje o niedozwolonym przejściu
```

### US-09: Dostęp pracownika do systemu

**Jako** pracownik warsztatu **chcę** logować się na własne konto, **aby** korzystać tylko z funkcji przypisanych do mojej roli.

- Wymagania: WF-24, WF-25 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Poprawne logowanie
  Zakładając że pracownik ma aktywne konto
  Gdy poda poprawne dane logowania
  Wtedy system udostępni funkcje zgodne z jego rolą

Scenariusz: Próba niedozwolonej operacji
  Zakładając że Mechanik jest zalogowany
  Gdy spróbuje wykonać operację zastrzeżoną dla Kierownika warsztatu
  Wtedy system odmówi wykonania operacji
  I nie zmieni danych
```

## 3.4. Reguły biznesowe

| ID | Reguła |
|---|---|
| RB-01 | Każde Zlecenie naprawy musi dotyczyć jednego zarejestrowanego Pojazdu. |
| RB-02 | Każdy Pojazd musi być przypisany do zarejestrowanego Klienta. |
| RB-03 | Każde Zlecenie naprawy musi mieć dokładnie jeden aktualny Status zlecenia. |
| RB-04 | Rozpoczęcie planowanej Naprawy wymaga wcześniejszej akceptacji Kosztorysu przez Klienta. |
| RB-05 | Odrzucenie Kosztorysu nie oznacza automatycznie usunięcia Zlecenia naprawy ani zgody na rozpoczęcie Naprawy. |
| RB-06 | Prace dodatkowe zwiększające zaakceptowany koszt wymagają przedstawienia zmienionego Kosztorysu i uzyskania ponownej akceptacji przed wykonaniem tych prac. |
| RB-07 | Rekomendacja serwisowa Asystenta AI ma charakter pomocniczy; ostateczną decyzję diagnostyczną i naprawczą podejmuje Mechanik. |
| RB-08 | W Zleceniu naprawy można odnotować Wykonaną pracę wyłącznie wtedy, gdy została faktycznie przeprowadzona. |
| RB-09 | Status GOTOWE_DO_ODBIORU można nadać dopiero po zakończeniu zaplanowanych prac. |
| RB-10 | Status WYDANE można nadać dopiero po przekazaniu Pojazdu Klientowi. |
| RB-11 | Zmiana Statusu zlecenia musi być zgodna z uzgodnionymi dozwolonymi przejściami. |
| RB-12 | Kierownik warsztatu odpowiada za przygotowanie Kosztorysu, a Mechanik za dokumentowanie Diagnozy i Wykonanych prac. |

**Proponowany przebieg statusów zlecenia:** `PRZYJETE → W_DIAGNOZIE → WYCENA → OCZEKUJE_NA_AKCEPTACJE → W_TRAKCIE → GOTOWE_DO_ODBIORU → WYDANE`. Możliwe zakończenie jako `ANULOWANE` wymaga ustalenia zasad. Status `W_DIAGNOZIE` jest propozycją i musi zostać dodany do słownika, jeśli zespół go zaakceptuje.

**Do potwierdzenia z klientem:** sposób udostępniania kosztorysu online, ponowna akceptacja po zmianie kosztów, sposób obsługi odrzuconych kosztorysów, kanały powiadomień i statusy. Po uzgodnieniu trzeba zsynchronizować te zapisy z `01_wizja_i_zakres.md` oraz `02_slownik.md`.
