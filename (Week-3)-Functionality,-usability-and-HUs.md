## Historias de usuario

### HU01 — Crear cuenta
Como usuario nuevo, quiero registrarme en la plataforma, para poder utilizar las funcionalidades personalizadas del sistema.

Criterios de aceptación
- El usuario puede introducir sus datos requeridos.
- El sistema valida la información.
- El sistema crea la cuenta correctamente.
- El usuario puede iniciar sesión posteriormente.


### HU02 — Iniciar sesión
Como usuario registrado,
quiero iniciar sesión,
para acceder a mis consultas y funcionalidades personalizadas.

Criterios de aceptación
El usuario puede introducir sus credenciales.
El sistema valida las credenciales.
El usuario accede al dashboard.
Las credenciales incorrectas generan un mensaje comprensible.


### HU03 — Buscar una empresa
Como usuario,
quiero buscar una empresa por nombre o ticker,
para consultar su información financiera.

Criterios de aceptación
El usuario puede escribir el nombre o ticker.
El sistema muestra coincidencias.
El usuario puede seleccionar una empresa.
El sistema muestra su perfil financiero.


### HU04 — Consultar información financiera
Como usuario,
quiero visualizar información financiera de una empresa,
para comprender su comportamiento histórico.

Criterios de aceptación
Se muestran datos financieros disponibles.
Se muestran gráficos históricos.
La información corresponde a la empresa seleccionada.
Los datos están acompañados por sus unidades y períodos correspondientes.


### HU05 — Realizar una pregunta en lenguaje natural
Como usuario,
quiero realizar preguntas sobre una empresa utilizando lenguaje natural,
para obtener información sin tener que buscar manualmente entre múltiples indicadores.

Ejemplo
"¿Cómo se ha comportado Apple durante los últimos seis meses?"

### HU06 — Obtener una explicación mediante IA
Como usuario,
quiero recibir una explicación sencilla de la información financiera,
para comprender mejor los datos presentados.

### HU07 — Consultar una predicción
Como usuario,
quiero consultar la predicción del modelo para una empresa,
para conocer la estimación generada por el sistema sobre su comportamiento futuro.

### HU08 — Consultar el ranking
Como usuario,
quiero visualizar un ranking de empresas según las predicciones del modelo,
para identificar cuáles presentan las predicciones más favorables.

### HU09 — Comprender una predicción
Como usuario,
quiero conocer los principales factores utilizados para contextualizar una predicción,
para entender mejor el resultado del modelo.

### HU10 — Consultar historial
Como usuario registrado,
quiero consultar mis preguntas anteriores,
para recuperar análisis realizados previamente.

### HU11 — Visualizar información gráficamente
Como usuario,
quiero visualizar los datos mediante gráficos,
para identificar tendencias y patrones de manera más sencilla que utilizando únicamente tablas.

HU12 — Recibir advertencias sobre las predicciones
Como usuario,
quiero conocer las limitaciones de las predicciones,
para no interpretar los resultados del modelo como una garantía de rendimiento financiero.

## Requisitos de usabilidad

### RU01 — Interfaz intuitiva
La interfaz deberá permitir que un usuario pueda realizar una consulta financiera sin necesidad de conocimientos técnicos.

### RU02 — Navegación sencilla
Las principales funcionalidades deberán estar disponibles desde el dashboard o mediante una navegación clara.

### RU03 — Lenguaje comprensible
La plataforma deberá evitar terminología excesivamente técnica cuando no sea necesaria.

Cuando se utilicen conceptos financieros o cuantitativos, deberán poder explicarse mediante información contextual o el asistente de IA.

### RU04 — Tiempo de respuesta
Las consultas comunes deberán producir una respuesta en un tiempo razonable, evitando que el usuario tenga que esperar innecesariamente.

### RU05 — Retroalimentación del sistema
Cuando una consulta esté siendo procesada, el sistema deberá indicar que está trabajando en ella.

### RU06 — Manejo de errores
Los errores deberán presentarse mediante mensajes comprensibles.

Por ejemplo, en lugar de:

API_ERROR_502

se deberá mostrar:

"No fue posible obtener la información de esta empresa en este momento. Intenta nuevamente más tarde."

### RU07 — Consistencia visual
Botones, colores, gráficos, tablas y elementos de navegación deberán mantener un diseño consistente en toda la aplicación.

### RU08 — Responsive design
La plataforma deberá adaptarse a diferentes tamaños de pantalla, especialmente computadores portátiles, tablets y dispositivos móviles.

### RU09 — Visualización clara
Los gráficos deberán utilizar escalas, etiquetas, unidades y períodos claramente identificables.

### RU10 — Transparencia de las predicciones
El sistema deberá indicar claramente cuándo una información corresponde a:

Datos históricos.
Indicadores calculados.
Predicciones del modelo.
Interpretaciones generadas mediante IA.

### RU11 — Prevención de errores
La interfaz deberá prevenir consultas inválidas cuando sea posible, por ejemplo, evitando que el usuario solicite información sobre una empresa que no pertenece al universo disponible.

### RU12 — Accesibilidad
Los elementos visuales deberán mantener suficiente contraste y los textos deberán ser legibles. Las acciones principales deberán poder identificarse claramente sin depender exclusivamente del color.


