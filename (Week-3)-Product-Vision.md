## Product Vision

# FinSight AI. Plataforma Inteligente de Análisis Financiero

## Product Vision Statement

El objetivo **FinSight AI** es desarrollar una plataforma que permita realizar consultas sobre información del mercado financiero y facilitar la interpretación mediante el uso de la inteligencia artificial.

El sistema ofrece acceso a datos de empresas que cotizan en bolsa permitirá a los usuarios realizar consultas en lenguaje natural sobre dichas empresas, utilizando información obtenida de fuentes externas.

La plataforma también busca proporcionar una interfaz intuitiva que va a facilitar el acceso a la información financiera y la interacción con un asistente inteligente capaz de responder preguntas relacionadas con el comportamiento del mercado y las empresas consultadas.

---

## Problem Statement

Actualmente, la información relacionada con el mercado financiero se encuentra distribuida entre múltiples fuentes y, en muchos casos, requiere conocimientos técnicos o financieros para ser interpretada correctamente. Los usuarios interesados en analizar empresas que cotizan en bolsa deben consultar diferentes plataformas para obtener información sobre precios, rendimiento histórico, indicadores financieros y comportamiento del mercado.

Además, aunque existen herramientas que presentan grandes cantidades de datos financieros, no todas permiten realizar consultas en lenguaje natural ni ofrecen una interpretación sencilla de la información.

FinSight AI busca solucionar este problema mediante una plataforma web que centraliza información financiera de empresas que cotizan en bolsa y permite al usuario interactuar con ella mediante lenguaje natural.

---

## Target Users

El producto está dirigido a cualquier persona interesada en aprender, explorar o consultar información relacionada con el mercado financiero, independientemente de su nivel de experiencia.

El sistema esta diseñado para personas con cualquier nivel de conocimiento y experiencia financiera y no requerirá conocimientos técnicos avanzados para realizar consultas. La interfaz y las respuestas del asistente de inteligencia artificial estarán orientadas a facilitar la comprensión de la información financiera presentada.

Esto incluye:

- Personas que desean iniciarse en el mundo de las inversiones.
- Usuarios interesados en comprender el comportamiento del mercado bursátil.
- Inversionistas principiantes que buscan apoyo para interpretar información financiera.
- Personas con conocimientos previos que desean consultar información de empresas de manera rápida e intuitiva.

---

## Value Proposition

El producto ofrece una plataforma que centraliza información del mercado financiero y facilita su comprensión mediante un asistente basado en inteligencia artificial.

Los usuarios podrán acceder a datos relevantes sobre empresas, consultar información del mercado en un solo lugar y obtener respuestas claras en lenguaje natural, reduciendo la complejidad del análisis financiero.

De esta manera, la plataforma busca hacer que la información bursátil sea más accesible, comprensible y útil tanto para personas que están iniciando en el mundo de las inversiones como para usuarios que desean realizar consultas de forma rápida y sencilla.

---

## Main Features

Las funcionalidades principales del producto incluyen:

- análisis financiero y cuantitativo en demanda.
- Consultas agénticas especificas al mercado.
- Visualización de información empresarial y bursátil.
- predicción local de mercados.

---

> ## Goals for Sprint 1

> Durante la primera iteración del proyecto se busca:
> 
> - Definir la visión del producto.
> - Definir el marco de trabajo
> - Conceptualización clara del pipeline
> - Construir un dataset completo y limpio para entrenar los modelos
> - Diseñar los mockups de la interfaz.
> - Implementar un prototipo del modelo de ML relacionado a las predicciones.
> - Integrar preliminarmente el asistente basado en IA.

---

## Constraints

El proyecto considera las siguientes restricciones:

- Requerimientos computacionales elevados para la ejecución.
- uso de arquitectura mixta. Data-centric para el RAG, y microservicios para el resto.
- Dependencia de fuentes externas de información financiera, APIs y demás dependencias del framework.
- predicciones solo sobre empresas incluidas en el universo de datos disponible.


---
## References

The idea of the project came from [a broker training website](https://stockstotrade.com/) one of the team's member's dad used to learn and take information from trained experts

of course, this would not be possible without the thorough documentation of [Microsoft's Qlib framework](https://qlib.readthedocs.io/en/latest/)

other notable sources are [Yahoo Finance](https://finance.yahoo.com/), [Kaggle](https://www.kaggle.com/), [HuggingFace](https://huggingface.co/) and [StackOverflow](https://stackoverflow.com/questions)