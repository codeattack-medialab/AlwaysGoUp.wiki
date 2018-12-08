# AlwaysGoUp!
![](http://games.zenvoid.org/always-go-up/concept.png)

## Notas del desarrollo

La resolución de la pantalla de juego es de 1280x720.

La zona de juego está limitada a 1408 pixels de ancho.

El mapa conviene hacerlo **después** de que la parte artística esté avanzada, porque el tileset actual es provisional. Se pueden ir haciendo bocetos y probando cosas en el mapa, pero habrá que volver a crearlo cuando cambiemos el tileset por el definitivo.

## Asignación de escenas

| Escena / Recurso        | Reservado por... | Notas
| ----------------------- | ---------------- | -----
| HUD                     | Fran             |
| Character               | Roberto          |
| Script Global.gd        | Roberto          |
| Start                   | Rubén            |
| Game.tscn               | Rubén            | Edición del mapa (nodo TileMap)
| Script game.gd          | Roberto          |
| End                     | Fran             |
| JumpPad                 | Roberto          |
| project.godot           | Roberto          | Project Settings

## Objetivos a corto plazo

* [x] Tileset definitivo.
* [ ] Primera versión de la escena de comienzo de juego (Start).
* [ ] Primera versión de la escena HUD con el marcador de puntuación.
* [x] Final de partida cuando el cerdito es alcanzado por el fuego.

## Descargas

| Versión | Fecha | Notas
| ------- | ----- | -----
| [Dev#1](http://games.zenvoid.org/always-go-up/AlwaysGoUp-20181207.zip) | 2018.12.07 | Primera revisión, es la base para el desarrollo posterior.
