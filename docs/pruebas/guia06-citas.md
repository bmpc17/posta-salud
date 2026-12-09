# Pruebas del módulo Citas (Guía 06)

Fecha: 09/12/2026 · Responsable: TU NOMBRE

| Caso | Descripción breve | Resultado | Observación |
|------|-------------------|-----------|-------------|
| CP01 | Recepción: abrir /citas y usar «Citas de hoy» | OK | |
| CP02 | Filtrar por estado y por profesional | OK | |
| CP03 | Buscar por apellido o DNI de un paciente | OK | |
| CP04 | Médico: abrir /citas (solo sus citas, sin filtro médico ni Programar) | OK | |
| CP05 | Programar con el formulario vacío | OK | |
| CP06 | Programar con fecha de ayer (RN03) | OK | |
| CP07 | Con F12, hora 08:17 (RN02) | OK | |
| CP08 | Con F12, id de un profesional inactivo (RN04) | OK | |
| CP09 | Programar una cita válida (Pendiente, fin = inicio + 30 min) | OK | |
| CP10 | Mismo profesional, otro paciente, misma hora (RF11) | OK | |
| CP11 | Mismo paciente, otro profesional, misma hora (RF11) | OK | |
| CP12 | Mismo profesional, hora contigua | OK | |
| CP13 | Cancelar una cita y reprogramar su hora | OK | |
| CP14 | Confirmar una cita pendiente | OK | |
| CP15 | Cancelar una cita confirmada | OK | |
| CP16 | Abrir /citas/ID/edit de una cita cancelada (RN06) | OK | |
| CP17 | Editar una cita pendiente sin cambiar nada | OK | |
| CP18 | Médico: confirmar una cita suya | OK | |
| CP19 | Médico: abrir /citas/ID de otro profesional (403) | OK | |
| CP20 | Médico: abrir /citas/create (403) | OK | |
| CP21 | Médico: abrir /agenda y probar ?medico=3 | OK | |
| CP22 | Recepción: cambiar de profesional y de día en /agenda | OK | |
| CP23 | Recepción: «Programar» en un turno libre | OK | |
| CP24 | Desactivar un profesional con citas y editar una cita suya (RN04) | OK | |