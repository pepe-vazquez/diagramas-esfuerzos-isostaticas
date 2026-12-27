# Vigas y pórticos isostáticos planos

**Idiomas / Languages:** [Castellano](README.md) · [Galego](README.gl.md) · [English](README.en.md)

Aplicación web interactiva para calcular y dibujar las reacciones, las leyes de esfuerzos y los diagramas de axiles (N), cortantes (V) y momentos flectores (Mf) de estructuras isostáticas planas: vigas, vigas quebradas, pórticos y estructuras de barras. Muestra la resolución paso a paso, para que el estudiantado pueda comprobar un ejercicio resuelto a mano. Se ha preparado como herramienta de aprendizaje para la materia **Fundamentos Físicos para la Arquitectura 1** de la Escuela Técnica Superior de Arquitectura de A Coruña (Universidade da Coruña).

**Abrir la aplicación:** https://pepe-vazquez.github.io/diagramas-esfuerzos-isostaticas

La aplicación es un único archivo, `index.html`. No necesita instalación ni conexión a ningún servidor propio y funciona en cualquier navegador actual, en ordenador, tableta o móvil.

La versión actual (v.06.3) trabaja con **vigas rectas horizontales e inclinadas**, **vigas quebradas**, **pórticos** y **estructuras de barras** (ramificadas, con contornos cerrados, articulaciones completas o parciales y bielas), siempre que sean isostáticas y de barras rectas. Unidades: kN, m y kN·m.

## Qué permite hacer

- **Definir la estructura** con sus apoyos y cargas, en una lista o directamente en el dibujo:
  - Apoyos: móvil (también girado, con su ángulo), fijo, empotramiento, biela biarticulada inclinada y **articulación interna** (vigas Gerber). Se pueden colocar varias articulaciones.
  - Cargas: puntuales, repartidas uniformes y triangulares (creciente o decreciente), y momentos. Las cargas puntuales y repartidas pueden ser **inclinadas**: el ángulo α se mide desde la viga, de 0° a 180°, como en las bielas (90° es perpendicular a la viga), y el sentido se elige aparte.
  - Apoyos y cargas se arrastran en el dibujo, siempre dentro de la viga. Las cargas puntuales, el apoyo móvil y la biela se giran con un tirador; la reacción del apoyo móvil es perpendicular a su plano de apoyo. Las cotas se editan con un clic (y después con la rueda del ratón).
  - Para eliminar un apoyo o una carga, se pulsa ✕ en su fila de la lista o la tecla Supr con el elemento seleccionado.
  - **Deshacer y rehacer** con Ctrl+Z y Ctrl+Y (o Ctrl+Mayús+Z), o con los botones de la barra del dibujo. Cubre añadir, borrar, mover, girar y editar apoyos y cargas, cambiar cotas, cargar ejemplos y vaciar.
  - **Vista del dibujo:** botones − y + para alejar y acercar, arrastrar el fondo para desplazar y «Encuadrar» para volver a ver toda la estructura.
  - **Propuesta aleatoria:** carga al azar uno de los ejemplos para resolverlo.
  - Las cargas se nombran solas (P₁, P₂…, q₁, q₂…, M₁…). Las repartidas que se solapan se apilan.
- **Diagramas «a ojo»:** con los botones N, V y Mf se superponen sobre la viga, en línea fina, para ver por dónde va cada diagrama mientras se mueven las cargas.
- **Avisos de error:** la aplicación comprueba si la estructura es isostática, hiperestática o un mecanismo, y avisa de datos que faltan o están fuera de rango.
- **Reacciones paso a paso**, con un esquema junto a cada ecuación:
  - Primero, una ecuación por cada articulación interna (momento nulo con las fuerzas del lado que tenga menos incógnitas). Después, ΣM en el punto con más incógnitas, ΣF<sub>y</sub> y ΣF<sub>x</sub>.
  - En los esquemas, las reacciones aún desconocidas van en rojo y las ya calculadas en azul, con su valor. En las ecuaciones se sustituyen los valores ya conocidos.
  - El punto donde se toman momentos lo marca un **monigote verde** de pie sobre la viga, que mira hacia las fuerzas que considera.
  - La figura **Criterio positivo de signos** (→ +, ↑ +, giro antihorario +) acompaña al sólido libre y a cada tramo.
  - Comprobación con ΣM en otro punto.
  - Reacciones tras el cálculo y un esquema del sólido libre completo, con cargas, reacciones y cotas.
- **Leyes de esfuerzos por tramos:**
  - Cada tramo se resuelve por el lado que tiene menos fuerzas. Si es el derecho, la variable x′ se mide desde el extremo derecho y entonces dMf/dx′ = V.
  - Cada tramo muestra su intervalo, un esquema del tramo (con la sección, N, V y Mf en su sentido positivo al otro lado del corte, el monigote sobre la sección, la cota x, el intervalo y la resultante de cada repartida), el equilibrio del tramo (ΣFx = 0, ΣFy = 0 y ΣM en la sección = 0), las leyes despejadas en forma simbólica y numérica, y una tabla de valores.
  - En los tramos con carga repartida, la tabla incluye los puntos ¼, ½ y ¾ y el punto con V = 0, donde el flector es máximo o mínimo.
