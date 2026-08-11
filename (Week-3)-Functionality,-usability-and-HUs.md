# Requisitos del sistema

## 1. Historias de usuario

### HU01 — Repetir consultas

**Como** usuario,  
**quiero** realizar nuevas consultas después de recibir una respuesta,  
**para** continuar explorando información financiera.

---

### HU02 — Buscar una empresa

**Como** usuario,  
**quiero** buscar una empresa por nombre o símbolo bursátil,  
**para** consultar su información financiera.

#### Criterios de aceptación

- El usuario puede escribir el nombre o símbolo bursátil de una empresa.
- El sistema muestra las coincidencias encontradas.
- El usuario puede seleccionar una empresa de los resultados.
- El sistema muestra el perfil financiero de la empresa seleccionada.

---

### HU03 — Consultar información financiera

**Como** usuario,  
**quiero** visualizar información financiera de una empresa,  
**para** comprender su comportamiento histórico.

#### Criterios de aceptación

- Se muestran los datos financieros disponibles.
- Se muestran gráficos históricos cuando existan datos suficientes.
- La información corresponde a la empresa seleccionada.
- Los datos están acompañados por sus respectivas unidades y períodos.

---

### HU04 — Realizar una pregunta en lenguaje natural

**Como** usuario,  
**quiero** realizar preguntas sobre una empresa utilizando lenguaje natural,  
**para** obtener información sin tener que buscar manualmente entre múltiples indicadores.

#### Ejemplo

> ¿Cómo se ha comportado Apple durante los últimos seis meses?

---

### HU05 — Obtener una explicación mediante IA

**Como** usuario,  
**quiero** recibir una explicación sencilla de la información financiera,  
**para** comprender mejor los datos presentados.

---

### HU06 — Consultar una predicción

**Como** usuario,  
**quiero** consultar la predicción del modelo para una empresa,  
**para** conocer la estimación generada por el sistema sobre su comportamiento futuro.

---

### HU07 — Consultar el ranking

**Como** usuario,  
**quiero** visualizar un ranking de empresas según las predicciones del modelo,  
**para** identificar cuáles presentan las predicciones más favorables.

---

### HU08 — Comprender una predicción

**Como** usuario,  
**quiero** conocer los principales factores utilizados para contextualizar una predicción,  
**para** entender mejor el resultado del modelo.

---

### HU09 — Consultar historial

**Como** usuario registrado,  
**quiero** consultar mis preguntas anteriores,  
**para** recuperar análisis realizados previamente.

---

### HU10 — Visualizar información gráficamente

**Como** usuario,  
**quiero** visualizar los datos mediante gráficos,  
**para** identificar tendencias y patrones de manera más sencilla que utilizando únicamente tablas.

---

### HU11 — Recibir advertencias sobre las predicciones

**Como** usuario,  
**quiero** conocer las limitaciones de las predicciones,  
**para** no interpretar los resultados del modelo como una garantía de rendimiento financiero.

---

## 2. Requisitos de usabilidad

### RU01 — Interfaz intuitiva

La interfaz deberá permitir que un usuario pueda realizar una consulta financiera sin necesidad de conocimientos técnicos.

### RU02 — Navegación sencilla

Las principales funcionalidades deberán estar disponibles desde el dashboard o mediante una navegación clara.

### RU03 — Lenguaje comprensible

La plataforma deberá evitar terminología excesivamente técnica cuando no sea necesaria.

Cuando se utilicen conceptos financieros o cuantitativos, deberán poder explicarse mediante información contextual o mediante el asistente de IA.

### RU04 — Tiempo de respuesta

Las consultas comunes deberán producir una respuesta en un tiempo razonable, evitando que el usuario tenga que esperar innecesariamente.

### RU05 — Retroalimentación del sistema

Cuando una consulta esté siendo procesada, el sistema deberá indicar claramente que está trabajando en ella.

### RU06 — Manejo de errores

Los errores deberán presentarse mediante mensajes comprensibles para el usuario.

Por ejemplo, en lugar de mostrar `API_ERROR_502`, se deberá mostrar:

> No fue posible obtener la información de esta empresa en este momento. Intenta nuevamente más tarde.

### RU07 — Consistencia visual

Los botones, colores, gráficos, tablas y elementos de navegación deberán mantener un diseño consistente en toda la aplicación.

### RU08 — Diseño responsive

La plataforma deberá adaptarse a diferentes tamaños de pantalla, especialmente:

- Computadores portátiles.
- Tablets.
- Dispositivos móviles.

### RU09 — Visualización clara

Los gráficos deberán utilizar escalas, etiquetas, unidades y períodos claramente identificables.

### RU10 — Transparencia de las predicciones

El sistema deberá indicar claramente cuándo una información corresponde a:

- Datos históricos.
- Indicadores calculados.
- Predicciones del modelo.
- Interpretaciones generadas mediante IA.

### RU11 — Prevención de errores

La interfaz deberá prevenir consultas inválidas cuando sea posible.

Por ejemplo, deberá evitar que el usuario solicite información sobre una empresa que no pertenece al universo disponible.

### RU12 — Accesibilidad

Los elementos visuales deberán mantener suficiente contraste y los textos deberán ser legibles.

Las acciones principales deberán poder identificarse claramente sin depender exclusivamente del color.

---

## 3. Requisitos de base de datos

### DBR01 — Empresas

El sistema deberá almacenar información básica de las empresas consultadas.

### DBR02 — Símbolos bursátiles

El sistema deberá almacenar el símbolo bursátil asociado a cada empresa.

### DBR03 — Actualizaciones

El sistema deberá almacenar la fecha de actualización de la información empresarial.

### DBR04 — Consultas realizadas

