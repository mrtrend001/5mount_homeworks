# Movie Catalog REST API

A Django REST Framework API for a movie catalog. The project stores directors, movies, and reviews, and exposes JSON endpoints under `/api/v1/` for listing, retrieving, and creating catalog records. Review scores are integers from 1 to 5, and the API can return movies with nested reviews plus a catalog-wide average rating.

## Features

- Director, movie, and review resources backed by Django models
- List and detail endpoints for directors, movies, and reviews
- Create endpoints for directors, movies, and reviews (`POST` routes under `/create/`)
- Page-number pagination with a default page size of 3
- Nested movie listing that includes each movie's reviews
- Average review rating across all reviews
- Token-based login that returns a DRF auth token
- Django admin for directors, movies, reviews, categories, and tags

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Python |
| Web framework | Django 4.2.1 |
| API framework | Django REST Framework 3.14.0 |
| Authentication | DRF token authentication (`rest_framework.authtoken`) |
| Database | PostgreSQL (`psycopg2` 2.9.9) |
| Configuration | `python-decouple` 3.8 |
| Admin UI | Jazzmin (`jazzmin` in `INSTALLED_APPS`) |

Dependency versions are listed in [`requarements.txt`](requarements.txt). That file also pins packages that this API does not import, such as `pygame` and Telegram client libraries.

## Data models

### Catalog (`movie_app`)

| Model | Fields |
| --- | --- |
| `Director` | `name` |
| `Movie` | `title`, `description` (optional), `duration` (string, max 7 characters), `director` (foreign key to `Director`) |
| `Review` | `text`, `stars` (1–5), `movie` (foreign key to `Movie`) |
| `Category` | `title` |
| `Tag` | `title` |

`Category` and `Tag` are registered in Django admin. They do not have REST routes.

### Users (`users`)

Authentication uses Django's built-in `User` model. Successful login creates or reuses a DRF `Token`. The `users` app does not define extra models.

## API endpoints

Base path: `/api/v1/`

List responses for directors, movies, and reviews use DRF page-number pagination:

```json
{
  "count": 4,
  "next": "http://127.0.0.1:8000/api/v1/movies/?page=2",
  "previous": null,
  "results": []
}
```

Use `?page=` to request a page. `MovieListView` also accepts `?ordering=` because ordering is enabled in the DRF settings.

### Directors

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/directors/` | Paginated director list |
| `GET` | `/api/v1/directors/<id>/` | Director detail |
| `GET` | `/api/v1/directors/movies-count/` | Paginated director list. The queryset annotates each director with a movie count; `DirectorSerializer` returns `id` and `name`. |
| `POST` | `/api/v1/directors/create/` | Create a director. `name` must contain letters only. |

Example create body:

```json
{"name": "Nolan"}
```

### Movies

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/movies/` | Paginated movie list |
| `GET` | `/api/v1/movies/<id>/` | Movie detail |
| `GET` | `/api/v1/movies/reviews/` | All movies with a nested `reviews` array |
| `POST` | `/api/v1/movies/create/` | Create a movie |

Example movie payload matching the model fields:

```json
{
  "title": "Inception",
  "description": "Dream heist",
  "duration": "02:28",
  "director": 1
}
```

`Movie.duration` is stored as a string. `MovieSerializer.validate_duration` currently calls `value.total_seconds()`, so creating a movie with a string duration raises an error in the serializer.

`GET /api/v1/movies/reviews/` returns a JSON array, not a paginated object. Each item includes the movie fields plus `reviews`.

### Reviews and ratings

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/reviews/` | Paginated review list |
| `GET` | `/api/v1/reviews/<id>/` | Review detail |
| `POST` | `/api/v1/reviews/create/` | Create a review. `stars` must be between 1 and 5. |
| `GET` | `/api/v1/average-rating/` | Average of all review `stars` values |

Example review body:

```json
{"text": "Great", "stars": 5, "movie": 1}
```

Example average response:

```json
{"average_rating": 4.0}
```

If no reviews exist, `average_rating` is `null`.

### Authentication

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/v1/login/` | Authenticate with `username` and `password`. On success, returns `token`, `username`, and `email`. |

