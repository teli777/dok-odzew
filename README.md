# Odzew

Polski · [English](README.en.md)

Odpowiedzi pod postami przeniesiono do [studio.imbir.media](https://studio.imbir.media/). Tam też jest bot w Telegramie. Agent nazywa się Hermes.

W Studio komentarze przychodzą z Instagrama i Facebooka. Propozycja odpowiedzi zostaje na liście, dopóki jej nie zatwierdzisz. Filtr dzieli listę na rzeczy do zatwierdzenia, wysłane i pominięte.

![Komentarze w Studio](images/komentarze.png)

Na tym zrzucie lista jest pusta, bo nie ma nowych komentarzy do zatwierdzenia.


## Opis i zakres

Obsługa komentarzy z Instagrama i Facebooka w Studio, z propozycjami odpowiedzi zatwierdzanymi przed wysłaniem.

### Główne funkcje

- Pobieranie komentarzy Instagram/Facebook.
- propozycje odpowiedzi.
- zatwierdzanie.
- filtrowanie statusów..

### Jak działa

```mermaid
flowchart LR
    N0["Komentarz"] --> N1
    N1["propozycja"] --> N2
    N2["zatwierdzenie"] --> N3
    N3["odpowiedź"]
```

[Schemat w docs/img](docs/img/przeplyw.md). To schemat, nie zrzut działającej aplikacji.

### Technologie

Bieżąca obsługa w Studio. Historyczny osobny panel: Python/FastAPI i Graph API; nie należy utożsamiać go z aktualną implementacją Studio.

### Status i ograniczenia

Pusta lista nie jest testem integracji. Nie wysyłano odpowiedzi na zewnętrzne konta.

Opis uzupełniono 9 grudnia 2026 na podstawie istniejącego README i dokumentacji projektowej z 2–3 grudnia. Nie jest to nowy test produkcyjny.
