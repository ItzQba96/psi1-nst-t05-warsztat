# 03. Wymagania

**Projekt:** System zarządzania zleceniami napraw z modułem inteligentnych rekomendacji serwisowych (AI) dla niezależnego warsztatu samochodowego.

**Status dokumentu:** propozycja wymagań do uzgodnienia z klientem. Wartości liczbowe i szczegóły procedur nie są potwierdzonymi ustaleniami z wywiadu.

## 3.1. Wymagania funkcjonalne

<!-- Priorytet MoSCoW: M (Must), S (Should), C (Could), W (Won't – tym razem nie). Źródło: dokumentacja projektu lub wywiad; nie przypisujemy niepotwierdzonych wypowiedzi klientowi. Jedno wymaganie opisuje jedną funkcję. -->

| ID | Wymaganie (System musi/powinien…) | Aktor | Priorytet | Źródło | Historyjki |
|---|---|---|---|---|---|
| WF-01 | System musi umożliwiać Kierownikowi warsztatu dodanie Klienta wraz z jego podstawowymi danymi kontaktowymi. | Kierownik warsztatu | M | 01, 02 | US-01 |
| WF-02 | System musi umożliwiać Kierownikowi warsztatu zarejestrowanie Karty pojazdu przypisanej do Klienta. | Kierownik warsztatu | M | 01, 02 | US-01 |
| WF-03 | System powinien umożliwiać użytkownikowi warsztatu przeglądanie historii napraw w Karcie pojazdu. | Kierownik warsztatu, Mechanik | S | 02 | US-08 |
| WF-04 | System musi umożliwiać Kierownikowi warsztatu utworzenie Zlecenia naprawy dla zarejestrowanego pojazdu. | Kierownik warsztatu | M | 01, 02 | US-01 |
| WF-05 | System musi umożliwiać zapisanie Objawów usterki zgłoszonych przez Klienta lub zaobserwowanych przy aucie. | Kierownik warsztatu, Mechanik | M | 01, 02 | US-01, US-02 |
| WF-06 | System musi umożliwiać Kierownikowi warsztatu przypisanie Mechanika oraz Stanowiska naprawczego do Zlecenia naprawy. | Kierownik warsztatu | M | 01, 02 | US-01 |
| WF-07 | System musi umożliwiać uprawnionemu użytkownikowi zmianę Statusu zlecenia zgodnie z dozwolonymi przejściami. | Kierownik warsztatu, Mechanik | M | 02, RB-11 | US-02, US-04, US-05, US-06, US-07 |
| WF-08 | System musi umożliwiać użytkownikowi warsztatu wyświetlenie listy Zleceń naprawy wraz z ich statusami. | Kierownik warsztatu, Mechanik | M | 01, 02 | US-01, US-02 |
| WF-09 | System powinien umożliwiać filtrowanie Zleceń naprawy według Statusu zlecenia. | Kierownik warsztatu, Mechanik | S | Propozycja zespołu | US-01, US-02 |
| WF-10 | System musi umożliwiać Mechanikowi zapisanie wyników Diagnozy przy Zleceniu naprawy. | Mechanik | M | 01, 02 | US-02 |
| WF-11 | System musi umożliwiać Mechanikowi przekazanie opisu Objawów usterki do Konsultanta AI. | Mechanik | M | 01, 02 | US-02 |
| WF-12 | System musi wyświetlać Mechanikowi rekomendacje diagnostyczne otrzymane od Konsultanta AI. | Mechanik | M | 01, 02 | US-02 |
| WF-13 | System powinien umożliwiać Mechanikowi zapisanie wybranej rekomendacji Konsultanta AI przy Zleceniu naprawy. | Mechanik | S | 02 | US-02 |
| WF-14 | System musi umożliwiać przygotowanie Kosztorysu obejmującego Części zamienne (z wyceną z API Hurtowni Części lub ręczną) oraz Robociznę (RBG). | Mechanik, Kierownik warsztatu | M | 01, 02, 05 | US-03 |
| WF-15 | System musi umożliwiać udostępnienie Kosztorysu Klientowi do akceptacji online za pomocą unikalnego linku (SMS / E-mail). | Mechanik, Kierownik warsztatu | M | 01, 02, 05; kanał do potwierdzenia | US-04 |
| WF-16 | System musi umożliwiać Klientowi zaakceptowanie udostępnionego Kosztorysu bez logowania. | Klient | M | 01, 02 | US-05 |
| WF-17 | System musi umożliwiać Klientowi odrzucenie udostępnionego Kosztorysu bez logowania. | Klient | M | 02 | US-05 |
| WF-18 | System musi zapisywać decyzję Klienta o Kosztorysie wraz z datą i godziną jej podjęcia. | Klient | M | 02, RB-04 | US-05 |
| WF-19 | System musi umożliwiać Mechanikowi zapisanie wykonanych prac przy Zleceniu naprawy. | Mechanik | M | 01, 02 | US-06 |
| WF-20 | System powinien umożliwiać Mechanikowi zapisanie zużytych Części zamiennych przy Zleceniu naprawy. | Mechanik | S | 02 | US-06 |
| WF-21 | System musi umożliwiać Mechanikowi oznaczenie Zlecenia naprawy jako `Gotowe do odbioru (READY_FOR_PICKUP)`. | Mechanik | M | 02 | US-06 |
| WF-22 | System musi umożliwiać Kierownikowi warsztatu oznaczenie Zlecenia naprawy jako `Zakończone (COMPLETED)`. | Kierownik warsztatu | M | 02 | US-07 |
| WF-23 | System powinien automatycznie wysyłać Klientowi powiadomienie (SMS / E-mail) o gotowości pojazdu do odbioru po zmianie statusu na `READY_FOR_PICKUP`. | System (wyzwalane przez Mechanika) | S | 02, 05; kanał do potwierdzenia | US-06 |
| WF-24 | System musi umożliwiać pracownikowi warsztatu zalogowanie się na indywidualne konto. | Kierownik warsztatu, Mechanik | M | Propozycja zespołu, bezpieczeństwo | US-09 |
| WF-25 | System musi ograniczać dostęp do funkcji zgodnie z rolą zalogowanego użytkownika. | Kierownik warsztatu, Mechanik | M | Propozycja zespołu, bezpieczeństwo | US-09 |

**Uwagi:** `01` oznacza `01_wizja_i_zakres.md`, `02` oznacza `02_slownik.md`, a `05` oznacza `05_architektura.md`. Powiązania ze źródłami oznaczają zgodność z założeniami dokumentacji, nie potwierdzenie przez klienta. Ostateczne priorytety wymagają uzgodnienia. Szczegóły wysyłania powiadomień oraz procedury akceptacji kosztorysu należy potwierdzić podczas wywiadu.

## 3.2. Wymagania niefunkcjonalne

<!-- Każde wymaganie MUSI być mierzalne/weryfikowalne. Kategorie jakości wg ISO/IEC 25010 (wyd. 2023; w nawiasie nazwy z wyd. 2011). Wymagania prawne to ograniczenia spoza modelu jakości. Parametry liczbowe poniżej są propozycją do uzgodnienia. -->

| ID | Kategoria | Wymaganie | Miara / sposób weryfikacji | Priorytet |
|---|---|---|---|---|
| WNF-01 | Efektywność wydajnościowa | Lista do 100 Zleceń naprawy powinna ładować się w czasie nieprzekraczającym 3 s dla co najmniej 95% żądań przy 10 równoczesnych użytkownikach. | Test obciążeniowy: co najmniej 100 żądań w określonych warunkach testowych. | M |
| WNF-02 | Bezpieczeństwo | System musi odmawiać niezalogowanemu użytkownikowi dostępu do wewnętrznych danych Klientów i Zleceń naprawy (z wyjątkiem unikalnego linku do Kosztorysu). | Test dostępu do chronionych widoków i operacji bez logowania. | M |
| WNF-03 | Zdolność interakcji (użyteczność) | Co najmniej 4 z 5 użytkowników testowych powinno samodzielnie utworzyć Zlecenie naprawy w czasie do 3 minut. | Test użyteczności z 5 użytkownikami i pomiarem czasu. | M |
| WNF-04 | Zdolność interakcji: inkluzywność (dostępność, accessibility) | Interfejs powinien spełniać WCAG 2.2 na poziomie AA oraz być responsywny (RWD) na tabletach i smartfonach. | Audyt narzędziem automatycznym, ręczna checklista oraz test na ekranach 360–1024 px. | S |
| WNF-05 | Niezawodność | W razie niedostępności Konsultanta AI system musi umożliwiać zapisanie ręcznej Diagnozy bez korzystania z rekomendacji. | Test z celowo niedostępną usługą AI. | M |
| WNF-06 | Łatwość utrzymania (utrzymywalność) | Projekt musi zawierać instrukcję uruchomienia wersji testowej oraz opis konfiguracji wymaganych usług. | Osoba spoza zespołu uruchamia system na podstawie instrukcji. | S |
| WNF-07 | Ograniczenie prawne (poza ISO 25010) | Przetwarzanie danych osobowych w systemie musi być zgodne z mającymi zastosowanie wymaganiami RODO. | Przegląd zgodności z checklistą w `08_bezpieczenstwo.md`. | M |
| WNF-08 | Efektywność wydajnościowa | Zapis standardowej zmiany Zlecenia naprawy powinien trwać najwyżej 2 s dla co najmniej 95% operacji przy 10 równoczesnych użytkownikach. | Test obejmujący co najmniej 100 zapisów. | M |
| WNF-09 | Efektywność wydajnościowa | Przy dostępnej usłudze AI odpowiedź Konsultanta AI powinna pojawić się w ciągu 15 s dla co najmniej 95% poprawnych zapytań testowych. | Test 100 zapytań z pomiarem czasu. | S |
| WNF-10 | Bezpieczeństwo | System musi blokować niedozwolone operacje także wtedy, gdy żądania są wysyłane z pominięciem interfejsu użytkownika. | Testy uprawnień API dla Kierownika warsztatu i Mechanika. | M |
| WNF-11 | Bezpieczeństwo | Komunikacja pomiędzy przeglądarką a systemem musi korzystać z HTTPS i TLS w wersji co najmniej 1.2. | Kontrola konfiguracji i test połączenia. | M |
| WNF-12 | Integralność danych | Nieudany zapis Zlecenia naprawy nie może pozostawić częściowo zatwierdzonych zmian tej operacji. | Test błędu podczas zapisu (rollback transakcji) i kontrola stanu danych. | M |

## 3.3. Historyjki użytkownika

<!-- Format: Jako <aktor> chcę <cel>, aby <korzyść>. Kryteria akceptacji w formacie Given/When/Then (Zakładając/Gdy/Wtedy). Minimum 2 scenariusze na historyjkę, w tym 1 błędny. -->

### US-01: Rejestracja Karty pojazdu i założenie Zlecenia naprawy
**Jako** Kierownik Warsztatu,  
**chcę** wyszukać lub utworzyć Kartę pojazdu, opisać zgłoszony przez klienta Objaw usterki oraz przypisać Zlecenie naprawy do Mechanika i Stanowiska naprawczego,  
**aby** przyjąć auto do systemu w uporządkowany sposób i od razu zaplanować pracę na hali.

**Kryteria akceptacji:**
* **Scenariusz 1 (Założenie zlecenia dla nowego pojazdu):**
  * **Zakładając, że (Given)** jestem zalogowany jako Kierownik Warsztatu, a pojazdu o danym numerze VIN nie ma jeszcze w bazie,
  * **Gdy (When)** utworzę nową Kartę pojazdu (VIN, marka, model, dane kontaktowe klienta), wpiszę Objaw usterki, wybiorę Mechanika oraz wolne Stanowisko naprawcze i kliknę „Utwórz zlecenie”,
  * **Wtedy (Then)** system zapisuje Kartę pojazdu oraz nowe Zlecenie naprawy ze statusem `Nowe (NEW)` i wyświetla je na liście zadań przypisanego Mechanika.
* **Scenariusz 2 (Brak wymaganych pól):**
  * **Zakładając, że (Given)** wypełniam formularz nowego Zlecenia naprawy,
  * **Gdy (When)** spróbuję zapisać formularz bez podania numeru VIN, danych kontaktowych klienta (telefon/e-mail) lub opisu Objawu usterki,
  * **Wtedy (Then)** system blokuje zapis i wyświetla komunikat wskazujący brakujące pola.

---

### US-02: Rozpoczęcie Diagnozy i konsultacja z Konsultantem AI
**Jako** Mechanik,  
**chcę** przejąć przypisane Zlecenie naprawy na tablecie i przesłać zaobserwowane Objawy usterki wraz z danymi auta do Konsultanta AI,  
**aby** otrzymać listę prawdopodobnych przyczyn awarii i szybciej postawić trafną Diagnozę.

**Kryteria akceptacji:**
* **Scenariusz 1 (Rozpoczęcie diagnozy i analiza AI):**
  * **Zakładając, że (Given)** jestem zalogowany jako Mechanik na widoku mobilnym (RWD) i otworzyłem Zlecenie naprawy ze statusem `Nowe (NEW)`,
  * **Gdy (When)** kliknę „Rozpocznij diagnozę”, uzupełnię opis Objawów usterki i wybiorę „Konsultuj z AI”,
  * **Wtedy (Then)** status zlecenia zmienia się na `W diagnozie (IN_DIAGNOSIS)`, a system pobiera z API Modułu AI listę prawdopodobnych przyczyn i pozwala zapisać ostateczną Diagnozę w zleceniu.
* **Scenariusz 2 (Niedostępność API Modułu AI):**
  * **Zakładając, że (Given)** zlecenie ma status `W diagnozie (IN_DIAGNOSIS)`, a zewnętrzne API Modułu AI nie odpowiada,
  * **Gdy (When)** kliknę „Konsultuj z AI”,
  * **Wtedy (Then)** system wyświetla komunikat o chwilowej niedostępności Konsultanta AI i umożliwia ręczne wpisanie Diagnozy bez utraty danych zlecenia.

---

### US-03: Przygotowanie Kosztorysu z wyceną Części zamiennych i Robocizny
**Jako** Mechanik,  
**chcę** dodać do Zlecenia naprawy Pozycje kosztorysu obejmujące Części zamienne (z aktualną ceną z hurtowni) oraz Robociznę liczoną w roboczogodzinach (RBG),  
**aby** dokładnie wyliczyć koszt naprawy przed przedstawieniem go klientowi.

**Kryteria akceptacji:**
* **Scenariusz 1 (Dodanie części z hurtowni i robocizny):**
  * **Zakładając, że (Given)** zlecenie ma status `W diagnozie (IN_DIAGNOSIS)` i wpisano w nim Diagnozę,
  * **Gdy (When)** wyszukam Część zamienną przez API Hurtowni Części, dodam ją jako Pozycję kosztorysu oraz dopiszę pozycję Robocizna (liczba RBG × stawka),
  * **Wtedy (Then)** system zapisuje wszystkie Pozycje kosztorysu i automatycznie wylicza łączną kwotę Kosztorysu.
* **Scenariusz 2 (Brak połączenia z API Hurtowni Części):**
  * **Zakładając, że (Given)** API Hurtowni Części nie zwraca wyników lub jest niedostępne,
  * **Gdy (When)** tworzę Pozycję kosztorysu dla Części zamiennej,
  * **Wtedy (Then)** system informuje o braku połączenia z hurtownią i pozwala wpisać nazwę oraz cenę części ręcznie.

---

### US-04: Wysłanie Kosztorysu do zdalnej akceptacji klienta
**Jako** Mechanik,  
**chcę** wysłać gotowy Kosztorys do klienta za pomocą jednego kliknięcia,  
**aby** klient otrzymał unikalny link na telefon lub e-mail i mógł szybko podjąć decyzję bez blokowania Stanowiska naprawczego.

**Kryteria akceptacji:**
* **Scenariusz 1 (Poprawna wysyłka wyceny):**
  * **Zakładając, że (Given)** zlecenie ma status `W diagnozie (IN_DIAGNOSIS)`, a Kosztorys zawiera co najmniej jedną Pozycję kosztorysu,
  * **Gdy (When)** kliknę „Wyślij kosztorys do klienta”,
  * **Wtedy (Then)** system generuje unikalny, bezpieczny link (HTTPS) niewymagający logowania, zleca jego wysyłkę przez Bramkę SMS / E-mail i zmienia status zlecenia na `Wycena do akceptacji (PENDING_APPROVAL)`.
* **Scenariusz 2 (Próba wysłania pustego kosztorysu):**
  * **Zakładając, że (Given)** Kosztorys nie zawiera żadnej Pozycji kosztorysu,
  * **Gdy (When)** spróbuję wysłać wycenę do klienta,
  * **Wtedy (Then)** przycisk wysyłki jest nieaktywny lub system wyświetla komunikat o konieczności dodania minimum jednej pozycji.

---

### US-05: Zdalna akceptacja lub odrzucenie Kosztorysu przez klienta
**Jako** Klient Warsztatu,  
**chcę** otworzyć link z SMS/e-mail na smartfonie, przejrzeć Pozycje kosztorysu i jednym kliknięciem zaakceptować lub odrzucić wycenę,  
**aby** świadomie zdecydować o naprawie bez konieczności zakładania konta i dzwonienia do warsztatu.

**Kryteria akceptacji:**
* **Scenariusz 1 (Akceptacja kosztorysu):**
  * **Zakładając, że (Given)** otworzyłem na smartfonie unikalny link do Kosztorysu w zleceniu o statusie `Wycena do akceptacji (PENDING_APPROVAL)`,
  * **Gdy (When)** kliknę „Akceptuj kosztorys” i potwierdzę decyzję,
  * **Wtedy (Then)** system rejestruje datę i godzinę akceptacji, zmienia status zlecenia na `W trakcie naprawy (IN_PROGRESS)` i wyświetla potwierdzenie przekazania decyzji do warsztatu.
* **Scenariusz 2 (Odrzucenie kosztorysu):**
  * **Zakładając, że (Given)** otworzyłem link do Kosztorysu w zleceniu o statusie `Wycena do akceptacji (PENDING_APPROVAL)`,
  * **Gdy (When)** kliknę „Odrzuć kosztorys” i potwierdzę wybór,
  * **Wtedy (Then)** system zmienia status zlecenia na `Odrzucone (REJECTED)` oraz wyświetla Kierownikowi i Mechanikowi informację o wstrzymaniu naprawy.
* **Scenariusz 3 (Ponowne wejście w link po decyzji):**
  * **Zakładając, że (Given)** decyzja dotycząca Kosztorysu została już wcześniej zapisana (`IN_PROGRESS` lub `REJECTED`),
  * **Gdy (When)** ponownie otworzę ten sam link,
  * **Wtedy (Then)** system pokazuje Kosztorys w trybie tylko do odczytu wraz z informacją o podjętej decyzji i blokuje możliwość jej zmiany.

---

### US-06: Zakończenie prac na stanowisku i powiadomienie o odbiorze
**Jako** Mechanik,  
**chcę** odnotować wykonane prace i oznaczyć Zlecenie naprawy jako gotowe po zakończeniu naprawy,  
**aby** zwolnić Stanowisko naprawcze i automatycznie powiadomić klienta o możliwości odbioru pojazdu.

**Kryteria akceptacji:**
* **Scenariusz 1 (Oznaczenie auta jako gotowego do odbioru):**
  * **Zakładając, że (Given)** zlecenie ma status `W trakcie naprawy (IN_PROGRESS)` i zapisałem wykonane prace,
  * **Gdy (When)** kliknę „Gotowe do odbioru”,
  * **Wtedy (Then)** status zlecenia zmienia się na `Gotowe do odbioru (READY_FOR_PICKUP)`, przypisane Stanowisko naprawcze zostaje oznaczone jako wolne, a Bramka SMS / E-mail wysyła do klienta powiadomienie z informacją o odbiorze i końcową kwotą z zaakceptowanego Kosztorysu.
* **Scenariusz 2 (Błąd wysyłki powiadomienia przez Bramkę SMS / E-mail):**
  * **Zakładając, że (Given)** zlecenie ma status `W trakcie naprawy (IN_PROGRESS)`, ale Bramka SMS / E-mail zwraca błąd dostarczenia,
  * **Gdy (When)** kliknę „Gotowe do odbioru”,
  * **Wtedy (Then)** status zlecenia mimo to zmienia się na `Gotowe do odbioru (READY_FOR_PICKUP)`, a system wyświetla ostrzeżenie o nieudanej wysyłce z prośbą o kontakt telefoniczny z klientem.

---

### US-07: Wydanie pojazdu i zamknięcie Zlecenia naprawy
**Jako** Kierownik Warsztatu,  
**chcę** zamknąć Zlecenie naprawy w momencie odbioru pojazdu przez klienta i rozliczenia na miejscu,  
**aby** zarchiwizować zlecenie w Karcie pojazdu i utrzymać aktualny widok otwartych prac w warsztacie.

**Kryteria akceptacji:**
* **Scenariusz 1 (Zamknięcie zrealizowanego zlecenia):**
  * **Zakładając, że (Given)** zlecenie ma status `Gotowe do odbioru (READY_FOR_PICKUP)`, a klient odebrał pojazd i rozliczył się w biurze warsztatu (poza systemem MVP),
  * **Gdy (When)** kliknę „Zakończ zlecenie”,
  * **Wtedy (Then)** status zlecenia zmienia się na `Zakończone (COMPLETED)`, a zamknięte zlecenie zostaje zapisane na stałe w historii Karty pojazdu.
* **Scenariusz 2 (Zamknięcie odrzuconego zlecenia):**
  * **Zakładając, że (Given)** zlecenie ma status `Odrzucone (REJECTED)`, a klient odebrał nienaprawione auto,
  * **Gdy (When)** kliknę „Zakończ zlecenie”,
  * **Wtedy (Then)** zlecenie przechodzi w status `Zakończone (COMPLETED)` z adnotacją o braku realizacji naprawy i zwalnia Stanowisko naprawcze (jeśli nadal było zajęte).

---

### US-08: Przegląd historii napraw w Karcie pojazdu
**Jako** Kierownik Warsztatu,  
**chcę** wyszukać Kartę pojazdu po numerze VIN lub rejestracyjnym i przejrzeć wcześniejsze Zlecenia naprawy,  
**aby** szybko sprawdzić dotychczasowe Diagnozy oraz wymienione Części zamienne przy kolejnej wizycie klienta.

**Kryteria akceptacji:**
* **Scenariusz 1 (Wyszukanie pojazdu z historią):**
  * **Zakładając, że (Given)** jestem zalogowany jako Kierownik Warsztatu, a pojazd ma co najmniej jedno archiwalne zlecenie (`COMPLETED`),
  * **Gdy (When)** wpiszę jego numer VIN lub numer rejestracyjny w wyszukiwarce Kart pojazdów,
  * **Wtedy (Then)** system wyświetla Kartę pojazdu wraz z chronologiczną listą (od najnowszych) wszystkich zakończonych zleceń, zawierającą daty, Objawy usterek, Diagnozy i Kosztorysy.
* **Scenariusz 2 (Brak pojazdu w bazie):**
  * **Zakładając, że (Given)** wpisany numer VIN nie istnieje w systemie,
  * **Gdy (When)** uruchomię wyszukiwanie,
  * **Wtedy (Then)** system wyświetla komunikat „Nie znaleziono pojazdu” oraz przycisk skrótu do utworzenia nowej Karty pojazdu.

---

### US-09: Logowanie pracownika i kontrola uprawnień według roli
**Jako** pracownik warsztatu (Kierownik Warsztatu lub Mechanik),  
**chcę** zalogować się na swoje indywidualne konto w systemie,  
**aby** mieć dostęp wyłącznie do funkcji przypisanych do mojej roli i chronić dane klientów przed osobami nieuprawnionymi.

**Kryteria akceptacji:**
* **Scenariusz 1 (Poprawne logowanie i ograniczenie uprawnień):**
  * **Zakładając, że (Given)** posiadam aktywne konto z rolą Mechanik,
  * **Gdy (When)** podam poprawny login i hasło na stronie logowania,
  * **Wtedy (Then)** system loguje mnie do panelu Mechanika i ukrywa/blokuje akcje zastrzeżone dla Kierownika (np. zamykanie zleceń `COMPLETED`).
* **Scenariusz 2 (Niepoprawne dane logowania):**
  * **Zakładając, że (Given)** jestem na stronie logowania,
  * **Gdy (When)** wprowadzę błędny login lub hasło i kliknę „Zaloguj”,
  * **Wtedy (Then)** system odmawia dostępu i wyświetla ogólny komunikat „Nieprawidłowy login lub hasło” bez wskazywania, które pole było błędne.

## 3.4. Reguły biznesowe

| ID | Reguła |
|---|---|
| RB-01 | Każde Zlecenie naprawy musi dotyczyć jednej zarejestrowanej Karty pojazdu. |
| RB-02 | Każda Karta pojazdu musi być przypisana do zarejestrowanego Klienta. |
| RB-03 | Każde Zlecenie naprawy musi mieć dokładnie jeden aktualny Status zlecenia. |
| RB-04 | Rozpoczęcie planowanej naprawy (`IN_PROGRESS`) wymaga wcześniejszej akceptacji Kosztorysu przez Klienta. |
| RB-05 | Odrzucenie Kosztorysu (`REJECTED`) nie oznacza automatycznie usunięcia Zlecenia naprawy ani zgody na rozpoczęcie naprawy. |
| RB-06 | Prace dodatkowe zwiększające zaakceptowany koszt wymagają przedstawienia zmienionego Kosztorysu i uzyskania ponownej akceptacji przed wykonaniem tych prac. |
| RB-07 | Rekomendacja serwisowa Konsultanta AI ma charakter pomocniczy; ostateczną decyzję diagnostyczną i naprawczą podejmuje Mechanik. |
| RB-08 | W Zleceniu naprawy można odnotować wykonaną pracę wyłącznie wtedy, gdy została faktycznie przeprowadzona. |
| RB-09 | Status `Gotowe do odbioru (READY_FOR_PICKUP)` można nadać dopiero po zakończeniu zaplanowanych prac. |
| RB-10 | Status `Zakończone (COMPLETED)` można nadać dopiero po przekazaniu pojazdu Klientowi (po naprawie lub po odrzuceniu kosztorysu). |
| RB-11 | Zmiana Statusu zlecenia musi być zgodna z uzgodnionymi dozwolonymi przejściami ze słownika (`02_slownik.md`). |
| RB-12 | Mechanik (lub Kierownik warsztatu) przygotowuje i wysyła Kosztorys na podstawie Diagnozy, a Kierownik odpowiada za przyjęcie i wydanie pojazdu. |

**Przebieg statusów zlecenia (spójny z `02_slownik.md`):**  
`NEW → IN_DIAGNOSIS → PENDING_APPROVAL → IN_PROGRESS → READY_FOR_PICKUP → COMPLETED`  
*(Ścieżka odrzucenia: `PENDING_APPROVAL → REJECTED → COMPLETED`).*

**Do potwierdzenia z klientem:** dokładny kanał wysyłki kosztorysu (SMS vs e-mail), ponowna akceptacja po zmianie kosztów oraz szczegółowy podział uprawnień między Kierownikiem a Mechanikiem przy tworzeniu kosztorysu.