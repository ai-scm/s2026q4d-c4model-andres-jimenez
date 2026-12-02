# s2026q4d-c4model-andres-jimenez
This repo contains the diagrams of the C4 activity and the conclussions

## Estructura del sistema
Para realizar el sistema, pensé en una plataforma externa a Teams, para poder realizar las funciones necesarias de el líder y de los integrantes. Dividiendo responsabilidades y añadiendo herramientas de nube como lo son Lambda, EventBridge (y EventBridge Scheduler) y RDS para las funciones principales, con tal de activar eventos por tiempo o condición y conectarlo a un bot de Teams, para realizar envío de mensajes tanto a cada integrante como a los grupos.

La idea general, es poder darle al líder un panel de visualización de cada reporte según los datos estructurados, para ver el desempeño del equipo. La razón de agregar los recordatorios y alertas, es liberar tareas del líder de recordatorios, pero también añadir un componente para poder conversarlo con el integrante del equipo. Inicialmente la arquitectura consideraba otro servicio a desarrollar, pero se decidió unificar tanto el generador de reportes, como su visualización, reduciendo la latencia de consumo de información y simplificando costos.

## Entendimiento C4-Model
Desde el primer nivel, se permiten ver conexiones a nivel general entre las personas, servicios internos y servicios externos que harán parte del sistema. Permite identificar que elemento se comunica con otro y qué es lo que espera de este.

El nivel 2, permite ver cómo los sistemas internos se dividen en contenedores. Cada contenedor, indica la aplicación o el mismo almacenamiento de datos. Permite ver aún a nivel general, qué partes lo van a componer internamente y qué flujo tendrán sus procesos.Responde, principalmente a dónde se va a ejecutar y almacenar

Finalmente (por el ejercicio), en el nivel 3, se nos permite ver cómo se estructura cada uno de estos contenedores. Es decir, qué componentes se van a desarrollar, dentro de cada uno de estos contenedores descritos. Indica la división interna para dar guía a los desarrolladores que construirán el contenedor específico.
