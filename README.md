# ROUTES.md
# Rutas de la API de Música

## GET /api/songs
- **Descripción:** Obtiene la lista de todas las canciones
- **Controlador:** getSongs()
- **Respuesta esperada:** { "songs": [...] }

## POST /api/songs
- **Descripción:** Crea una nueva canción
- **Controlador:** createSong()
- **Respuesta esperada:** { "message": "Canción creada", "id": 1 }

## GET /api/songs/:id
- **Descripción:** Obtiene una canción por su ID
- **Controlador:** getSongById()
- **Parámetro:** id (número)
- **Respuesta esperada:** { "id": 1, "title": "Mi Canción" }
