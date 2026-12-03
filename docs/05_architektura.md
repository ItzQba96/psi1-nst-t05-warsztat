# 05. Architektura systemu

## 5.1. Styl architektoniczny i uzasadnienie

<!-- np. monolit modularny / trójwarstwowa aplikacja web / SPA + REST API. Szczegółowe uzasadnienia w ADR. -->

## 5.2. Diagram kontekstu (C4, poziom 1)

```mermaid
C4Context
    title Diagram kontekstu – Warsztat Samochodowy z Konsultantem AI

    Person(kierownik, "Kierownik Warsztatu", "Przyjmuje pojazdy, zakłada zlecenia i przydziela mechaników")
    Person(mechanik, "Mechanik", "Diagnozuje usterki z pomocą AI, buduje kosztorys i zmienia statusy napraw")
    Person_Ext(klient, "Klient Warsztatu", "Otrzymuje link do kosztorysu i zdalnie go akceptuje lub odrzuca")

    System(warsztat_sys, "System Warsztatowy AI", "Zarządza zleceniami napraw, kosztorysami, powiadomieniami oraz wspiera diagnostykę przez AI")

    System_Ext(ai_api, "API Modułu AI", "Zewnętrzny model językowy analizujący objawy i sugerujący przyczyny usterek")
    System_Ext(sms_mail, "Bramka SMS / E-mail", "Wysyła klientom powiadomienia z linkiem do wyceny oraz statusem odbioru")
    System_Ext(hurtownia, "API Hurtowni Części", "Udostępnia katalog i aktualne ceny części zamiennych")

    Rel(kierownik, warsztat_sys, "Zarządza zleceniami i kartami pojazdów", "HTTPS / Przeglądarka")
    Rel(mechanik, warsztat_sys, "Wpisuje objawy, tworzy kosztorys", "HTTPS / Tablet (RWD)")
    Rel(klient, warsztat_sys, "Akceptuje lub odrzuca wycenę", "HTTPS / Unikalny link")

    Rel(warsztat_sys, ai_api, "Wysyła objawy, odbiera sugestie diagnozy", "REST API / JSON")
    Rel(warsztat_sys, sms_mail, "Zleca wysyłkę powiadomień", "REST API / SMTP")
    Rel(sms_mail, klient, "Dostarcza link do kosztorysu i statusy", "SMS / E-mail")
    Rel(warsztat_sys, hurtownia, "Pobiera ceny i dostępność części", "REST API / JSON")
```

<!-- Jeśli C4Context nie renderuje się poprawnie, użyjcie flowchart z opisanymi węzłami. -->

| Aktor / System zewnętrzny | Typ | Interakcja i protokół |
|---|---|---|
| **Kierownik Warsztatu** | Aktor wewnętrzny | Panel webowy w biurze (HTTPS) – tworzenie zleceń, obsługa bazy klientów i przydział stanowisk. |
| **Mechanik** | Aktor wewnętrzny | Widok mobilny RWD na tablecie/telefonie (HTTPS) – diagnoza z AI, dobór części, aktualizacja statusów. |
| **Klient Warsztatu** | Aktor zewnętrzny | Przeglądarka mobilna bez logowania (HTTPS, jednorazowy link) – podgląd i akceptacja/odrzucenie wyceny. |
| **API Modułu AI** | System zewnętrzny | REST API (JSON) – przesyłanie objawów i danych auta, odbiór listy prawdopodobnych przyczyn usterki. |
| **Bramka SMS / E-mail** | System zewnętrzny | REST API / SMTP – wysyłka linku do kosztorysu i powiadomień o gotowości pojazdu do odbioru. |
| **API Hurtowni Części** | System zewnętrzny | REST API (JSON) – pobieranie aktualnych cen części zamiennych podczas tworzenia kosztorysu. |

## 5.3. Diagram kontenerów (C4, poziom 2)

```mermaid
flowchart LR
    U((Użytkownik)) -->|HTTPS| FE[Aplikacja SPA<br/>React]
    FE -->|REST/JSON| BE[Backend API<br/>np. Spring Boot / ASP.NET / Django]
    BE -->|SQL| DB[(Baza danych<br/>PostgreSQL)]
    BE -->|SMTP| MAIL[Serwer e-mail]
```

| Kontener | Technologia | Odpowiedzialność |
|---|---|---|
| | | |

## 5.4. Komponenty (C4, poziom 3) – dla backendu

<!-- Moduły/komponenty i ich zależności. -->

## 5.5. Projekt API

<!-- Lista endpointów (lub odnośnik do pliku OpenAPI w docs/api/openapi.yaml). -->

| Metoda | Ścieżka | Opis | Uprawnienia | UC/US |
|---|---|---|---|---|
| POST | /api/reservations | Utworzenie rezerwacji | Klient | UC-01 |

## 5.6. Stos technologiczny (propozycja dla cz. 2)

| Warstwa | Technologia | Uzasadnienie (ADR) |
|---|---|---|
| Frontend | | |
| Backend | | |
| Baza danych | | |
| Testy | | |

## 5.7. Decyzje architektoniczne

Lista ADR w katalogu [adr/](adr/):

| ADR | Tytuł | Status |
|---|---|---|
| [ADR-0000](adr/0000-wzor-adr.md) | Wzór (nie usuwać, kopiować) | wzór |
| ADR-0001 | [pierwsza decyzja zespołu] | |