- **Diagramas de N, V y Mf**, con un esquema de la viga y sus cargas encima, alineado en x, y los valores (con unidades) en los puntos singulares y los extremos. Al pasar el cursor, un recuadro junto a él da los esfuerzos en cada sección; el cursor se imanta a los puntos singulares. Botones −, +, «Encuadrar» y «Ajustar al ancho» para la vista de los diagramas.
- **Vigas inclinadas** (desde la v.03): ver «Novedades de la v.03».
- **Vigas quebradas, pórticos y estructuras de barras** (desde la v.04): ver «Novedades de la v.04».
- **Exámenes históricos, deslizaderas y vínculo genérico** (desde la v.05): ver «Novedades de la v.05».
- **Estructuras articuladas (cerchas) y compuestas con parte articulada** (desde la v.06): ver «Novedades de la v.06» y «Novedades de la v.06.1».
- **52 ejemplos** para cargar, en un menú por familias (vigas, vigas quebradas, pórticos, estructuras compuestas y exámenes) con un esquema pequeño de cada estructura, entre ellos biapoyadas, ménsulas, vigas con voladizos, bielas, vigas Gerber, cargas triangulares, cargas inclinadas, vigas inclinadas (también bajando hacia la derecha), vigas quebradas, un arco triarticulado y una escalera.
- **Problemas de examen:** grupo de ejemplos con problemas de examen. Al cargarlos aparece lo que se pide en el problema.
- **Casos prácticos imprescindibles para la comprensión del tema:** biapoyada y ménsula con carga puntual y con carga repartida.
- **Conceptos y procedimientos básicos:** método de resolución, apoyos y grado de vínculo, reacciones, convenio de signos, grados de libertad e isostatismo, y relaciones entre leyes de esfuerzos (ley de carga, ley de flectores y forma de V y Mf según el tipo de carga).
- **Modo claro y oscuro.** La viga en curso se guarda en el navegador.

Los resultados deben revisarse con la documentación de la materia disponible en el campus virtual y en el equipo de Teams.

## Convenio de signos

- Reacciones supuestas: x hacia la derecha, y hacia arriba, momentos antihorarios positivos. Una reacción negativa tiene el sentido contrario al supuesto.
- Esfuerzos con las fuerzas de la izquierda de la sección: N = −ΣF<sub>x</sub>, V = −ΣF<sub>y</sub>, y Mf es el momento horario de esas fuerzas. Con las fuerzas de la derecha: N = ΣF<sub>x</sub>, V = ΣF<sub>y</sub>, y Mf es el momento antihorario.
- Diagramas: valores negativos (⊖) hacia arriba y positivos (⊕) hacia abajo. En pórticos y estructuras que encierran un espacio, los positivos se dibujan por dentro y los negativos por fuera.

## Criterio de resolución

La aplicación reproduce el cálculo que hace un estudiante a mano. Este criterio vale para vigas rectas e inclinadas, vigas quebradas, pórticos y estructuras compuestas, y no debe perderse en versiones futuras:

- **Si la distancia perpendicular del punto de momentos a la fuerza es directa, se usa.** Es directa si se lee en el dibujo sin calcular nada: la horizontal para una fuerza vertical, la vertical para una horizontal y, para una inclinada, la medida sobre la barra perpendicular a ella que las une (R·s).
- **Si no es directa, la fuerza (carga o reacción) se proyecta en x e y.** Cada componente se multiplica por su distancia: la vertical, por la horizontal, y la horizontal, por la vertical. No se usa una distancia que haya que sacar con un seno, un coseno o Pitágoras fuera de las barras.
- Lo mismo en la **comprobación final** y en los **tramos**. En los tramos, para N y V, las fuerzas se proyectan además sobre la barra (∥) y su perpendicular (⊥).
- Las reacciones se obtienen con ΣF<sub>x</sub>, ΣF<sub>y</sub> y ΣM; no se proyecta sobre otras direcciones.
- En los esquemas se dibujan las componentes de las fuerzas inclinadas, con el mismo texto que en la ecuación (R<sub>E</sub>·cos 60°, R<sub>E</sub>·sen 60°).
- **Todas las cotas y distancias, en metros con 2 decimales**: ecuaciones, esquemas, tramos y tablas.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `index.html` | La aplicación: HTML, estilos y código |
| `README.md`, `README.gl.md`, `README.en.md` | Este documento en castellano, gallego e inglés |
| `LICENSE` | Licencia MIT |

## Publicar una versión nueva

1. Sustituye `index.html` (y el README si ha cambiado) por la versión nueva con **Add file → Upload files**.
2. En el mensaje del cambio, indica la versión y las novedades. Por ejemplo: `v.03 – …`.
3. Opcionalmente, crea un **Release** con la etiqueta de la versión.

