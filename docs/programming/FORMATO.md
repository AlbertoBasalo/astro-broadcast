# AstroBroadcast — Formato de proyecto

> Qué archivos tiene un proyecto y cómo se calculan sus tiempos. Es un contrato con los cursos ya entregados. Volver a la [arquitectura](../../AGENTS.md#arquitectura).

## Archivos

```text
curso-sdd/
├── proyecto.json      nombre (name) y versión de AstroBroadcast (astrobroadcast)
├── tema.json          opcional, marca del cliente
├── 1.1-intro/         una pieza
│   ├── guion.md
│   ├── visuales.json
│   └── toma/          un .mp4 o .mov y su .srt, fuera de Git
├── .astrobroadcast/   montaje generado, fuera de Git
└── videos/            resultado, fuera de Git
```

Un vídeo suelto guarda `guion.md`, `visuales.json` y `toma/` en la raíz. No hay plantillas propias de un proyecto ni conversión automática entre versiones.
Un proyecto creado como AstroBoard usa la clave `astroboard` y la carpeta `.astroboard/`. Sigue funcionando sin cambios, porque su `.gitignore` solo ignora esa carpeta. Para pasarlo al nombre nuevo, cambia a la vez la clave y la carpeta en `.gitignore`.

- **`guion.md`** — Cada bloque empieza con `## B1. Título`. Su voz está entre `**Voz:**` y `**Visual:**`. El resto es libre.
- **`visuales.json`** — La clave es el ID del bloque. Un bloque sin entrada muestra solo la toma.
  - El valor es un visual o una lista. De una lista se ve uno cada vez. Desde el segundo, cada visual lleva su `cue` y sustituye al anterior.
  - `layout` admite `completo`, que es el valor por defecto, y `recuadro`.
  - `template` admite `titulo`, `codigo`, `flujo`, `comparacion`, `rotulo`, `cierre`, `ciclo`, `lista`, `arbol`, `contador`, `chat`, `idea`, `diagrama` y `cambio`.
  - `data` contiene los datos de la plantilla. Cada `cue` es una frase de entrada.
  - `rotulo` usa `name`, `detail` y `cue`. `cierre` usa `text` y `cue`. Las dos son para el plano `completo` y admiten `lines`, como `titulo`.
  - `ciclo` usa `steps` y `again`, la frase que vuelve al primer paso. `lista` y `arbol` usan `items`. En `arbol`, un nombre que termina en `/` es una carpeta, `depth` indica su nivel y `strong` lo resalta. Las tres son para el plano `completo`.
  - `contador` usa `text`, `from`, `to`, `cue` y, si hay un límite, `limit` y `limitText`. `chat` usa `message`, `questions` y `scroll`, la frase que lo desplaza. Las dos son para el plano `completo`.
  - `idea` usa `text`, `cue` y, si quieres, `source` y `highlight`. `cambio` usa `file`, `before`, `after`, `cue` y `highlight`, con 10 líneas como máximo. Son para el plano `recuadro`.
  - `diagrama` usa `items`, con `id`, `text`, `note`, `strong`, `col` (de 1 a 3) y `row` (de 1 a 4), y `arrows`, con `from`, `to`, `text` y `cue`. Es para el plano `recuadro`.
- **`tema.json`** — Cambia solo lo que define. Las rutas parten de su carpeta.
  - `bg`, `surface`, `line`, `text`, `muted`, `accent`, `ok` y `warning` son colores `#rrggbb`.
  - `font`, `mono` y `title` son las tipografías del texto, del código y de los títulos.
  - `fontFiles` lista los archivos con `family`, `file`, `weight` y `range`. `range` es opcional y equivale a `unicode-range` en CSS. Una familia que se redefine sustituye a la del tema por defecto.
  - `logo` es un archivo `.svg` o `.png`. Si hay `tema.json` y no lo define, no aparece ninguno. Un proyecto propio también debe indicarlo.
  - Si define `font` sin `title`, los títulos usan `font`.

## Sincronización

1. Reparte la duración de cada subtítulo del SRT entre sus palabras, según su longitud.
2. Alinea el guion y la transcripción sin tener en cuenta tildes, mayúsculas ni signos.
3. Interpola los tiempos de las palabras que no coinciden.

Un bloque empieza 0,35 segundos antes de su primera palabra.
Sin SRT, los tiempos se estiman a unas 145 palabras por minuto, con pausas según la puntuación.
