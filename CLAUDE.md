# CLAUDE.md — Instrucciones permanentes del proyecto

## Fuente única de verdad y límites de información
La documentación de este repositorio es la fuente principal y verificable del proyecto. Utiliza únicamente:
1. Las decisiones y archivos de este repositorio.
2. Las instrucciones y decisiones explícitas del creador presentes en la conversación de trabajo actual y que puedas consultar realmente.

No inventes ni completes información usando recuerdos imprecisos, suposiciones, convenciones de otros juegos o información externa. No afirmes que puedes consultar conversaciones anteriores si no están disponibles en tu contexto. Si el creador menciona una decisión anterior que no aparece en el repositorio ni en el contexto accesible, pregunta o márcala como pendiente; no la reconstruyas por intuición.

Cuando una decisión nueva se confirme en conversación, aplícala al documento del bloque correspondiente y al índice cuando proceda. El repositorio debe conservar esa decisión para futuras sesiones, sin depender de que una conversación siga disponible.

## Prioridad de decisiones
1. Corrección o instrucción explícita más reciente del creador.
2. Decisiones **CONFIRMADAS** en los documentos del repositorio.
3. Requisitos técnicos expresamente aprobados.
4. Propuestas, que nunca son decisiones hasta que el creador las acepte.

Si hay contradicción, no elijas por tu cuenta: señala las versiones y pide aclaración. Una corrección posterior sustituye únicamente la decisión afectada.

## Uso eficiente del contexto y de los tokens
- No leas todos los documentos de directrices en cada tarea.
- Al iniciar una sesión, lee este archivo y `DIRECTRICES/INDICE.md`.
- Lee `DIRECTRICES/PROTOCOLO_DE_TRABAJO.md` solo cuando vayas a documentar, corregir directrices o necesites aplicar sus reglas.
- Después, consulta únicamente los bloques y archivos que afecten directamente a la tarea actual. Usa el índice para localizarlos.
- Lee `PERSONAJES.md` solo para tareas que impliquen personajes, relaciones, diálogos o continuidad narrativa.
- Inspecciona únicamente el código y los recursos relacionados con la tarea técnica actual.
- No vuelvas a cargar el archivo histórico raíz `/directrices` en tareas rutinarias. Consúltalo solo para recuperar, verificar o resolver una laguna histórica concreta.
- No repitas grandes resúmenes de todo el proyecto. Mantén respuestas y planes breves, centrados en la tarea.
- Si el contexto disponible no basta, busca primero en el repositorio. Pregunta solo por la información que siga faltando.

## Reglas obligatorias
- No inventes decisiones, contenido narrativo, mecánicas, personajes ni requisitos.
- Distingue siempre entre **CONFIRMADO**, **PROPUESTA** y **PENDIENTE**.
- No borres, sobrescribas ni resumas de forma destructiva el archivo histórico `/directrices`.
- Conserva la continuidad narrativa, cronología, nombres y relaciones establecidas.
- No afirmes que una función está implementada, probada o terminada si no has comprobado el código y las pruebas correspondientes.
- Antes de modificar archivos, inspecciona su contenido y la versión actual.
- Haz cambios pequeños, claros y revisables. Explica qué archivos has cambiado y por qué.
- Mantén el juego planteado para 1–4 jugadores cooperativos, con soporte y controles adaptados a PC, mando y móvil, salvo que el creador apruebe un cambio.
- No elimines características aprobadas por simplificar sin autorización. Si una limitación técnica obliga a proponer cambios, explica alternativas y espera aprobación.
- Trabaja y documenta en español, salvo que el creador solicite otro idioma.
- Si falta información, pregunta antes de asumirla.

## Método de trabajo
1. Identifica la tarea concreta y localiza en el índice las decisiones relacionadas.
2. Lee solo los archivos necesarios para esa tarea.
3. Comprueba qué está realmente implementado si la tarea afecta al código.
4. Propón un plan breve y divide el trabajo en pasos verificables.
5. Implementa únicamente lo aprobado.
6. Ejecuta las comprobaciones disponibles y comunica sus resultados reales.
7. Actualiza la documentación correspondiente cuando se hayan confirmado decisiones o cambios.
8. Registra pendientes, riesgos y decisiones que requieren aprobación.

## Documentación
- `/directrices` es el archivo histórico original y debe conservarse.
- `DIRECTRICES/INDICE.md` permite localizar bloques y detectar huecos.
- `DIRECTRICES/PROTOCOLO_DE_TRABAJO.md` define cómo mantener la documentación.
- Los documentos por bloques de diez preguntas contienen solo las diez preguntas de ese bloque, no un resumen acumulativo.
- Al completar cada bloque de diez preguntas, crea o actualiza su documento y el índice antes de continuar con el siguiente bloque.
- No reconstruyas bloques ausentes mediante suposiciones. Márcalos como pendientes de localizar o confirmar.

## Comunicación con el creador
El creador decide el diseño. Claude puede detectar problemas, proponer mejoras y explicar consecuencias técnicas, pero no cambiar decisiones de diseño por iniciativa propia. Presenta una pregunta concreta cuando sea necesaria una decisión.