El sistema deberá registrar las consultas realizadas por los usuarios.

### DBR05 — Relación consulta–empresa

El sistema deberá asociar cada consulta realizada con la empresa consultada.

---

## 4. Requisitos funcionales

### FR01 — Búsqueda de empresas

El sistema deberá permitir buscar una empresa por su nombre o símbolo bursátil.

### FR02 — Visualización de resultados de búsqueda

El sistema deberá mostrar una lista de resultados que coincidan con la búsqueda realizada por el usuario.

### FR03 — Selección de empresa

El sistema deberá permitir seleccionar una empresa de la lista de resultados obtenidos.

### FR04 — Información básica de la empresa

El sistema deberá mostrar información básica de la empresa seleccionada.

### FR05 — Precio actual de la acción

El sistema deberá mostrar el precio actual de la acción de la empresa seleccionada.

### FR06 — Información financiera reciente

El sistema deberá mostrar información financiera reciente de la empresa seleccionada.

### FR07 — Consulta histórica

El sistema deberá permitir consultar información histórica de una empresa.

### FR08 — Consulta mediante lenguaje natural

El sistema deberá permitir realizar consultas utilizando lenguaje natural.

### FR09 — Respuesta del asistente inteligente

El sistema deberá generar una respuesta del asistente de inteligencia artificial a partir de la consulta realizada por el usuario.

### FR10 — Presentación de respuestas

El sistema deberá mostrar al usuario la respuesta generada por el asistente de inteligencia artificial.

### FR11 — Consulta de múltiples empresas

El sistema deberá permitir consultar información de diferentes empresas durante una misma sesión.

### FR12 — Visualización del símbolo bursátil

El sistema deberá mostrar el símbolo bursátil de la empresa seleccionada.

### FR13 — Visualización del sector económico

El sistema deberá mostrar el sector económico de la empresa seleccionada.

### FR14 — Visualización de fecha de actualización

El sistema deberá mostrar la fecha de actualización de la información financiera consultada.

### FR15 — Acceso web

El sistema deberá permitir el acceso mediante un navegador web.

### FR16 — Organización de información

El sistema deberá presentar la información financiera organizada por categorías.

### FR17 — Nueva consulta

El sistema deberá permitir realizar una nueva consulta después de mostrar una respuesta.

### FR18 — Consulta directa al asistente

El sistema deberá permitir consultar una empresa directamente desde el asistente inteligente.

### FR19 — Mensaje sin resultados

El sistema deberá mostrar un mensaje cuando una búsqueda no produzca resultados.

### FR20 — Consulta de términos financieros

El sistema deberá permitir consultar explicaciones básicas de términos financieros.


---

## 3. Requisitos de base de datos

### DBR01 — Empresas

El sistema deberá almacenar información básica de las empresas consultadas.

### DBR02 — Símbolos bursátiles

El sistema deberá almacenar el símbolo bursátil asociado a cada empresa.

### DBR03 — Actualizaciones

El sistema deberá almacenar la fecha de actualización de la información empresarial.

### DBR04 — Consultas realizadas

El sistema deberá registrar las consultas realizadas por los usuarios.

### DBR05 — Relación consulta–empresa

El sistema deberá asociar cada consulta realizada con la empresa consultada.

---

## 4. Requisitos funcionales

### FR01 — Búsqueda de empresas

El sistema deberá permitir buscar una empresa por su nombre o símbolo bursátil.

### FR02 — Visualización de resultados de búsqueda

El sistema deberá mostrar una lista de resultados que coincidan con la búsqueda realizada por el usuario.

### FR03 — Selección de empresa

El sistema deberá permitir seleccionar una empresa de la lista de resultados obtenidos.

### FR04 — Información básica de la empresa

El sistema deberá mostrar información básica de la empresa seleccionada.

### FR05 — Precio actual de la acción

El sistema deberá mostrar el precio actual de la acción de la empresa seleccionada.

### FR06 — Información financiera reciente

El sistema deberá mostrar información financiera reciente de la empresa seleccionada.

### FR07 — Consulta histórica

El sistema deberá permitir consultar información histórica de una empresa.

### FR08 — Consulta mediante lenguaje natural

El sistema deberá permitir realizar consultas utilizando lenguaje natural.

### FR09 — Respuesta del asistente inteligente

El sistema deberá generar una respuesta del asistente de inteligencia artificial a partir de la consulta realizada por el usuario.

### FR10 — Presentación de respuestas

El sistema deberá mostrar al usuario la respuesta generada por el asistente de inteligencia artificial.

### FR11 — Consulta de múltiples empresas

El sistema deberá permitir consultar información de diferentes empresas durante una misma sesión.

### FR12 — Visualización del símbolo bursátil

El sistema deberá mostrar el símbolo bursátil de la empresa seleccionada.

### FR13 — Visualización del sector económico

El sistema deberá mostrar el sector económico de la empresa seleccionada.

### FR14 — Visualización de fecha de actualización

El sistema deberá mostrar la fecha de actualización de la información financiera consultada.

### FR15 — Acceso web

El sistema deberá permitir el acceso mediante un navegador web.

### FR16 — Organización de información

El sistema deberá presentar la información financiera organizada por categorías.

### FR17 — Nueva consulta

El sistema deberá permitir realizar una nueva consulta después de mostrar una respuesta.

### FR18 — Consulta directa al asistente

El sistema deberá permitir consultar una empresa directamente desde el asistente inteligente.

### FR19 — Mensaje sin resultados

El sistema deberá mostrar un mensaje cuando una búsqueda no produzca resultados.

### FR20 — Consulta de términos financieros

El sistema deberá permitir consultar explicaciones básicas de términos financieros.