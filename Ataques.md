# Ataques

En PokeJava existen **6 ataques comunes** y **un ataque especial por personaje**. Cada ataque tiene daño base, coste de energía y precisión.

## Cálculo del daño

- **Daño mínimo garantizado:** 5.
- **Crítico:** 10% de probabilidad → ×1.5 al daño.
- **Precisión:** si la tirada aleatoria (1–100) supera la precisión del ataque, falla.

---

## Ataques comunes

| ID | Nombre | Daño base | Energía | Precisión |
|---|---|---|---|---|
| 1 | Punch | 25 | 20 | 95% |
| 2 | Dash | 20 | 25 | 70% |
| 3 | Kick | 15 | 15 | 80% |
| 4 | Bola de Fuego | 30 | 30 | 75% |
| 5 | Tajo de Papel | 24 | 15 | 90% |
| 6 | Golpe Relámpago | 18 | 12 | 90% |

### Notas
- **Kick** es el ataque más barato (15 de energía) pero el que menos daño hace.
- **Bola de Fuego** es el ataque común con más daño base (30), pero solo tiene 75% de precisión.
- **Punch** es el más preciso (95%) a un coste razonable.

---

## Ataques especiales

Cada personaje tiene un ataque especial único con **100% de precisión** y coste de **40 de energía**.

| Personaje | Especial | Daño base |
|---|---|---|
| La Roca | Slam Sísmico | 45 |
| Gatoso | Zarpazo Relámpago | 38 |
| Turbo | Turbo Overdrive | 42 |
| Mago | Meteoro Arcano | 50 |
| Barquito de papel | Tsunami de Folio | 48 |

> 💥 Al tener **100% de precisión**, el especial nunca falla. Es el ataque más fiable del juego.