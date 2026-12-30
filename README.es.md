# Brick Studio

[English](README.md) · [Français](README.fr.md) · **Español**

Editor 3D para ensamblar ladrillos, crear tus propios modelos y obtener de ellos unas
instrucciones de montaje y la lista de piezas que pedir. Funciona en Linux, Windows y macOS,
en español, inglés y francés.

**➜ [Descargar la última versión](https://github.com/lkuuluF24/brick-studio-releases/releases/latest)**

![Brick Studio: biblioteca de piezas, escena 3D, pasos de montaje e inventario](docs/es/editor.png)

## Instalación

| Sistema | Archivo |
|---|---|
| Linux | `…-linux-amd64.deb` (`sudo apt install ./Brick-Studio-….deb`) o `…-linux-x86_64.AppImage` (hacerlo ejecutable y lanzarlo) |
| Windows | `…-win-x64.exe` (instalador) o `…-win-x64.zip` (versión portátil) |
| macOS | `…-mac-arm64.dmg` (Apple Silicon) o `…-mac-x64.dmg` (Intel) |

En el primer inicio, la aplicación descarga la biblioteca de piezas 3D
[LDraw](https://library.ldraw.org) (≈ 130 MB, sin cuenta ni clave), una sola vez. Después
funciona sin conexión.

**Actualizaciones** (desde la versión 0.1.9): al iniciar, la aplicación comprueba si hay una
versión más reciente y lo avisa; **Acerca de** muestra el estado y un botón de actualización.
Con el instalador de Windows y la AppImage de Linux, la nueva versión se descarga y se instala
al reiniciar; en macOS, con el paquete `.deb` o el zip, el botón abre la página de descarga.

Los instaladores no están firmados:
- **Windows**: SmartScreen → «Más información» → «Ejecutar de todas formas».
- **macOS**: si la aplicación aparece como «dañada», ejecuta
  `xattr -cr "/Applications/Brick Studio.app"` y luego ábrela.

## Funcionamiento

La pantalla tiene tres zonas: la **biblioteca** de piezas y la paleta de colores a la
izquierda, la **escena 3D** en el centro, los **pasos de montaje** y el **inventario** a la
derecha. El menú **Brick Studio ▾**, arriba a la izquierda, reúne Nuevo, Abrir, Guardar, las
instrucciones, la pantalla completa, el **idioma** (FR / EN / ES) y «Acerca de» (versión
instalada, enlace a las nuevas versiones).

### Elegir y colocar una pieza

- La biblioteca contiene más de 20 000 piezas, ordenadas por familias: ladrillos, placas,
  tiles, ladrillos inclinados, Technic… En cada familia, las piezas básicas se ordenan por
  tamaño (1×1, 1×2, 1×3…) y después vienen las variantes. Las piezas impresas están ocultas
  por defecto (casilla «impresas»).
- La búsqueda acepta un número de pieza (`3001`), un nombre (`brick 2 x 4`) o una palabra
  clave.
- Elige un color en la paleta: «existentes» solo muestra los colores en los que la pieza se
  fabrica realmente. Los colores que usas pasan al principio de la paleta; al abrir un
  modelo, sus colores se ordenan del más usado al menos usado.
- Haz clic en una pieza: sigue al ratón, en transparencia, ajustada a las espigas. Apunta a la
  **parte superior** de una pieza para encajarla encima, a la **inferior** para engancharla
  debajo, a un **lado** para ponerla al lado. Clic = colocar (tantas veces como quieras);
  `R` = girar 90°; `Esc` o clic derecho = parar. Una pieza roja no se puede colocar ahí.
- La pieza encaja en las **espigas reales** de la pieza a la que apuntas, aunque esté girada
  (sujeta por un eje), desplazada media espiga (placa «jumper») o tenga espigas en un lado:
  la pieza nueva se tumba entonces sobre ellas, y `R` la gira alrededor de la espiga.
- Un clic en la paleta **cambia el color** de la selección. El cuentagotas (a la izquierda de
  «Color», tecla `I` o `Alt+clic` en una pieza) toma el color de una pieza.
- ☆ junto a una pieza la añade a tus **favoritas**: «★ Favoritas» y «Recientes» están al
  principio de la lista de familias.
- **Sustituir** (o `Alt+clic` en la biblioteca) cambia las piezas seleccionadas por la próxima
  pieza que elijas, sin moverlas.
- O **arrastra** una pieza de la lista hasta la escena: se coloca al soltarla (si la sueltas
  en otro sitio, no se coloca nada).
- Arrastra en el vacío para girar la vista, rueda del ratón para el zoom.
- `F` inclina la pieza 90° hacia delante (`Mayús+F`: de lado; dos veces: boca abajo). Sin
  ninguna pieza colocándose, `F` inclina la selección en su sitio.

### Trabajar por debajo: suelo y vista volteada

- El suelo es solo una referencia: no bloquea nada, así que puedes enganchar piezas bajo el
  modelo, incluso por debajo de la altura 0. Su cuadrícula crece con el modelo. Visto desde
  abajo, se vuelve casi transparente.
- **Voltear** (arriba a la derecha de la escena) pasa la cámara bajo el modelo, boca abajo,
  como si le dieras la vuelta en la mano; las piezas no se mueven. Apunta a la parte inferior
  de una pieza para enganchar otra. Un segundo clic devuelve la vista al derecho.
- **Al suelo** vuelve a poner el modelo en el suelo: su punto más bajo vuelve a la altura 0.

### Technic: ejes, pines y agujeros

![Un eje atraviesa dos ladrillos Technic con un engranaje en su extremo; un segundo eje lleva un conector en ángulo encajado en su punta](docs/es/technic.png)

- Un **eje** o un **pin** acercado a un agujero se alinea y entra en él; una pieza con
  agujero (engranaje, viga, conector, buje) acercada a un eje se ensarta en él. Un eje entra
  en un agujero redondo o en cruz, un pin solo en uno redondo.
- Una vez encajada, la pieza **se desliza a lo largo del eje** siguiendo al ratón, de media
  espiga en media espiga. `R` la gira alrededor del eje, `Mayús+R` pasa al siguiente agujero
  de la pieza (en un conector con varios agujeros, por ejemplo).
- Las colisiones se calculan con la forma real de las piezas: un eje puede atravesar un
  agujero abierto por los dos lados (ladrillo Technic, engranaje), pero se detiene en el fondo
  de un agujero cerrado (extremo de un conector, agujero ciego). Los desplazamientos con el
  teclado y los giros que meterían una pieza dentro de otra se rechazan.
- Una pieza colocada sujeta por un eje o un pin (aquí el conector rojo) puede después **girar
  alrededor de ese eje**, mostrado en naranja: selecciónala y pulsa `R` / `Mayús+R`, en pasos
  de 22,5° (agujero redondo) o 90° (eje en un agujero en cruz). O **arrastra el anillo
  naranja**: la selección gira en directo, de 5° en 5° (1° con `Mayús`, 90° para un eje en un
  agujero en cruz); al soltar se aplica, `Esc` cancela. Un anillo rojo indica una colisión.
- **Los engranajes se arrastran**: girar una pieza alrededor de su eje hace girar los
  engranajes rectos cuyos dientes engranan con los suyos, en sentido contrario y según la
  relación de dientes, junto con su grupo o las piezas caladas en el mismo eje en cruz, en
  cadena. Si un engranaje arrastrado está sujeto por el resto del modelo (eje calado en una
  viga…), el giro se rechaza. Los engranajes cuyo agujero en cruz está dibujado en cuatro
  cuartos (16 dientes) ya se insertan en los ejes.

### Barras, clips y bisagras

- Una **barra** (barra, asa de placa, antena…) llevada a un **clip** se engancha en él,
  centrada, y luego se desliza por el clip; un clip llevado a una barra se encaja en ella.
  Una barra también entra en una espiga hueca, en el tubo bajo una placa 1 × 2 o en la mano
  de una minifigura.
- **Bisagras**: el dedo simple de una bisagra de clic se aloja entre los dos dedos de la otra
  mitad; las placas con bisagra clásicas encajan 2 dedos en 3.
- Una pieza sujeta por una barra o una bisagra gira a su alrededor, como en un eje Technic
  (`R` o el anillo naranja).

### Seleccionar, mover, agrupar

- Clic = seleccionar una pieza; `Ctrl+clic` añade o quita una; `Ctrl+A` = todas.
- `Mayús`+arrastrar en el vacío dibuja un **recuadro de selección** (`Ctrl` además: añade a la
  selección). `C` o un doble clic selecciona **todo lo que está unido** a la selección (piezas
  realmente encajadas, no solo colocadas una junto a otra).
- `Ctrl+C` / `Ctrl+X` / `Ctrl+V`: copiar / cortar / pegar; las piezas pegadas conservan su
  disposición y siguen al ratón.
- **Espejo** (`S`): coloca una copia simétrica de la selección; `Mayús+S` la invierte en su
  sitio. Las piezas que existen en versión izquierda y derecha (alas, pendientes) se cambian
  por su pareja.
- Arrastrar una pieza seleccionada la mueve con el resto de la selección; flechas del teclado
  = desplazar una espiga, `RePág` / `AvPág` = una placa más arriba / abajo; `D` = duplicar;
  `Supr` = eliminar.
- `Ctrl+G` **agrupa** la selección: el grupo se selecciona, se mueve y gira como un bloque.
  `Ctrl+Mayús+G` desagrupa.
- `Ctrl+Z` / `Ctrl+Y`: deshacer / rehacer. El botón ▾ de al lado muestra el **historial** de
  tus acciones: un clic en una de ellas vuelve a ese momento (y se puede volver hacia delante).

### Pasos de montaje e instrucciones

![Una página de las instrucciones: piezas del paso, piezas nuevas resaltadas](docs/es/instructions.png)

- Cada pieza colocada pertenece al **paso** actual. El panel de la derecha lista los pasos:
  «+ Paso» añade uno, las flechas pasan de uno a otro, y puedes mover la selección a otro
  paso.
- **Volver a dividir los pasos**: selecciona piezas y luego «Selección → nuevo paso
  siguiente» (tecla `E`): se crea un paso justo después del paso activo, las piezas pasan a
  él y los pasos siguientes se desplazan. Te quedas en el paso activo, así que puedes seguir
  dividiendo: ideal para retocar un modelo con demasiado pocos pasos.
- El botón **Instrucciones** genera las instrucciones de montaje: una portada, luego una
  página por paso con el recuadro de las piezas que añadir (miniaturas y cantidades) y la
  vista del modelo con las piezas nuevas resaltadas, y al final el inventario completo.
  **PDF / Imprimir** las exporta.
- **📷 Ángulo** (herramientas del paso activo) guarda la vista 3D actual como ángulo de las
  instrucciones para este paso y los siguientes; el 📷 de la lista devuelve la vista 3D a ese
  ángulo.
- **Subensamblaje**: márcalo en pasos consecutivos y las instrucciones los dibujan en un
  recuadro numerado («construye primero esto») en la página del paso donde se coloca el
  subensamblaje.
- **Voltear el modelo**: márcalo en un paso, y las instrucciones muestran en su página el
  pictograma «voltea el modelo» y luego dibujan el modelo volteado a partir de ese paso (hasta
  el siguiente paso marcado, que lo vuelve a poner al derecho).

### Inventario y pedidos

- El inventario cuenta las piezas por referencia y por color, con la referencia de elemento
  cuando existe.
- Exportaciones: **CSV**, lista **Rebrickable** y **BrickLink XML**, para importarlas en esas
  webs y encontrar o pedir las piezas. **Copiar → BrickLink** copia la wanted list y abre la
  página de importación de BrickLink: solo queda pegarla.
- Las piezas o colores sin equivalencia en esas webs se marcan con ⚠ en el inventario (se
  exportan con su número LDraw, a comprobar en la web).

### Archivos

Los modelos se guardan en formato LDraw `.mpd`, legible por otros programas LDraw (LDCad,
LeoCAD, Stud.io…). El nombre que das al archivo pasa a ser el nombre del modelo (título de
las instrucciones, nombre del PDF). **Abrir** lee un archivo `.mpd` o `.ldr`.

Los nombres de las piezas y de los colores proceden de los catálogos LDraw y Rebrickable, que
están en inglés: se quedan en inglés sea cual sea el idioma de la aplicación.

## Atajos

| Tecla | Acción |
|---|---|
| `Ctrl+N` / `Ctrl+O` / `Ctrl+S` | nuevo / abrir / guardar |
| `R` / `Mayús+R` | girar (90°, o alrededor del eje Technic) / sentido inverso, siguiente agujero |
| `F` / `Mayús+F` | inclinar 90° hacia delante / de lado |
| `Esc`, clic derecho | dejar de colocar, deseleccionar todo |
| `Ctrl+clic` | añadir a / quitar de la selección |
| `Mayús`+arrastrar | recuadro de selección |
| `C`, doble clic | seleccionar todo lo que está unido |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | copiar / cortar / pegar |
| `S` / `Mayús+S` | copia espejo / espejo en su sitio |
| `I`, `Alt+clic` | cuentagotas (tomar el color de una pieza) |
| `Ctrl+A` | seleccionar todo |
| `M` | mover la selección (sigue al ratón) |
| flechas | desplazar la selección una espiga |
| `RePág` / `AvPág` | subir / bajar la selección una placa |
| `D`, `Ctrl+D` | duplicar la selección |
| `Supr` | eliminar la selección |
| `E` | enviar la selección a un nuevo paso siguiente |
| `Ctrl+G` / `Ctrl+Mayús+G` | agrupar / desagrupar |
| `Ctrl+Z` / `Ctrl+Y` (o `Ctrl+Mayús+Z`) | deshacer / rehacer |
| `F11` | pantalla completa |

## Datos

- Piezas 3D: biblioteca [LDraw](https://library.ldraw.org) (CC BY 4.0).
- Categorías, colores y referencias: [Rebrickable](https://rebrickable.com).

Este repositorio solo contiene las versiones publicadas de la aplicación.
