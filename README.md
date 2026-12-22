# Turnos y vacaciones de enfermería

Aplicación web que genera los cuadrantes rotativos de una unidad de enfermería y gestiona vacaciones, permisos y cambios de turno. La usa un hospital.

*Web app that builds rotating nursing rosters and handles leave and shift swaps. In use at a hospital.*

![Cuadrante mensual de turnos](./turnos-01-cuadrante.png)

## El problema

Una unidad que trabaja mañana, tarde y noche necesita cobertura todos los días. En hojas de cálculo, un cambio de turno o unas vacaciones solapadas dejan huecos que se descubren tarde.

## Qué hace

- **Cuadrantes:** genera la rotación mensual o anual a partir de patrones, y permite corregir cualquier turno a mano.
- **Vacaciones y permisos:** cada persona solicita, supervisión aprueba y el sistema avisa de los solapamientos.
- **Cambios de turno:** los acepta primero el compañero y después supervisión.
- **Planes de vacaciones:** compara varios planes y mueve personas entre ellos arrastrando.
- **Documentos:** exporta el cuadrante a PDF, XML y CSV.
- **Roles:** trabajador, supervisión y administración ven y hacen cosas distintas.

| Planes de vacaciones | Panel de supervisión |
| :---: | :---: |
| ![Creador de planes](./turnos-02-planes.png) | ![Panel de supervisión](./turnos-03-panel.png) |

![Aprobación de solicitudes](./turnos-04-aprobaciones.png)

Todas las personas y fechas de las capturas son inventadas.

## Cómo está hecho

| Parte | Tecnología |
| --- | --- |
| Interfaz | React, Vite, Tailwind |
| API | Node.js, Express |
| Motor de restricciones | Python |
| Datos y acceso | Supabase (PostgreSQL) |

- 150 pruebas automáticas: 120 de la API y 30 del motor.
- Registro de auditoría, copia de seguridad semanal cifrada y aviso de errores en producción.
- Manejo con teclado y compatibilidad con lector de pantalla.

El código es privado porque la aplicación está en uso.

## Autoría

**Miguel Scarabaggio**, Solutions Specialist. Defino el producto con el cliente, diseño la interfaz y desarrollo el código con Claude (Anthropic).

[LinkedIn](https://www.linkedin.com/in/miguel-scarabaggio/) · [FARO](https://faro.ascensofinanciero.com) · miguel.scarabaggio@gmail.com

© 2026 Miguel Scarabaggio. Todos los derechos reservados.
