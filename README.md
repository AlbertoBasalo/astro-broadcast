# AstroBroadcast

> Convierte un guion y una toma grabada en un vídeo con animaciones, sin pasar por el editor. Cada animación entra cuando dices su frase.

**Estado:** beta, de uso personal. Consulta [hacia dónde vamos](ROADMAP.md) y [qué hay de nuevo](CHANGELOG.md).

## Úsalo

AstroBroadcast es el programa. Cada vídeo o curso es un proyecto aparte, en su propia carpeta y repositorio.

### Primeros pasos

1. Instala [Bun](https://bun.com/docs/installation) y [FFmpeg](https://ffmpeg.org/download.html). En Windows puedes usar `winget install Gyan.FFmpeg`.
2. Ejecuta `bun install --frozen-lockfile` y `bun link` en la raíz de este repositorio.
3. Ejecuta `astrobroadcast nuevo video mi-video` en la carpeta donde quieras el vídeo.
4. Entra en `mi-video` y ejecuta `astrobroadcast ver`. Comprueba que el navegador muestra el primer título.

### Aprende más

- **Hacer un vídeo:** escribe `guion.md`, elige las animaciones en `visuales.json` y revísalas con `astrobroadcast ver`. Verás tiempos estimados y una silueta.
- **Añadir tu grabación:** grábate, corta los errores y guarda el vídeo y su SRT en `toma/`.
- **Obtener el resultado:** ejecuta `astrobroadcast comprobar` y después `astrobroadcast generar`. El vídeo queda en `videos/`.
- **Hacer un curso:** ejecuta `astrobroadcast nuevo curso mi-curso`, entra en su carpeta y añade cada lección con `astrobroadcast pieza 1.1-intro`.
- **Conocer cada archivo:** consulta el [formato de proyecto](docs/programming/FORMATO.md).
- **Ver todas las órdenes:** ejecuta `astrobroadcast --ayuda`.
- **Venir de AstroBoard:** es el nombre anterior. Repite `bun link` para tener la orden nueva. La orden `astroboard` y tus proyectos siguen funcionando.

## Desarróllalo

### Prepáralo

1. Instala la versión de Bun que indica `package.json`, y FFmpeg.
2. Ejecuta `bun install --frozen-lockfile`.
3. Ejecuta `bun start -- --ayuda` para usar el programa desde el código.
4. Ejecuta `bun run verify` y comprueba que pasan los tipos y las pruebas.

### Documentos útiles

- [STATUS](STATUS.md): quién hace qué ahora, personas y agentes. Si tu nombre está en QUESTION, el trabajo te espera.
- [AGENTS](AGENTS.md): el [producto](AGENTS.md#producto), la [tecnología](AGENTS.md#programación) y [cómo hacemos un cambio](AGENTS.md#proceso).
- [DESIGN](docs/product/DESIGN.md): el aspecto de los vídeos.

---

Hecho por [Alberto Basalo](https://albertobasalo.dev) · [Repositorio](https://github.com/AlbertoBasalo/astro-broadcast) · Documentado con [AIDD](https://aiddlabs.github.io/AIDDbook/)
