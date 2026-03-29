# Auth/User Service (UMBB e-learning)

Microservice **Auth/User** en **Django REST Framework** avec **JWT (SimpleJWT)** et gestion de rôles.

## Endpoints

Base URL: `/api/`

- `POST /api/auth/register/` (public)  
  Body: `{ "email": "...", "password": "...", "first_name": "", "last_name": "" }`  
  Remarque: l’auto-inscription crée uniquement des **students**.

- `POST /api/auth/login/` (public)  
  Body: `{ "email": "...", "password": "..." }`  
  Réponse: `{ "access": "...", "refresh": "..." }` (le token contient aussi `email` + `role` dans les claims)

- `POST /api/auth/refresh/` (public)  
  Body: `{ "refresh": "..." }`

- `GET /api/auth/me/` (JWT requis)

Admin (JWT requis + `role=admin`):

- `GET/POST /api/admin/users/`
- `GET/PATCH/DELETE /api/admin/users/{id}/`
- `GET /api/admin/users/stats/`

## Lancer en local (SQLite)

```bash
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Lancer avec Docker + Postgres

1) Crée un fichier `.env` à partir de `.env.example`  
2) Lance:

```bash
docker compose up --build
```

## Rôles

Le modèle `users.User` a un champ `role`:
- `student`
- `teacher`
- `admin`

