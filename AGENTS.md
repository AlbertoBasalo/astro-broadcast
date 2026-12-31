# AstroBroadcast — Instrucciones para agentes

> AstroBroadcast debe convertir un guion y una toma en un vídeo con animaciones, sin pasar por el editor. Tú eliges cómo, dentro de estos límites:

- Pide permiso a Alberto antes de integrar en `main`, publicar una versión o salir del [alcance](#funciones). Puedes subir otras ramas sin preguntar.
- No cambies el guion de un proyecto sin permiso.
- No guardes contenido de cursos ni de clientes en este repositorio.
- No cambies los documentos históricos: `docs/process/requests/`, `docs/process/logs/` y `docs/programming/specs/archive/`. Corrige solo sus enlaces.
- Escribe los documentos en español, con los principios de ASD-STE100: frases cortas, una idea por línea y una sola palabra para cada cosa. Escribe cada dato en un solo lugar.
- Mantén cada documento por debajo de 100 instrucciones: líneas con texto, sin contar títulos, cabeceras de tabla, comentarios, código ni diagramas. Si este las supera, mueve su sección más grande a `docs/`, por ejemplo `docs/PROGRAMMING.md`, y deja aquí un resumen y un enlace. CHANGELOG y los archivos históricos no tienen máximo.

## Producto

### Usuarios

- **Alberto:** quiere obtener el vídeo final de una toma ya cortada sin abrir de nuevo el editor, porque añadir animaciones y textos a mano es lento y se repite en cada vídeo. Graba para YouTube, Udemy y clientes, con su imagen y su voz.

### Funciones

- **[Proyectos](docs/product/features/F0001.proyecto.feature):** crea un vídeo suelto o un curso con varias piezas, cada uno en su carpeta.
- **[Sincronización](docs/product/features/F0002.sincronizacion.feature):** cada animación entra en su frase, aunque cambien palabras al hablar.
- **[Vídeo](docs/product/features/F0003.video.feature):** previsualiza sin toma, aplica las plantillas y la marca, comprueba el montaje y genera un MP4.
- **Fuera del alcance:** grabar, cortar la toma y transcribir, porque lo hace Filmora.
- **Fuera del alcance del MVP:** voces y presentadores sintéticos, publicación en plataformas, interfaz de escritorio y otros usuarios.
- **Previsto:** consulta el [ROADMAP](ROADMAP.md).

### Dominio

- **Proyecto:** carpeta con `proyecto.json`. Contiene un vídeo suelto o un curso.
- **Pieza:** carpeta con `guion.md`. Produce un vídeo.
- **Guion:** texto de la pieza, dividido en bloques. Dirige el montaje.
- **Bloque:** parte del guion con un ID, como `B1`, su voz y la descripción de lo que se ve.
- **Voz:** lo que dice el presentador en un bloque.
- **Visual:** animación de un bloque. Une una plantilla con sus datos en `visuales.json`.
- **Frase de entrada** (`cue`): frase literal de la voz que activa un elemento del visual.
- **Plantilla** (`template`): diseño reutilizable de un visual.
- **Plano** (`layout`): posición del presentador. `completo` ocupa la pantalla y `recuadro` lo reduce abajo a la derecha.
- **Toma:** vídeo ya cortado y su SRT, en `toma/`.
- **Tema:** colores, tipografías y logo. El del proyecto está en `tema.json`.
- **Montaje:** composición de HyperFrames que se genera en `.astrobroadcast/`.

## Programación

### Tecnología

- **Ejecución, pruebas y paquetes:** solo Bun, porque una herramienta ejecuta TypeScript sin compilar (ADR 2). No añadas Node, npm ni otro ejecutor.
- **Generación de vídeo:** HyperFrames, porque pasa de HTML a vídeo, es libre y está pensado para agentes. Fija su versión exacta, porque cambia con frecuencia (ADR 3).
- **Animación:** GSAP, porque HyperFrames usa su línea de tiempo.
- **Codificación:** FFmpeg del sistema, porque HyperFrames lo necesita.
- **Interfaz de escritorio, si hace falta:** Tauri 2, como en Astro-beat.
- **Órdenes:** `bun start -- <orden>` ejecuta el programa desde el código y `bun run verify` comprueba los tipos y las pruebas.

### Arquitectura

```mermaid
flowchart LR
  G[guion.md] --> S[script.ts] --> T[timing.ts]
  R[toma/*.srt] --> T
  T --> C[compose.ts]
  V[visuales.json] --> P[templates.ts] --> C
  M[tema.json] --> H[theme.ts] --> C
  C --> O[.astrobroadcast/] --> F[HyperFrames] --> MP4[videos/*.mp4]
```

- **Programa y proyectos:** están separados, porque el contenido de un cliente queda fuera de este repositorio (ADR 1). El [formato de proyecto](docs/programming/FORMATO.md) es un contrato: un cambio puede romper cursos ya entregados.
- **[cli.ts](src/cli.ts):** interpreta las órdenes y llama a HyperFrames con el propio Bun, sin telemetría y con `HYPERFRAMES_NO_WARM_CHECK`, porque en Windows se perdía el informe (ADR 3). Al actualizar HyperFrames, repite `comprobar` varias veces y confirma que siempre muestra el informe.
- **[project.ts](src/project.ts):** crea, busca y lee los proyectos. Es el único módulo que escribe archivos.
- **[script.ts](src/script.ts):** separa el guion en bloques y busca las frases de entrada.
- **[timing.ts](src/timing.ts):** da un tiempo a cada palabra. Busca la subsecuencia común más larga entre el guion y el SRT e interpola el resto, porque al grabar se cambian palabras (ADR 4).
- **[templates.ts](src/templates.ts):** contiene las plantillas. Cada una es una función de `TEMPLATES` que devuelve CSS, HTML y animación, según el [diseño](docs/product/DESIGN.md#formas-y-composición).
- **[theme.ts](src/theme.ts):** une el [tema por defecto](theme/default.json) con el del proyecto. No hereda el logo ni la tipografía de títulos, porque la marca de Alberto no debe aparecer en el vídeo de un cliente (ADR 5).
- **[compose.ts](src/compose.ts):** coloca la toma, los visuales y los subtítulos. Un bloque muestra varios visuales, uno cada vez, porque así el texto conserva su tamaño (ADR 6).
- **Demos de pantalla (ADR 7):** aprobadas y sin implementar. Su diseño está en la [S0003](docs/programming/specs/S0003.demos.spec.md).
- **Nombre anterior (ADR 8):** el programa se llamaba AstroBoard. La orden `astroboard` y los proyectos con su clave siguen funcionando, porque el formato es un contrato.

### Requisitos

- `B1` El sistema DEBERÁ mantener sin cambios el guion, los visuales, el tema y la toma al generar un vídeo. **Comprobación:** prueba `B1`.
- `B2` El sistema DEBERÁ producir la misma composición a partir de los mismos archivos y la misma versión. **Comprobación:** prueba `B2`.
- `B3` El sistema DEBERÁ funcionar solo con Bun, FFmpeg y un navegador, sin Node. **Comprobación:** ejecutar con un PATH sin Node.
- `B4` El sistema DEBERÁ aceptar los mismos proyectos en Windows y en Linux. **Comprobación:** prueba `B4` en los dos sistemas.
- `B5` Con un SRT correcto, el sistema DEBERÁ situar cada animación a menos de 0,3 segundos del inicio de su frase. **Comprobación:** medir con una toma real.

## Proceso

### Ciclo de cambio

- **Acordar** el cambio antes del código.
  - Si cambia el comportamiento o el formato de proyecto, cambia primero su [Feature](docs/product/features/). Si un Escenario contradice la petición, díselo a Alberto.
  - Escribe una Spec en `docs/programming/specs/` solo si el cambio no cabe en la conversación o si Alberto debe aprobarlo antes del código. El siguiente ID es `S0004`.
  - No programes una Spec en `draft`. Solo Alberto cambia su estado a `approved`.
  - No reutilices los ID. Consulta también los documentos históricos.
- **Desarrollar** en una rama `tipo/descripción` a partir de `main`. Escribe en inglés los identificadores del código.
- **Verificar** cada punto de [Verificación](#verificación).
- **Entregar** tras la aprobación de Alberto, con Conventional Commits que den el motivo y la evidencia.
  - Archiva la Spec. La Feature sigue vigente.
  - Para publicar, cambia la versión en `package.json`, pasa los cambios de "Sin publicar" a esa versión en CHANGELOG y crea el tag, por ejemplo `v0.1.0`. Comprueba que `astrobroadcast --version` responde con ella desde otra carpeta.

### Verificación

- **Código:** pasa `bun run verify`. SC0012 genera un vídeo real, así que necesita FFmpeg y tarda unos segundos.
- **Comportamiento:** cada Escenario que cambia está comprobado. El nombre de su prueba empieza por el ID, y la evidencia lo nombra.
- **Montaje:** si cambia, `astrobroadcast comprobar` pasa en un proyecto y has mirado varios fotogramas. Un resultado sin errores no garantiza que se lea bien.
- **Documentos:** coinciden con el código, sus enlaces funcionan y los ID son únicos.
- **Calidad:** lee el cambio como un revisor que no lo ha escrito. Busca errores, riesgos y deuda, como código duplicado o complejo, o un nombre que no esté en [Dominio](#dominio).
- **Hallazgos:** corrige lo que encuentres. Si ahora no puedes, escríbelo en [FINDINGS](FINDINGS.md) como fallo, riesgo o deuda.
- **Informe:** qué ha cambiado, la evidencia, lo que no has comprobado y lo que Alberto debe decidir.

### Seguimiento

- **[ROADMAP](ROADMAP.md):** qué queremos. Solo Alberto aprueba un cambio en los objetivos.
- **[STATUS](STATUS.md):** quién hace qué ahora. Léelo al empezar. Actualízalo al terminar un paso, si no puedes continuar y cuando una persona deba decidir.
- **Elementos de STATUS:** una línea cada uno, `` `@nombre`: tarea ``, y un máximo de 10 por sección. Cambia solo los tuyos. Para delegar una tarea, añádela a NEXT.
- **[FINDINGS](FINDINGS.md):** fallos, riesgos y deuda que esperan su corrección. Léelo al empezar. Antes de cada versión, revisa el proyecto completo y elige qué corregir. Borra un hallazgo cuando su corrección pase la verificación.
- **[CHANGELOG](CHANGELOG.md):** qué ha cambiado para quien usa AstroBroadcast. Cuando se cumpla un objetivo, muévelo aquí desde ROADMAP, en el mismo commit.
