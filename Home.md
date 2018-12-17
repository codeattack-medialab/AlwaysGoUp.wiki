# AlwaysGoUp!
![](http://games.zenvoid.org/always-go-up/concept.png)

## Notas del desarrollo

La resolución de la pantalla de juego es de 1280x720.

La zona de juego está limitada a 1408 pixels de ancho (22 piezas).

Está disponible el nuevo tileset. Las piezas no se deben invertir ni rotar, porque el diseño tiene efecto de sombreado y sólo queda bien en su posición original. Se puede poner alguna rampa pero es preferible utilizar piezas cuadradas en las plataformas para favorecer la mecánica de saltos continuos (además, el deslizamiento por rampas no está muy afinado en el script).

![](http://games.zenvoid.org/always-go-up/ejemplo-tileset.png)

Para la transición de escenas, hay que llamar a la función Global.go_to_scene, pasando como parámetro la ruta de la nueva escena. Por ejemplo, cuando la escena Start termina tiene que dar paso a la escena Game: Global.go_to_scene("res://Game.tscn")

## Versión web

[Always Go Up - Beta#2](http://games.zenvoid.org/always-go-up/AlwaysGoUp_Beta2.html)

## Ejecutables

| Versión | Sistema |
| ------- | ------- |
| [Beta#2](http://games.zenvoid.org/always-go-up/AlwaysGoUp_Beta2_Linux.tar.xz) | Linux 64
| [Beta#2](http://games.zenvoid.org/always-go-up/AlwaysGoUp_Beta2_Windows.zip) | Windows 64
