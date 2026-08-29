# 🎌 Animedle

Juego de adivinanzas de anime estilo **Wordle** con múltiples modos de juego. Adiviná el anime o personaje del día usando pistas que se revelan progresivamente.

> **Repo showcase público.** Acá se muestra la cara pública del proyecto (descripción, gameplay, capturas y stack). El código fuente no se publica.

🌐 **Jugar:** [animedle.lat](https://www.animedle.lat)

Proyecto hermano de [AnimeLink](https://www.animelink.lat): comparten la misma base de datos.

---

## 🎮 Modos de juego

### Anime

| Modo | Mecánica |
|------|----------|
| **Classic** | Adiviná el anime con pistas de franquicia, año, géneros, estudio y episodios |
| **Emoji** | 4 emojis se revelan progresivamente, adiviná la franquicia |
| **Opening** | Escuchá fragmentos cada vez más largos del opening |

### Personaje

| Modo | Mecánica |
|------|----------|
| **Classic** | Adiviná el personaje con pistas de género, especie, poder, edad, altura y color de ojos |
| **Pixel** | La imagen del personaje se va despixelando con cada intento |
| **Silueta** | Adiviná el personaje solo por su silueta oscura |

### ⚔️ Versus (multijugador)

- **VS Classic:** creá una sala, compartí el link y competí contra un amigo. Gana quien adivine en menos intentos. Las salas viven en memoria del servidor (TTL de 24 horas).

### Extras

- **Estadísticas diarias:** porcentaje de jugadores que adivinó y promedio de intentos por modo.
- **Sugerencias:** formulario para proponer animes o personajes nuevos.
- **Easter eggs:** hay algunos escondidos en el sitio.

---

## 🖼️ Capturas

| | |
|---|---|
| ![screen1](./screenshots/screen1.png) | ![screen2](./screenshots/screen2.png) |
| ![screen3](./screenshots/screen3.png) | ![screen4](./screenshots/screen4.png) |
| ![screen5](./screenshots/screen5.png) | |

---

## 🏗️ Stack

- **Frontend:** React 18, Vite 5, React Router 6, iconos de `lucide-react`, confetti en las victorias.
- **Backend:** Express (ESM), Mongoose, `helmet`, `cors`, `express-rate-limit`.
- **Base de datos:** MongoDB.
- **Assets:** imágenes y audios servidos desde Cloudflare R2 en producción.
- **Internacionalización:** ES / EN / PT, autodetección por `navigator.language`.
- **Tema:** oscuro por defecto, con modo claro.

Proyecto personal. Los nombres, logos e imágenes de anime y personajes pertenecen a sus respectivos autores y estudios.
