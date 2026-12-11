---
name: mis-tareas
description: Muestra con Valialo las tareas del usuario, su estado, sus entregas y sus recibos, y el saldo de su cuenta. Úsala cuando el usuario pide ver sus tareas o sus entregas, pregunta por una tarea con su código (como t000123), quiere volver a un informe o una búsqueda anterior, o pregunta cuánto saldo le queda.
---

# Mis tareas y mi saldo en Valialo

Valialo guarda cada tarea con su estado, su entrega y su recibo, en todos los canales donde el usuario la pidió: su IA, WhatsApp o el sitio.

## Qué herramienta usar

- **Varias tareas:** `valialo_mis_tareas`, con `limite` si el usuario pide un número (10 si no lo dice).
- **Una tarea con su código:** `valialo_tarea` con el código, como t000123. Úsala también cuando una tarea quedó en curso.
- **El saldo:** `valialo_saldo`, solo cuando el usuario lo pregunta. No hace falta consultarlo antes de pedir una tarea.

## Cómo mostrar el resultado

- Muestra cada tarea con su estado y su enlace, tal cual los entrega Valialo.
- Si una tarea terminó, muestra su entrega y su recibo.
- No des montos de memoria. Usa los que entrega Valialo en cada tarea y en `valialo_saldo`.
