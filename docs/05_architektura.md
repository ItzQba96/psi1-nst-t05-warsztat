# 05. Architektura systemu

## 5.1. Styl architektoniczny i uzasadnienie

<!-- np. monolit modularny / trójwarstwowa aplikacja web / SPA + REST API. Szczegółowe uzasadnienia w ADR. -->

## 5.2. Diagram kontekstu (C4, poziom 1)

```mermaid
flowchart TB
    kierownik["<b>Kierownik Warsztatu</b><br/>[Osoba]<br/>Przyjmuje pojazdy, zakłada zlecenia<br/>i przydziela mechaników"]
    mechanik["<b>Mechanik</b><br/>[Osoba]<br/>Diagnozuje usterki z AI,<br/>tworzy kosztorys i zmienia statusy"]
    klient["<b>Klient Warsztatu</b><br/>[Osoba zewnętrzna]<br/>Zdalnie akceptuje lub odrzuca<br/>kosztorys bez logowania"]

    warsztat_sys["<b>System Warsztatowy AI</b><br/>[System oprogramowania]<br/>Zarządza zleceniami, kosztorysami,<br/>powiadomieniami i wsparciem AI"]

    ai_api["<b>API Modułu AI</b><br/>[System zewnętrzny]<br/>Analizuje objawy i sugeruje<br/>przyczyny usterek"]
    hurtownia["<b>API Hurtowni Części</b><br/>[System zewnętrzny]<br/>Udostępnia katalog i aktualne<br/>ceny części zamiennych"]
    sms_mail["<b>Bramka SMS / E-mail</b><br/>[System zewnętrzny]<br/>Wysyła link do wyceny oraz<br/>powiadomienia o odbiorze"]

    kierownik -->|"Zarządza zleceniami<br/>[HTTPS / Przeglądarka]"| warsztat_sys
    mechanik -->|"Wpisuje objawy i wycenę<br/>[HTTPS / Tablet RWD]"| warsztat_sys
    klient -->|"Akceptuje / odrzuca wycenę<br/>[HTTPS / Unikalny link]"| warsztat_sys

    warsztat_sys -->|"Objawy i sugestie diagnozy<br/>[REST API / JSON]"| ai_api
    warsztat_sys -->|"Ceny i dostępność części<br/>[REST API / JSON]"| hurtownia
    warsztat_sys -->|"Zleca wysyłkę powiadomień<br/>[REST API / SMTP]"| sms_mail
    sms_mail -->|"Link do kosztorysu i statusy<br/>[SMS / E-mail]"| klient

    classDef person fill:#08427B,stroke:#052E56,color:#FFFFFF
    classDef extPerson fill:#686868,stroke:#4A4A4A,color:#FFFFFF
    classDef system fill:#1168BD,stroke:#0B4884,color:#FFFFFF
    classDef extSystem fill:#999999,stroke:#6B6B6B,color:#FFFFFF

    class kierownik,mechanik person
    class klient extPerson
    class warsztat_sys system
    class ai_api,hurtownia,sms_mail extSystem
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