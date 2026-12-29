# ORDEN DE INICIO PARA CLAUDE — LA CALLE VACÍA

**Estado:** preparada; pendiente de ejecución cuando Claude tenga disponibilidad.
**Objetivo:** recuperar y ordenar el diseño existente, convertirlo en una base de trabajo fiable y comenzar el desarrollo sin perder decisiones.

## 1. Lectura obligatoria al regresar

Antes de hacer cualquier cambio, lee en este orden:

1. `/CLAUDE.md`
2. `/DIRECTRICES/INDICE.md`
3. `/DIRECTRICES/PROTOCOLO_DE_TRABAJO.md`
4. El archivo histórico `/directrices`
5. Este documento.

Comprueba la rama activa y el contenido actual del repositorio. No presupongas que el repositorio contiene código del juego: inspecciona qué existe realmente.

## 2. Primera tarea: recuperar y ordenar todas las directrices

El creador ha ido compartiendo directrices de diseño en conversaciones anteriores de Claude. Cuando esa conversación vuelva a estar disponible:

- Recupera las directrices originales de esa conversación y compáralas con el archivo histórico `/directrices`.
- No dependas exclusivamente del historial de conversación: utiliza también los archivos de este repositorio.
- Conserva las versiones originales como referencia. No borres ni sobrescribas el histórico.
- Crea documentos Markdown independientes por bloques de diez preguntas: `001-010.md`, `011-020.md`, `021-030.md` y así sucesivamente.
- Cada documento debe contener solo su bloque de diez preguntas, no un resumen acumulativo.
- Respeta correcciones posteriores del creador. Por ejemplo, la decisión final de la pregunta 130 es la opción 4.
- Si no encuentras una decisión o no puedes verificarla, márcala como **PENDIENTE DE VERIFICACIÓN**. No rellenes huecos inventando contenido.
- Actualiza `DIRECTRICES/INDICE.md` con enlaces a los documentos que hayas verificado.
- Mantén separados **CONFIRMADO**, **PROPUESTA** y **PENDIENTE**.

El índice histórico actual señala bloques localizados y algunos pendientes de verificación. Comprueba el contenido real antes de modificar esa lista. No declares ausente un bloque solo porque no tenga un encabezado evidente.

## 3. Segunda tarea: crear una base de proyecto ejecutable

Una vez ordenadas las directrices:

1. Inspecciona todos los archivos y determina qué partes del videojuego existen realmente y cuáles son solo diseño.
2. Identifica motor, lenguaje, estructura técnica y herramientas únicamente si aparecen en el repositorio o los confirma el creador.
3. Prepara un informe de estado: implementado, parcialmente implementado, no iniciado y bloqueado.
4. Detecta contradicciones, dependencias técnicas y decisiones que falten.
5. Presenta un plan de desarrollo por hitos pequeños y comprobables, priorizando una primera versión jugable.
6. No empieces una implementación grande ni elijas tecnologías importantes sin aprobación del creador cuando la decisión no esté ya confirmada.

No afirmes que una mecánica está terminada hasta que exista implementación comprobable y pruebas pertinentes.

## 4. Criterios de diseño que deben mantenerse

- Videojuego de supervivencia zombi en 3D.
- Cooperativo previsto para 1 a 4 jugadores, además de experiencia en solitario.
- Compatibilidad de diseño con PC, mando y móvil; adaptar interfaz y controles a cada dispositivo.
- Historia seria, cruda y realista, con momentos naturales de humor.
- Exploración ambiental y edificios interiores explorables como prioridad.
- Mundo abierto vivo, con actividades, grupos humanos, asentamientos y consecuencias.
- Sistemas de inventario, saqueo, combate, vehículos, clima, economía y reconstrucción según las directrices confirmadas.
- No simplificar ni retirar características aprobadas sin consultar al creador.
- Mantener la continuidad de Diego, Mel, Irene, Frank, Nathan y el resto de personajes; comprobar siempre la cronología antes de escribir escenas nuevas.

## 5. Audio y música

Claude también participa en la composición musical del videojuego. Por tanto:

- Reserva y organiza el área `05_AUDIO_Y_MÚSICA` cuando se establezca la estructura general de producción.
- Trata composición, diseño sonoro, ambientes, efectos y música como entregables del proyecto, no como elementos improvisados al final.
- Antes de producir la banda sonora definitiva, confirma con el creador el enfoque musical pendiente y los requisitos de entrega (formatos, loops, stems, integración y nomenclatura).
- No copies música protegida ni imites de forma demasiado cercana una obra o banda sonora existente.

## 6. Forma de trabajar

- Trabaja en español y comunica los cambios con claridad.
- Divide las tareas en pasos pequeños.
- Antes de editar un archivo, léelo y comprueba su versión actual.
- No sobrescribas el archivo histórico `/directrices`.
- No cambies decisiones confirmadas sin permiso.
- Si hay una contradicción, presenta las dos versiones y pregunta.
- Después de cada hito, informa de archivos modificados, pruebas ejecutadas, resultados reales y asuntos pendientes.
- Mantén un registro de cambios.
- No hagas commits que mezclen cambios no relacionados.

## 7. Primer informe que debe entregar Claude

Al completar la primera revisión, entrega al creador:

1. Lista de directrices recuperadas y organizadas.
2. Bloques que siguen pendientes de localizar o verificar.
3. Correcciones detectadas y cómo se han aplicado.
4. Estado real del repositorio y de cualquier código existente.
5. Propuesta de primeros hitos de desarrollo.
6. Preguntas concretas que necesitan decisión del creador.

**No declares completada la migración ni comiences a implementar sistemas basándote en documentación incompleta.**

---

Esta orden prepara el reinicio del trabajo. No significa que Claude vaya a ejecutarla automáticamente: deberá abrir este repositorio y recibir la instrucción de comenzar por esta orden cuando vuelva a estar disponible.
