# Bienvenido a la wiki de PokeJava

Aquí podrás ver las estadísticas y configuraciones de los distintos personajes, además de mucha otra información sobre el juego.

## 📚 Índice de contenidos

| Sección | Descripción |
|---|---|
| [Personajes](Personajes) | Estadísticas, ataques y curiosidades de cada luchador |
| [Ataques](Ataques) | Lista completa de movimientos comunes y especiales |
| [Objetos](Objetos) | Pociones, bebidas y sus probabilidades |
| [Mecánicas de combate](Mecanicas-de-combate) | Fórmulas de daño, críticos, precisión y estados |
| [Cómo jugar](Como-jugar) | Controles, menús y flujo de la partida |
| [Consejos y estrategias](Consejos-y-estrategias) | Trucos para ganar sin despeinarte |
| [Preguntas frecuentes](FAQ) | Dudas comunes y respuestas rápidas |

## 🎮 ¿Qué es PokeJava?

PokeJava es un juego de combate por turnos escrito en **Java**, donde eliges uno de **5 personajes** y te enfrentas a un rival controlado por la IA. Ganas si reduces a 0 la **vida** o la **energía** del rival, y pierdes si cualquiera de las tuyas llega a 0.

### Características principales

- **5 personajes jugables**, cada uno con estadísticas propias, **2 ataques comunes** y un **ataque especial** único.
- **Combate por turnos**: atacar, usar objetos o descansar para recuperar energía.
- Sistema de **golpes críticos** (10% → ×1.5), **precisión** por ataque y **energía** como segundo recurso vital.
- **IA adaptativa**: el rival decide entre atacar, usar objetos o descansar según tu vida, la suya y su energía.
- **2 modos de juego**: Clásico (un combate) e Infinito (rondas consecutivas).
- **Tutorial integrado** al empezar (opcional, se muestra si respondes "N" a "¿sabes jugar?").
- **Logro persistente** (estrellas ★ en el logo) al ganar tu primer combate.

## 🕹️ Modos de juego

| Modo | Descripción |
|---|---|
| **Clásico** | Un único combate. Ganas o pierdes y se muestran los créditos finales. |
| **Infinito** | Rondas consecutivas contra rivales aleatorios. Al ganar una ronda recuperas **la mitad de tu vida máxima** y **+20 de energía**, y aparece un nuevo rival con vida llena y **40 de energía**. Sigues hasta caer. |

Al terminar cada partida se te pregunta si quieres **volver a jugar (S/N)**.

## ⭐ Sistema de logro

Cuando ganas tu **primer combate**, se activa el logro `gamePlayerArchievement`, que añade una **fila de estrellas ★** alrededor del logo principal en todas las pantallas siguientes. Es persistente durante la sesión (no se resetea al perder).

> No hay sistema de guardado: al cerrar el juego, las estrellas desaparecen.

## 🏁 Mensajes de fin de partida

Al terminar un combate (`endOfTheRoad()`) se muestran varios mensajes según lo ocurrido. **Ojo:** no son "logros" persistentes, sino texto de resumen.

| Mensaje | Cuándo aparece |
|---|---|
| **"Más rápido que el rayo"** | La partida duró **menos de 10 rondas** (independientemente de si ganaste o perdiste). |
| **"Esta partida ha sido fruto de tu esfuerzo"** | La partida duró **10 rondas o más**. |
| **"Te faltó poco para morder el polvo"** | Ganaste habiendo estado tú en **estado crítico** (vida o energía < 20 en algún momento). |
| **"Ni te despeinaste tio"** | Ganaste **sin haber estado en estado crítico**. |
| **"No diste ninguna piedad a tu enemigo"** | Ganaste habiendo llevado al rival a **estado crítico**. |
| **"Nadie se esperaba esto"** | Ganaste **sin que el rival haya entrado en estado crítico**. |

> 💡 Algunos mensajes solo aparecen si **no perdiste** (el código los condiciona a `!(playerHealth ≤ 0 || playerEnergy ≤ 0)`). Por eso un combate perdido solo muestra el mensaje de duración y los de derrota.

## 🎯 Condiciones de victoria (resumen)

| Situación | Resultado |
|---|---|
| Vida o energía del rival ≤ 0 | **Victoria** |
| Tu vida o energía ≤ 0 | **Derrota** |
| Ambos a 0 en el mismo turno | **Empate** |

> Detalles completos en [Mecánicas de combate](Mecanicas-de-combate).

## 🔧 Detalles técnicos

- **Lenguaje:** Java (consola).
- **Autores:** Aaron Coll y Christian Vico.
- **Dependencias:** solo `java.util.Scanner` y `java.util.Random`.
- **Sin guardado:** todo el estado vive en memoria mientras el programa se ejecuta.
- **Todo en un archivo:** `Main.java` contiene la lógica, los datos de personajes/ataques/objetos y el arte ASCII.