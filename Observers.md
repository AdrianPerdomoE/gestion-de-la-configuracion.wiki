# ¿Qué son?
En programación, un **"observable"** se refiere a un patrón de diseño o una abstracción que se utiliza en programación reactiva y programación asíncrona. La programación reactiva se centra en manejar flujos de datos y eventos de manera eficiente y concisa. Un **"observable"** es una entidad que emite secuencias de eventos o valores a lo largo del tiempo, y los observadores pueden suscribirse a estos observables para recibir notificaciones cuando se produzcan eventos o cambios en los valores.

# Caso de uso en el proyecto
Durante la realizacion del proyecto nos encontramos con la dificultad de que al momento de añadir o eliminar productos al carrito, el icono en la parte superior derecha no actualizaba su valor hasta volver a cargar la pagina o el componente y no se sentia fluida la experiencia, por lo cual investigando nos dimos cuenta que era necesario que implementaramos un patron observer.
`public carritoState = new Subject<Kart>();`
En angular añadimos esta linea de codigo en el servicio de carrito, esto es asi, porque ese servicio es inyectado en los componentes al importarlo e incuirlo en el constructor, por lo cual, Hay una unica instancia en todo el proyecto en todo momento lo cual no favorece ya que al suscribirnos al estado del carro (Suscribirse se refire a volver un suscriptor del observable y de esta manera, cada cambio que se haga sera notificado a sus suscriptores para que estos actualicen el valor de este elemento), lo elementos que necesitan conocer el valor de productos en el carrito, se suscriben al carrito y los metos que hagan cambios en el carrito, se aseguran de actualizar el estado del carrito para notificar a los suscriptores de los cambios.

***

`  saveCartSession(kart: Kart): void {
    let kartString = JSON.stringify(kart);
    localStorage.setItem(Global.KART, kartString);
    this.carritoState.next(kart);
  }
`
este es un ejemplo de un metodo que hace un proceso con el carrito y posteriormente actualiza su estado para que los suscriptores lo sepan.
