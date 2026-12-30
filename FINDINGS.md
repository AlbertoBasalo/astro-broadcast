# AstroBroadcast — Hallazgos

> Qué falla o puede mejorar en AstroBroadcast. Borra cada hallazgo cuando su corrección pase la verificación.

## Riesgo

> [!WARNING]
> Ahora funciona, pero puede fallar.

### Un visual puede dejar la pantalla vacía unos segundos

- **Encontrado por:** producción de las primeras lecciones de un curso, al revisar los fotogramas.
- **Efecto:** si la primera frase de entrada llega tarde, el visual empieza vacío. `comprobar` no avisa. En el plano `recuadro` se nota más, porque queda libre casi toda la pantalla.

## Deuda

> [!NOTE]
> Funciona, pero cada cambio cuesta más.

- El programa mantiene dos claves de proyecto, dos carpetas de montaje y dos órdenes por el nombre AstroBoard (ADR 8). Se retira cuando no queden proyectos anteriores. **Encontrado por:** el cambio de nombre.
