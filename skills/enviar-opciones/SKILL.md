---
name: enviar-opciones
description: Arma con Valialo una página con hasta 12 inmuebles para el cliente de un agente inmobiliario, con la marca de su inmobiliaria y sin los datos de los colegas que los publicaron. Úsala cuando el agente inmobiliario quiere mandarle a su cliente varias opciones de una búsqueda o inmuebles por su código, o la ficha de un inmueble suyo.
---

# Enviar opciones al cliente con Valialo

Valialo arma una página con las opciones que el agente inmobiliario elige, con su marca. El agente recibe el enlace y se lo manda a su cliente.

## Varias opciones

1. Llama a `valialo_enviar_opciones` con:
   - `opciones`: los números de las opciones de la búsqueda, como 1 y 3.
   - `inmuebles`: códigos de inmueble, como i005723, si el agente los da así.
   - `todas: true` si quiere todas las opciones de la búsqueda.
   - `pedido`: el código de la búsqueda (como p00037) si no es la última.
   - `cliente`: el nombre del cliente.
2. Si el agente la pidió, llámala de una vez, sin consultar el saldo ni pedir confirmación.
3. Entrega el enlace de la página tal cual, listo para copiar.

## Un inmueble propio

Si el agente quiere mandar un solo inmueble que él publicó, usa `valialo_ficha` con su código. La ficha sale con su marca para su cliente.

## Lo que Valialo no hace aquí

- Valialo no le escribe al cliente del agente. Entrega el enlace para que el agente lo mande por su canal.
- La página no muestra los datos de contacto de los colegas que publicaron los inmuebles.
