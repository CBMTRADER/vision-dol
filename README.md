# vision-dol

Órdenes para el bot **Vision_DOL** (NinjaTrader 8, VPS). El bot lee `dol.txt` cada minuto.

## Cómo poner una orden (desde el móvil)
1. Abre `dol.txt` en la app de GitHub → lápiz (editar).
2. En el bloque de la sesión (`[NOCHE]`, `[LONDRES]` o `[NY]`) cambia:
   - `ID=` → la fecha de hoy (cada orden nueva necesita un ID nuevo; si repites el ID, no se ejecuta),
   - `DIR=` → COMPRA o VENTA,
   - `DOL=` → tu objetivo,
   - `INV=` → tu invalidación (opcional),
   - `ACTIVA=SI`.
3. Guarda (Commit changes). Hazlo **al menos 10 minutos antes** de la hora de entrada: GitHub tarda unos minutos en servir el cambio.

| Bloque | Hora de entrada (NY) | Hora en España |
|---|---|---|
| `[NOCHE]` | 18:00 | 00:00 |
| `[LONDRES]` | 02:00 | 08:00 |
| `[NY]` | 09:30 | 15:30 |

Para cancelar una orden que aún no ha entrado: `ACTIVA=NO`.

**¿Y si doy el DOL tarde?** Si el bot lee la orden hasta 30 minutos después de la hora de la sesión, entra igual (con el precio de ese momento y las mismas comprobaciones). Si la lee más tarde, espera a la próxima hora de esa sesión. Para entrar ya, añade `HORA=AHORA` en el bloque. Si el ID es una fecha y no es la de hoy, la orden no se ejecuta nunca (así no entra una orden vieja por error).

## Qué hace el bot
- Mitad de la posición a mercado a la hora de la sesión y mitad con orden límite en la banda del VWAP −2 desviaciones (+2 si vendes) hasta las 11:00 NY (12:00 en la sesión NY).
- Objetivo: el DOL. Stop: el que da el ratio configurado (1:1 por defecto).
- No opera si el precio ya pasó el DOL, si está más allá de la invalidación o si el DOL queda demasiado cerca.
- Break even opcional al 75 % del camino; cierre a las 15:55 NY.

La dirección para el bot es la versión **Raw** de `dol.txt` (empieza por `https://raw.githubusercontent.com/`).
