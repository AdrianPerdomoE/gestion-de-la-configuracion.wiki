# ¿Qué es SweetAlert2?
SweetAlert2 es una librería de JavaScript que sirve para crear alertas y mensajes personalizables en una aplicación web. En una aplicación web con JavaScript puedes usar el comando `alert()` para mostrar alertas nativas, las cuales tienen un estilo muy básico:

![alertJS](https://github.com/AdrianPerdomoE/gestion-de-la-configuracion/assets/88862376/4e8125d3-01c5-42bc-b64a-572a86894574)

Estas alertas cumplen su función. Sin embargo, no brindan una buena experiencia de usuario, y, para aprovechar todos los recursos que nos aporta usar librerías y frameworks modernos para desarrollar aplicaciones web, podemos usar una librería como SweetAlert2 y hacer que nuestras aplicaciones sean mucho mejores en todos los sentidos. Una alerta usando SweetAlert2 luce así:

![alertSA2](https://github.com/AdrianPerdomoE/gestion-de-la-configuracion/assets/88862376/f84e901e-8330-495e-9f4f-c6a2a15934d7)


# ¿Cómo instalarlo en tu proyecto?
Hay muchas formas de instalarlo, que puedes visualizar en la [documentación oficial](https://sweetalert2.github.io/). Para este proyecto en particular, simplemente se usó el comando para instalar la librería usando **npm**:

```sh
npm install sweetalert2
```


# ¿Cómo usarlo?
Es muy simple, basta con importar la librería en el archivo .js (o .ts) donde lo vayas a usar de esta manera:

```ts
import Swal, { SweetAlertIcon } from 'sweetalert2';
```

**NOTA:** Nótese que se importa también `SweetAlertIcon` que se usará para añadir íconos de la misma librería a la alerta. Para ver el uso de esta librería en el proyecto, haz [click aquí](https://github.com/AdrianPerdomoE/gestion-de-la-configuracion/blob/adrian_david_perdomo_echeverri-alejandro_cordoba_rios/frontend/src/app/shared/services/Notification.service.ts).

Como en el archivo que se muestra en el enlace anterior, supongamos que hemos creado un servicio en Angular que va a mostrar las notificaciones dentro de la aplicación. Entonces definimos el servicio `NotificationService` y creamos una función dentro de él llamada `sendAlert()` que va a recibir el tipo de ícono de la alerta, el título y el mensaje que mostrará:

```ts
import { Injectable } from '@angular/core';
import Swal, { SweetAlertIcon } from 'sweetalert2';

@Injectable({
  providedIn: 'root'
})
export class NotificationService {
  sendAlert(typeIcon: SweetAlertIcon, title: string, message: string) {
    Swal.fire({
      icon: typeIcon,
      title: title,
      text: message
    });
  }
}
```

Por medio de la función `fire()` de la librería es que creamos la alerta que se mostrará en el cliente de la aplicación. En cuanto esa función se llame desde un componente de Angular, se mostrará el mensaje correspondiente. Esta librería no solo permite lanzar alertas informativas, sino que también se pueden crear alertas que esperen una respuesta del usuario, como alertas de confirmar cambios o incluso enviar datos como si fueran un formulario. Todo esto lo puedes checar en la [documentación oficial](https://sweetalert2.github.io/).

