<div align="center">

<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest"><img src="assets/banner.svg" width="100%" alt="Calculadora push fold Pushfold: K9 del mismo palo desde el cutoff con 5.4 ciegas grandes en una burbuja con tres premios, respuesta SHOVE"></a>

<h1>Pushfold — Calculadora push fold gratis para Windows, macOS y Linux</h1>

Pushfold es una calculadora push/fold e ICM gratis y de código abierto para Windows, macOS y Linux que te dice si ir all-in (shove) o tirar (fold) según tu mano, los stacks y la estructura de pagos.

Escribe la situación. Recibes una sola palabra, **SHOVE** o **FOLD**, y todo el rango detrás de ella en una cuadrícula de 13×13. Una **calculadora push fold**, una **calculadora ICM** y un solver **Nash push/fold** para la **burbuja de SNG** y el juego de torneo con stack corto, sin un solo número que no hayas pedido.

[![Última versión de Pushfold](https://img.shields.io/github/v/release/CyanMillerSaw/poker-pushfold?style=flat-square&labelColor=141517&color=ff4438&label=release)](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest)
[![Descargas totales de Pushfold](https://img.shields.io/github/downloads/CyanMillerSaw/poker-pushfold/total?style=flat-square&labelColor=141517&color=222327&label=downloads)](https://github.com/CyanMillerSaw/poker-pushfold/releases)
[![Estrellas de Pushfold en GitHub](https://img.shields.io/github/stars/CyanMillerSaw/poker-pushfold?style=flat-square&labelColor=141517&color=222327)](https://github.com/CyanMillerSaw/poker-pushfold/stargazers)
[![Licencia MIT](https://img.shields.io/badge/license-MIT-222327?style=flat-square&labelColor=141517)](LICENSE)
![Windows, macOS y Linux](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-222327?style=flat-square&labelColor=141517)
![Modelo ICM: Malmuth-Harville](https://img.shields.io/badge/ICM-Malmuth--Harville-222327?style=flat-square&labelColor=141517)
![18+, herramienta de estudio](https://img.shields.io/badge/18%2B-study%20tool-222327?style=flat-square&labelColor=141517)
[![Chat de la comunidad de Pushfold](https://img.shields.io/badge/chat-Discord-222327?style=flat-square&labelColor=141517)](https://github.com/DISCORD_INVITE)

<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-Windows-ff4438?style=for-the-badge&labelColor=141517" width="178" alt="Descargar la calculadora push fold Pushfold para Windows"></a>
<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-macOS-ff4438?style=for-the-badge&labelColor=141517" width="164" alt="Descargar la calculadora push fold Pushfold para macOS"></a>
<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-Linux-ff4438?style=for-the-badge&labelColor=141517" width="156" alt="Descargar la calculadora push fold Pushfold para Linux"></a>

[English](README.md) · **Español** · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [ไทย](README.th.md)

<img src="assets/gifs/shove-or-fold-calculator.gif" width="92%" alt="Calculadora de shove o fold en Pushfold: cuatro manos desde el cutoff con un stack de 5.4 ciegas grandes cambian la respuesta entre SHOVE y FOLD">

</div>

<a id="at-a-glance"></a>
## De un vistazo

| | |
|---|---|
| **Qué es** | Una calculadora push/fold e ICM de escritorio: entran tu mano, los stacks, las ciegas y los pagos; salen SHOVE / FOLD (o CALL / FOLD) y el rango |
| **Precio y licencia** | Gratis y de código abierto con licencia MIT. Sin anuncios, sin cuenta, sin versión de pago |
| **Plataformas** | Windows 10 / 11 (x64), macOS 12+ (Apple Silicon e Intel), Linux x64 (AppImage, .deb) |
| **Modelo** | Independent Chip Model (Malmuth-Harville) para la equity de premios; equilibrio push/fold para los rangos |
| **Límites del modelo** | Solo all-in o fold; como mucho un jugador que paga; una mano a la vez. Detalles en [El modelo y sus límites](#model) |
| **Tamaño de mesa** | De 2 a 9 jugadores, stacks en ciegas grandes o en fichas, ante opcional |
| **Tus datos** | Las situaciones guardadas, en un único archivo local. Sin nube, sin telemetría, funciona sin conexión |
| **Lo que nunca hace** | Leer un cliente de póker, mirar la pantalla, importar una mano en juego ni darte consejos durante una mano con dinero real |

<a id="contents"></a>
## Contenido

- [Cómo leer la respuesta](#read)
- [Tres situaciones resueltas](#spots)
- [El ICM en cinco líneas](#icm)
- [El modelo y sus límites](#model)
- [Qué cambia el rango](#changes)
- [Pagos, situaciones guardadas y ajustes](#screens)
- [Capturas de pantalla](#screenshots)
- [Descarga e instalación](#download)
- [Inicio rápido](#quick-start)
- [Pushfold frente a otras calculadoras](#compare)
- [Para quién es](#use-cases)
- [Preguntas frecuentes](#faq)
- [Hoja de ruta](#roadmap) · [Hecho con](#built-with) · [Contribuir](#contributing) · [Licencia y avisos](#licence)

<a id="read"></a>
## Cómo leer la respuesta

La ventana tiene dos mitades.

- **Izquierda: la situación.** Tus dos cartas, los jugadores en orden de acción con sus stacks, las ciegas y los pagos. Todo lo escribes o lo eliges tú.
- **Derecha: la respuesta.** Un bloque, SHOVE en rojo o FOLD en gris, con una frase que explica por qué. Debajo, la cuadrícula de 13×13: las celdas rojas son las manos que van all-in (o pagan) en esta situación, tu mano lleva un marco blanco y el número grande es la parte de las 1,326 manos iniciales que entra en el rango.

Las parejas van por la diagonal, las manos del mismo palo (suited) quedan encima y las de distinto palo (offsuit) debajo. Si la celda de tu mano está en rojo, la respuesta es SHOVE. Ese es todo el manual de la pantalla principal.

<a id="spots"></a>
## Tres situaciones resueltas

Las tres salen de las capturas y GIF de este repositorio y del modelo de diseño en [`design/model/`](design/model/spots.js). La equity de premios se muestra como porcentaje del bote de premios.

> **Los rangos de abajo son ilustrativos.** Salen de un modelo pequeño construido para dibujar los mock-ups (equities por Monte Carlo, fictitious play sobre las 169 clases de manos). El motor que se publique puede diferir en una o dos manos en el borde de un rango. Consulta [Verify before publishing](design/DESIGN.md#verify-before-publishing).

### Situación 1 — K♠ 9♠ desde el cutoff en la burbuja

<img src="assets/screenshots/push-fold-calculator-shove-range.png" width="100%" alt="Resultado de la calculadora push fold en Pushfold: K9 del mismo palo desde el cutoff con 5.4 ciegas grandes, respuesta SHOVE y un rango de shove del 24%">

| Entrada | |
|---|---|
| Jugadores, en orden | CO **tú 5.4 bb** · BTN 8.5 bb · SB 5.3 bb · BB 3.4 bb |
| Ciegas | 200/400, sin ante |
| Pagos | 50/30/20 (quedan 4, cobran 3: la burbuja) |
| Mano | K♠ 9♠ |

| Salida | |
|---|---|
| Respuesta | **SHOVE** |
| Rango de shove | 24% de las manos (316 combos): 33+, A2s+, K9s+, Q9s+, J9s+, T9s, A7o+, A5o, A4o, KTo+, QJo |
| Equity de premios, fold | 26.60% del bote de premios |
| Equity de premios, shove | 26.68% del bote de premios |

K9s está en el borde inferior del rango: ir all-in vale menos de una décima de punto porcentual del bote de premios más que tirar. Justo, pero SHOVE.

### Situación 2 — la misma mesa, J♥ 10♦

<img src="assets/screenshots/push-fold-calculator-fold.png" width="100%" alt="Calculadora push fold con respuesta FOLD para J10 de distinto palo desde el cutoff en la burbuja de un SNG en Pushfold">

| Entrada | |
|---|---|
| Situación | La misma que la situación 1 |
| Mano | J♥ 10♦ |

| Salida | |
|---|---|
| Respuesta | **FOLD** |
| Rango de shove | Sin cambios, 24%. JTo queda fuera |
| Shove menos fold | −0.05% del bote de premios |
| Qué lo cambiaría | Con 6.9 bb en el cutoff (lo demás igual) el rango sube al 31% y JTo pasa a SHOVE |

<img src="assets/gifs/push-fold-range-by-stack-size.gif" width="92%" alt="Rango push fold según el tamaño del stack en Pushfold: el stack del cutoff pasa de 5.4 a 7.4 ciegas grandes, el rango de shove crece del 24% al 34% y J10 de distinto palo pasa de FOLD a SHOVE">

### Situación 3 — ante un all-in en la ciega grande

<img src="assets/screenshots/icm-calculator-call-or-fold-bubble.png" width="100%" alt="Calculadora ICM de call o fold en la burbuja en Pushfold: AJ de distinto palo en la ciega grande ante un all-in de la ciega pequeña, respuesta CALL y un rango de call del 10%">

| Entrada | |
|---|---|
| Jugadores, en orden | CO 3.0 bb tira · BTN 6.3 bb tira · SB 7.4 bb **all-in** · BB **tú 5.8 bb** |
| Ciegas | 200/400, sin ante |
| Pagos | 50/30/20 |
| Mano | A♦ J♣ |

| Salida | |
|---|---|
| Respuesta | **CALL** |
| Rango de call | 10% de las manos (138 combos): 66+, A8s+, KTs+, ATo+ |
| Equity de premios, fold | 23.67% del bote de premios |
| Equity de premios, call | 24.36% del bote de premios |

Todavía hay un stack de 3 bb en la mesa, así que quedar eliminado aquí cuesta mucho: la ciega grande paga solo el 10% contra una ciega pequeña que va all-in con cualquier par de cartas. En la misma situación con **el ganador se lo lleva todo**, el rango de call se abre al 56%. Esa diferencia es justo para lo que sirve el ICM.

<a id="icm"></a>
## El ICM en cinco líneas

1. Las fichas no son dinero. En un torneo, lo que vale tu stack depende de los pagos.
2. El **Independent Chip Model** le da a cada jugador una probabilidad de terminar en cada puesto pagado, solo a partir de los stacks.
3. **Malmuth-Harville:** tu probabilidad de terminar 1.º es tu parte de las fichas; para el 2.º, quitas al ganador y usas tu parte de lo que queda, sobre todos los ganadores posibles; y así sucesivamente.
4. Tu equity de premios es la suma de *probabilidad de cada puesto × premio de ese puesto*.
5. Pushfold compara la equity de premios de tirar con la de ir all-in (o pagar) y te muestra la mayor.

**Ejemplo.** Un bote de premios de $1,000 pagado 50/30/20, tres jugadores con 5,000 / 3,000 / 2,000 fichas. El chip leader tiene el 50% de las fichas pero solo **$383.93** de equity de premios; los otros tienen **$327.50** y **$288.57**. El stack corto tiene el 20% de las fichas y el 29% del dinero. Por eso un stack corto puede tirar manos que, contando solo fichas, parecen un all-in fácil.

<a id="model"></a>
## El modelo y sus límites

| Pushfold supone | Qué significa para ti |
|---|---|
| Cada jugador solo puede ir all-in o tirar | Correcto para stacks cortos (unas 15 bb o menos); incorrecto para juego profundo con subidas y limps |
| **Aproximación de un solo caller:** cuando un jugador paga, todos los que quedan detrás tiran | Muy cercano en la práctica, porque los overcalls a un all-in son raros; los botes a tres bandas no se modelan |
| Los rivales juegan los rangos de equilibrio | Los jugadores reales pagan demasiado poco o demasiado. La respuesta es una base, no una lectura de una persona |
| Una mano a la vez | Las ciegas y posiciones de la mano siguiente no se modelan (no hay simulación de "future game") |
| Bloqueo de cartas (card removal) entre las dos manos que se enfrentan | Tus cartas cambian lo que puede tener quien paga; eso se tiene en cuenta |
| Las manos mixtas se muestran como fold | Una mano que el equilibrio juega solo parte de las veces gana lo mismo de un modo u otro; se dibuja en gris |

Si necesitas modelos más profundos (simulación de future game, botes multiway, ajustes explotativos), las herramientas de pago de la [comparativa](#compare) hacen más. Pushfold sigue siendo una respuesta rápida y sencilla para el caso habitual.

<a id="changes"></a>
## Qué cambia el rango

La misma mesa que en la situación 1, K♠ 9♠ en el cutoff; solo cambian los pagos:

| Pagos | Rango de shove | K9s |
|---|---|---|
| El ganador se lo lleva todo (100) | 31% | SHOVE |
| 65/35 | 27% | SHOVE |
| Estilo 18 jugadores 40/30/20/10 | 26% | SHOVE |
| 50/30/20 (la burbuja) | 24% | SHOVE, por poco |

<img src="assets/gifs/icm-payout-structure-range.gif" width="92%" alt="La estructura de pagos ICM cambia el rango push fold en Pushfold: el ganador se lo lleva todo, 65/35 y 50/30/20 cierran el rango del cutoff del 31% al 24%">

La misma mesa; solo cambia tu stack (lo demás igual, 50/30/20):

| Tu stack | 5.4 bb | 5.9 bb | 6.4 bb | 6.9 bb | 7.4 bb | 7.9 bb | 8.4 bb |
|---|---|---|---|---|---|---|---|
| Rango de shove | 24% | 26% | 28% | 31% | 34% | 37% | 40% |
| J♥ 10♦ | FOLD | FOLD | FOLD | SHOVE | SHOVE | SHOVE | SHOVE |

<a id="screens"></a>
## Pagos, situaciones guardadas y ajustes

- **Pagos.** Preajustes: el ganador se lo lleva todo, sit & go 6-max 65/35, sit & go 9-max 50/30/20, sit & go de 18 jugadores 40/30/20/10, satélite con plazas iguales y tu propia estructura con hasta 9 puestos pagados, escrita en porcentajes o en importes.
- **Situaciones guardadas.** Ctrl+S guarda la situación de la pantalla en un archivo local. Filtra por respuesta, vuelve a abrir una o usa *Copy as text* para un post en un foro o para tu coach.
- **Ajustes.** Stacks en ciegas grandes o en fichas, quién paga el ante, baraja de cuatro o de dos colores, pagos iniciales, comprobación de actualizaciones una vez al día o nunca. El panel *How it calculates* nombra el modelo: ICM Malmuth-Harville, equilibrio push/fold, como mucho un caller, de 2 a 9 jugadores.

<a id="screenshots"></a>
## Capturas de pantalla

<table>
<tr>
<td width="33%"><a href="assets/screenshots/push-fold-calculator-shove-range.png"><img src="assets/screenshots/push-fold-calculator-shove-range.png" width="100%" alt="Calculadora push fold con respuesta SHOVE y el rango de shove en Pushfold"></a><br><b>Situación</b> · SHOVE y el rango</td>
<td width="33%"><a href="assets/screenshots/push-fold-calculator-fold.png"><img src="assets/screenshots/push-fold-calculator-fold.png" width="100%" alt="Calculadora push fold con respuesta FOLD para J10 de distinto palo en Pushfold"></a><br><b>Fold</b> · la misma situación, una mano que se tira</td>
<td width="33%"><a href="assets/screenshots/icm-calculator-call-or-fold-bubble.png"><img src="assets/screenshots/icm-calculator-call-or-fold-bubble.png" width="100%" alt="Calculadora ICM de call o fold en la burbuja de un SNG con el rango de call en Pushfold"></a><br><b>Call</b> · ante un all-in</td>
</tr>
<tr>
<td><a href="assets/screenshots/icm-payout-structure-presets.png"><img src="assets/screenshots/icm-payout-structure-presets.png" width="100%" alt="Preajustes y editor de estructura de pagos ICM para torneos sit and go en Pushfold"></a><br><b>Pagos</b> · preajustes y los tuyos</td>
<td><a href="assets/screenshots/saved-push-fold-spots.png"><img src="assets/screenshots/saved-push-fold-spots.png" width="100%" alt="Lista de situaciones push fold guardadas en Pushfold"></a><br><b>Guardadas</b> · las situaciones que conservaste</td>
<td><a href="assets/screenshots/pushfold-settings-icm-model.png"><img src="assets/screenshots/pushfold-settings-icm-model.png" width="100%" alt="Ajustes de Pushfold con el modelo ICM, Malmuth-Harville, y el equilibrio push/fold"></a><br><b>Ajustes</b> · unidades, baraja, el modelo</td>
</tr>
</table>

<a id="download"></a>
## Descarga e instalación

| Sistema | Archivo | Notas |
|---|---|---|
| **Windows 10 / 11** (x64) | [Pushfold-Setup-1.0.0-x64.exe](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | Instalador. Versión portable: [Pushfold-1.0.0-portable-x64.zip](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) |
| **macOS 12+** (Apple Silicon e Intel) | [Pushfold-1.0.0-universal.dmg](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | Abre la imagen de disco y arrastra Pushfold a Aplicaciones |
| **Linux** (x64) | [Pushfold-1.0.0-x86_64.AppImage](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) · [pushfold_1.0.0_amd64.deb](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | Haz ejecutable el AppImage o instala el .deb |

**Requisitos del sistema:** un sistema de 64 bits, 4 GB de RAM y unos 100 MB de espacio en disco. No hace falta conexión a internet después de la descarga. Las sumas de verificación están en `SHA256SUMS.txt` en la [página de versiones](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest).

<a id="quick-start"></a>
## Inicio rápido

1. **Escribe la mesa.** Los stacks en orden de acción, empezando por el primer jugador que aún tiene que actuar; marca cuál eres tú. Pon las ciegas y elige los pagos.
2. **Elige tus dos cartas.** La respuesta y el rango aparecen al instante.
3. **Para estudiar un call,** abre *Call*, marca al jugador que fue all-in y lee CALL o FOLD. Pulsa Ctrl+S para guardar una situación.

<a id="compare"></a>
## Pushfold frente a otras calculadoras

Son buenas herramientas, y varias son más profundas que Pushfold. La tabla refleja lo que mejor entendemos en el momento de escribir esto (finales de 2026); los productos cambian, así que revisa sus propias páginas. Un ✅ significa que estamos seguros; "—" significa que no estamos seguros o no lo sabemos.

| | Pushfold | ICMIZER | HoldemResources Calculator | SnapShove |
|---|---|---|---|---|
| Rangos push/fold con ICM | ✅ | ✅ | ✅ | ✅ |
| App de escritorio para Windows | ✅ | — | ✅ | — |
| Versiones para macOS y Linux | ✅ | — | — | — |
| Funciona sin conexión | ✅ | — | — | — |
| Código abierto | ✅ | — | — | — |
| Future game / modelos más profundos | no | — | — | — |
| Respuesta de una palabra, pantalla sencilla | ✅ | — | — | — |
| Precio | gratis | de pago (algo de uso gratis) | de pago | de pago |

Si un modelo push/fold de un solo caller se te queda corto, esas herramientas son el siguiente paso.

<a id="use-cases"></a>
## Para quién es

**Estudio de la burbuja de SNG.** Quedan cuatro, cobran tres, hay un stack corto en la mesa: la situación donde más falla la intuición del chip EV. Escríbela y mira cómo se encoge el rango.

**Deberes de Spin & Go y hyper-turbo.** Stacks cortos desde la primera mano, pagos de ganador se lo lleva todo o muy concentrados arriba. Pushfold muestra cuánto se abre el rango cuando no hay burbuja.

**Mesas finales de MTT y juego con stack corto.** Hasta nueve jugadores y nueve puestos pagados; escribe los pagos reales como importes.

**Burbujas de satélite.** El preajuste de plazas iguales muestra por qué un stack grande tira casi todo cuando una eliminación más le da plaza a todos.

**Revisar una tabla.** Las tablas Nash impresas suponen chip EV y una única situación fija. Pushfold responde para los stacks que tenías de verdad.

**Coaches y grupos de estudio.** *Copy as text* convierte una situación en un bloque corto que puedes pegar en un hilo de foro o en una clase.

<a id="faq"></a>
## Preguntas frecuentes

<details>
<summary><b>¿Pushfold es gratis?</b></summary>

Sí. Pushfold es gratis y de código abierto con licencia MIT. No hay versión de pago, ni cuenta, ni publicidad.
</details>

<details>
<summary><b>¿Qué es una calculadora push/fold?</b></summary>

Una calculadora push/fold te dice si ir all-in o tirar con un stack corto, y qué manos lo hacen. Supone que cada jugador solo puede ir all-in o tirar, algo muy parecido a como juegan los buenos jugadores con unas 15 ciegas grandes o menos. Pushfold añade el ICM, así que la respuesta depende de los pagos además de las fichas.
</details>

<details>
<summary><b>¿Qué es el ICM en el póker?</b></summary>

El ICM, Independent Chip Model, convierte los stacks de un torneo en partes del bote de premios. Pushfold usa el método Malmuth-Harville: tu probabilidad de ganar es tu parte de las fichas, y las probabilidades de los puestos más bajos salen de quitar a los posibles ganadores uno por uno. Con 5,000 / 3,000 / 2,000 fichas y $1,000 pagados 50/30/20, los stacks valen $383.93 / $327.50 / $288.57.
</details>

<details>
<summary><b>¿Los rangos son rangos de equilibrio de Nash?</b></summary>

Son rangos de equilibrio push/fold bajo ICM con aproximación de un solo caller, hallados por fictitious play sobre las 169 clases de manos. Las manos que el equilibrio mezcla se muestran como fold. Los rangos de este README salen del modelo de diseño y son ilustrativos; el motor de la versión publicada puede diferir en una o dos manos en los bordes.
</details>

<details>
<summary><b>¿Qué significa "aproximación de un solo caller"?</b></summary>

Significa que Pushfold supone que, cuando un jugador paga tu all-in, todos los que quedan detrás tiran. Los all-in a tres bandas existen, pero son raros con stacks cortos, y modelarlos haría más lenta cada respuesta para un cambio muy pequeño en el rango.
</details>

<details>
<summary><b>¿Por qué Pushfold dice fold cuando una tabla Nash dice shove?</b></summary>

Porque la mayoría de las tablas son de chip EV: suponen que las fichas son dinero. En una burbuja, perder fichas cuesta más equity de premios de la que ganarlas aporta, así que el rango con ICM es más cerrado. En la situación 1 de arriba, el cutoff va all-in con el 31% si el ganador se lo lleva todo y con el 24% con 50/30/20.
</details>

<details>
<summary><b>¿Puedo usar Pushfold mientras juego?</b></summary>

No. Pushfold es una herramienta de estudio para después de jugar. Nunca lee un cliente de póker ni una mano en juego; cada situación la escribes tú. La mayoría de las salas de póker consideran una calculadora usada durante una mano como asistencia en tiempo real (real-time assistance) y la prohíben, así que cierra Pushfold antes de sentarte en una mesa con dinero real. Las reglas de cada sala son distintas y cambian; lee las reglas de tu sala (en el momento de escribir esto, finales de 2026).
</details>

<details>
<summary><b>¿Sirve para cash games?</b></summary>

En parte. Pon los pagos en "el ganador se lo lleva todo" y Pushfold te da rangos push/fold de chip EV, que es el modelo correcto para stacks de cash muy cortos. La mayoría de las decisiones de cash no son push/fold, y para esas es la herramienta equivocada.
</details>

<details>
<summary><b>¿Cuántos jugadores y puestos pagados admite?</b></summary>

De 2 a 9 jugadores y hasta 9 puestos pagados, con stacks en ciegas grandes o en fichas y un ante opcional que paga la ciega grande o todos.
</details>

<details>
<summary><b>¿Dónde se guardan mis situaciones?</b></summary>

En tu computadora, en un único archivo SQLite local (`pushfold.db`). No se sube nada, no hay cuenta ni telemetría. La única petición de red es la comprobación de actualizaciones, que puedes desactivar.
</details>

<details>
<summary><b>¿En qué se diferencia Pushfold de ICMIZER o HoldemResources Calculator?</b></summary>

Pushfold es gratis, de código abierto, funciona sin conexión y es sencillo a propósito: una situación, una respuesta, un rango. Herramientas de pago como ICMIZER y HoldemResources Calculator ofrecen modelos más profundos, por ejemplo la simulación de future game; si los necesitas, úsalas.
</details>

<a id="roadmap"></a>
## Hoja de ruta

- [x] Shove / fold y call / fold con ICM (Malmuth-Harville)
- [x] De 2 a 9 jugadores, antes, preajustes de pagos y pagos propios
- [x] Situaciones guardadas y Copy as text
- [ ] Pagos con bounty (PKO)
- [ ] Un modo de preguntas creado a partir de tus situaciones guardadas
- [ ] Interfaz en español, árabe, hindi, chino simplificado y tailandés
- [ ] Paquetes para winget, Homebrew y Flathub

<a id="built-with"></a>
## Hecho con

Tauri 2 con un núcleo en Rust para el ICM y el solver de equilibrio, SQLite para las situaciones guardadas y una interfaz en TypeScript. El diseño fuente de cada pantalla está en [`design/`](design/DESIGN.md).

<a id="contributing"></a>
## Contribuir

La contribución más útil es una situación en la que la respuesta de Pushfold parezca incorrecta, con la entrada completa. Empieza por [CONTRIBUTING.md](CONTRIBUTING.md). Los reportes de seguridad van por [SECURITY.md](SECURITY.md). Los cambios están en [CHANGELOG.md](CHANGELOG.md).

<a id="licence"></a>
## Licencia y avisos

Pushfold se publica con la [licencia MIT](LICENSE).

Pushfold no está afiliado a PokerStars, GGPoker ni a ninguna sala de póker; los nombres pertenecen a sus dueños. ICMIZER, HoldemResources Calculator y SnapShove se mencionan solo para comparar y pertenecen a sus dueños.

Pushfold es una ayuda para estudiar, no una garantía de resultados. El ICM y los rangos de equilibrio son modelos con límites declarados; los rivales reales no juegan el equilibrio.

**Juega con responsabilidad.** Solo para adultos (18+). Juega dentro de límites que te puedas permitir. Hay ayuda gratuita: [BeGambleAware](https://www.begambleaware.org), [GamCare](https://www.gamcare.org.uk), 1-800-GAMBLER (EE. UU.). El póker online con dinero real está restringido o es ilegal en algunos países; Pushfold es para estudiar y para usarse donde sea legal.

<div align="center">

<sub>calculadora push fold · calculadora ICM · Nash push fold · burbuja SNG · tabla de shove · ICM sit and go · estrategia de stack corto · póker online · herramienta de póker gratis</sub>

</div>
