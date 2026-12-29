# Protocolo de trabajo y mantenimiento de directrices

## 1. Antes de trabajar
- Leer `/CLAUDE.md`, este protocolo, `INDICE.md` y el archivo histórico `/directrices`.
- Comprobar la rama y el estado actual de los archivos que se vayan a modificar.
- Identificar las decisiones confirmadas que afectan a la tarea.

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
- Incluir contexto suficiente para que el equipo pueda ejecutar las decisiones.
- Separar claramente pendientes y propuestas.
- Si una respuesta posterior corrige una decisión del bloque, actualizar el documento del bloque afectado y dejar constancia de la corrección.

## 4. Correcciones y contradicciones
- La corrección explícita más reciente del creador prevalece sobre la decisión anterior que corrige.
- No resolver contradicciones entre decisiones distintas sin consultar.
- Mantener un registro claro de qué cambió y por qué.

## 5. Cambios técnicos
- Inspeccionar primero los archivos y el código relacionados.
- No sobrescribir archivos sin leer su contenido y obtener el SHA actual cuando la operación lo requiera.
- Preferir cambios pequeños y revisables.
- Ejecutar pruebas o comprobaciones pertinentes.
- Informar con precisión de archivos modificados, pruebas realizadas, resultados y limitaciones.
- No afirmar que algo funciona si no se ha verificado.

## 6. Protección del histórico
- El archivo `/directrices` es una fuente histórica y debe conservarse intacto salvo autorización explícita del creador.
- La reorganización se realiza mediante nuevos archivos y enlaces desde el índice.
- No inventar los bloques que no se hayan localizado.
