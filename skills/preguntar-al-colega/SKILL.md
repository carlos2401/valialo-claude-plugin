---
name: preguntar-al-colega
description: Pide a Valialo que le escriba por WhatsApp al agente inmobiliario que publicó un inmueble, para preguntarle si sigue disponible, pedir una visita o pedir un dato, y trae su respuesta. Úsala cuando un agente inmobiliario quiere consultarle algo al colega de una opción de su búsqueda o de un inmueble por su código.
---

# Preguntar al colega con Valialo

Valialo le escribe por WhatsApp al colega que tiene el inmueble y trae su respuesta. Le escribe a una persona real, así que esta tarea siempre se confirma antes.

## Antes de llamar

1. Identifica el inmueble: el número de la opción en la última búsqueda o su código, como i005723.
2. Define qué preguntar:
   - `disponible`: si el inmueble sigue disponible.
   - `visita`: pedir una visita, con el día y la hora en `cuando`, por ejemplo «el sábado a las 10 am».
   - `dato`: una pregunta concreta en `pregunta`, por ejemplo «acepta mascotas».
3. **Confirma siempre con el usuario el inmueble y la pregunta** antes de llamar.

## La llamada

- Llama a `valialo_preguntar_al_colega` con `opcion` o `inmueble`, `que` y, si aplica, `cuando` o `pregunta`.
- La respuesta del colega llega después. Para verla, llama a `valialo_tarea` con el código de la tarea.

## Lo que esta skill no hace

- No le escribe al cliente del usuario. Para mandarle opciones al cliente, usa la skill de enviar opciones.
- Es una tarea para agentes inmobiliarios. Si el usuario busca para él, ofrécele el enlace de contacto de la opción.
