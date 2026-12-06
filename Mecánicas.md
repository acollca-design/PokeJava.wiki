# Mecánicas de combate

## Orden de turnos (por velocidad)

Cada ronda se resuelve según la **velocidad** de ambos personajes:

| Comparación de velocidad | Orden de la ronda |
|---|---|
| Jugador más rápido | Jugador → IA |
| IA más rápida | IA → Jugador |
| Empate | **Aleatorio** (50/50): decide quién empieza |

## Acciones disponibles

En su turno, el jugador puede elegir entre:

1. **Atacar** → elegir entre 2 ataques comunes o el ataque especial.
2. **Objeto** → usar Poción Mini, Poción Max o Bebida energética.
3. **No hacer nada** → descansar: **+15 de energía extra** (además de la regeneración pasiva).

## Regeneración pasiva

Al final de cada ronda completa, **ambos combatientes recuperan +20 de energía**, sin superar su máximo.

> Nota: el descanso (+15) se suma a esta regeneración (+20), por lo que descansar equivale a **+35 de energía** en esa ronda.

## Cálculo de daño

Cuando un ataque acierta, el daño se calcula así:
`daño = ataqueDelMovimiento + (ataqueDelPersonaje × 0.3) − (defensaDelRival × 0.25)`

- **Precisión:** primero se tira `1–100`; si supera la precisión del ataque → **falla** (pero el coste de energía **se paga igual**).
- **Crítico:** 10% de probabilidad (`tirada ≤ 10`) → daño **×1.5**.
- **Daño mínimo:** nunca baja de **5**.
- **Energía gastada:** se resta **antes** de tirar precisión y se recorta al máximo si hiciera falta.

## Energía inicial

Ambos combatientes empiezan cada combate con **40 de energía** (la vida empieza al máximo).

## Condiciones de victoria y derrota

| Situación | Resultado |
|---|---|
| Vida del rival ≤ 0 | **Victoria** ("El enemigo no aguantó eso") |
| Energía del rival ≤ 0 | **Victoria** ("Al enemigo le dio un infarto") |
| Tu vida ≤ 0 | **Derrota** ("No aguantaste ese golpe...") |
| Tu energía ≤ 0 | **Derrota** ("Te dio un infarto...") |
| Vida de ambos ≤ 0 | **Empate** ("Muerte súbita") |
| Energía de ambos ≤ 0 | **Empate** ("Os dio un infarto") |

> La energía también mata: si llega a 0, el personaje cae igual que con la vida.

## Lógica de la IA

La IA decide su acción en `enemyAI()` con esta prioridad:

1. **Si tu vida ≤ 20** → ataca con un ataque común (50/50).
2. **Si tiene energía para el especial** → elige al azar entre ataque común 1, común 2 o especial.
3. **Si no le llega para el especial y su vida < 35% del máximo** → usa un objeto (Poción Mini o Poción Max, al azar).
4. **Si su vida ≥ 20** → ataca con un ataque común (50/50).
5. **En cualquier otro caso** → descansa (+15 energía).

## Modo Infinito

Al ganar una ronda en Modo Infinito, el jugador **no vuelve a empezar desde cero**:

- **Vida:** recupera la **mitad de su vida máxima** (recortado al máximo).
- **Energía:** recupera **+20** (recortado al máximo).
- **Rival:** cada ronda aparece un rival nuevo con vida llena y **40 de energía**.

El combate continúa hasta que la vida o la energía del jugador lleguen a 0.

## Detalles visuales

- Si la vida o la energía de un combatiente bajan de **20**, su sprite se **deforma** (se desplaza) para indicar peligro.
- Ganar un combate activa el **logro** (`gamePlayerArchievement`), que muestra una fila de estrellas ★ en el logo principal.
- Los créditos finales varían según: rondas jugadas, si hubo crítico del jugador/IA, y si el combate se ganó o perdió.