GitHub Pages actualiza la página publicada en uno o dos minutos.

## Historial de versiones

| Versión | Fecha | Novedades |
|---|---|---|
| v.01 | Diciembre 2026 | Primera versión publicada: vigas rectas horizontales isostáticas |
| v.02 | Diciembre 2026 | Resolución más didáctica (equilibrio del tramo, monigote, criterio de signos), mejoras de edición (apoyo móvil girable, propuesta aleatoria, deshacer y rehacer, zoom y encuadre) y teoría reorganizada. Detalle abajo |
| v.03 | Diciembre 2026 | Vigas inclinadas: geometría por nodos, cargas y vínculos en ejes globales o locales, reacciones con fuerza × brazo y resultantes, leyes en s y s', proyecciones sobre la barra y diagramas sobre la barra inclinada. Detalle abajo |
| v.03.1 | Diciembre 2026 | Corrección para iPhone/iPad (textos y cotas desplazados en los esquemas inclinados) y revisión de visualización en móvil, tableta y escritorio. Detalle abajo |
| v.03.2 | Diciembre 2026 | ΣM con las reacciones perpendiculares a la barra por su brazo medido sobre la barra (R·s), sin descomponer, y textos explicativos más claros. Detalle abajo |
| v.04 | Diciembre 2026 | Vigas quebradas, pórticos y estructuras de barras: dibujo por nudos y barras, articulaciones completas y parciales, reacciones, leyes por barra y diagramas sobre cada barra; avisos de estructuras mal definidas; problemas de examen. Detalle abajo |
| v.05 | Diciembre 2026 | Exámenes históricos resueltos, menú de ejemplos por familias con esquemas, deslizadera entre barras (con o sin giro), vínculo genérico configurable, barras alineadas y botones para ver u ocultar cargas y cotas. Detalle abajo |
| v.06 | Diciembre 2026 | Estructuras articuladas (cerchas): método de los nudos con polígonos de fuerzas cerrados, método de las secciones eligiendo tres barras, solo diagrama de axiles y barras nulas; estructuras compuestas con parte articulada separada, resuelta y comprobada. Detalle abajo |
| v.06.1 | Diciembre 2026 | En las estructuras compuestas, la parte articulada se resuelve solo por nudos y las leyes por tramo se hacen solo en la parte rígida. El botón «Barras nulas» solo controla la marca de las dos rayitas: las barras se dibujan siempre. Detalle abajo |
| v.06.2 | Diciembre 2026 | Compuestas con cercha que ya es estable con sus apoyos (2023 celosía, biela y viga quebrada): primero la fuerza de unión desde la parte rígida, luego la cercha por nudos y la parte rígida por tramos. En los esquemas de tramo de barra sola se dibujan los esfuerzos N, V y Mf del extremo de origen |
| v.06.3 | Diciembre 2026 | **Cambio de idioma: castellano, gallego e inglés.** Selector ES / GL / EN en la cabecera (también `?lang=gl`), con cambio en caliente y recuerdo de la elección. Se traducen la interfaz, las ayudas, los mensajes y la resolución paso a paso, los 52 ejemplos con sus enunciados y el formato de los números (coma decimal en castellano y gallego, punto en inglés; en inglés, «sin» en lugar de «sen»). Los símbolos N, V y Mf no cambian |
| Revisión de la v.06.3 | Diciembre 2026 | **Reacciones paso a paso también cuando las ecuaciones habituales no bastan** (13 ejemplos terminaban en «Resolviendo el sistema de las ecuaciones»): la estructura se separa en partes por sus uniones y se sigue el camino con menos operaciones; si no hay ecuación con una sola incógnita, dos ecuaciones por sustitución. **Aviso de geometría próxima a una configuración crítica.** Fuerzas de unión entre partes en naranja discontinuo, como en Articuladas. **En pórticos y estructuras que encierran un espacio, los esfuerzos positivos se dibujan por dentro y los negativos por fuera** (`qAxEsf`): si el interior queda al otro lado de la barra, s se mide desde el extremo contrario. Esquemas de nudos, polígonos de fuerzas y partes de las estructuras compuestas más grandes y con los rótulos separados. **Las repartidas dadas por metro de proyección sobre barras inclinadas se dibujan separadas de la barra**, sobre una línea horizontal (vertical si la carga es horizontal); las dadas por metro de barra, sobre ella. Corregido: el vínculo genérico conserva su orientación al añadir o quitar un nudo en una viga inclinada; signo del momento de empotramiento en la ley de Mf con letras de pórticos y barras; en la barra tomada sola ya no se repite la reacción de su extremo. **Método de las secciones también en la parte articulada de las estructuras compuestas**: se pulsan las tres barras del corte. **«2007, pórtico y celosía»**: la carga de 2 kN/m va a lo largo de toda la barra BC (20 kN, antes 12), según el enunciado, y el ejemplo se abre con el corte por EG, EF y DF. **El valor de las repartidas es siempre por metro de barra** (total q·L) y Global o Local solo indica desde dónde se mide el ángulo, sin cambiar la carga; en estructuras, la opción «En proyección» la dibuja aparte y conserva la carga total. Corregidos los diez ejemplos cuya repartida se dibujaba sobre una barra inclinada y se calculaba por su proyección: ahora el total es q·L. En 2023 (celosía, biela y viga quebrada) la carga va en proyección y se dibuja aparte. **«Vaciar» deja un pórtico de dos pilares y una viga**, sin vínculos ni cargas. **Rótulos y esquemas de las cargas inclinadas**: el ángulo ya no parece multiplicar a la carga («q₁ = 2 kN/m (⊥ a la barra)», «α = 60°»); en ΣF<sub>y</sub> y ΣF<sub>x</sub> se dibuja la resultante con su valor y la componente que entra en la ecuación. Al cambiar entre Global y Local se conserva el ángulo escrito y gira la carga. **Cotas en los esquemas de momentos de la viga horizontal**: cada distancia de la ecuación está acotada en el dibujo. Las cargas inclinadas se descomponen (F·sen α, F·cos α) en el esquema y en la ecuación. En estructuras, ΣF<sub>x</sub> y ΣF<sub>y</sub> dibujan la componente de cada carga inclinada. **Ecuaciones sin proyecciones innecesarias**: una fuerza paralela al eje entra entera (sin sen 90°) y la que no tiene componente, o pasa por el punto de momentos, no se escribe. Corregido: una repartida que pasa sobre una articulación salía con «?» en las ecuaciones por partes; «Articulada» dejaba unidas dos barras que antes giraban juntas; un momento aplicado justo en una articulación daba ecuaciones que no cuadraban y ahora se pide colocarlo a un lado; intervalo válido del ángulo del apoyo móvil en vigas inclinadas; rótulos de reacciones y momentos que pisaban su flecha. En el móvil las ecuaciones largas pasan a la línea siguiente y nada se sale de la página. Al cambiar de idioma se traducen también los avisos de los botones, el criterio de signos y los casos prácticos; «Tu viga» ya no queda marcado al pasar a un pórtico. En el dibujo principal los rótulos de cargas y ángulos buscan un hueco libre (`deMain`). |
| Corrección del 26-12-2026 | Diciembre 2026 | **Fuerzas inclinadas proyectadas en x e y en toda la aplicación** (reacciones, comprobación y tramos), con sus componentes dibujadas; en vigas quebradas, pórticos y compuestas se usaba la distancia perpendicular. **Todas las cotas con 2 decimales.** El ejemplo de 2000 se resuelve con ΣFx y ΣFy. Los resultados no cambian. Criterio escrito en «Criterio de resolución» |
| Criterios comunes, 26-12-2026 | Diciembre 2026 | **Mismos textos y colores que Articuladas, Cables y Compuestas.** Se dice «subestructura» o «lado» en vez de «parte», y «generar momento» en vez de «dar momento». Cargas en verde azulado, reacciones ya calculadas en violeta, incógnitas en rosa, uniones en naranja discontinuo, tracción en verde y compresión en naranja rojizo. El cálculo no cambia |
| Terminología común, 27-12-2026 | Diciembre 2026 | **Mismos términos en todas las aplicaciones y en los tres idiomas.** Deslizadera articulada (giro libre) o rígida (giro impedido); «ménsula» para la barra empotrada con un extremo libre y «voladizo» para el tramo que sobresale de un apoyo. En gallego, *deslizadeira* (antes *corredoira*) y *esvarar*. En inglés, *cranked* (antes *broken*), *overhang* y *cantilever*. El cálculo no cambia |