Send the token on later requests as:

```http
Authorization: Token <token>
```

`Afisha/settings.py` sets `TokenAuthentication` as the default authentication class. Catalog views do not set permission classes, so list, detail, and create routes are reachable without a token.

The `users` app also defines register, logout, profile, and confirmation views:

| View | Intended path | Notes from the current code |
| --- | --- | --- |
| `RegisterView` | `/api/v1/register/` | Creates a user with `is_active=False` and returns a token plus serializer data |
| `LogoutAPIView` | `/api/v1/logout/` | Requires authentication and is written to delete the user's token |
| `ProfileView` | `/api/v1/profile/` | Requires authentication and returns the current user's profile fields |
| `UserConfirmationView` | `/api/v1/confin/` | Looks up a user by `confirmation_code` and sets `is_active=True` |

Those four routes are registered in `users/urls.py` as view classes rather than `View.as_view()`. Django's system check reports that configuration, and the development server does not start until the check is skipped or the routes are corrected.

### Other routes

| Method | Path | Description |
| --- | --- | --- |
| `GET`, `POST` | `/api/v1/test/` | Sample endpoint that returns a fixed JSON object |
| — | `/admin/` | Django admin |

### Update and delete views

`movie_app/views.py` defines `DirectorUpdateDeleteView`, `MovieUpdateDeleteView`, and `ReviewUpdateDeleteView` as retrieve/update/destroy views. `movie_app/urls.py` maps them to `/directors/<id>/`, `/movies/<id>/`, and `/reviews/<id>/`. The same paths are registered earlier to retrieve-only views, so Django matches the retrieve views first. `PUT`, `PATCH`, and `DELETE` on those detail URLs currently return `405 Method Not Allowed`.

## Project structure

```text
.
├── Afisha/                 # Project settings, root URLconf, WSGI/ASGI
│   ├── settings.py
│   └── urls.py
├── movie_app/              # Catalog models, serializers, views, admin
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
├── users/                  # Login and related user views
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
├── manage.py
├── requarements.txt
└── db.sqlite3              # Present in the repo; runtime settings use PostgreSQL
```

Root URLs mount `movie_app.urls` and `users.urls` at `/api/v1/`, and Django admin at `/admin/`.

## Local setup

### 1. Create a virtual environment and install packages

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requarements.txt
```

`psycopg2` 2.9.9 builds against PostgreSQL client headers, so `libpq` development files need to be available. `jazzmin` is listed in `INSTALLED_APPS` and is not pinned in `requarements.txt`; install the Jazzmin package as well (`django-jazzmin`) before starting the server.

### 2. Configure environment variables

`Afisha/settings.py` loads these values with `python-decouple`:

```env
SECRET_KEY=change-me
ALLOWED_HOSTS=localhost,127.0.0.1
DB_NAME=afisha
DB_USER=afisha
DB_PASSWORD=afisha
DB_HOST=127.0.0.1
DB_PORT=5432
```

Place them in a `.env` file in the project root, or export them in the shell. `DEBUG` is set to `True` in settings.

Create the PostgreSQL database named in `DB_NAME` before migrating.

### 3. Apply migrations

```bash
python manage.py migrate
```

`python manage.py check` currently fails because four user routes are missing `.as_view()`. Migration and the development server can be run with `--skip-checks` until those URL patterns are updated:

```bash
python manage.py migrate --skip-checks
python manage.py runserver --skip-checks
```

### 4. Create an admin user (optional)

```bash
python manage.py createsuperuser
```

Then open `http://127.0.0.1:8000/admin/` to manage catalog records, or call the API at `http://127.0.0.1:8000/api/v1/`.

## Example requests

```bash
curl http://127.0.0.1:8000/api/v1/directors/
curl http://127.0.0.1:8000/api/v1/movies/
curl http://127.0.0.1:8000/api/v1/movies/reviews/
curl http://127.0.0.1:8000/api/v1/average-rating/

curl -X POST http://127.0.0.1:8000/api/v1/directors/create/ \
  -H "Content-Type: application/json" \
  -d '{"name": "Nolan"}'

curl -X POST http://127.0.0.1:8000/api/v1/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "pass12345"}'
```
