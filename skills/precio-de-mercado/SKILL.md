---
name: precio-de-mercado
description: Averigua con Valialo el precio de mercado de un inmueble en venta o en alquiler en Argentina, Chile, Colombia, Ecuador, México, Panamá o Perú, con rango y comparables. Úsala cuando el usuario pregunta cuánto vale, en cuánto se vende o en cuánto se alquila una casa, un departamento, una oficina, un local o un terreno, o cuando un agente inmobiliario pide el informe de precio para su cliente.
---

# Precio de mercado con Valialo

Valialo prepara el informe de precio de mercado de un inmueble: el precio, un rango y los comparables que lo sostienen. Si el usuario es agente inmobiliario, el informe sale con la marca de su inmobiliaria.

## Antes de llamar

1. **Revisa el país.** Valialo trabaja con inmuebles de Argentina, Chile, Colombia, Ecuador, México, Panamá y Perú. Si el inmueble está en otro país, dile al usuario que Valialo no cubre esa ciudad y no llames a ninguna herramienta.
2. **Junta los datos que mueven el precio.** Pide en una sola pregunta lo que falte:
   - Ubicación: dirección con su distrito o ciudad, el código de inmueble de Valialo (como i005723) o el enlace del aviso.
   - Tipo (departamento, casa, oficina, local o terreno) y operación (venta o alquiler).
   - Áreas: en un departamento, los m² techados y los totales; en una casa, los m² de terreno y los construidos.
   - Dormitorios, piso (en departamentos) y año de construcción.
3. Si el usuario dice que no tiene un dato, llama igual con `correr_igual: true`. No presentes estos datos como opcionales.

## La llamada

- Llama a `valialo_averiguar_precio` con los campos que tengas. Si el usuario la pidió, llámala de una vez: no hace falta consultar el saldo ni pedir otra confirmación.
- Si Valialo responde que falta un dato, pregúntaselo al usuario y vuelve a llamar.
- Si responde que la tarea sigue en curso, espera un minuto y llama a `valialo_tarea` con el código de la tarea (como t000123).
- Cuando la respuesta lo pida, llama a `valialo_mostrar_precio` para mostrar la tarjeta con el precio, el rango y el enlace al informe.

## Cómo dar el resultado

- Usa esta forma: «El precio de mercado es X, con un rango entre A y B.» Copia las cifras tal como las entrega Valialo, con su moneda.
- Muestra el enlace al informe tal cual.
- No califiques el precio como barato o caro. Da el número y el rango.
- Valialo no hace tasaciones. Si el usuario pide una tasación oficial, explícale que Valialo entrega el precio de mercado con comparables y que una tasación la firma un perito.
- No des montos del costo de memoria. Al terminar cada tarea, Valialo indica cuánto costó y cuánto saldo queda. Los planes están en https://valialo.com/precios.
