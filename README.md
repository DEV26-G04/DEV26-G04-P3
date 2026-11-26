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

* **Motor y Plantillas:** Desarrollado en **Unreal Engine 5.8** partiendo de *Spinner Base* (o la plantilla *First Person* con la variante *Arena Shooter*, que incluye vista en primera persona, disparo, cambio de arma y dos enemigos con IA). Se utilizan recursos de *Starter Content*, *Quixel Megascans* y paquetes gratuitos de Fab (*Modular SciFi Season 1 & 2 Starter Bundle*).
* **Dinámica:** Pringar de pintura todas las veletas, esquivando o pringando a los enemigos y cooperando con compañeros que comparten nuestras mismas mecánicas.
* **Sistema de Castigo:** Si el protagonista recibe demasiado daño (pringue) de proyectiles enemigos o amigos, aparece un icono indicando que no puede disparar y debe pasar por la ducha para recuperar su limpieza original.

---

## 📦 Instalación y Uso

### Archivos del proyecto
* `Characters`
* `Weapons`
* `Starter Content`
* `FirstPerson`
* `LevelPrototyping`

Hay un problema en la carpeta First Person que hay que arreglar con los siguientes pasos: 

* En BP_FirsPersonPlayerController hay que reestablecer el IMC_Default como IMC
* En BP_FirstPersonCharacter hay que reestablecer el IMC_MouseLook como IMC, además de conectar las event action (spliteadas) de los eventos IA_Look al nodo Aim, IA_MouseLook al nodo Aim, IA_Move al nodo Move, e IA_Jump al nodo Jump.


### Descarga
📥 [Descargar archivos del proyecto en Google Drive](https://drive.google.com/drive/folders/1x_tmv3YvOeoc-B_lmeuPpOBNb4D0vQCV?pli=1)

---

## 🎥 Video Demo

*(Espacio reservado para el enlace o incrustación del vídeo demostrativo)*

---

## 📁 Contenido

*(To do...)*

---

## 📚 Referencias

* id Software. (1992). *Wolfenstein 3D* [Videojuego]. Apogee Software.
* Nintendo EAD. (2015). *Splatoon* [Videojuego]. Nintendo.
* Proyas, A. (Director). (2004). *Yo, Robot* [Película]. 20th Century Fox.

---

## 📄 Licencia

**Alonso Campillo** y **Juan Girón**, autores de la documentación, código y recursos de este trabajo, concedemos permiso permanente a los profesores de la Facultad de Informática de la Universidad Complutense de Madrid para utilizar nuestro material, con sus comentarios y evaluaciones, con fines educativos o de investigación; ya sea para obtener datos agregados de forma anónima como para utilizarlo total o parcialmente reconociendo expresamente nuestra autoría.

Una vez superada con éxito la asignatura se prevé publicar todo en abierto:
* **Documentación:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
* **Código:** [GNU Lesser General Public License 3.0 (LGPL-3.0)](https://www.gnu.org/licenses/lgpl-3.0.html)
