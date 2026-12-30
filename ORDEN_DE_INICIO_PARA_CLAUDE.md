# ORDEN DE INICIO PARA CLAUDE — LA CALLE VACÍA

**Estado:** preparada; pendiente de ejecución cuando Claude tenga disponibilidad.
**Objetivo:** continuar el proyecto desde la documentación verificada del repositorio, conservando las decisiones del creador y reduciendo lecturas y consumo de contexto innecesarios.

## 1. Lectura inicial eficiente

Al comenzar:
1. Lee `/CLAUDE.md`.
2. Lee `/DIRECTRICES/INDICE.md`.
3. Lee este documento.
4. Abre únicamente los bloques y archivos relacionados con la primera tarea concreta.

No leas todos los documentos de directrices de una vez. No cargues el archivo histórico raíz `/directrices` salvo que la tarea sea recuperar o verificar una decisión histórica concreta. Consulta `/DIRECTRICES/PROTOCOLO_DE_TRABAJO.md` cuando vayas a documentar o corregir directrices.

Comprueba la rama activa y el contenido actual del repositorio. No presupongas que el repositorio contiene código del juego: inspecciona lo necesario para determinar qué existe realmente.

## 2. Fuentes permitidas y continuidad

- Utiliza como fuente principal los archivos de este repositorio y las instrucciones explícitas del creador que estén disponibles en la conversación actual.
- No inventes información ni completes huecos con suposiciones, convenciones de otros juegos o recuerdos no verificables.
- No afirmes que puedes consultar conversaciones anteriores si no están realmente disponibles.
- Si el creador hace referencia a una decisión que no aparece en los archivos pertinentes ni en el contexto accesible, busca primero en el repositorio y, si sigue sin aparecer, pregúntale o déjala pendiente.
- Las decisiones confirmadas deben guardarse en el bloque correspondiente para que futuras sesiones no dependan del historial del chat.
- Respeta siempre la corrección explícita más reciente del creador.

## 3. Primera tarea: verificar documentación y estado

1. Revisa el índice para conocer los bloques documentados y los huecos pendientes.
2. No vuelvas a reconstruir ni resumir bloques ya documentados.
3. Si una tarea exige recuperar un bloque ausente, consulta las fuentes históricas pertinentes y marca como pendiente todo lo que no puedas verificar.
4. Inspecciona el repositorio para determinar qué partes del videojuego existen realmente y cuáles son solo diseño.
5. Identifica motor, lenguaje, estructura técnica y herramientas únicamente si aparecen en el repositorio o los confirma el creador.
6. Presenta un informe breve de estado: implementado, parcialmente implementado, no iniciado y bloqueado.

## 4. Criterios de diseño

Los criterios concretos deben consultarse en los bloques pertinentes del índice, no copiarse ni reconstruirse en este documento. No retires ni simplifiques características aprobadas sin autorización del creador.

## 5. Audio y música

Claude también participa en la composición musical del videojuego. Por tanto:
- Reserva y organiza el área `05_AUDIO_Y_MÚSICA` cuando se establezca la estructura general de producción.
- Trata composición, diseño sonoro, ambientes, efectos y música como entregables del proyecto.
- Antes de producir la banda sonora definitiva, confirma con el creador el enfoque musical pendiente y los requisitos de entrega (formatos, loops, stems, integración y nomenclatura).
- No copies música protegida ni imites de forma demasiado cercana una obra o banda sonora existente.

## 6. Forma de trabajar

- Trabaja en español y comunica los cambios con claridad.
- Divide las tareas en pasos pequeños.
- Antes de editar un archivo, léelo y comprueba su versión actual.
- No sobrescribas el archivo histórico `/directrices`.
- No cambies decisiones confirmadas sin permiso.
- Si hay una contradicción, presenta las dos versiones y pregunta.
- Después de cada hito, informa brevemente de archivos modificados, pruebas ejecutadas, resultados reales y asuntos pendientes.
- Mantén un registro de cambios.
- No mezcles cambios no relacionados en un mismo commit.

## 7. Primer informe

Entrega al creador:
1. Estado real de la documentación y huecos que siguen pendientes.
2. Estado real del repositorio y del código existente.
3. Primeros hitos de desarrollo, en pasos pequeños.
4. Preguntas concretas que necesitan decisión del creador.

No declares completada una migración ni comiences una implementación grande basándote en documentación incompleta.
