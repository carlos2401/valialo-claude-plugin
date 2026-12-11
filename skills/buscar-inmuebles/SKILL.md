---
name: buscar-inmuebles
description: Busca con Valialo casas, departamentos, oficinas, locales y terrenos en venta o en alquiler en Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú, para el usuario o para el cliente de un agente inmobiliario. Úsala cuando alguien busca un inmueble por zona, presupuesto, tamaño o dormitorios, quiere ver más opciones o afinar una búsqueda, pide ver un inmueble por su código, o una persona pide un agente inmobiliario en su zona.
---

# Buscar inmuebles con Valialo

Valialo busca entre los inmuebles publicados en siete países y trae opciones numeradas con su precio, su área, su zona y un enlace para contactar al agente inmobiliario que publicó cada una.

## La búsqueda

1. Pasa a `valialo_buscar` lo que el usuario dijo, en sus campos:
   - `operacion` (venta o alquiler) y `tipo` (uno o varios).
   - `pais` (PE, MX, CO, CL, AR, EC o PA) y `distritos`, como los dice el usuario.
   - `precio_min`, `precio_max` y `moneda` (dólares si no la dice).
   - `dormitorios_min`, `banos_min`, `cocheras_min`, `area_min`, `area_max`.
   - `preferencias` para lo que quiere de preferencia, como «con terraza». Valialo pone primero las opciones que lo cumplen y mantiene las demás.
   - `cliente` con el nombre del cliente, si el usuario es agente inmobiliario y lo dijo.
   - `pedido` con las palabras del usuario, solo como nota.
2. Si el usuario la pidió, llámala de una vez, sin consultar el saldo ni pedir confirmación.
3. Si Valialo hace una pregunta para afinar, muéstrasela al usuario y manda su respuesta con `valialo_responder`. Cualquier respuesta sirve, también «cualquiera».

## Ver más y afinar

- Para la página siguiente, llama otra vez a `valialo_buscar` con `pagina`.
- Para cambiar un criterio, llámala otra vez con los campos cambiados, o usa `valialo_responder` con las palabras del usuario, por ejemplo «ver 3 más» o «con cochera».

## Mostrar las opciones

- Muestra cada opción con su número, su precio, su área y su zona.
- Copia el enlace de contacto de cada opción tal cual: es el camino al agente inmobiliario que la publicó.
- Para ver un inmueble por su código (como i005723), usa `valialo_ficha`.

## Si el usuario busca para él

- Para ver los inmuebles que guardó, usa `valialo_mis_favoritos`.
- Si pide un agente inmobiliario que lo ayude en una zona, usa `valialo_buscar_agentes` con la zona y lo que busca.

## Lo que esta skill no hace

- Para saber cuánto vale un inmueble, usa la skill de precio de mercado.
- Para mandarle opciones al cliente, usa la skill de enviar opciones.
- Fuera de los siete países, dile al usuario que Valialo no cubre esa ciudad.
