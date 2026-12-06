# Panel de indicadores de producción · Tarefa 2.1

Panel de indicadores clave (KPI) de una empresa ficticia de componentes mecatrónicos, **MecaTrón Componentes S.L.**, para analizar la producción de noviembre de 2026. Los datos están en GitHub, se trabajan en Google Sheets y se presentan en un dashboard. Así se puede trabajar igual en el aula y desde casa.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `produccion_mecatronica.csv` | Datos de producción (180 registros) compatibles con Google Sheets |
| `index.html` | Dashboard interactivo con KPIs, gráficos y filtros. Se puede publicar con GitHub Pages |
| `README.md` | Este documento |

## Datos

- **Periodo:** del 2 al 27 de noviembre de 2026 (días laborables, 4 semanas)
- **Turnos:** Mañana (06:00–14:00), Tarde (14:00–22:00) y Noche (22:00–06:00)
- **Líneas y productos:**
  - L01: Actuador electromecánico ACT-100 (ciclo ideal de 45 s)
  - L02: Sensor industrial SEN-200 (ciclo ideal de 50 s)
  - L03: Módulo de control CON-300 (ciclo ideal de 60 s)
- **Columnas:** fecha, semana, turno, hora de inicio y fin, línea, producto, código, operarios, tiempo de turno, descanso programado, tiempo planificado, paradas no programadas, tiempo operativo, causa principal de la parada, ciclo ideal, objetivo de piezas, piezas fabricadas, piezas buenas, piezas a retrabajar, piezas a chatarrar, % de cumplimiento, % de disponibilidad, % de rendimiento, % de calidad a la primera, % de OEE y piezas por operario.

## Indicadores calculados

| KPI | Fórmula |
|---|---|
| Disponibilidad | Tiempo operativo ÷ Tiempo planificado |
| Rendimiento | (Piezas fabricadas × Ciclo ideal) ÷ Tiempo operativo |
| Calidad a la primera | Piezas buenas ÷ Piezas fabricadas |
| **OEE** | Disponibilidad × Rendimiento × Calidad |
| Cumplimiento del objetivo | Piezas fabricadas ÷ Objetivo de piezas |
| % de retrabajo y % de chatarra | Piezas a retrabajar (o a chatarrar) ÷ Piezas fabricadas |

**Resultados globales:** 79.665 piezas fabricadas frente a un objetivo de 95.400 (83,5 %), OEE del 80,3 %, disponibilidad del 91,8 %, rendimiento del 90,9 % y calidad a la primera del 96,2 %.

## Dashboard

Incluye:
- Tarjetas con los KPI.
- Producción diaria frente al objetivo.
- Evolución del OEE, la disponibilidad y la calidad.
- Paradas no programadas por causa.
- Reparto de la producción por línea.
- OEE por turno y línea.
- Resumen por producto.
- Filtros de fechas, línea, turno y producto.

Para verlo, abre `index.html` en el navegador o activa **GitHub Pages** en *Settings → Pages → Branch: main*.

## Herramientas

GitHub (repositorio en la nube) y GitHub Desktop, un agente de IA para generar los datos y el panel, Google Sheets y Google Data Studio (Looker Studio).
