# Zlecenia Wiedźmińskie

**Tablica zleceń ze świata Wiedźmina**, zrobiona w Django. Dodaj zlecenie na potwora, przeglądaj tablicę
i zarządzaj własnymi zleceniami. Jest też małe **REST API**.

> 🎓 **Projekt na studia.** Powstał w ramach nauki, więc to projekt edukacyjny, a nie gotowy produkt.
> Strona jest po **polsku**.

🇬🇧 [English version](README.md)

## Co potrafi

- **Tablica zleceń**: lista wszystkich zleceń, sortowana wg **najnowszych**, **najwyższej nagrody** albo **krainy**.
- **Strona zlecenia**: tytuł, kraina, miejscowość, potwór (z kategorią i opisem), nagroda, stan i zleceniodawca.
- **Konta**: rejestracja, logowanie, wylogowanie.
- **Twoje zlecenia**: dodajesz zlecenie, a **edytować i usuwać możesz tylko własne** (profil pokazuje je po 10 na stronę).
- **Panel administratora** dla krain, miejscowości, potworów i zleceń.
- **REST API** z logowaniem tokenem, wyszukiwaniem i kilkoma statystykami.

Zlecenie ma tytuł, opis, **krainę**, **miejscowość**, **potwora**, **nagrodę** w **koronach, orenach lub florenach** i stan
(*aktywne, przyjęte, zakończone, anulowane*). Potwory są podzielone na kategorie (bestie, drakonidy, hybrydy, insektoidy, upiory, wampiry, …).
Strona główna wita odwiedzających i pokazuje cztery zaprzyjaźnione królestwa: **Temerię, Redanię, Skellige i Nilfgaard**.

## Zrzuty ekranu

<table>
  <tr>
    <td width="50%"><img src="docs/img/home.jpg" alt="Strona główna"><br><sub>Strona główna</sub></td>
    <td width="50%"><img src="docs/img/list.png" alt="Tablica zleceń"><br><sub>Tablica zleceń</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/img/detail.png" alt="Jedno zlecenie"><br><sub>Jedno zlecenie</sub></td>
    <td width="50%"><img src="docs/img/profile.png" alt="Twoje zlecenia"><br><sub>Twoje zlecenia (edycja i usuwanie)</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/img/realms.jpg" alt="Sekcja zaprzyjaźnionych królestw"><br><sub>Cztery zaprzyjaźnione królestwa na dole strony głównej: po najechaniu na kartę pokazuje się za nią flaga królestwa (tu Skellige).</sub></td>
  </tr>
</table>

## Z czego jest zrobione

Python, **Django 5.2**, **Django REST framework** (uwierzytelnianie tokenem), **SQLite**, zwykłe HTML i CSS,
oraz **django-debug-toolbar** do pracy deweloperskiej.

## Uruchomienie

Potrzebujesz Pythona 3.10 lub nowszego.

```bash
git clone https://github.com/PiotrZurynski/witcher-app.git
cd witcher-app
python -m venv .venv
# Windows:  .venv\Scripts\activate      Linux/macOS:  source .venv/bin/activate
pip install "Django>=5.2,<5.3" djangorestframework django-debug-toolbar

cd witcher
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Otwórz http://127.0.0.1:8000/. Baza na początku jest **pusta**, więc najpierw zaloguj się do panelu admina pod
http://127.0.0.1:8000/admin/ i dodaj trochę **krain, miejscowości i potworów**; bez nich nie da się dodać zlecenia.
Żeby strona główna pokazała królestwa, dodaj krainy o nazwach dokładnie **Temeria, Redania, Skellige** i **Nilfgaard**.
(Ikony w menu są ładowane z internetu, więc potrzebują połączenia.)

## Strony

| Adres | Co |
|---|---|
| `/` | Strona główna |
| `/contract/list/` | Tablica zleceń (`?sort=newest`, `?sort=reward` lub `?sort=realm`) |
| `/contracts/<slug>/` | Jedno zlecenie |
| `/contracts/create/` | Dodanie zlecenia (po zalogowaniu) |
| `/profile/` | Twoje zlecenia, z edycją i usuwaniem |
| `/signup/`, `/login/`, `/logout/` | Konta |
| `/admin/` | Panel administratora |

## REST API

Pobierz token i wysyłaj go w nagłówku `Authorization`:

```bash
curl -X POST http://127.0.0.1:8000/api/token-auth/ -d "username=TWOJ_LOGIN" -d "password=TWOJE_HASLO"
curl -H "Authorization: Token TWOJ_TOKEN" http://127.0.0.1:8000/api/contracts/user/me/
```

| Endpoint | Metody | Kto może |
|---|---|---|
| `/api/token-auth/` | POST | każdy (zwraca token) |
| `/api/realms/`, `/api/towns/`, `/api/monsters/` oraz `…/<id>/` | GET, POST, PUT, DELETE | odczyt: każdy; zmiany wymagają odpowiedniego uprawnienia Django |
| `/api/contracts/` | GET, POST | odczyt: każdy; dodawanie: zalogowany |
| `/api/contracts/<id>/` | GET | każdy |
| `/api/contracts/<id>/update/` | PUT | właściciel lub staff |
| `/api/contracts/<id>/delete/` | DELETE | właściciel lub staff |
| `/api/contracts/search/?title=…` | GET | każdy |
| `/api/contracts/user/me/` | GET | zalogowany (Twoje zlecenia) |
| `/api/contracts/user/me/summary/` | GET | zalogowany (liczba wg stanu, sumy nagród wg waluty) |
| `/api/contracts/stats/monthly/?year=2025` | GET | każdy (zlecenia w poszczególnych miesiącach) |

Żeby dodać lub zmienić zlecenie, wyślij JSON z polami `title`, `description`, `realm_id`, `town_id`, `monster_id`, `currency` (`KRN`, `ORN` lub `FLO`),
`reward` i opcjonalnie `state` (`OPN`, `TKN`, `DON` lub `CAN`).

## Układ projektu

```text
witcher/
├── manage.py
├── witcher/          ustawienia projektu i główne adresy URL
└── contracts/        aplikacja: modele, widoki, formularze, widoki API, serializery,
                      szablony, pliki statyczne (CSS, czcionka, obrazki) i migracje
```
