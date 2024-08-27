Explicacion:

Para este proyecto voy a usar la estrategia de los eventos de Unity. Los cuales llamaran los eventos de Fmod.

Para un ejemplo, vamos a usar el evento de cuando tocamos la pantalla durante el juego debe de pasar una de dos cosas.

1. Hay un topo, debe sonar al topo.
2. No hay topo, debe sonar pasto o tierra.

## Eventos dentro de Unity

![EventosTouchTopo](/images/EventosTouchTopo.png)

### Hay topo

Para cuando haya topo se va a ejecutar lo que haya en el evento `On Topo Touch`

### No hay topo
Para cuando no haya topo se va a ejecutar lo que haya en el evento `On Touch Screen`


Por lo que para este caso, es ahi donde deberia buscar el script de la libreria `Fmod` y llamar a su funcion `Play()` como lo indica en la imagen.