### Novedades de la v.06.2

- **Compuestas con la cercha ya estable por sí sola:** la fuerza de unión se obtiene antes con el equilibrio de la parte rígida (ΣFx, ΣFy y comprobación con ΣM); después se resuelve la cercha por nudos (el último nudo comprueba) y la parte rígida por tramos.
- **Tramos de barra sola:** el esquema dibuja ya N, V y Mf del extremo de origen, con su valor, para que se vea qué equilibra la parte tomada.

### Novedades de la v.06.1

- **Compuestas con parte articulada:** el orden es reacciones, parte articulada por el método de los nudos y parte rígida por tramos. Las barras de la parte articulada ya no llevan leyes ni equilibrio por tramos: se resuelven solo por nudos.
- **Botón «Barras nulas»:** controla únicamente la marca de las dos rayitas, y las barras se dibujan siempre. Aparece en las estructuras articuladas y en las compuestas que contienen una parte articulada.

### Novedades de la v.06

- **Estructuras articuladas (cerchas):** si todos los nudos son articulados, las barras son rectas y las cargas están en los nudos, la aplicación lo reconoce y resuelve la estructura con los dos métodos de clase. Comprueba que es isostática (b + r = 2n) y avisa si es un mecanismo o es hiperestática.
- **Método de los nudos:** se recorren los nudos empezando por uno con alguna fuerza conocida y como máximo dos incógnitas (ΣFx = 0 y ΣFy = 0), pasando al nudo vecino como en clase. Todos los esfuerzos se suponen de tracción: un resultado negativo es compresión. Cada nudo muestra sus ecuaciones, su dibujo y su **polígono de fuerzas cerrado** a escala. El último nudo cierra y comprueba la resolución.
- **Método de las secciones:** el esquema de la estructura permite elegir las tres barras del corte. Se comprueba que el corte separe la estructura en dos partes y que las barras no sean concurrentes ni paralelas. Se toma la parte sin vínculos si la hay (no hacen falta las reacciones) y se plantean los momentos respecto al punto donde se cortan las otras dos barras (fuerza × brazo), o la proyección perpendicular si son paralelas. El resultado se contrasta con el método de los nudos.
- **Solo axiles:** en una estructura articulada solo se dibuja el diagrama de N.
- **Barras nulas:** un botón junto a «Cargas» y «Cotas» (solo en estructuras articuladas, apagado por defecto) muestra u oculta la marca de las dos rayitas en las barras que no trabajan. En el cálculo, la barra aparece como nula en el nudo donde se analiza. (Desde la v.06.1 las barras se dibujan siempre.)
- **Cargas y vínculos solo en los nudos:** en una estructura articulada, los vínculos y las cargas puntuales solo se mueven de nudo a nudo. Una carga sobre la barra, una repartida, un momento o un empotramiento piden confirmación: con «Sí» la estructura deja de ser articulada y pasa a ser compuesta.
- **Compuestas con parte articulada:** si dentro de una estructura hay una parte articulada (barras rectas, articuladas en sus extremos y sin cargas a lo largo), se separa de la parte rígida con las fuerzas de unión dibujadas, se resuelve por el método de los nudos, y sus fuerzas de unión pasan, con el sentido contrario, a la parte rígida, que se comprueba con ΣFx, ΣFy y ΣM. Los diagramas N, V y Mf de la estructura completa se dibujan como siempre.
- **Esquemas de resolución más limpios:** en ΣFx y ΣFy ya no aparecen cotas; en ΣM y en la comprobación solo aparecen los brazos de las fuerzas que intervienen.
- **Ejemplos:** el menú no incluye una categoría de estructuras articuladas independiente (las tres cerchas de esta versión se retiraron del menú). Los ejercicios de examen con estructuras compuestas, incluso con barras y uniones articuladas, se conservan íntegros.
- **Correcciones:** las cargas repartidas de las estructuras de barras ya no cambian de barra al editar sus valores (pórtico en A de 2002), y el texto de las articulaciones parciales aclara que las barras articuladas entre sí siguen siendo continuas y transmiten momento.

