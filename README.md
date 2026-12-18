# PEC3 · Manovich Reloaded

### Dos casos de hibridación digital: MetaHuman Animator y THE FINALS

**Autor:** Denis Triviño Astigarraga
**Estudios:** Grado en Multimedia · Universitat Oberta de Catalunya
**Asignatura:** Cultura Digital · PEC3
**Fecha:** diciembre de 2026
**Licencia:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es)

---

## Índice

1. [Introducción](#1-introducción)
2. [Qué entiendo por hibridación](#2-qué-entiendo-por-hibridación)
3. [Caso 1 · MetaHuman Animator (Epic Games)](#3-caso-1--metahuman-animator-epic-games)
4. [Caso 2 · THE FINALS (Embark Studios)](#4-caso-2--the-finals-embark-studios)
5. [Reflexión final: personajes y escenarios como sistemas](#5-reflexión-final-personajes-y-escenarios-como-sistemas)
6. [Bibliografía y enlaces](#6-bibliografía-y-enlaces)
7. [Créditos de imágenes y recursos multimedia](#7-créditos-de-imágenes-y-recursos-multimedia)
8. [Declaración de uso de inteligencia artificial](#8-declaración-de-uso-de-inteligencia-artificial)
9. [Licencia](#9-licencia)

---

## 1. Introducción

Trabajo como artista de personajes, artista técnico y desarrollador independiente de videojuegos, y esa mezcla de oficios condiciona la mirada con la que leo a Manovich. Para esta PEC he elegido dos casos posteriores a *El software toma el mando (Manovich, 2013)* que, además, miran a las dos mitades artisticas de cualquier videojuego: los **personajes** y los **escenarios**.

- **MetaHuman Animator** (Epic Games) convierte una actuación humana en animación facial para un personaje digital 3D.
- **THE FINALS** (Embark Studios) convierte la arquitectura en un sistema físico que se rompe, se deforma y se reconfigura durante en tiempo real.

He comprobado que ninguno de los dos aparece en el libro. Sí lo hacen sus antecedentes (la captura de movimiento, la animación 3D, la simulación), y esa continuidad es precisamente lo que me interesa: no son tecnologías sin pasado, son mezclas nuevas de técnicas viejas.

## 2. Qué entiendo por hibridación

Para Manovich, el software no se limita a digitalizar los medios anteriores: les da un entorno común en el que sus técnicas dejan de estar separadas (Manovich, 2013). La fotografía, el cine, la animación, la arquitectura o la escultura compartían objetivos, pero no herramientas. Dentro del software sí las comparten, y por eso pueden combinarse.

Su concepto de **remixabilidad profunda** (*deep remixability*) va un paso más allá de mezclar contenidos: lo que se combina son los métodos de cada medio (Manovich, 2013). No se trata de poner una fotografía dentro de una animación, sino de que los *métodos* de un medio se apliquen a otro: la cámara virtual del cine en un entorno 3D, el modelado de la escultura en el diseño de un edificio, la tipografía en movimiento en una película.

La pregunta que guía los dos ensayos es, por tanto, esta:

> **¿Cómo está transformando el software la naturaleza de los elementos tradicionales del videojuego (personajes y escenarios) hasta convertirlos en sistemas dinámicos, híbridos e interactivos?**

---

## 3. Caso 1 · MetaHuman Animator (Epic Games)

### La cara como datos 3D

![Metahuman Animator, Unreal Engine, Epic Games](https://cms-assets.unrealengine.com/cm6ts095h04fm07oh6wxhfjst/resize=width:1000/quality=value:90/auto_image/cmayoyr0b1ysd07o1cq55tyg9)

Cada vez que he rigeado una cara me he encontrado con los mismos problemas, como que los parpados y labios se muevan correctamente, o el hecho de animar una cara a mano pretendiendo que sea realista. MetaHuman Animator, publicado por Epic Games en junio de 2023 como parte del plugin MetaHuman para Unreal Engine (CG Channel, 2023), responde con otra estrategia: no animar la cara, sino grabarla. Lo he elegido porque en él la actuación, la captura, el rigging y la animación dejan de ser etapas sucesivas y se convierten en un único flujo de software.

El sistema recibe una actuación (datos de profundidad de un iPhone o iPad, cámaras estéreo en casco, vídeo monocular o incluso solo audio) y la resuelve sobre una malla del actor, el MetaHuman Identity (Epic Games, s. f.-a). El resultado son curvas de animación para el *control rig* facial del personaje, que se exportan como Animation Sequence o Level Sequence y se pueden retocar a mano. La versión 5.8 ya añade captura corporal desde una sola cámara y funcionamiento en Linux y macOS.

Manovich sostiene que el software hibrida las *técnicas* de los medios, no solo sus contenidos (Manovich, 2013), y aquí ocurre de forma casi literal. Del teatro y el cine llega la actuación; de la captura de movimiento, la medición; de la animación 3D, el rig y las curvas; del modelado, la anatomía del personaje. Todo se traduce al mismo lenguaje: valores de controles faciales. Por eso el audio puede acabar siendo animación (la voz produce movimiento) (Epic Games, s. f.-b) y el vídeo de un actor puede acabar siendo una curva editable, igual que un fotograma clave dibujado a mano. La actuación pasa a ser un dato fácilmente manipulable. 

No es una mera suma de piezas: el rig es el idioma común que permite que entradas tan distintas produzcan el mismo tipo de salida. Antes, la expresividad facial dependía de la sensibilidad del animador y de horas de ajuste; ahora una parte de esa sensibilidad viaja dentro de la actuación y el software la interpreta. Lo que antes eran oficios separados se vuelve un mismo pipeline, y eso es exactamente lo que Manovich entiende por hibridación: técnicas que se transforman al convivir, no herramientas que se suman (Manovich, 2013).

Observación desde mi práctica: el skinning de labios y párpados exige mucho refinado, y animar a keyframes una cara realista es muy costoso, porque el ojo humano detecta cualquier error de ritmo. En este medio el esfuerzo se sitúa en otro punto: el resultado es válido para producción, aunque conviene retocarlo, y ahí interviene el artista técnico con scripts, herramientas y plugins de apoyo. Además, al ser gratuito y de gran relación calidad/precio, está al alcance de equipos pequeños.

Lo veo como el surgimiento de un rol propio dentro de este medio: el de quien dirige y corrige la expresión. Sigue siendo necesario el criterio para decidir qué emoción pide la escena, el ojo para detectar un labio que no sella bien y un personaje bien construido que reciba los datos sin deformarse. El software resuelve la parte medible, pero la decisión de qué se quiere contar sigue siendo humana.


#### Esquema del flujo de trabajo (pipeline)

```mermaid
flowchart LR
    A[Actuación humana] --> B[Captura<br/>iPhone · HMC · vídeo · audio]
    B --> C[Resolución sobre<br/>MetaHuman Identity]
    C --> D[Curvas del Control Rig facial]
    D --> E[Retoque del artista]
    E --> F[Personaje digital<br/>en Unreal Engine]
```

#### Recursos

- Documentación oficial: [MetaHuman Animator in Unreal Engine](https://dev.epicgames.com/documentation/metahuman/metahuman-animator-in-unreal-engine)
- [Audio Driven Animation](https://dev.epicgames.com/documentation/metahuman/audio-driven-animation-for-metahuman)
- [Novedades de la versión 5.8](https://dev.epicgames.com/documentation/metahuman/metahuman-5-8-release-notes-in-unreal-engine)
- Lanzamiento: [CG Channel, 15 de junio de 2023](https://www.cgchannel.com/2023/06/epic-games-releases-metahuman-animator/)

---

## 4. Caso 2 · THE FINALS (Embark Studios)

### Estructuras como sistema

![Destrucción del escenario en The Finals, Embark Studios](https://i.ytimg.com/vi/lZtn_85-VYc/maxresdefault.jpg)
Video análisis complementario: https://www.youtube.com/watch?v=lZtn_85-VYc

En casi todos los videojuegos un edificio es una fachada sin mayor complejidad. En THE FINALS, lanzado por Embark Studios en diciembre de 2023 sobre Unreal Engine 5, es una estructura que se evalúa, se rompe y modifica el terreno de juego. Lo elijo porque en él arquitectura, geometría, física y diseño de juego no se pueden separar.

El flujo parte de la arquitectura. Björkerud (s. f.) describe la herramienta Building Creator, desarrollada en Houdini**, que ensambla los edificios** a partir de módulos procedurales (muros, suelos, tejados, ventanas) sobre una malla de bloqueo, con interiores completos y colisiones automatizadas. Los activos se fracturan de antemano en Houdini, con las costuras ocultas hasta que reciben daño, ya que fracturar en tiempo real sería demasiado costoso e impredecible (Björkerud, s. f.). Según Embark, una capa llamada Strain evalúa la integridad estructural y decide cuándo una parte deja de sostenerse, tras lo cual la simulación física gestiona los escombros (Isaksson, 2024). La destrucción se simula en el servidor, de modo que todos los jugadores comparten el mismo estado del edificio (Isaksson, 2024).

Para Manovich, la remixabilidad profunda consiste en aplicar las técnicas de un medio a otro (Manovich, 2013). Aquí**, las reglas de composición y estructura de la arquitectura actúan como datos de entrada de un simulador, y la planta de un edificio funciona como un sistema de cargas. El plano es, a la vez, representación y comportamiento.** Además, el diseño de juego se funde con la física y hace de la destrucción una propiedad estructural de la experiencia: derribar un muro modifica rutas, líneas de visión y decisiones tácticas, y los escombros pasan a formar parte del terreno. El escenario es parte de la propia acción.

No se trata de un edificio con efectos de destrucción añadidos, sino de un medio propio donde la construcción, la ruptura y la táctica pertenecen a un mismo sistema. La actualización PRIME TIME (octubre de 2026) lo lleva más lejos con la destrucción gradual, en la que un suelo puede combarse mientras se combate sobre él (IDC Games, 2026). Embark insiste además en que el caos debe seguir siendo legible: la simulación solo funciona como diseño si el jugador entiende por qué el edificio se comporta así y puede anticiparlo (Isaksson, 2024).

Observación desde mi práctica: el análisis se basa en fuentes técnicas y secundarias, sin experiencia directa de juego. Sí conozco el problema de fondo: he creado rocas y muros de hormigón destructibles en Unreal y sé que lo difícil es equilibrar calidad y rendimiento. Siempre priorizo el rendimiento, vigilo la GPU en tiempo real y hago pruebas de estrés con más carga de la que tendrá el producto final. En un juego donde todo se rompe, esa disciplina forma parte del propio diseño: cada decisión de topología, de fracturación o de coste de simulación influye en cómo se juega. Por eso me parece una frontera interesante para el artista técnico: la geometría se diseña no solo para ser vista, sino para comportarse.


#### Esquema del flujo de trabajo (pipeline)

```mermaid
flowchart LR
    A[Diseño arquitectónico<br/>y blockout] --> B[Building Creator<br/>módulos procedurales en Houdini]
    B --> C[Fracturación previa<br/>de los activos]
    C --> D[Strain: evaluación<br/>de integridad estructural]
    D --> E[Simulación física<br/>de escombros en servidor]
    E --> F[Nuevo espacio jugable]
```

#### Recursos

- [Engineering Mayhem: Technical Deep-Dive into Environmental Destruction in THE FINALS](https://www.gdcvault.com/play/1034307/Engineering-Mayhem-Technical-Deep-Dive) (GDC 2024, Måns Isaksson, Embark Studios)
- [Creating Procedural Buildings In THE FINALS With Houdini](https://80.lv/articles/how-embark-studios-built-procedural-environments-for-the-finals-using-houdini) (80 Level, marzo de 2026)
- [Making the procedural buildings of THE FINALS using Houdini](https://www.sidefx.com/community/making-the-procedural-buildings-of-the-finals-using-houdini/) (SideFX, artículo original de Björkerud)
- [Resumen de PRIME TIME y la *Dynamism Upgrade*](https://idcgames.com/en/the-finals/news/the-finals-makes-buildings-bend%2C-swing-and-fight-back-in-its-biggest-destruction-upgrade-yet-2026-10-05-11-30-14024) (IDC Games, octubre de 2026; fuente secundaria, que resume el showcase de desarrolladores)
- Vídeo del showcase de PRIME TIME: [YouTube](https://www.youtube.com/watch?v=Zm9sF-ijcB4)

---

## 5. Reflexión final: personajes y escenarios como sistemas

Los dos casos describen el mismo fenómeno desde lados opuestos. En MetaHuman Animator, el personaje es un modelo que recibe datos procedentes de una actuación, y la hibridación se concentra en el rig. En THE FINALS, el escenario es un sistema que responde, y la hibridación se concentra en el paso de la estructura arquitectónica a la simulación. En ambos, el software no se limita a abaratar la producción: da lugar a medios nuevos, con una idea propia de lo que es un personaje y de lo que es un escenario (Manovich, 2013).

También hay límites que conviene reconocer. Que una herramienta lo haga posible no implica que el proceso sea sencillo, barato o accesible: hay hardware, conocimiento, rendimiento y tiempo de producción detrás. La destrucción de THE FINALS exige un servidor que simule y un equipo que la acote, y la animación facial automática exige ojo para corregir. Estos medios requieren un perfil propio, el de un director de sistemas más que un artesano de cada fotograma. En mi caso, esa figura se parece mucho a la del artista técnico.

---

## 6. Bibliografía y enlaces

La bibliografía completa está en [`references/bibliografia.md`](references/bibliografia.md).

## 7. Créditos de imágenes y recursos multimedia

| Recurso | Autoría |
|---|---|
| Diagramas de flujo (Mermaid) | Elaboración propia |
| Captura del proceso con MetaHuman Animator | [Metahuman, Epic Games](https://www.metahuman.com/news/delivering-high-quality-facial-animation-in-minutes-metahuman-animator-is-now-available?lang=es-ES) |
| Escenario destruido de THE FINALS | [Random Madness, Youtube](https://www.youtube.com/watch?v=lZtn_85-VYc) |

Las marcas, los nombres y los materiales de terceros pertenecen a sus propietarios: MetaHuman y Unreal Engine, a Epic Games; THE FINALS, a Embark Studios.

## 8. Declaración de uso de inteligencia artificial

Se ha utilizado Claude (Anthropic) como apoyo durante la planificación y documentación del trabajo, para localizar y contrastar fuentes y organizar los conceptos de análisis. También se ha usado para corregir y acabar el código simple de "Mermaid" de los esquemas. La experiencia profesional que sustenta las reflexiones es propia.

Anthropic. (2026). *Claude* [Modelo de lenguaje de gran tamaño]. https://claude.ai

## 9. Licencia

Este trabajo se publica bajo licencia [Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es). Los materiales de terceros mantienen sus licencias y derechos originales.


