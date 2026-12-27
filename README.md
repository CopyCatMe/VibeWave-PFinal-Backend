# VibeWabe: backend

API de [VibeWabe](https://github.com/CopyCatMe/VibeWabe-PFinal), un reproductor de música web. Gestiona los usuarios, las canciones y los me gusta.

**[Ver la aplicación](https://vibe-wabe-olive.vercel.app)**

## Tecnologías

- Next.js 15
- MongoDB
- bcrypt para cifrar las contraseñas

## Rutas

| Ruta | Método | Para qué |
|---|---|---|
| `/api/auth/register` | POST | Crear una cuenta |
| `/api/auth/login` | POST | Iniciar sesión |
| `/api/auth` | POST | Recuperar la sesión |
| `/api/auth/config/name` | POST | Cambiar el nombre |
| `/api/auth/config/email` | POST | Cambiar el correo |
| `/api/auth/config/password` | POST | Cambiar la contraseña |
| `/api/canciones` | GET | Ver las canciones |
| `/api/canciones` | POST | Añadir una canción |
| `/api/canciones` | PATCH | Dar o quitar un me gusta |
| `/api/canciones` | DELETE | Borrar una canción |

Las peticiones llevan la clave de la aplicación en la cabecera `x-api-key`.

## Instalación

Necesitas Node.js y una base de datos MongoDB.

```bash
git clone https://github.com/CopyCatMe/VibeWabe-PFinal-Backend.git
cd VibeWabe-PFinal-Backend
npm install
cp .env.example .env
npm run dev
```

Rellena el `.env` antes de arrancar:

```env
MONGODB_URI=
MONGODB_DATABASE=
MONGODB_COLLECTION=
CLIENT_API_KEY=
```

## Autor

Antonio Priego López · [github.com/CopyCatMe](https://github.com/CopyCatMe)