### Novedades de la v.05

- **Exámenes históricos:** 19 problemas de examen (de 1984 a 2024) comprobados y resueltos, ordenados por tipo (vigas quebradas, pórticos y estructuras compuestas) y por año. Al cargarlos aparece lo que se pide.
- **Menú de ejemplos por familias:** al pulsar «Cargar un ejemplo…» aparecen las familias (vigas, vigas quebradas, pórticos, estructuras compuestas y exámenes) y, a su derecha, los ejemplos de cada una con un esquema pequeño de la estructura. En el móvil se navega por niveles.
- **Deslizadera entre barras:** en la ventana del nudo, la unión puede ser «Deslizadera». Una barra desliza a lo largo de otra, que hace de guía recta: si es articulada (giro libre) solo transmite la fuerza perpendicular a la guía, y si es rígida (giro impedido) transmite también el momento. Se dibuja con dos trazos paralelos a la guía y, si gira, una articulación. Doble clic sobre la barra que llega, cerca del nudo, permite o impide el giro. Solo puede deslizar una barra si las otras están en línea.
- **Barras alineadas:** un nudo puede quedarse en la recta que une los extremos de dos de sus barras; al mover esos extremos, las barras siguen en línea.
- **Unión del nudo en una sola fila:** Rígida, Articulada, un botón por barra para articular solo esa barra, y Deslizadera.
- **Vínculo genérico:** apoyo con el suelo en ejes globales o locales en el que se activa por separado la restricción en x′, en y′ y del giro.
- **Ver cargas y cotas:** junto a «Encuadrar», dos botones muestran u ocultan las cargas y las cotas del dibujo.
- Los nudos rígidos interiores se dibujan en gris suave.
- **Leyes por tramo con el equilibrio completo:** en cada tramo se plantean ΣF∥, ΣF⊥ y ΣM con todas las fuerzas y la geometría de un lado de la sección, y se despejan N, V y Mf. Esto vale también en contornos cerrados (la barra se toma desde su origen, con los esfuerzos de ese extremo como fuerzas sobre ella) y con cargas triangulares o trapeciales (la parte cargada se descompone en un rectángulo y un triángulo, con sus brazos).

### Novedades de la v.04

