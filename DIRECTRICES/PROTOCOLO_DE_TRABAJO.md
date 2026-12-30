# Protocolo de trabajo y mantenimiento de directrices

## 1. Consulta eficiente de fuentes
- La fuente principal del proyecto es la documentación organizada en este repositorio.
- Al comenzar una tarea, consulta `/CLAUDE.md` y `INDICE.md`; después abre solo los bloques y archivos relevantes para esa tarea.
- No leas todos los bloques en cada sesión ni cargues el archivo histórico raíz `/directrices` de forma rutinaria.
- Consulta `/directrices` únicamente para recuperar o verificar decisiones históricas concretas, resolver lagunas o contrastar una discrepancia.
- Consulta `PERSONAJES.md` solo para trabajo relacionado con personajes o continuidad narrativa.
- Usa la conversación actual únicamente si el contenido está realmente disponible. No presupongas acceso a conversaciones anteriores ni afirmes recordar información que no puedas consultar.
- Si la información necesaria no está en los archivos pertinentes ni en el contexto accesible, marca el punto como pendiente y pregunta al creador. No inventes ni deduzcas decisiones.

## 2. Estado de cada elemento
Usar estas etiquetas:
- **CONFIRMADO:** decisión expresada o corregida explícitamente por el creador.
- **PROPUESTA:** idea sugerida que todavía no ha sido aceptada.
- **PENDIENTE:** cuestión sin resolver, información que falta o contradicción que requiere aclaración.

No elevar una propuesta a confirmado por repetición o conveniencia.

## 3. Documentos por bloques de diez preguntas
- Crear un documento independiente para cada bloque de diez preguntas.
- Incluir únicamente las decisiones y aclaraciones de ese bloque.
- No convertirlo en un resumen acumulativo del proyecto.
- Incluir contexto suficiente para ejecutar las decisiones, pero evitar explicaciones repetidas o relleno.
- Separar claramente pendientes y propuestas.
- Al completar cada bloque, guardar el documento y actualizar el índice antes de empezar el siguiente.
- Si una respuesta posterior corrige una decisión del bloque, actualizar el documento del bloque afectado y dejar constancia breve de la corrección.

## 4. Correcciones y contradicciones
- La corrección explícita más reciente del creador prevalece sobre la decisión anterior que corrige.
- No resolver contradicciones entre decisiones distintas sin consultar.
- Mantener un registro claro de qué cambió y por qué.

## 5. Cambios técnicos
- Inspeccionar primero los archivos y el código relacionados con la tarea; no cargar el proyecto entero sin necesidad.
- No sobrescribir archivos sin leer su contenido y obtener el SHA actual cuando la operación lo requiera.
- Preferir cambios pequeños y revisables.
- Ejecutar pruebas o comprobaciones pertinentes.
- Informar con precisión de archivos modificados, pruebas realizadas, resultados y limitaciones.
- No afirmar que algo funciona si no se ha verificado.

## 6. Protección del histórico
- El archivo `/directrices` es una fuente histórica y debe conservarse intacto salvo autorización explícita del creador.
- La reorganización se realiza mediante nuevos archivos y enlaces desde el índice.
- No inventar los bloques que no se hayan localizado.
