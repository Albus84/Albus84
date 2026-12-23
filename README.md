[![Alberto · APG-Lab · Systems, Security & Automation](apg-lab.svg)](https://apglab.es/)

**[Visita APG-Lab ↗](https://apglab.es/)** · [English](#english)

## Hola, soy Alberto 👋

Cada mañana empiezo el día leyendo la auditoría de mi servidor. Una de esas mañanas me llamó la atención que una IP reincidente solo hubiera estado bloqueada una hora. Según mi configuración, le correspondían 24.

Esa pregunta me llevó de los registros de Apache a la base de datos de Fail2Ban y, finalmente, a su código fuente. Aislé el comportamiento en una prueba local y compartí los resultados con el mantenedor del proyecto.

Así trabajo en **APG-Lab**, el laboratorio que monté en casa y que se ha convertido en mi proyecto de fin de ciclo de Administración de Sistemas Informáticos en Red (ASIR).

### Qué construyo en el laboratorio

| Proyecto | Qué hago |
| --- | --- |
| **Auditoría diaria** | Desarrollo en Python una herramienta que cruza registros de servicios, alertas y bloqueos. Uso pruebas de regresión para comprobar cada cambio. |
| **Defensa web** | Diseño filtros para Fail2Ban y los pruebo con peticiones sospechosas y tráfico legítimo antes de activarlos. |
| **Redes y disponibilidad** | Separo redes con MikroTik y automatizo la actualización del DNS en Cloudflare cuando cambia mi IP pública. |

### Una mejora que pude medir

Al probar dos reglas nuevas sobre los mismos **1.499 registros de Apache**, el filtro pasó de 4 a 49 coincidencias. Revisé las 45 adicionales y comprobé que ninguna de las 8 peticiones legítimas de control activara el filtro.

## English

I’m Alberto. I built **[APG-Lab](https://apglab.es/)** at home as part of my final project in network and systems administration. I run Debian services, segment networks with MikroTik and write Python tools to review security events.

One morning, my daily audit showed a repeat offender had been banned for one hour when I expected 24. I traced the discrepancy through the logs, SQLite records and Fail2Ban source code, isolated the behaviour in a local test and shared my findings with the maintainer.

I also test web filters against historical traffic before deployment. In one comparison, two new rules increased matches from 4 to 49 across the same 1,499 Apache log entries. None of the eight benign control requests triggered the filter.