**Geometría y edición**
- Vigas quebradas, pórticos y estructuras de barras: se dibujan por nudos y barras. Se pueden añadir barras desde cualquier nudo, terminar una barra en un nudo existente y formar contornos cerrados.
- Cada nudo puede ser rígido o articulado, y también **articulado solo para algunas de sus barras**. Doble clic sobre una barra cerca de un nudo articula ese extremo; otro doble clic lo vuelve rígido. Una barra articulada en sus dos extremos y sin cargas trabaja como biela.
- Ventana flotante para cada nudo, vínculo, carga y barra: coordenadas globales o locales, longitud y ángulo de la barra, distancias a los puntos vecinos y candados para fijar nudos, vínculos y cotas.
- Cotas globales y a lo largo de cada barra, editables con un clic. El ángulo de las barras inclinadas se dibuja junto a su nudo más bajo.
- Cargas en ejes globales (repartidas por metro de proyección) o locales de cada barra. Las repartidas pueden recorrer varias barras. La altura de su banda depende de su valor.
- Listas de nudos y cargas en el orden en que se recorre la estructura, con iconos.

**Cálculo y resolución**
- Reacciones con fuerza × distancia (las fuerzas inclinadas, proyectadas en x e y), resultantes de las repartidas y brazos acotados. En cada ecuación de articulación solo se dibuja el trozo usado. El monigote verde se coloca perpendicular a la barra en el punto de momentos y, en un extremo, mira hacia el interior de la barra.
- En los esquemas, las reacciones aún desconocidas van en rojo, y las ya calculadas, en azul con su valor, como en las vigas rectas.
- Leyes de N, V y Mf por barra y tramo, cortando por la parte con menos fuerzas. El esquema de cada tramo dibuja todas las barras y fuerzas de ese lado, con resultantes, brazos y la sección con el monigote.
- Diagramas de N, V y Mf sobre cada barra, y diagramas «a ojo» superpuestos en el dibujo.
- **Barras que no trabajan:** una barra recta, articulada en sus dos extremos, sin cargas a lo largo de ella y con axil nulo se marca con dos pequeños trazos inclinados, en el dibujo y en el diagrama de axiles.
- Lectura de valores en los diagramas: al pasar el cursor, se imanta a la barra más cercana (y a sus extremos y puntos con carga), marca la sección en los tres diagramas y un recuadro da la barra, la distancia s desde su origen y N, V y Mf. Funciona también con el zoom.
- **Vista de los diagramas** (en toda la aplicación, también en vigas rectas e inclinadas): botones − y + o la rueda del ratón para alejar y acercar (con el zoom, se arrastra para desplazar), «Encuadrar» para ver todos los diagramas en la pantalla (y volver a ellos) y «Ajustar al ancho» para verlos al ancho máximo de la ventana. Estos botones quedan siempre a la vista mientras se recorren los diagramas.
- Avisos: estructura hiperestática o mecanismo, barras que se cruzan sin nudo, barras superpuestas, momento puntual en una articulación y repartida global paralela a su barra (sin efecto).
- Nuevo apartado de teoría «Qué resuelve esta aplicación y sus límites».
- Nuevo apartado de teoría «Equilibrio de la rebanada», con un esquema de los esfuerzos positivos en las dos caras y cómo se aplica al recorrer un tramo de izquierda a derecha o de derecha a izquierda.

**Ejemplos y comprobaciones**
- Ejemplos de vigas quebradas, arco triarticulado y escalera, y el grupo **Problemas de examen**, con lo que se pide en cada problema en un recuadro. El recuadro desaparece si se cambia la estructura.
- Verificado con unas 1.500 estructuras aleatorias por dos métodos de cálculo independientes (equilibrio global, de cada barra y de cada nudo; relación dMf/ds = −V; flector nulo en las articulaciones) y con problemas de examen.

### Novedades de la v.03.2

- En ΣM, una reacción perpendicular a la barra (por ejemplo, la de un apoyo móvil girado perpendicular a una viga inclinada) se multiplica directamente por su brazo, que es la distancia medida a lo largo de la barra (R·s). Ya no se descompone en componentes horizontal y vertical. El esquema acota esa distancia sobre la barra y la comprobación la usa igual.
- Una reacción paralela a la barra pasa por el punto de momentos y no genera momento. Las reacciones con otra dirección se siguen descomponiendo en horizontal y vertical.
- Textos más claros: «Las fuerzas que pasan por el punto C no generan momento» y, en el análisis por tramos de la viga inclinada, «las componentes paralelas a la barra generan esfuerzo axil (N), y las perpendiculares, cortante (V) y flector (Mf)».
- Más separación entre las cotas de brazo apiladas en los esquemas de ΣM.

### Novedades de la v.03.1

