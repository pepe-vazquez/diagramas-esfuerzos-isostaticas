# Diagramas de esfuerzos en estructuras isostáticas planas

Aplicación web interactiva para calcular y dibujar las reacciones, las leyes de esfuerzos y los diagramas de axiles (N), cortantes (V) y momentos flectores (Mf) de estructuras isostáticas planas. Muestra la resolución paso a paso, para que el estudiantado pueda comprobar un ejercicio resuelto a mano. Se ha preparado como herramienta de aprendizaje para la materia **Fundamentos Físicos para la Arquitectura 1** de la Escuela Técnica Superior de Arquitectura de A Coruña (Universidade da Coruña).

**Abrir la aplicación:** https://pepe-vazquez.github.io/diagramas-esfuerzos-isostaticas/

La aplicación es un único archivo, `index.html`. No necesita instalación ni conexión a ningún servidor propio y funciona en cualquier navegador actual, en ordenador, tableta o móvil.

Esta primera versión (v.01) trabaja con **vigas rectas horizontales**. Los pórticos se añadirán en versiones posteriores (ver «Líneas futuras»). Unidades: kN, m y kN·m.

## Qué permite hacer

- **Definir la viga** con su longitud, apoyos y cargas, en una tabla o directamente en el dibujo:
  - Apoyos: móvil (también girado, con su ángulo), fijo, empotramiento, biela biarticulada inclinada y **articulación interna** (vigas Gerber). Se pueden colocar varias articulaciones.
  - Cargas: puntuales, repartidas uniformes y triangulares (creciente o decreciente), y momentos. Las cargas puntuales y repartidas pueden ser **inclinadas**: el ángulo α se mide desde la viga, de 0° a 180°, como en las bielas (90° es perpendicular a la viga), y el sentido se elige aparte.
  - Apoyos y cargas se arrastran en el dibujo. Las cargas puntuales se giran con un tirador. Las cotas se editan con un clic o con la rueda del ratón.
  - Las cargas se nombran solas (P₁, P₂…, q₁, q₂…, M₁…). Las repartidas que se solapan se apilan.
- **Diagramas «a ojo»:** con los botones N, V y Mf se superponen sobre la viga, en línea fina, para ver por dónde va cada diagrama mientras se mueven las cargas.
- **Avisos de error:** la aplicación comprueba si la estructura es isostática, hiperestática o un mecanismo, y avisa de datos que faltan o están fuera de rango.
- **Reacciones paso a paso**, con un esquema junto a cada ecuación:
  - Primero, una ecuación por cada articulación interna (momento nulo con las fuerzas del lado que tenga menos incógnitas). Después, ΣM en el punto con más incógnitas, ΣF<sub>y</sub> y ΣF<sub>x</sub>.
  - En los esquemas, las reacciones aún desconocidas van en rojo y las ya calculadas en azul, con su valor. En las ecuaciones se sustituyen los valores ya conocidos.
  - Comprobación con ΣM en otro punto.
  - Resumen de las reacciones con su sentido real y un esquema del sólido libre completo, con cargas, reacciones y cotas.
- **Leyes de esfuerzos por tramos:**
  - Cada tramo se resuelve por el lado que tiene menos fuerzas. Si es el derecho, la variable x′ se mide desde el extremo derecho y entonces dMf/dx′ = V.
  - Cada tramo muestra su intervalo, un esquema del trozo considerado (con la sección, N, V y Mf en su sentido positivo, la cota x y el intervalo), las leyes en forma simbólica y numérica, y una tabla de valores.
  - En los tramos con carga repartida, la tabla incluye los puntos ¼, ½ y ¾ y el punto con V = 0, donde el flector es máximo o mínimo.
- **Diagramas de N, V y Mf** con los valores en los puntos singulares y los extremos. Al pasar el cursor se leen los esfuerzos en cada sección.
- **Casos básicos que hay que saber:** 15 ejemplos, entre ellos biapoyadas, voladizos, vigas con voladizos, bielas, vigas Gerber, cargas triangulares y cargas inclinadas.
- **La teoría en una página:** convenio de signos, tipos de apoyo y relaciones entre carga, cortante y flector.
- **Modo claro y oscuro.** La viga en curso se guarda en el navegador.

Los resultados deben revisarse con la documentación de la materia disponible en el campus virtual y en el equipo de Teams.

## Convenio de signos

- Reacciones supuestas: x hacia la derecha, y hacia arriba, momentos antihorarios positivos. Una reacción negativa tiene el sentido contrario al supuesto.
- Esfuerzos con las fuerzas de la izquierda de la sección: N = −ΣF<sub>x</sub>, V = −ΣF<sub>y</sub>, y Mf es el momento horario de esas fuerzas. Con las fuerzas de la derecha: N = ΣF<sub>x</sub>, V = ΣF<sub>y</sub>, y Mf es el momento antihorario.
- Diagramas: valores negativos (⊖) hacia arriba y positivos (⊕) hacia abajo.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `index.html` | La aplicación: HTML, estilos y código |
| `README.md` | Este documento |
| `LICENSE` | Licencia MIT |

## Publicar una versión nueva

1. Sustituye `index.html` (y el README si ha cambiado) por la versión nueva con **Add file → Upload files**.
2. En el mensaje del cambio, indica la versión y las novedades. Por ejemplo: `v.02 – …`.
3. Opcionalmente, crea un **Release** con la etiqueta de la versión.

GitHub Pages actualiza la página publicada en uno o dos minutos.

## Historial de versiones

| Versión | Fecha | Novedades |
|---|---|---|
| v.01 | Diciembre 2026 | Primera versión publicada: vigas rectas horizontales isostáticas, con todo lo descrito en «Qué permite hacer» |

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

- **Pórticos y vigas inclinadas o quebradas:** lienzo con cuadrícula como en la aplicación de inercia, con nudos y barras, apoyos y articulaciones en cualquier nudo, ejes locales de cada barra y cargas referidas a la barra (perpendiculares, con un ángulo o proyectadas).
- **Cargas trapezoidales.**
- **PDF del ejercicio** con el enunciado y la resolución, como en la aplicación de inercia.
- **Idiomas:** gallego e inglés.
- **Mejoras de uso en el móvil.**

## Desarrollo

La aplicación se desarrolló en diciembre de 2026, iterando con Claude a partir de las pruebas con el propio material de clase.

## Autoría y créditos

- **Autor:** Pepe Vázquez-Rodríguez, doctor arquitecto, integrado en el Grupo de innovación educativa Diseño de Estructuras Arquitectónicas. Profesor titular del área de Estructuras Arquitectónicas de la Escuela Técnica Superior de Arquitectura, Universidade da Coruña.
- La aplicación se ha desarrollado con la ayuda de Claude (Anthropic) como herramienta de aprendizaje.

## Licencia

Distribuido bajo la **licencia MIT** (ver `LICENSE`). Se permite copiar, modificar y redistribuir la aplicación libremente, siempre que se mantenga el aviso de autoría original.

Los logotipos institucionales que aparecen en la aplicación pertenecen a sus respectivos titulares y no están incluidos en esta licencia:

- Departamento de Construcciones y Estructuras Arquitectónicas, Civiles y Aeronáuticas
- Escuela Técnica Superior de Arquitectura
- Universidade da Coruña
