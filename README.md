# DEV26-G04-P3

Videojuego de disparos 3D para un solo jugador que consiste en disparar pintura a veletas con ayuda de compañeros y enfrentando a enemigos que se mueven y disparan como nosotros.

La estructura está basada en el enunciado de la [Práctica 3 (Pringa-Veletas)](https://narratech.com/es/desarrollo-de-videojuegos/herramientas/pringa-veletas/) de la asignatura **Desarrollo de Videojuegos**, donde destacamos las siguientes características:

---

## 🎮 Características Principales y Mecánicas

A. Hay un mundo virtual consistente en un nivel principal que representa una «arena de combate» con distintos obstáculos y localizaciones. Cada vez que empieza el juego cuatro participantes, dos por cada equipo (equipo rojo y equipo azul), aparecen aleatoriamente en distintos puntos de la arena, así como una serie de 9 objetivos (veletas) que también pueden aparecer en distintas localizaciones y otros recursos como armas, recargas de munición y «duchas». Hay un menú al inicio y otro al final de la partida.

B. Nuestro protagonista interactúa con distintos objetos, como armas, recargas de munición, duchas y veletas. Hay tres tipos de arma: pistola, rifle y lanzagranadas… siendo cada una más poderosa que la anterior en cuanto a la capacidad de «pringar» (dañar) veletas y otros jugadores, pero también más lenta y de munición más escasa y valiosa. Sobre la pantalla se muestra un resumen del inventario del protagonista (las armas que va cogiendo, salvo la pistola que tiene de serie) y cuando se selecciona un arma también se muestra la munición restante. Si nuestro protagonista está muy pringoso, porque ha recibido mucho daño (pringue) de los proyectiles amigos o enemigos, aparece un icono que indica que ya no puede disparar y necesita pasarse por la ducha para recuperar su limpieza original.

C. Las veletas, al igual que los demás personajes, muestran una barra encima de ellos que indica cómo de pringadas están. Según la veleta se va pringando se mueve a menor velocidad y cuando está muy pringada se para totalmente, cambiando su color al del equipo del último jugador que la disparó y contando como 1 punto para dicho equipo. Cuando un equipo ha parado 5 veletas se declara vencedor de la ronda y el nivel con todo su contenido vuelve a reiniciarse. En la pantalla también hay un cronómetro que indica cuánto queda de los 5 minutos que dura la partida completa, más las rondas ganadas y las veletas paradas en esta ronda por cada equipo. El avatar que controlamos puede quedarse incapacitado para disparar si está muy pringado, aunque los avatares tienen mucha más resistencia al pringue que las veletas.

D. Los enemigos buscan los objetivos más interesantes por el nivel, generalmente veletas que tienen cerca pero a veces también nos atacan a nosotros o al otro jugador de nuestro equipo. Con su comportamiento inteligente son capaces de detectar (mediante percepción visual, si hay algún otro jugador cerca), saben el nivel de pringue de cada objetivo y pueden perseguir, huir y hasta disparar desde cierta distancia a las veletas o los jugadores hasta pringarlos del todo.

E. El juego es fácil de superar (solemos ganar) si sabemos equilibrar el disparar veletas con lanzar alguna granada o algo así de contundente a enemigos que estén a punto de llevarse nuestra puntuación. Sin embargo, se vuelve difícil (solemos perder) si jugamos de manera imprudente, sin mucho criterio o si no me coordino bien con mi compañero. 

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

Hay un problema en la carpeta First Person que hay que arreglar con los siguientes pasos: 

* En BP_FirsPersonPlayerController hay que reestablecer el IMC_Default como IMC
* En BP_FirstPersonCharacter hay que reestablecer el IMC_MouseLook como IMC, además de conectar las event action (spliteadas) de los eventos IA_Look al nodo Aim, IA_MouseLook al nodo Aim, IA_Move al nodo Move, e IA_Jump al nodo Jump.

### Ejecutables 
En la sección *Releases* del repositorio se encuentra disponible un ejecutable del proyecto.

---

## 🎥 Video Demo

[![DEMO](https://img.youtube.com/vi/SnG6qBI1S9Y/0.jpg)](https://youtu.be/SnG6qBI1S9Y)

## 📁 Contenido

### 🚿 Duchas 
Sitios especiales que se reparten a lo largo del mapa y permiten recuperar la "salud" a los personajes (jugador y bots) al pasar por ellos. Mientras se permanece en ella se muestra una pequeña luz <strong> azul </strong> indicando que la ducha está limpiando/curando, cuando al personaje no le quede pringue dicha luz se apagará.  

### 🔫 Armas 

Las armas disponibles en el juego son la pistola, el rifle de asalto y el lanzagranadas. La pistola la tiene por defecto el jugador al empezar la partida, el resto de ellas aparecen en puntos específicos del mapa. Cada una de ellas tiene un cargador con balas (con una capacidad máxima concreta de cada arma). 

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

Hay un NPC que comparte equipo con el jugador y otros dos que son del equipo contrario. Pero ambos usarán el mismo *Behaviour Tree* , que es el siguiente. 

``` mermaid 
flowchart TD
    A([INICIO NPC]) --> B{¿Pringue acumulado<br/>superior al límite?}

    B -->|Sí| C[IR A DUCHAS]
    C --> D{¿Está limpio?}
    D -->|No| C
    D -->|Sí| A

    B -->|No| E{¿Hay jugadores enemigos<br/>al alcance?}

    E -->|Sí| F[DISPARAR JUGADOR]
    F --> G{¿Ha alcanzado el límite<br/>de pringue?}
    G -->|Sí| C
    G -->|No| A

    E -->|No| H{¿Veleta limpia<br/>cerca?}

    H -->|Sí| I[DISPARAR VELETA]
    I --> J{¿Ha alcanzado el límite<br/>de pringue?}
    J -->|Sí| C
    J -->|No| A

    H -->|No| K[BUSCAR VELETA]
    K --> A
```

---

## 📚 Referencias

* id Software. (1992). *Wolfenstein 3D* [Videojuego]. Apogee Software.
* Nintendo EAD. (2015). *Splatoon* [Videojuego]. Nintendo.
* Proyas, A. (Director). (2004). *Yo, Robot* [Película]. 20th Century Fox.
* Narratech. (s.f.). Pringa Veletas. Desarrollo de videojuegos. Recuperado el 2 de diciembre de 2026, de https://narratech.com/es/desarrollo-de-videojuegos/herramientas/pringa-veletas/

---

## 📄 Licencia

**Alonso Campillo** y **Juan Girón**, autores de la documentación, código y recursos de este trabajo, concedemos permiso permanente a los profesores de la Facultad de Informática de la Universidad Complutense de Madrid para utilizar nuestro material, con sus comentarios y evaluaciones, con fines educativos o de investigación; ya sea para obtener datos agregados de forma anónima como para utilizarlo total o parcialmente reconociendo expresamente nuestra autoría.

Una vez superada con éxito la asignatura se prevé publicar todo en abierto:
* **Documentación:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
* **Código:** [GNU Lesser General Public License 3.0 (LGPL-3.0)](https://www.gnu.org/licenses/lgpl-3.0.html)