- En iPhone y iPad (Safari y Chrome usan el mismo motor), los textos y cotas de los esquemas de la viga inclinada y de los diagramas salían desplazados. Ahora se colocan con un método que todos los navegadores interpretan igual.
- Esquemas que no recortan rótulos (resultantes, reacciones) y rótulos de cargas, valores de diagramas y ángulo θ que ya no se pisan.
- En móvil: tablas de valores con desplazamiento horizontal, esquema de cada tramo a todo el ancho y recuadro de semejanza en vertical.
- Revisado simulando iPhone SE, iPhone 14 Pro Max (vertical y apaisado), Pixel 7 (vertical y apaisado), iPad Mini, Windows (1366×768 y 1920×1080) y macOS Retina, en claro y oscuro.

### Novedades de la v.03

**Geometría y edición**
- Viga inclinada: nodos extremos arrastrables en el plano y con coordenadas x, y en «Nodos y vínculos»; L y las posiciones se miden a lo largo de la barra.
- Cotas duplicadas (a lo largo de la barra, en proyección horizontal y en vertical), todas editables y con candados, y el ángulo θ con la horizontal. Todas las cotas con 2 decimales.
- Nodos y vínculos: cada nodo con su vínculo, «Nudo» rígido o articulado (doble clic para cambiar), lista de barras y botón «Ayuda» con un panel breve.
- Cargas con conmutador **Global | Local**: dirección respecto a los ejes x, y (la repartida, por metro de proyección horizontal) o respecto a la barra (por metro de barra). Imanes a la vertical, horizontal, perpendicular y paralela a la barra, y botón ⊥.
- Apoyos móviles y bielas con conmutador **Global | Local** para su ángulo α (Global por defecto: 90° = vertical). Al cambiar la inclinación de la viga, los vínculos conservan su orientación global; en Local giran con la barra. Bielas con cualquier ángulo, también paralelas a la barra (botón ∥).
- Cargas triangulares rotuladas como tales (por ejemplo, «q₂: 0 → 10 kN/m (triangular)»).

**Reacciones**
- Sólido libre con cotas horizontal, vertical y a lo largo de la barra, ángulo θ y encuadre centrado.
- Reacciones de bielas y apoyos girados con sus componentes horizontal y vertical y el ángulo agudo φ.
- Momentos como fuerza × brazo: cada carga repartida se sustituye por su resultante (flecha a trazos con su valor) y se multiplica por su brazo; las reacciones, por sus componentes con las distancias horizontal y vertical. Los brazos se acotan en el esquema.
- Cajas de ecuaciones más compactas.

**Leyes por tramos**
- Leyes en s (de izquierda a derecha) o s' (de derecha a izquierda) con ΣF∥ = 0, ΣF⊥ = 0 y ΣM en la sección = 0.
- En el esquema de cada tramo, la proyección de cada fuerza sobre la barra (∥, axil) y su perpendicular (⊥, cortante y flector) con el ángulo θ, en azul secundario (se puede ocultar), y los brazos acotados (s·cos θ, s/3·cos θ…).
- Carga triangular como en clase: semejanza de triángulos, resultante base·y/2 a un tercio de la base y trapecio como rectángulo + triángulo; coordenada medida desde el inicio del tramo.
- Las reacciones nulas no se dibujan; las bandas de las repartidas tienen los extremos paralelos a la dirección de la carga.

**Diagramas**
- N, V y Mf dibujados sobre la barra inclinada, con las ordenadas perpendiculares a ella, los vínculos en su posición real, ⊖/⊕ girados y tamaño que cabe en una pantalla Full HD.

**Ejemplos y comprobaciones**
- 9 ejemplos de vigas inclinadas, entre ellos uno con carga triangular y tres con la viga bajando hacia la derecha.
- Revisado con casos simétricos (viga subiendo y bajando) y con vigas aleatorias: reacciones, leyes y diagramas cuadran.

### Novedades de la v.02

**Reacciones**
- Rótulos «ΣFy = 0 (suma de fuerzas verticales igual a cero)» y «ΣFx = 0 (…horizontales…)», como los de momentos; sin etiquetas sueltas bajo las ecuaciones.
- El punto donde se toman momentos se marca con un monigote verde que mira hacia las fuerzas que considera (a la derecha, a la izquierda o a ambos lados).
- Momentos aplicados rotulados con su referencia (M₁) en todos los esquemas.
- Figura «Criterio positivo de signos» junto al diagrama de sólido libre.
- «Reacciones tras el cálculo» en lugar de «con su sentido real».
- Recuadro «Viga isostática» con incógnitas, ecuaciones y vínculos.

**Leyes por tramos**
- Equilibrio del tramo planteado antes de las leyes: ΣFx = 0, ΣFy = 0 y ΣM en la sección = 0 con N, V y Mf positivos; después, «Despejando:».
- Esquema de cada tramo escalado al tramo, con N, V y Mf al otro lado de la línea de corte, el monigote sobre la sección mirando a los dos lados, la figura de criterio de signos, la cota x con punta de flecha y la resultante de cada repartida a trazos en su color, con su valor en función de x y su cota.
- Texto explicativo a todo el ancho: los esfuerzos a un lado de la sección se equilibran con los del otro lado.

