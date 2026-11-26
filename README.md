# DEV26-G04-P3

Videojuego de disparos 3D para un solo jugador que consiste en disparar pintura a veletas con ayuda de compañeros y enfrentando a enemigos que se mueven y disparan como nosotros.

La estructura está basada en el enunciado de la [Práctica 3 (Pringa-Veletas)](https://narratech.com/es/desarrollo-de-videojuegos/herramientas/pringa-veletas/) de la asignatura **Desarrollo de Videojuegos**, donde destacamos las siguientes características:

---

## 🎮 Características Principales y Mecánicas

### A) Exploración del Mundo, Cámaras y Baldosas Mágicas
Hay un mundo virtual por explorar que consiste en **3 niveles diferentes** representando el interior del caserón del brujo, el prado exterior —cuyo paisaje, además de la fachada exterior del caserón, tiene un molino al este (visualmente a la derecha del caserón)— y la cima de un monte al norte (visualmente arriba del caserón), al que accedemos acercándonos al inicio del camino que lleva a dicha cima.

* **Controles base:** Movimiento con **clic izquierdo** e interacción con **clic derecho** del avatar que controla el jugador.
* **Comportamiento de la cámara:**
  * *Interior del caserón:* Cámara fija en tercera persona cercana al avatar.
  * *Prado exterior:* Cámara casi cenital (no se ve la cima del monte) que sigue los movimientos del avatar sin rotar y desde cierta distancia.
  * *Camino al norte:* Cámara fija que observa al avatar desde muy lejos, permitiendo ver el caserón y el prado exterior con el molino.
* **Sistema de luz y color:** Dentro del caserón hay tres baldosas mágicas (roja, verde y azul) que se activan o desactivan al pisarlas. Al activarse, iluminan el interior de ese color y, al combinarlas, generan nuevos colores que habilitan distintos hechizos en el entorno.

### B) Posesión y Físicas
Cambiando la luz de las baldosas podemos dar vida a varios objetos inanimados, que se mueven gracias a la física o a la «posesión» del jugador, usando controles de entrada y cámaras diferentes según el objeto. Esto permite avanzar en las tareas encomendadas por el brujo con el objetivo último de fabricar sacos de harina para su repostería.

### C) Tarea 1: Reparación del Carro (Hechizo de Levitación)
* **Ubicación:** En el prado, cerca de la fachada del caserón.
* **Requisito:** Luz **amarilla** (baldosas **roja + verde** activas).
* **Mecánica:** Al hacer **clic derecho** sobre la rueda de repuesto (que brilla con luz amarilla), se activa el hechizo de levitación. La cámara queda fija en perspectiva hacia el carro y el movimiento del ratón deja de controlar al avatar para mover «telepáticamente» la rueda por el aire hasta encajarla en el carro volcado, reparándolo mágicamente.

### D) Tarea 2: Carga de Trigo (Hechizo de Propulsión)
* **Ubicación:** En la cima del monte al norte del caserón.
* **Requisito:** Carro previamente reparado y luz **morada** (baldosas **roja + azul** activas).
* **Mecánica:** Hay que cargar **3 barriles de trigo** en el carro. Como pesan demasiado, el jugador debe colocarse cerca de un barril (brillando en morado), apuntar hacia el carro y hacer **clic derecho** para empujarlo monte abajo mediante el hechizo de propulsión. Si un barril choca contra obstáculos del escenario que no sean el carro arreglado, recibe daño; si acumula demasiado, se destruye y reaparece en su posición original a los 5 segundos.

### E) Tarea 3: Transporte al Molino (Hechizo de Conducción)
* **Ubicación:** Prado este, cruzando el puente sobre el río hasta el pie del molino.
* **Requisito:** Carro reparado, cargado con los 3 barriles (brillando en cian) y luz **cian** (baldosas **verde + azul** activas).
* **Mecánica:** Al hacer **clic derecho**, el jugador toma el control del carro con una cámara muy cercana en primera persona para recorrer un camino tortuoso:
  * *Movimiento del ratón:* Gira el vehículo-avatar levemente a izquierda o derecha.
  * *Mantener clic izquierdo:* Acelera el carro (soltarlo reduce la velocidad progresivamente debido a su alta inercia).
  * *Penalización:* Si el carro se sale totalmente del camino, reaparece en su posición inicial sin barriles, obligando a repetir la segunda tarea.
* **Progresión y Guardado:** Al llegar al molino se completa el juego y vuelve a empezar desde el principio, añadiendo un **saco de harina** dentro del caserón como trofeo permanente guardado en el disco duro para futuras partidas.

---

## 🛠️ Punto de Partida y Dinámica de Combate

* **Motor y Plantillas:** Desarrollado en **Unreal Engine 5.8** partiendo de *Spinner Base* (o la plantilla *First Person* con la variante *Arena Shooter*, que incluye vista en primera persona, disparo, cambio de arma y dos enemigos con IA). Se utilizan recursos de *Starter Content*, *Quixel Megascans* y paquetes gratuitos de Fab (*Modular SciFi Season 1 & 2 Starter Bundle*).
* **Dinámica:** Pringar de pintura todas las veletas, esquivando o pringando a los enemigos y cooperando con compañeros que comparten nuestras mismas mecánicas.
* **Sistema de Castigo:** Si el protagonista recibe demasiado daño (pringue) de proyectiles enemigos o amigos, aparece un icono indicando que no puede disparar y debe pasar por la ducha para recuperar su limpieza original.

---

## 📦 Instalación y Uso

### Archivos del proyecto
* `Characters`
* `Cursor`
* `Stylized Provencal`
* `Starter Content`
* `TopDown`
* `LevelPrototyping`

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

* *Splatoon* (Nintendo, 2015)
* *Wolfenstein 3D* (id Software, 1992)
* *Yo, Robot* (20th Century Fox, 2004)

---

## 📄 Licencia

**Alonso Campillo** y **Juan Girón**, autores de la documentación, código y recursos de este trabajo, concedemos permiso permanente a los profesores de la Facultad de Informática de la Universidad Complutense de Madrid para utilizar nuestro material, con sus comentarios y evaluaciones, con fines educativos o de investigación; ya sea para obtener datos agregados de forma anónima como para utilizarlo total o parcialmente reconociendo expresamente nuestra autoría.

Una vez superada con éxito la asignatura se prevé publicar todo en abierto:
* **Documentación:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
* **Código:** [GNU Lesser General Public License 3.0 (LGPL-3.0)](https://www.gnu.org/licenses/lgpl-3.0.html)
