# Witcher Contracts

A **contract board from the world of The Witcher**, built with Django. Post a monster-hunting job, browse the board,
and manage your own contracts. There is a small **REST API** too.

> 🎓 **A university project.** Built for my studies, so expect a learning project rather than a finished product.
> The website is in **Polish**.

🇵🇱 [Wersja polska](README.pl.md)

## What it does

- **Contract board**: a list of all contracts, sortable by **newest**, **highest reward** or **realm**.
- **Contract page**: title, realm, town, monster (with its category and description), reward, state and who posted it.
- **Accounts**: sign up, log in, log out.
- **Your contracts**: add a contract, and **edit or delete only your own** (the profile page lists them, 10 per page).
- **Admin panel** for realms, towns, monsters and contracts.
- **REST API** with token login, search and a few statistics.

A contract has a title, description, **realm**, **town**, **monster**, a **reward** in **Crowns, Orens or Florens** and a state
(*active, taken, done, cancelled*). Monsters are grouped in categories (beasts, draconids, hybrids, insectoids, specters, vampires, …).
The home page greets visitors and shows the four friendly kingdoms: **Temeria, Redania, Skellige and Nilfgaard**.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/img/home.jpg" alt="Home page"><br><sub>Home page</sub></td>
    <td width="50%"><img src="docs/img/list.png" alt="The contract board"><br><sub>The contract board</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/img/detail.png" alt="A single contract"><br><sub>A single contract</sub></td>
    <td width="50%"><img src="docs/img/profile.png" alt="Your contracts"><br><sub>Your contracts (edit and delete)</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/img/realms.jpg" alt="The friendly kingdoms section"><br><sub>The four friendly kingdoms at the bottom of the home page: hover over one and its flag shows up behind the card (here Skellige).</sub></td>
  </tr>
</table>

## Built with

Python, **Django 5.2**, **Django REST framework** (token authentication), **SQLite**, plain HTML and CSS,
and **django-debug-toolbar** for development.

## Run it

You need Python 3.10 or newer.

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

Open http://127.0.0.1:8000/. The database starts **empty**, so first log in to the admin panel at
http://127.0.0.1:8000/admin/ and add some **realms, towns and monsters**; you need them to create contracts.
For the home page to show the kingdoms, add realms named exactly **Temeria, Redania, Skellige** and **Nilfgaard**.
(The menu icons are loaded from the internet, so they need a connection.)

## Pages

| Address | What |
|---|---|
| `/` | Home |
| `/contract/list/` | The board (`?sort=newest`, `?sort=reward` or `?sort=realm`) |
| `/contracts/<slug>/` | One contract |
| `/contracts/create/` | Add a contract (login required) |
| `/profile/` | Your contracts, with edit and delete |
| `/signup/`, `/login/`, `/logout/` | Accounts |
| `/admin/` | Admin panel |

## REST API

Get a token, then send it in the `Authorization` header:

```bash
curl -X POST http://127.0.0.1:8000/api/token-auth/ -d "username=YOUR_USER" -d "password=YOUR_PASSWORD"
curl -H "Authorization: Token YOUR_TOKEN" http://127.0.0.1:8000/api/contracts/user/me/
```

| Endpoint | Methods | Who can use it |
|---|---|---|
| `/api/token-auth/` | POST | anyone (returns a token) |
| `/api/realms/`, `/api/towns/`, `/api/monsters/` and `…/<id>/` | GET, POST, PUT, DELETE | read: anyone; changes need the matching Django permission |
| `/api/contracts/` | GET, POST | read: anyone; create: logged in |
| `/api/contracts/<id>/` | GET | anyone |
| `/api/contracts/<id>/update/` | PUT | the owner or staff |
| `/api/contracts/<id>/delete/` | DELETE | the owner or staff |
| `/api/contracts/search/?title=…` | GET | anyone |
| `/api/contracts/user/me/` | GET | logged in (your contracts) |
| `/api/contracts/user/me/summary/` | GET | logged in (counts by state, reward sums by currency) |
| `/api/contracts/stats/monthly/?year=2025` | GET | anyone (contracts per month) |

To create or update a contract send JSON with `title`, `description`, `realm_id`, `town_id`, `monster_id`, `currency` (`KRN`, `ORN` or `FLO`),
`reward` and optionally `state` (`OPN`, `TKN`, `DON` or `CAN`).

## Project layout

```text
witcher/
├── manage.py
├── witcher/          project settings and root URLs
└── contracts/        the app: models, views, forms, API views, serializers,
                      templates, static files (CSS, font, images) and migrations
```
