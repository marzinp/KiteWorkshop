# AtelierCV — ayuda

[Français](README.md) · [English](README.en.md) · **Español**

AtelierCV sirve para dibujar una cometa (armazón, vela, embridado) y calcular su forma: en
reposo, en vuelo con viento o en planeo.

**Lo más sencillo: en línea, sin descargar nada** —
[marzinp.github.io/KiteWorkshop](https://marzinp.github.io/KiteWorkshop). La última versión se abre
en el navegador (se recomiendan Chrome o Edge); el botón **Modelos** abre directamente una cometa de
la biblioteca (Eddy, Edo, Flare, Sled, Eclipse, Mouette…). Es lo más sencillo para descubrir la
herramienta, y una buena base para un diseño nuevo.

**O en su ordenador**: es **un solo archivo**, `AtelierCV_v681.html`, que se abre en un navegador
reciente, sin instalar nada. Los modelos están en la carpeta **`Modeles/`**: botón **Abrir**, luego
el archivo `.json`.

> **Una herramienta en desarrollo.** AtelierCV sigue evolucionando y sus resultados **no son
> fiables tal cual**: dan **pistas** (tendencias, comparaciones entre variantes, sentido de una
> corrección), que hay que confirmar en la realidad. Sus principales límites:
> - **el flujo de aire solo se simula a modo de prueba**: el vuelo con viento usa un modelo
>   simplificado de superficie sustentadora, sin entrada en pérdida real, capa límite, turbulencia
>   ni estela; el túnel de viento integrado simula el flujo, pero sigue en prueba (ver «Estado de cada parte»);
> - **todavía no gestiona las estructuras totalmente flexibles** (parafoils, cajones): la presión
>   interior de los cajones existe, pero no está validada;
> - la tela, el armazón y el viento siguen siendo modelos: rozamiento, costuras, dobladillos,
>   conectores y tejidos reales son aproximados.

En todas partes, el pequeño **ⓘ** explica un ajuste; la mayoría de los valores se ajustan con un
cursor, y un clic en el valor permite escribirlo (más allá de los límites del cursor si hace falta).

La interfaz existe en francés, inglés y español (elección en la cabecera).

## Estado de cada parte

**Sólido** — se puede usar con confianza, dentro de los límites anteriores:
- dibujo por planos, simetría, «Verificar la cometa» y «Simetrizar», paneles y costuras, corte de varillas y uniones;
- forma en reposo: armazón, tela, cables y bridas;
- patrones planos (.dxf), informe de cálculo, biblioteca de materiales.

**Delicado** — funciona en la mayoría de los modelos, hay que mirar los resultados con atención:
- vuelo con viento: en una cometa flexible, la forma y la orientación pueden oscilar sin fijarse
  («équilibre oscillant»: el veredicto se basa en la media), o el acoplamiento puede fallar
  («tours alternés»: resultado aproximado);
- sondas de estabilidad (cabeceo, alabeo, guiñada);
- vuelo planeado y su optimización;
- cálculo en GPU: más rápido, pero algunos modelos (cola larga, Dazzle) son más seguros en el procesador.

**Experimental** — una pista, no una medida:
- túnel de viento integrado: bien probado para la fuerza de una cola (Dazzle, Kiteman); los
  intercambios de presión para una cometa sin cola siguen en prueba;
- cola aproximada con cintas (sin tarjeta gráfica compatible): a ± 25 % del túnel de viento;
- presión interior de los cajones; exportación a FluidX3D;
- intercambios con PanelSearch (todavía poco probados).

## La pantalla

- **A la izquierda — Dibujo**: las capas, las herramientas, los ajustes de lo seleccionado.
- **En el centro — Cálculo**: las condiciones de cálculo, el botón **Calcular**, y luego los
  resultados (tensiones, esfuerzos en tubos y cables, masas, viento, consejos).
- **A la derecha — las vistas**: el dibujo plano (Superior, Frontal, Lateral) y la vista 3D, que
  muestra el resultado (colores = tensión de la tela; tubos azules en compresión, rojos en tracción).

Arriba: Nuevo, Abrir, Guardar (.json), exportaciones (patrones planos en DXF, informe de cálculo
en HTML, lista de materiales), la biblioteca, el idioma, el tema, Deshacer (Ctrl+Z).

## Dibujar

Se trabaja en una capa a la vez; las demás siguen visibles y sirven de enganche.

| Capa | Herramientas |
|---|---|
| **Armazón** | Varilla (tubo, junco o sable plano), Cable, Línea de construcción |
| **Embridado** | Brida / línea, Cola, Lastre |
| **Velamen** | Forma (un clic por vértice), Círculo, Costura (corte en paneles), Unión (vela ↔ armazón), Montar |

- **Planos**: Superior = plano XY, vela vista desde el lado de las bridas, frente de la cometa
  arriba; Frontal = vista desde delante; Lateral = perfil. Z es vertical.
- **Puntos**: un punto compartido por varios elementos se convierte en un **nodo** (conector).
  Seleccionarlo para elegir su tipo: **rígido** (soldado), **rótula**, **corredera** (el elemento
  que lo atraviesa se desliza en él, como en un manguito) o **libre**. Un nodo también puede ser
  **Punto fijo** (anclaje al suelo) o la **Anilla** (donde se ata la línea).
- **Bordes de vela**: dobladillo, funda sobre una varilla, o borde unido a un cable.
- **Simetría**: se dibuja el lado izquierdo (X negativa) y el lado derecho lo sigue. El botón
  **Simetrizar** reconstruye el lado derecho de un dibujo existente.
- **Aislar**: mostrar una sola forma para retocarla, en su propio plano si está inclinada.
- **Varillas**: material y sección de la biblioteca, **sobrelongitud** (pretensado), **Recta en
  reposo** (desmarcada: la curva dibujada es su forma libre), y **sujeción en la tela**: solo en los
  extremos (con o sin rótulas: separador, whisker), en los nudos intermedios, en apoyo (lado
  intradós o extradós, tela enganchada o no), en vaina abierta (en un extremo o en ambos), en vaina
  cerrada (sable: la sobrelongitud tensa la tela).
- **Velas**: tejido (biblioteca), patrón, agujeros y refuerzos; casilla **Quilla** (fuera del
  cálculo en reposo) y casilla **Cajón** (parafoil: piel inflada por la presión interior).

## Ratón y teclado

Los mismos gestos valen en la vista de dibujo y en la vista 3D.

| Gesto | Efecto |
|---|---|
| **Clic** | seleccionar una forma entera, sea cual sea su capa (la capa activa va primero, luego cambia a la de la forma); con una herramienta, colocar un punto (se engancha a los puntos, puntos medios y trazados cercanos) |
| **Arrastrar** una forma seleccionada | moverla (las formas enganchadas a sus nudos la siguen; si su familia está oculta, siguen visibles en punteado mientras la forma esté seleccionada) |
| **Tiradores** del marco de selección | cuadrados: escalar (esquina: proporcional, lado: una dirección, desde la esquina o el lado opuesto); **otro clic** sobre la forma: rotación en las esquinas (Mayús: de 15° en 15°), inclinación en los lados, centro de rotación desplazable (imantado a los puntos). Solo vistas planas; una forma en el eje solo gira en la vista Lateral |
| **Clic** en un nudo (cuadradito gris) | seleccionarlo para ajustarlo (unión, punto fijo, anilla, empalme); otro clic: forma siguiente. Para moverlo: doble clic en una de sus formas y luego arrastrarlo (las formas que lo comparten lo siguen) |
| **Flechas X, Y del gizmo** (abajo a la izquierda del marco) | mover la selección a lo largo de un solo eje; flecha punteada: en profundidad |
| **Arrastrar sobre el fondo** o sobre una forma no seleccionada | desplazar la vista |
| **Ctrl+arrastrar** (Cmd en Mac) | ventana de selección: de izquierda a derecha = formas completamente dentro, de derecha a izquierda = formas tocadas |
| **Ctrl+clic** | añadir o quitar de la selección; en edición de puntos: seleccionar varios puntos |
| **Doble clic** sobre una forma | editar sus puntos (tiradores de curva incluidos); **Esc** o un clic en el fondo para terminar (arrastrar en el fondo desplaza la vista sin salir). Los nudos (puntos compartidos) son cuadrados, los puntos de control círculos. Arrastrar el trazado: la curva se deforma para pasar por el ratón. Un punto puede ser anguloso (Casser), suave o simétrico (tiradores de igual longitud) |
| **Doble clic**, en edición de puntos | sobre un punto: quitarlo de esta forma (un nudo sigue en las demás); sobre el trazado: añadir un punto (en un cruce: nudo común a los dos trazados). Solo doble clic rápido: un segundo clic más lento retoma el punto |
| **Clic derecho** (sin arrastrar) | sobre un borde de vela: su menú (dobladillo, funda, cable, costura); durante un trazado: cancelarlo |
| **Alt** pulsado | sin imán (punto colocado libremente); **Alt+clic**: la forma de debajo |
| **Arrastrar con clic derecho** | girar (vista 3D y perspectiva) o desplazar la vista (vistas planas) |
| **Mayús+clic derecho**, **botón central** o **Espacio+arrastrar** | desplazar la vista |
| **Rueda** | zoom (hacia el cursor; en 3D hacia la cruz naranja, el pivote) |
| **Doble clic en el fondo** | reencuadrar la cometa (durante el trazado de una forma: cerrarla) |
| **F** | colocar el pivote en la selección o en el punto bajo el ratón |
| **Mayús** al arrastrar la flecha de profundidad | movimiento fino (÷ 10) |

| Tecla | Efecto |
|---|---|
| **Ctrl+Z** / **Ctrl+Y** | deshacer / rehacer |
| **Supr** | borrar la selección |
| **Esc** | terminar la edición de puntos, cancelar el trazado en curso, vaciar la selección, salir de Aislar |
| **Intro** | cerrar la forma en curso (3 vértices como mínimo) |
| **Cifras** durante un trazado | escribir una longitud exacta, luego Intro |
| **Flechas** | mover la forma seleccionada o, en edición de puntos, el punto seleccionado (1 mm, Mayús: 10 mm, sin imán) |
| **D** | duplicar la selección |
| **V** selección · **U** varilla · **B** cable · **L** línea · **R** brida · **T** forma · **O** círculo · **C** costura | elegir la herramienta |

## Verificar antes de calcular

**Verificar la cometa** (arriba del marco Dibujo) enumera lo que impediría un cálculo correcto: puntos sin unir, cables que
pasan por un punto suelto, patrones incoherentes, sables acodados, nombres repetidos… La mayoría
de las líneas tienen un botón que lo corrige (Unir, Recortar sobre el armazón, Alinear, Renombrar…).

## Calcular

Elegir las condiciones en el centro, luego **Calcular**:

- **En reposo (en el suelo)**: la forma bajo el solo pretensado (sobrelongitudes, tensión de los
  cables). Las quillas quedan excluidas. Una cometa sin armazón (parafoil) no tiene forma en reposo.
  La forma en reposo obtenida se guarda en el archivo: el cálculo siguiente parte de ella.
- **Sujeta por la línea (tiro)**: un tiro repartido sobre la tela, opuesto a la línea.
- **En vuelo, viento de frente horizontal**: el viento real (velocidad en km/h); la cometa
  encuentra su orientación al extremo de su línea, luego su forma bajo el viento, vuelta tras
  vuelta. Los resultados dan la calidad del vuelo, un consejo de embridado y la estabilidad
  (guiñada, alabeo, cabeceo). Opciones: peso, colas, resistencia de las bridas.
- **Planeo (sin línea)**: la actitud en la que la cometa planea estable, su velocidad, su
  pendiente y su fineza (rozamiento de la tela ajustable), la polar, el mejor planeo y el
  **centrado**: cuánto desplazar el centro de gravedad, y qué masa de lastre poner en el morro o
  atrás. El botón **Optimizar el planeo** ajusta la masa del lastre (el único, o el marcado «A optimizar») con
  cálculos de planeo reales, intento tras intento, hasta la mejor fineza en planeo estable; los
  demás lastres (por ejemplo el peso de la línea en la anilla) quedan fijos. Si el lastre cuelga de la anilla,
  una segunda pasada desliza la anilla a lo largo de la brida, con la masa fija. El dibujo solo cambia
  con «Aplicar».

**Perfil de cálculo**: Estimación (rápido, malla gruesa) o Estándar. En caso de duda
sobre un resultado, repetir el cálculo en Estándar.

El cálculo es un modelo: la tela y el armazón se calculan bien; el aire, de forma simplificada
(sin entrada en pérdida ni capa límite). Sirve sobre todo para **comparar variantes** y para
encontrar **en qué sentido corregir** (tensión, embridado, centrado).

## Cómo calcula

- **El modelo.** Cada vela se corta en pequeños triángulos (la *malla*; cuanto mayor es la
  finura, más pequeños son). La tela tiene su propia rigidez en urdimbre, en trama y al bies, y no
  resiste la compresión (forma pliegues); tiene además una pequeña rigidez a la flexión, como una
  hoja de papel (ajustable por tejido, medible con el ensayo del voladizo), que cuenta sobre todo en
  los planeadores ligeros poco tensos. Tubos y sables son vigas (tracción, compresión, flexión,
  torsión); cables, bridas y dobladillos solo trabajan a tracción. Los conectores lo unen todo según
  su tipo.
- **La búsqueda del equilibrio (relajación dinámica).** El cálculo mueve todos los nodos paso a
  paso, como un objeto que se suelta y se amortigua, hasta que las fuerzas se anulan en todas
  partes. Cada paso es una **iteración**.
  - **Tolerancia**: el desequilibrio de fuerza aceptado al final, referido a los esfuerzos de la
    cometa (0,001 = 0,1 %). Más pequeña = más exacto, pero más largo.
  - **Iteraciones máx.**: el cálculo se detiene ahí si no ha terminado («no convergido»).
  - **Inicio de pandeo**: un defecto inicial mínimo, para que un tubo demasiado comprimido pandee
    del lado correcto en vez de quedarse recto en equilibrio inestable; una sonda comprueba luego
    que ningún tubo se ha quedado recto por encima de su carga de pandeo.
  - **Masas aligeradas**: un ajuste del cálculo que acelera la convergencia; no cambia el resultado.
- **El viento (método de anillos de vórtice).** La superficie se corta en paneles, cada uno con
  un vórtice; de ellos se deduce la presión en cada panel, y así la sustentación, la resistencia
  inducida y el centro de presión. La presión sigue a la tela cuando se deforma y se actualiza con
  regularidad (*frecuencia del acoplamiento*). La entrada en pérdida se aproxima panel por panel.
  El vuelo con viento alterna: orientación de la cometa al extremo de su línea, luego forma bajo
  el viento, hasta que nada se mueve de una vuelta a la siguiente.
- **El planeo.** Para cada actitud, el momento del aire respecto al centro de gravedad; el planeo
  estable está donde se anula devolviendo la cometa. La velocidad es aquella en la que el aire
  sostiene el peso; la pendiente viene de la resistencia (inducida + rozamiento estimado).
- **Procesador o tarjeta gráfica.** El cálculo funciona normalmente en el procesador, aparte,
  para que la página siga utilizable. **Cálculo en GPU** lo confía a la tarjeta gráfica (navegador
  compatible con WebGPU): mismas ecuaciones, más rápido en modelos grandes. De una máquina a otra,
  el número de iteraciones y la última cifra de los resultados pueden variar un poco.
- **Forma en reposo guardada.** El resultado en reposo se guarda en el archivo; mientras la cometa
  no cambie (salvo las bridas), el cálculo siguiente parte de él y termina rápido.

## Líneas de trabajo

- En las cometas celulares (Cody), el centro de presión calculado depende de la finura de la
  malla: buscar la causa.
- Una verdadera medida de estabilidad para las cometas que vuelan en movimiento (bebean balinés,
  colas largas): amortiguamiento, ciclos.
- Una presión que siga la cola durante una vuelta, en lugar de estar congelada.
- La comparación con medidas reales.

**Colaborar.** La herramienta se desarrolla en un repositorio privado. Los colaboradores son
bienvenidos, a petición: escríbanme por GitHub o Facebook.

## Después del cálculo

- **Tensar los cables**: acorta los cables flojos hasta la tensión deseada.
- **Patrones planos (.dxf)**: el corte de cada panel, listo para cortar.
- **Informe de cálculo (.html)**: todos los resultados y la vista 3D, con el archivo de la cometa
  incluido (se puede recuperar desde el informe).
- **PanelSearch**: envía una vela a la herramienta compañera PanelSearch, para buscar su panelado.

## Túnel de viento integrado (prueba)

AtelierCV tiene su propio túnel de viento (integrado en el archivo de AtelierCV): calcula el
aire alrededor de la tela en la tarjeta gráfica (navegador compatible con WebGPU) y se abre junto al dibujo.
- **Cometa con cola** (cola ajustada en «soufflerie»): «Calculer» envía la cometa, el túnel mide la fuerza de la cola
  que flamea y AtelierCV la aplica en sus enganches durante el vuelo con viento. Es el uso más probado (Dazzle,
  Kiteman). Sin tarjeta gráfica compatible, la cola se aproxima con cintas.
- **Cometa sin cola**: «Envoyer à la soufflerie», o «Échanges de pression avec la soufflerie» para rehacer el vuelo
  con la presión medida hasta que las fuerzas se estabilicen. Todavía experimental.
- Resolución según el perfil de cálculo: 32 celdas en Estimación, 48 en Estándar.

## Túnel de viento virtual FluidX3D

FluidX3D es un simulador de flujo de aire que funciona en la tarjeta gráfica, escrito por Moritz Lehmann
(https://github.com/ProjectPhysX/FluidX3D). Es gratuito para uso personal, educativo o de investigación pública;
el uso comercial o militar está prohibido (ver LICENSE.md en FluidX3D). AtelierCV no lo incluye: hay que instalarlo
y compilarlo una sola vez. Después, cada cometa pasa por el túnel sin recompilar.

### Lo que hace falta

- Una tarjeta gráfica compatible con OpenCL (NVIDIA, AMD o Intel) con su controlador al día; se aconsejan 4 GB de memoria gráfica o más.
- Windows: Visual Studio Community (gratuito), con la carga de trabajo «Desarrollo para el escritorio con C++».
- Linux: g++, make y el controlador OpenCL de la tarjeta (paquete ocl-icd-opencl-dev, más el controlador del fabricante).

### Instalación (una vez)

1. Descargar FluidX3D: en su página de GitHub, botón «Code» y luego «Download ZIP», y descomprimir.
2. En AtelierCV: **Alt + clic** en Exportar → «Túnel de viento FluidX3D (.stl)». Además de los archivos de la cometa,
   se obtiene el ajuste `atelier_fluidx3d.cpp` y esta guía.
3. Abrir `FluidX3D/src/setup.cpp`. Contiene una serie de ejemplos `void main_setup()`, todos entre `/*` y `*/`
   salvo uno: comentar también ese, y pegar todo el contenido de `atelier_fluidx3d.cpp` al final del archivo.
4. Abrir `FluidX3D/src/defines.hpp`:
   - comentar (añadir `//` delante): `#define BENCHMARK`
   - activar (quitar el `//` delante): `#define FP16S`, `#define EQUILIBRIUM_BOUNDARIES`, `#define SUBGRID`,
     `#define FORCE_FIELD`, `#define INTERACTIVE_GRAPHICS`
5. Compilar:
   - Windows: abrir `FluidX3D.sln` en Visual Studio, elegir «Release» y luego Depurar → Iniciar sin depurar (Ctrl + F5).
   - Linux: en `make.sh`, elegir la línea de compilación «with X11» (ventana interactiva) y ejecutar `./make.sh`.

En el primer arranque, FluidX3D todavía no encuentra ninguna cometa: es normal.

### Para cada cometa

1. En AtelierCV, calcular la forma, de preferencia en vuelo con viento, y luego Exportar → «Túnel de viento FluidX3D (.stl)» (clic simple).
2. Copiar `atelier_soufflerie.txt` en `FluidX3D/stl/` (crear la carpeta si falta), sustituyendo el anterior. Este archivo único contiene los ajustes, y después la vela y el armazón.
3. Volver a lanzar FluidX3D (`FluidX3D.exe` en `FluidX3D/bin/`, o Ctrl + F5 en Visual Studio). No hace falta recompilar.

En la ventana: P arranca o pausa, H muestra la ayuda de las teclas, las teclas 1 a 7 cambian la vista
(líneas de corriente, torbellinos…). La consola muestra con regularidad el arrastre, la sustentación y sus coeficientes.

### Ajustes al principio de atelier_soufflerie.txt (sin recompilar)

- `n`: finura, en celdas a lo largo de la cometa (75 por defecto). La memoria crece como n³, el tiempo de cálculo como n⁴ aproximadamente.
- `amont`, `aval`, `largeur`, `hauteur`: tamaño del túnel en longitudes de la cometa — delante, detrás, anchura, altura (1, 2,5, 2,5, 2,5).
  Dejar al menos 1 delante.
- `d`: número de dominios, para forzar la división de la malla (si no, se calcula según la tarjeta gráfica).

### Leer los resultados

- Comparar sobre todo en relativo (dos ajustes de una misma cometa): a estos tamaños, los valores absolutos siguen siendo aproximados.
- Los tubos se engruesan para que la malla los vea: su arrastre está sobreestimado.
- Las bridas no están en el túnel: sumar su arrastre, dado por AtelierCV («Resistencia y peso de las bridas»).

## Biblioteca

Materiales, tubos y varillas, cables, tejidos y perfiles de cálculo. Una **referencia** elegida
en un elemento puede modificarse después; **Aplicar la biblioteca al proyecto** actualiza los
elementos que la siguen. Las fichas personales nunca son sobrescritas por las nuevas fichas de
fábrica.

## Licencia

AtelierCV © 2026 Pierre Marzin, bajo licencia GNU GPL v3.0 (archivo `LICENSE`): libre de usar,
estudiar, modificar y compartir; toda versión modificada que se distribuya debe seguir bajo la
misma licencia, con sus fuentes y el nombre del autor. Las cometas que dibuje le pertenecen.