**Diagramas**
- Esquema de la viga con apoyos y cargas encima del diagrama de axiles, alineado en x.
- Valores con unidades, recuadro de lectura junto al cursor e imán en los puntos singulares (con salto: valor a la izquierda | a la derecha).

**Edición**
- Apoyo móvil girable con tirador y campo α siempre visible; reacción perpendicular al plano de apoyo.
- Botón «Propuesta aleatoria».
- Cargas y apoyos siempre dentro de la viga, también al escribir o al usar la rueda en las listas.
- La rueda solo cambia una cota después de hacer clic en ella.
- Las cotas no se mueven al activar los diagramas a ojo.
- Cargas triangulares siempre apiladas por encima de las uniformes.
- Listas de vínculos y cargas más compactas («x» y «α» en negrita, números junto a su unidad).

**Textos y teoría**
- «Definición de la estructura», «Casos prácticos imprescindibles para la comprensión del tema» y «Conceptos y procedimientos básicos».
- Conceptos reorganizados: método, apoyos, reacciones (con la figura de signos) y convenio en una fila; «Grados de libertad e isostatismo» y «Relaciones entre leyes de esfuerzos» a todo el ancho, con la tabla de cómo varían V y Mf según la carga (puntual, uniforme y triangular).
- Puntas de flecha de los momentos centradas sobre el arco.

**Actualización menor de la v.02**
- Deshacer y rehacer (Ctrl+Z, Ctrl+Y o Ctrl+Mayús+Z, y botones).
- Barra del dibujo en la misma línea que el título, como en la app de inercia: Deshacer, Rehacer, −, + y Encuadrar; a la derecha, los diagramas a ojo N, V y Mf. Arrastrando el fondo se desplaza la vista.
- Elemento seleccionado más visible: halo y recuadro en el dibujo, y su fila resaltada en la lista.
- Se retira la papelera; para borrar, ✕ en la lista o Supr.

### Cómo se llegó a la v.01

La v.01 recoge unas treinta iteraciones de trabajo, hechas a partir de las pruebas con el propio material de clase:

1. **Cálculo base:** viga, apoyos y cargas en tabla; reacciones, leyes por tramos y diagramas de N, V y Mf; ejemplos básicos; teoría en una página; aspecto común con la aplicación de ejes principales de inercia.
2. **Edición en el dibujo:** apoyos en azul con iconos, bielas, ventana de edición en el color de cada carga, arrastre de apoyos y cargas, repartidas apiladas y textos de tamaño legible.
3. **Cotas y apoyos:** cotas con puntos, editables con un clic y con un decimal; apoyo móvil girado; reacciones dibujadas bajo el apoyo.
4. **Articulaciones internas (vigas Gerber):** varias articulaciones, ecuaciones de momento nulo en cada una y avisos de mecanismo o hiperestaticidad.
5. **Más cargas:** carga triangular, numeración de las repartidas de abajo arriba, cargas inclinadas con un único campo de ángulo y, al final, el ángulo medido desde la viga.
6. **Resolución más didáctica:**
   - Esquemas junto a cada ecuación, con las incógnitas en rojo y las ya conocidas en azul.
   - Valores conocidos sustituidos en las ecuaciones.
   - Sólido libre final con cotas.
   - En cada tramo, esquema del trozo considerado y elección del lado con menos operaciones, de izquierda a derecha o de derecha a izquierda.
   - Maquetación de cada tramo como en clase: cabecera, esquema, operaciones y tabla.
7. **Lectura de resultados:** vínculos en gris en el sólido libre y en los diagramas, tablas con los puntos intermedios y el máximo del flector, y diagramas «a ojo» superpuestos sobre la viga.

## Líneas futuras

- **Más problemas de examen** en el grupo de ejemplos.
- **Cargas trapezoidales.**
- **PDF del ejercicio** con el enunciado y la resolución, como en la aplicación de inercia.
- **Mejoras de uso en el móvil.**

## Desarrollo

La aplicación se desarrolló en diciembre de 2026, iterando con Claude a partir de las pruebas con el propio material de clase.

## Autoría y créditos

- **Autor:** Pepe Vázquez-Rodríguez, doctor arquitecto, integrado en el Grupo de innovación educativa Diseño de Estructuras Arquitectónicas. Profesor titular del área de Estructuras Arquitectónicas de la Escuela Técnica Superior de Arquitectura, Universidade da Coruña.
- La aplicación se ha desarrollado con Claude (Anthropic) como principal desarrollador y ChatGPT como supervisor del trabajo.

## Licencia

Distribuido bajo la **licencia MIT** (ver `LICENSE`). Se permite copiar, modificar y redistribuir la aplicación libremente, siempre que se mantenga el aviso de autoría original.

Los logotipos institucionales que aparecen en la aplicación pertenecen a sus respectivos titulares y no están incluidos en esta licencia:

- Departamento de Construcciones y Estructuras Arquitectónicas, Civiles y Aeronáuticas
- Escuela Técnica Superior de Arquitectura
- Universidade da Coruña
