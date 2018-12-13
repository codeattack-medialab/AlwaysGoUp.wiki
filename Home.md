# AlwaysGoUp!
![](http://games.zenvoid.org/always-go-up/concept.png)

## Notas del desarrollo

La resolución de la pantalla de juego es de 1280x720.

La zona de juego está limitada a 1408 pixels de ancho (22 piezas).

Está disponible el nuevo tileset. Para crear el mapa, hay que eliminar el nodo TileMap antiguo, crear un nuevo y asignar el recurso Tileset2.tres. Las piezas no se deben invertir ni rotar, porque el diseño tiene efecto de sombreado y sólo queda bien en su posición original. Se puede poner alguna rampa pero es preferible utilizar piezas cuadradas en las plataformas para favorecer la mecánica de saltos continuos (además, el deslizamiento por rampas no está muy afinado en el script).

![](http://games.zenvoid.org/always-go-up/ejemplo-tileset.png)

Para la transición de escenas, hay que llamar a la función Global.go_to_scene, pasando como parámetro la ruta de la nueva escena. Por ejemplo, cuando la escena Start termina tiene que dar paso a la escena Game: Global.go_to_scene("res://Game.tscn")

## Asignación de escenas

| Escena / Recurso        | Reservado por... | Notas
| ----------------------- | ---------------- | -----
| HUD                     | Fran             |
| Character               | Roberto          |
| Script Global.gd        | Fran             |
| Start                   | Rubén            |
| Game.tscn               | Roberto          |
| Game.tscn               | Rubén            | Nodo TileMap, se instanciará desde una escena separada
| Script game.gd          | Roberto          |
| End                     | Fran             |
| JumpPad                 | Roberto          |
| project.godot           | Roberto          | Project Settings

## Objetivos a corto plazo

* [ ] Final de juego cuando el jugador llega a la cima. Aplausos o alguna indicación de victoria.
* [ ] Resaltar la última puntuación en la tabla de puntuaciones.
* [ ] Pruebas y corrección de errores.

## Descargas

### Código fuente

| Versión | Fecha | Notas
| ------- | ----- | -----
| [Dev#1](http://games.zenvoid.org/always-go-up/AlwaysGoUp-20181207.zip) | 2018.12.07 | Primera revisión, es la base para el desarrollo posterior.
| [Dev#2](http://games.zenvoid.org/always-go-up/AlwaysGoUp-20181208-Dev2.zip) | 2018.12.08 | Tileset definitivo. Final de partida cuando el fuego alcanza al cerdito y efectos especiales. Convertido el script Golbal.gd en un "Singleton" y eliminada la escena Global.tscn. Función global para cambiar de escena.
| [Dev#3](http://games.zenvoid.org/always-go-up/AlwaysGoUp-20181211-Dev3.zip) | 2018.12.11 | Fondo definitivo.
| [Dev#4](http://games.zenvoid.org/always-go-up/AlwaysGoUp-20181213-Dev4.zip) | 2018.12.13 | Escena de comienzo, HUD con marcadores de tiempo y puntuación, nuevo mapa
| [Beta#1](http://games.zenvoid.org/always-go-up/AlwaysGoUp-20181214-Beta1.zip) | 2018.12.14 | Escena final con las mejores puntuaciones. Nuevos sonidos y música.

### Ejecutables

| Versión | Sistema |
| ------- | ------- |
| [Beta#1](http://games.zenvoid.org/always-go-up/AlwaysGoUp_Beta1_Linux.tar.xz) | Linux 64
| [Beta#1](http://games.zenvoid.org/always-go-up/AlwaysGoUp_Beta1_Windows.zip) | Windows 64
| [Beta#1](http://games.zenvoid.org/always-go-up/AlwaysGoUp_Beta1_MacOSX.zip) | MacOS X
