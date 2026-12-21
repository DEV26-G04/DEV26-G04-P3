# DEV26-G04-P3
---
### Realizada por [Alonso Campillo](https://github.com/AlonsoCampi09) y [Juan Girón](https://github.com/JuanUNI001) 
---

Videojuego de disparos 3D para un solo jugador que consiste en disparar pintura a veletas con ayuda de compañeros y enfrentando a enemigos que se mueven y disparan como nosotros.

La estructura está basada en el enunciado de la [Práctica 3 (Pringa-Veletas)](https://narratech.com/es/desarrollo-de-videojuegos/herramientas/pringa-veletas/) de la asignatura **Desarrollo de Videojuegos**, donde destacamos las siguientes características:

---

## 🎮 Características Principales y Mecánicas

A. El juego empieza en un escenario que simula una arena de batalla donde el jugador se enfrentará en una competición 2 vs 2 (siendo los demás participantes NPC's) por ver quien "captura" antes los 5 objetivos, en esta ocasión las llamamos veletas, usando sus armas de pintura dentro del tiempo cronometrado. Al inicio del juego hay un menú para comenzar la partida, y al agotarse el tiempo sale otro menú con la opción de volver a jugar. 

B. El jugador puede obtener tres tipos de armas: una pistola, un rifle y un lanzagranadas. La información sobre qué armas ha recolectado, cuál tiene equipada en ese momento y cuánta munición le queda se muestra en la pantalla en todo momento (si se queda sin munición debe recoger alguna caja de las que están repartidas por el escenario). 

   Si el jugador ha recibido demasiado pringue, este no puede disparar hasta que vaya a alguna de las duchas que hay por el mapa para limpiarse mientras se queda quieto. 

C. En cuanto a las veletas, cuando el jugador se acerca a alguna de ellas puede ver su barra de vida, donde el color de esta refleja cuál equipo tiene ya su control. Cuando algún equipo captura 5 veletas, gana la ronda y se continua con la partida, reiniciándose todos los elementos (jugador, NPC's, veletas...). Además de la información de las armas, también es visible el tiempo que queda de partida, las veletas capturadas, las rondas ganadas...

D. Los enemigos buscan los objetivos más interesantes por el nivel, generalmente veletas que tienen cerca pero a veces también atacan al jugador o a su compañero. Con su comportamiento inteligente son capaces de detectar (mediante percepción visual, si hay algún otro jugador cerca), saben el nivel de pringue de cada objetivo y pueden perseguir, huir y hasta disparar desde cierta distancia a las veletas o los jugadores hasta pringarlos del todo.

E. El juego es fácil de superar (es decir, ganar) si se sabe equilibrar el disparar veletas con combatir a los enemigos que estén a punto de llevarse la puntuación. Sin embargo, se vuelve difícil (es decir, perder) si se juega de manera imprudente, sin mucho criterio o si no hay coordinación con el compañero. 

---

## 🛠️ Punto de Partida y Dinámica de Combate

* **Motor y Plantillas:** Desarrollado en **Unreal Engine 5.8** partiendo del proyecto <a href = "https://github.com/narratech/spinner-base"> *Spinner Base* </a>.
* **Dinámica:** Pringar de pintura todas las veletas, esquivando o pringando a los enemigos y cooperando con compañeros que comparten nuestras mismas mecánicas.
* **Sistema de Castigo:** Si el protagonista recibe demasiado daño (pringue) de proyectiles enemigos o amigos, aparece un icono indicando que no puede disparar y debe pasar por la ducha para recuperar su limpieza original.

---

## 📦 Instalación y Uso

### Archivos del proyecto
Hay que descargarse algunas carpetas desde el siguiente enlace de [Google Drive](https://drive.google.com/drive/folders/1x_tmv3YvOeoc-B_lmeuPpOBNb4D0vQCV?pli=1). Estas son: 

* `Characters`
* `Weapons`
* `Starter Content`
* `FirstPerson`
* `LevelPrototyping`

La estructura del proyecto es la siguiente (sin incluir las carpetas de Drive que van dentro de Content) 

```text
DEV26-G04-P3/
├── Config/
├── Content/
|   ├── Spinner_Base
|   ├── DEV26_G04_P3
└── └── fix
```

* Dentro de la carpeta Content/Spinner Base está el punto de partida, donde nosotros hemos completado algunas   funcionalidades que faltaban. 

* En la carpeta de Content/DEV26-G04-P3 se encuentra la fuente de texto que se usa en el juego, más la interfaz de usuario correspondiente al menú principal y al menú final. 

* Dentro de las carpetas descargadas de Drive, concretamente en FirstPerson, hay un problema que hay que arreglar de la siguiente manera:

     En la carpeta Content/fix hay que copiar los dos archivos (BP_FirstPersonCharacter.uasset y
     BP_FirstPersonPlayerController.uasset) y pegarlos de vuelta en la carpeta First Person. 

### Ejecutables 
En la sección *Releases* del repositorio se encuentra disponible un ejecutable del proyecto.

---

## 🎥 Video Demo

[![DEMO](https://img.youtube.com/vi/SnG6qBI1S9Y/0.jpg)](https://youtu.be/SnG6qBI1S9Y)

## 📁 Contenido

### 🚿 Duchas 
Sitios especiales que se reparten a lo largo del mapa y permiten recuperar la "salud" a los personajes (jugador y bots) al pasar por ellos. Mientras se permanece en ella se muestra una pequeña luz <strong> azul </strong> indicando que la ducha está limpiando/curando, cuando al personaje no le quede pringue dicha luz se apagará.  

### 🔫 Armas 

Las armas disponibles en el juego son la pistola, el rifle de asalto y el lanzagranadas. Las tres aparecen en puntos específicos del mapa y cada una de ellas tiene un cargador con balas (con una capacidad máxima concreta de cada arma). 

| | Cadencia | Cargador | Potencia|
| ----  | -------- | -------- | --------|
| Pistola| Baja| Poco | Baja |
| Rifle | Alta| Mucho | Media |
| Lanzagranadas | Poca | Poco | Alta |

#### Munición 
Para poder cargar el arma, en el mapa se encontrarán varias cajas de munición por las cuales el jugador debe pasar a través de ellas para obtenerlas. 

### Veletas 
Objetivos del jugador y de los NPC's. A medida que van llenándose de pringue, van reduciendo su velocidad de giro hasta detenerse.  
### 📺 Interfaz de usuario 

#### Menú principal 
<img src="https://docs.google.com/drawings/d/e/2PACX-1vSOhr8SNRpNhtud-FOU2kRQpfrodcEk7ubUlPZr0f23mU29cAXa4gvANlV_U8DWzH1h9Uj6cjmm66Kn/pub?w=480&amp;h=360">

#### HUD de armas 
##### Boceto

<img src="https://docs.google.com/drawings/d/e/2PACX-1vSgbM4lwDzel9wGdrH20Dx8nK45DoeVL3iAYBNNocZTK1nFUgBYBmGxWweDcaMJVmK7HvwxLm8WijgL/pub?w=480&amp;h=480">

Dos elementos principales; a la derecha se encuentran los slots de las armas que has recogido, y a la izquierda la munición que te queda de dicha arma. La arma que llevas equipada en ese momento se representa mediante un bordeado verde en su *slot*.

#### HUD de la arena 
##### Boceto
<img src="https://docs.google.com/drawings/d/e/2PACX-1vTtpIVv0E4acZbfm1-gCfmHLwM88j0EvHj7q4rNd2AXl7Vfh9DYipd7zavxxIx0y04Kriy4rBtC7_8J/pub?w=480&amp;h=360">

Informa al jugador de 
* Tiempo restante de la partida. 
* Rondas ganadas por cada equipo. 
* Puntos obtenidos por cada equipo en la ronda actual. 

Además, cada vez que finalice una ronda se mostrará durante 2.5 segundos una pantalla resumen de como va la partida hasta el momento. 

#### Menú "Fin de partida"
<img src="https://docs.google.com/drawings/d/e/2PACX-1vSsH9KwkRP65GIXzDewuxMnjtIZ4Vl-lOnSBsynyO2RxxWHjv59bCUyeWytxyoiQ3Fq-EN7zzitxlLR/pub?w=480&amp;h=360">

### 👾 IA de los NPC's 
Tienen tres comportamientos: 

1. Ir a por el jugador
2. Ir a la ducha
3. Ir a por la veleta

Hay un NPC que comparte equipo con el jugador y otros dos que son del equipo contrario. Pero ambos usarán el mismo Árbol de Comportamiento , que es el siguiente. 

``` mermaid 

flowchart TD
    A([INICIO]) --> B[PERCEPCIÓN VISUAL]
    
    B --> C[Detectar jugadores,<br/>veletas y duchas]
    
    C --> D{¿Pringue propio<br/>superior al límite?}
    
    D -->|Sí| E[IR A DUCHAS]
    E --> F{¿Está limpio?}
    F -->|No| E
    F -->|Sí| A
    
    D -->|No| G{¿Hay jugadores<br/>visibles?}
    
    G -->|Sí| H[VALORAR OBJETIVOS]
    G -->|No| M{¿Hay veletas<br/>visibles?}
    
    H --> I[Evaluar equipo,<br/>distancia y nivel<br/>de pringue del objetivo]
    
    I --> J{¿Existe una amenaza<br/>demasiado peligrosa?}
    
    J -->|Sí| K[HUIR / BUSCAR<br/>COBERTURA]
    K --> A
    
    J -->|No| L{¿Hay enemigos<br/>al alcance?}
    
    L -->|Sí| N[DISPARAR JUGADOR]
    L -->|No| M
    
    M -->|Sí| O[DISPARAR VELETA]
    M -->|No| P[BUSCAR VELETA]
    
    N --> A
    O --> A
    P --> A
```

---

## 📚 Referencias

* id Software. (1992). *Wolfenstein 3D* [Videojuego]. Apogee Software.
* Nintendo EAD. (2015). *Splatoon* [Videojuego]. Nintendo.
* Valve. (2012). Counter-Strike: Global Offensive [Videojuego]. Valve Corporation.
* Proyas, A. (Director). (2004). *Yo, Robot* [Película]. 20th Century Fox.
* Narratech. (s.f.). Pringa Veletas. Desarrollo de videojuegos. Recuperado el 2 de diciembre de 2026, de https://narratech.com/es/desarrollo-de-videojuegos/herramientas/pringa-veletas/
---

## 📄 Licencia

**Alonso Campillo** y **Juan Girón**, autores de la documentación, código y recursos de este trabajo, concedemos permiso permanente a los profesores de la Facultad de Informática de la Universidad Complutense de Madrid para utilizar nuestro material, con sus comentarios y evaluaciones, con fines educativos o de investigación; ya sea para obtener datos agregados de forma anónima como para utilizarlo total o parcialmente reconociendo expresamente nuestra autoría.

Una vez superada con éxito la asignatura se prevé publicar todo en abierto:
* **Documentación:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
* **Código:** [GNU Lesser General Public License 3.0 (LGPL-3.0)](https://www.gnu.org/licenses/lgpl-3.0.html)
