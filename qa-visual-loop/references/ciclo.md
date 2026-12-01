# El ciclo de QA hasta cumplir la checklist

Un commit por tarea y un solo PR final: así se lleva una app, nueva o existente, al nivel de la checklist.

## Preparación (una vez)

1. Checklist (`app-escritorio-blueprint/references/checklist-app.md`) → tabla de cobertura `pieza | equivalente | estado | evidencia`.
2. Capturas iniciales de la app en claro y oscuro, si ya existe (`shots.sh`).
3. Plan `odd/tasks/<feature>.md`: encabezado (objetivo, rama, entrega, runner), `## Specs` con las frases exactas del usuario, `## Tasks` con una línea por tarea, `## Log` con la petición original como L1.

## Cada vuelta

```text
1. Elegir la siguiente tarea del plan (la brecha más visible de la checklist).
2. Capturar ANTES:  qa/shots.sh /tmp/antes
3. Hacer el cambio mínimo de esa tarea (solo tokens; nada fuera de DESIGN.md).
4. Verificar:
   - chequeo de tipos + tests unitarios
   - scripts de QA del área tocada: qa/run.sh qa/<tema>.js
   - auditoría de slop (diseno-sin-slop/references/auditoria.md)
5. Capturar DESPUÉS: qa/shots.sh /tmp/despues  → comparar pantalla por pantalla, claro y oscuro.
   Opcional: montage /tmp/despues/*.png -tile 7x2 -geometry 640x+8+8 hoja.png (ImageMagick)
6. Si algo falla: arreglar dentro de la misma tarea. Un fallo nuevo descubierto fuera del alcance → anotarlo como tarea nueva, no arreglarlo a escondidas.
7. Commit de la tarea (Conventional Commits). Log: qué cambió, comandos corridos y resultado, hallazgos, siguiente tarea.
8. Actualizar la tabla de cobertura.
```

## Qué mirar en las capturas

Una sola acción primaria visible · nada de glass, mayúsculas, pastillas ni sombras en tarjetas · cifras en mono alineadas · nada desbordado o cortado a 1280 y a 900 de ancho · contraste en oscuro · sidebar en el orden de la checklist · estados vacíos con guía.

## Parar cuando

- Toda la tabla de cobertura está en "hecho" o "descartado con motivo", y
- todos los scripts de QA dan PASS, la auditoría está en cero (con excepciones anotadas) y las capturas están revisadas.

Si una tarea falla dos veces por la misma causa, se detiene esa tarea, se anota la causa y se cambia de hipótesis; no se repite el mismo intento.

## Modo "sin parar"

Si el usuario pide terminar todo de corrido ("sigue con todos sin parar"), se recorre el plan completo con un commit por fase, arreglando lo que falle, y se reporta al final con la evidencia de cada fase. Push y PR siguen siendo decisión del usuario.
