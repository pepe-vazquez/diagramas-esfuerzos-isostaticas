# Vigas e pórticos isostáticos planos

**Idiomas:** [Castelán](README.md) · [Galego](README.gl.md) · [English](README.en.md)

Aplicación web interactiva para calcular e debuxar as reaccións, as leis de esforzos e os diagramas de axiais (N), cortantes (V) e momentos flectores (Mf) de estruturas isostáticas planas: vigas, vigas quebradas, pórticos e estruturas de barras. Amosa a resolución paso a paso, para que o estudantado poida comprobar un exercicio resolto a man. Preparouse como ferramenta de aprendizaxe para a materia **Fundamentos Físicos para a Arquitectura 1** da Escola Técnica Superior de Arquitectura da Coruña (Universidade da Coruña).

**Abrir a aplicación:** https://pepe-vazquez.github.io/diagramas-esfuerzos-isostaticas/

A aplicación é un único ficheiro, `index.html`. Non precisa instalación nin conexión a ningún servidor propio e funciona en calquera navegador actual, en ordenador, tableta ou móbil.

## Idioma

Na cabeceira hai tres botóns, **ES / GL / EN**, para cambiar entre castelán, galego e inglés sen perder a estrutura que estea na pantalla. Tamén se pode abrir directamente nun idioma con `?lang=gl` (ou `?lang=es`, `?lang=en`) ao final do enderezo. A elección lémbrase no navegador e, se non hai ningunha, úsase o idioma do navegador. Tradúcense a interface, as axudas, os avisos, a resolución paso a paso e os 52 exemplos cos seus enunciados. Os números usan coma decimal en castelán e galego e punto en inglés. Os símbolos N, V e Mf non cambian.

## Que permite facer

- **Definir a estrutura** cos seus apoios e cargas, nunha lista ou directamente no debuxo: apoio móbil (tamén xirado), fixo, encastre, biela biarticulada, articulacións internas, deslizadeiras e vínculo xenérico; cargas puntuais, repartidas uniformes e triangulares (tamén inclinadas) e momentos.
- **Diagramas «a ollo»** de N, V e Mf sobre a estrutura mentres se moven as cargas.
- **Avisos de erro:** comproba se a estrutura é isostática, hiperestática ou un mecanismo.
- **Reaccións paso a paso**, con un esquema xunto a cada ecuación e comprobación con ΣM noutro punto.
- **Leis de esforzos por tramos**, en forma simbólica e numérica, con esquema e táboa de valores.
- **Diagramas de N, V e Mf** cos valores nos puntos singulares e lectura ao pasar o cursor.
- **Estruturas articuladas (cerchas) e compostas**, e **exames históricos resoltos**.
- **Exemplos** para cargar, por familias, e unha proposta aleatoria para practicar.
- **Desfacer e refacer**, zoom e encadre.

## Convenio de signos

- Reaccións supostas: x cara á dereita, y cara arriba, momentos antihorarios positivos. Unha reacción negativa ten o sentido contrario ao suposto.
- Esforzos coas forzas da esquerda da sección: N = −ΣF<sub>x</sub>, V = −ΣF<sub>y</sub>, e Mf é o momento horario desas forzas. Coas forzas da dereita: N = ΣF<sub>x</sub>, V = ΣF<sub>y</sub>, e Mf é o momento antihorario.
- Diagramas: valores negativos (⊖) cara arriba e positivos (⊕) cara abaixo. En pórticos e estruturas que encerran un espazo, os positivos debúxanse por dentro e os negativos por fóra.

## Criterio de resolución

A aplicación reproduce o cálculo que fai un estudante a man. Este criterio vale para todas as estruturas e non debe perderse en versións futuras:

- **Se a distancia perpendicular do punto de momentos á forza é directa, úsase.** É directa se se le no debuxo sen calcular nada: a horizontal para unha forza vertical, a vertical para unha horizontal e, para unha inclinada, a medida sobre a barra perpendicular a ela que as une (R·s).
- **Se non é directa, a forza (carga ou reacción) proxéctase en x e y.** Cada compoñente multiplícase pola súa distancia: a vertical, pola horizontal, e a horizontal, pola vertical. Non se usa unha distancia que haxa que obter cun seno, un coseno ou Pitágoras fóra das barras.
- O mesmo na **comprobación final** e nos **tramos**. Nos tramos, para N e V, as forzas proxéctanse ademais sobre a barra (∥) e a súa perpendicular (⊥).
- As reaccións obtéñense con ΣF<sub>x</sub>, ΣF<sub>y</sub> e ΣM; non se proxecta sobre outras direccións.
- Nos esquemas debúxanse as compoñentes das forzas inclinadas, co mesmo texto que na ecuación.
- **Todas as cotas e distancias, en metros con 2 decimais**: ecuacións, esquemas, tramos e táboas.

## Estrutura do repositorio

| Ficheiro | Contido |
|---|---|
| `index.html` | A aplicación: HTML, estilos e código |
| `README.md`, `README.gl.md`, `README.en.md` | Este documento en castelán, galego e inglés |
| `LICENSE` | Licenza MIT |

## Versión

**v.06.3** (decembro de 2026): cambio de idioma entre castelán, galego e inglés. O historial completo de versións está no [README en castelán](README.md).

### Revisión da v.06.3

- **Reaccións paso a paso en todos os exemplos:** cando as ecuacións habituais non abondan, a estrutura sepárase en subestruturas polas súas unións e séguese o camiño con menos operacións.
- **Ecuacións sen proxeccións innecesarias:** unha forza paralela ao eixe entra enteira (sen sen 90°), e a que non ten compoñente ou pasa polo punto de momentos non se escribe.
- **Cargas inclinadas:** debúxanse coa súa resultante e coas súas compoñentes, e os esquemas de momentos inclúen a descomposición e as cotas.
- **Cargas repartidas:** o valor é sempre por metro de barra (total q·L). Global e Local só indican desde onde se mide o ángulo.
- **Método das seccións** tamén na subestrutura articulada das estruturas compostas.
- **Aviso** cando a xeometría está preto dunha configuración crítica.
- **Cores comúns coas outras aplicacións:** cargas en verde azulado, reaccións xa calculadas en violeta, incógnitas en rosa, unións en laranxa descontinuo, tracción en verde e compresión en laranxa avermellado.
- **«Baleirar»** deixa un pórtico de dous piares e unha viga, sen vínculos nin cargas.
- **Articulacións:** «Articulada» solta todas as barras do nó, e un momento aplicado xusto nunha articulación pide colocarse a un lado.
- **Presentación:** rótulos separados nos esquemas e no debuxo, ecuacións completas no móbil e todos os textos traducidos ao cambiar de idioma.

## Autoría e créditos

- **Autor:** Pepe Vázquez-Rodríguez, doutor arquitecto, integrado no Grupo de innovación educativa Deseño de Estruturas Arquitectónicas. Profesor titular da área de Estruturas Arquitectónicas da Escola Técnica Superior de Arquitectura, Universidade da Coruña.
- A aplicación desenvolveuse con Claude (Anthropic) como principal desenvolvedor e ChatGPT como supervisor do traballo. As traducións ao galego e ao inglés fixéronse coa axuda de Claude e están abertas a correccións.

## Licenza

Distribuído baixo a **licenza MIT** (ver `LICENSE`). Permítese copiar, modificar e redistribuír a aplicación libremente, sempre que se manteña o aviso de autoría orixinal. Os logotipos institucionais que aparecen na aplicación pertencen aos seus respectivos titulares e non están incluídos nesta licenza.
