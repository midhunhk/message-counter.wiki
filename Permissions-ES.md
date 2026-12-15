> **Actualización de diciembre de 2026:** la versión 6.0 vuelve a ser la app completa y se distribuye en [GitHub Releases](https://github.com/midhunhk/message-counter/releases/latest). La ficha de Google Play se ha retirado. Consulta la [página en inglés](Permissions) para ver la situación actual.

A partir de Marzo De 2019, Google Play restringe el [Uso de SMS o Llamada Registro de grupos de permisos]
En orden a cumplir con estas políticas, tuvimos que quitar el núcleo de la funcionalidad de la aplicación que se distribuye a través de Google Play Store.

Tenga en cuenta que esta restricción es aplicable a todas las aplicaciones que se distribuyen en Google Play, incluyendo otras contador de mensajes de aplicaciones.

### Posibilidades Exploradas
Hemos explorado las posibilidades de seguir adelante.
 - Detener el desarrollo y soporte de la aplicación completamente
 - Distribuir a través de otros canales de distribución ya que esta restricción es sólo para Google Play

### De fondo
El más reciente de Google Play Políticas de estado:
> Sólo debe acceder a llamadas o SMS permisos para habilitar la aplicación de las principales funciones.
> Funcionalidad principal es el propósito principal de la aplicación. Es la característica más prominente documentado y promovido en la descripción de la aplicación

Google no proporciona excepcional de escenarios, el cual excepción temporal a las aplicaciones que no son predeterminada de SMS, Teléfono o Ayudante de controladores puede ser determinado cuando:
 - Uso del permiso proporciona el núcleo de la funcionalidad de la aplicación para los usuarios
 - Actualmente no existe un método alternativo para proporcionar la funcionalidad básica

Excepcional usos enumerados por Google incluye IDENTIFICADOR de llamadas, detección de spam y el bloqueo de

### La eliminación de Google Play
Aunque estamos de lleno en la forma personal que indica que el acceso a SMS es una característica principal de la aplicación, esto no fue aprobado, ya que no es parte de la excepcional escenarios tienen en la lista. Por tanto, la aplicación fue retirado de la Tienda de Google Play en Marzo de 2019.

### Situación Actual
Con el fin de cumplir con Google Play, la app subido a Google Play Store no contiene el núcleo de la funcionalidad de la aplicación. En lugar de la característica de actualizaciones y correcciones de errores sería proporcionado a través de la distribución alternativa de fuentes. Haga clic [aquí](https://github.com/midhunhk/message-counter/wiki/Alternate-Sources) para visitar las fuentes alternas.

### Leer Más
 - https://support.google.com/googleplay/android-developer/answer/9047303
 - https://proandroiddev.com/no-more-sms-call-log-permissions-now-what-9b8226de7827