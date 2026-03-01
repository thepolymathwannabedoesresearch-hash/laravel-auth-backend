# API Documentation - Auth Backend

## Base URL
http://127.0.0.1:8000

---

## POST /api/register

Crée un nouvel utilisateur.

### Request
- **URL** : `/api/register`
- **Method** : `POST`
- **Headers** :
  - `Content-Type: application/json`
  - `Accept: application/json`

### Body (JSON)
{
    "name": "string (obligatoire)",
    "email": "string (obligatoire, unique)",
    "password": "string (obligatoire, min 8 caractères)"
}

### Réponse succès (201)
{
    "message": "User created successfully",
    "user": {
        "id": 1,
        "name": "Imene",
        "email": "imene@test.com"
    },
    "access_token": "1|abc123...",
    "token_type": "Bearer"
}

### Réponse erreur (422)
{
    "message": "The email has already been taken.",
    "errors": {
        "email": ["The email has already been taken."]
    }
}