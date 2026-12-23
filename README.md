[![Alberto · APG-Lab · Systems, Security & Automation](apg-lab.svg)](https://apglab.es/)

**[Visita mi web ↗](https://apglab.es/)** · [English](#english)

## Hola, soy Alberto

Me dedico a la administración de sistemas informáticos. Me interesa especialmente cómo mantener los servicios disponibles, protegerlos y automatizar las tareas que se repiten a diario.

Monté **APG-Lab** en casa para poner en práctica lo que aprendía en el ciclo de Administración de Sistemas Informáticos en Red (ASIR). Hoy es la base de mi proyecto de fin de ciclo y el lugar desde el que gestiono mi propia web y mi servidor de correo.

### Qué hago en APG-Lab

- **Superviso el servidor.** Desarrollé una herramienta en Python que revisa la actividad de los servicios y reúne en un informe diario los avisos que requieren atención.
- **Protejo la web.** Analizo los intentos de acceso sospechosos y pruebo nuevas reglas de bloqueo con ejemplos de tráfico legítimo y malicioso antes de activarlas.
- **Automatizo la gestión de la red.** Cuando mi proveedor cambia la dirección de internet del servidor, un proceso actualiza los registros de mi dominio para que la web y el correo sigan siendo accesibles.

### Una investigación a partir de la auditoría diaria

En uno de los informes vi que un bloqueo había durado **una hora en lugar de las 24 previstas**. Revisé los registros y el código de Fail2Ban, la herramienta que uso para bloquear accesos sospechosos. Conseguí reproducir el comportamiento en una prueba aislada y compartí los resultados con el mantenedor, que desarrolló una corrección.

### Cómo compruebo si una mejora funciona

En otra prueba, comparé dos versiones de un filtro de seguridad con las mismas **1.499 solicitudes web**. Al añadir dos reglas, el filtro pasó de señalar 4 solicitudes a señalar 49. Revisé los 45 casos adicionales y comprobé que ninguna de las 8 solicitudes legítimas de control activara el filtro.

## English

I’m Alberto, a systems administrator interested in keeping services available, protecting them and automating everyday tasks.

I built **[APG-Lab](https://apglab.es/)** at home while studying network and systems administration. It became the basis of my final project. I host my website and email there, build monitoring tools in Python and automate DNS updates when my public IP address changes.

**Working with Fail2Ban.** A daily report showed that a block had lasted one hour instead of the expected 24. I reviewed the logs and source code, reproduced the behaviour in an isolated test and shared my findings with the maintainer, who developed a fix.

**Testing web security rules.** In a separate test, I compared two versions of a filter against the same 1,499 web requests. Two new rules increased the number of flagged requests from 4 to 49. I reviewed the 45 additional matches and verified that none of the eight legitimate control requests triggered the filter.
