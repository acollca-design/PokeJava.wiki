# Ataques

En PokeJava existen **10 ataques comunes** (2 por personaje) y **un ataque especial por personaje**. Cada ataque tiene daño base, coste de energía y precisión.

## Cálculo del daño

- **Daño mínimo garantizado:** 5 (si el cálculo da menos, se sube a 5).
- **Crítico:** 10% de probabilidad (`tirada 1–100 ≤ 10`) → **×1.5** al daño.
- **Precisión:** primero se tira `1–100`; si supera la precisión del ataque → **falla**.
- ⚠️ **La energía se gasta igualmente aunque el ataque falle** (se resta antes de la tirada de precisión).

---

## Ataques comunes

| ID | Nombre | Daño base | Energía | Precisión | Personaje |
|---|---|---|---|---|---|
| 1 | Puñetazo | 10 | 8 | 95% | La Roca |
| 2 | Cabezazo | 20 | 18 | 75% | La Roca |
| 3 | Arañazo | 12 | 5 | 100% | Gatoso |
| 4 | Mordisco | 21 | 13 | 80% | Gatoso |
| 5 | Derrape | 11 | 9 | 95% | Turbo |
| 6 | Atropello | 20 | 17 | 80% | Turbo |
| 7 | Chispa | 11 | 9 | 100% | Mago |
| 8 | Bola de Fuego | 27 | 22 | 75% | Mago |
| 9 | Tajo de Papel | 15 | 7 | 95% | Barquito de papel |
| 10 | Avión Kamikaze | 35 | 19 | 65% | Barquito de papel |

### Notas
- **Arañazo** es el ataque más barato (5 de energía) y además tiene **100% de precisión**.
- **Avión Kamikaze** es el ataque común con más daño base (35), pero es el menos preciso (**65%**).
- **Chispa** (Mago) también tiene **100% de precisión** por solo 9 de energía.
- **Bola de Fuego** (Mago) es el segundo más dañino (27) con 75% de precisión.
- Cada personaje solo puede usar **sus 2 ataques comunes asignados**.

---

## Ataques especiales

Cada personaje tiene un ataque especial único con **100% de precisión** y coste de **100 de energía**.

| Personaje | Especial | Daño base |
|---|---|---|
| La Roca | Slam Sísmico | 52 |
| Gatoso | Zarpazo Relámpago | 58 |
| Turbo | Turbo Overdrive | 52 |
| Mago | Meteoro Arcano | 68 |
| Barquito de papel | Tsunami de Folio | 65 |

> 💥 Al tener **100% de precisión** y ser el ataque con más daño de cada personaje, el especial es el movimiento más fiable y potente... **pero cuesta 100 de energía**, lo que obliga a planificarlo con cuidado (recordá que empezás con 40 y regenerás +20 por ronda).

### ¿Quién puede usar el especial?
Solo si `energía ≥ 100`. Si no llegás, el menú te lo muestra igual pero al intentarlo **falla por falta de recursos** (la energía se recorta a 0 en el intento).

---

## Tabla resumen por personaje

| Personaje | Común 1 (daño / energía / prec.) | Común 2 (daño / energía / prec.) | Especial (daño / energía / prec.) |
|---|---|---|---|
| La Roca | Puñetazo (10 / 8 / 95%) | Cabezazo (20 / 18 / 75%) | Slam Sísmico (52 / 100 / 100%) |
| Gatoso | Arañazo (12 / 5 / 100%) | Mordisco (21 / 13 / 80%) | Zarpazo Relámpago (58 / 100 / 100%) |
| Turbo | Derrape (11 / 9 / 95%) | Atropello (20 / 17 / 80%) | Turbo Overdrive (52 / 100 / 100%) |
| Mago | Chispa (11 / 9 / 100%) | Bola de Fuego (27 / 22 / 75%) | Meteoro Arcano (68 / 100 / 100%) |
| Barquito de papel | Tajo de Papel (15 / 7 / 95%) | Avión Kamikaze (35 / 19 / 65%) | Tsunami de Folio (65 / 100 / 100%) |