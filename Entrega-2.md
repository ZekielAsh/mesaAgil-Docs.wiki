## Resumen Ejecutivo

### Qué se agregó/modificó en esta iteración

Para esta segunda entrega, y en base a la retroalimentación recibida durante la entrega anterior, nos enfocamos principalmente en completar las Historias de Usuario pendientes relacionadas con la separación de perfiles y accesos dentro de la aplicación.

A partir de este objetivo se avanzó hacia una arquitectura basada en experiencias diferenciadas para clientes y personal del establecimiento, incorporando autenticación mediante credenciales para empleados, acceso mediante códigos QR para clientes y sesiones asociadas a mesas.

Además, se agregaron nuevas funcionalidades orientadas a mejorar la operación diaria del restaurante, como la administración de mesas, la gestión de solicitudes de cuenta, la actualización de estados de preparación de comidas y nuevas herramientas de filtrado y navegación en el menú para los clientes.

* **Autenticación del personal**: acceso mediante credenciales para administradores, mozos y personal de cocina.
* **Separación de experiencias**: división definitiva entre la experiencia del cliente y la experiencia del establecimiento.
* **Acceso del cliente mediante QR**: ingreso automático a una mesa a través de un código QR único.
* **Sesiones por mesa**: cada mesa posee una sesión propia que permite identificar y mantener el contexto del cliente.
* **Administración de mesas**: creación, modificación, habilitación y deshabilitación de mesas.
* **Protección de rutas**: restricción de acceso según el perfil autenticado y validación de sesiones activas.
* **Gestión de pedidos y cuentas**: se completó el flujo de solicitud y cierre de cuentas, evitando modificaciones posteriores al pedido de cuenta.
* **Gestión de órdenes de cocina**: visualización y actualización de estados de preparación.
* **Filtro de categorías**: facilita a los clientes encontrar comidas de interés dentro del menú.
* **Mejoras de UX/UI**: mejoras visuales en la pantalla de inicio de sesión y en la visualización del menú.
* **Integración de ZXing**: incorporación de una nueva tecnología para generación y lectura de códigos QR.
* **Eliminación de herramientas temporales de testing**: se eliminó el sistema ProfileSwitcher debido a la separación definitiva entre experiencias.


### Decisiones tomadas

### Arquitectura basada en QR

Se decidió utilizar códigos QR como núcleo del flujo de ingreso de clientes para simplificar el acceso al sistema y evitar procesos manuales de autenticación.

### Persistencia histórica de mesas

Se decidió no implementar una eliminación física de mesas debido a que las mismas estarán vinculadas a estadísticas e información histórica del establecimiento.
Como alternativa, se implementó un sistema de habilitación y deshabilitación.

### Gestión de sesiones por mesa

Se decidió asociar las sesiones de cliente a mesas específicas en lugar de cuentas de usuario tradicionales. Con esto se busca simplificar el flujo de acceso mediante QR y permite mantener contexto para pedidos, cuentas y futuras estadísticas.

### Separación definitiva de experiencias

Se optó por abandonar el enfoque inicial de experiencia unificada y avanzar hacia una separación completa entre cliente y establecimiento.
Se decidió mantener una arquitectura Progressive Web App (PWA) para permitir acceso inmediato desde dispositivos móviles sin requerir instalación obligatoria. Esto resulta especialmente útil para el flujo de ingreso mediante QR.

### Incorporación de ZXing

Se decidió incorporar ZXing como nueva tecnología en el proyecto. Esto se hizo con el objetivo de permitir la generación y lectura de códigos QR.


### Desafíos técnicos encontrados

- Separar correctamente los flujos de cliente y establecimiento sin duplicar la lógica de navegación.
- Mantener persistencia de sesiones temporales asociadas a mesas.
- Implementar protección de rutas para evitar accesos indebidos.
- Reestructurar el modelo de perfiles existente para soportar usuarios temporales y usuarios autenticados.
- Adaptar la estructura de mesas para soportar sesiones y futuras estadísticas.
- Integrar generación y lectura de códigos QR dentro del flujo principal de navegación.

---

# User stories

## Actores

- **Cliente**: representa al usuario que consume en el restaurante y utiliza la aplicación para visualizar el menú y gestionar su pedido.
- **Admin**: representa al usuario  encargado de administrar el contenido y configuración de la aplicación del restaurante.
- **Mozo**: representa al usuario encargado de administrar las mesas y pedidos de cuenta, se puede referir también como Staff.
- **Cocina**: representa al usuario encargado de administrar pedidos de comidas de las mesas.

---

## US-07 - Autenticación y gestión de sesión del personal

### Actores

* Admin
* Mozo
* Cocina

### Descripción

Como personal del establecimiento quiero iniciar y cerrar sesión para acceder a las funcionalidades correspondientes a mi rol dentro de la aplicación.

### Valor que aporta

* Permite acceder a funcionalidades específicas según el rol.
* Mejora la seguridad del sistema.
* Evita accesos no autorizados a herramientas internas.
* Facilita el cambio de usuario dentro del establecimiento.

### Criterios de aceptación

* El usuario puede ingresar usuario y contraseña.
* Ambos campos son obligatorios.
* Si las credenciales son correctas, se redirige al panel correspondiente.
* Si las credenciales son incorrectas, se muestra un mensaje de error claro.
* La sesión se mantiene activa mientras el usuario navega.
* Existe una opción para cerrar sesión.
* Al cerrar sesión, el usuario es redirigido a la pantalla de inicio de sesión.
* El usuario no puede acceder a funcionalidades protegidas sin autenticarse nuevamente.
* Cada rol visualiza únicamente las funcionalidades permitidas para su perfil.

---

## US-08 - Acceso a mesa mediante QR

### Actores

* Cliente
* Admin

### Descripción

Como administrador quiero generar códigos QR únicos para cada mesa y como cliente quiero utilizarlos para acceder automáticamente a la sesión correspondiente y realizar pedidos dentro del establecimiento.

### Valor que aporta

* Simplifica el acceso del cliente.
* Elimina la necesidad de autenticación manual.
* Permite identificar automáticamente la mesa asociada.
* Mantiene el contexto de navegación y pedidos mediante sesiones de mesa.
* Reduce fricción durante el ingreso al sistema.

### Criterios de aceptación

* El sistema genera un código QR único para cada mesa.
* El administrador puede visualizar el QR asociado a una mesa.
* Cada mesa posee una sesión única asociada.
* Al escanear el QR, el cliente accede automáticamente a la sesión de la mesa.
* El sistema identifica correctamente la mesa vinculada.
* El cliente puede visualizar el menú correspondiente.
* El cliente puede realizar pedidos y solicitar la cuenta.
* El QR permanece asociado a la misma mesa aunque se reinicie la aplicación.
* Las mesas deshabilitadas no permiten iniciar nuevas sesiones.

---

## US-09 - Administración de mesas

### Actores

* Admin

### Descripción

Como administrador quiero gestionar las mesas del establecimiento para controlar su disponibilidad y permitir el acceso de clientes mediante códigos QR.

### Valor que aporta

* Permite administrar la disponibilidad de mesas.
* Facilita la organización del salón.
* Permite controlar el acceso de clientes al sistema.
* Conserva información histórica asociada a cada mesa.

### Criterios de aceptación

* El administrador puede crear mesas.
* El administrador puede modificar mesas existentes.
* Cada mesa posee un identificador único.
* No se permiten mesas duplicadas.
* El sistema confirma la creación de una mesa.
* El sistema confirma la modificación de una mesa.
* El administrador puede habilitar mesas.
* El administrador puede deshabilitar mesas.
* Las mesas deshabilitadas no permiten nuevas sesiones.
* El estado de la mesa se refleja correctamente en el sistema.

---

## US-10 - Visualización de órdenes de comidas activas

### Actores
- Cocina

### Descripción
Como empleado de cocina quiero visualizar las órdenes de comidas activas para poder gestionar su preparación.

### Valor que aporta
- Permite a la cocina conocer las órdenes pendientes de preparación.
- Facilita el seguimiento del estado de cada comida solicitada por los clientes.

### Criterios de aceptación
- Se pueden visualizar las órdenes de comidas entrantes.
- Solo se muestran órdenes de comida no completadas.
- Cada orden muestra:
- Identificador de la orden de comida.
- Nombre de la comida.
- Estado actual de la comida.
- La información se actualiza automáticamente cuando se producen cambios.

---

## US-11 - Visualización del menú agrupado por categorías

### Actores
- Cliente

### Descripción
Como cliente quiero ver las comidas del menú ordenadas por categorías para encontrar las comidas que quiero más fácilmente.

### Valor que aporta
- Facilita la navegación del menú.
- Permite encontrar comidas de interés de forma más rápida.
- Mejora la experiencia de búsqueda dentro del menú.

### Criterios de aceptación
- Las comidas se muestran agrupadas bajo su categoría correspondiente.
- Cada categoría muestra únicamente las comidas asociadas a ella.
- Las categorías se visualizan claramente diferenciadas dentro del menú.
- El cliente puede recorrer las categorías para consultar las comidas disponibles.

---

## US-12 - Cambiar estado de orden de comida

### Actores
- Cocina

### Descripción
Como personal de cocina quiero cambiar el estado de los ítems de un pedido para poder gestionar su preparación.

### Valor que aporta
- Ahora del lado de cocina se puede ver las órdenes de comidas de todas las mesas
- Permite modificar el estado de las comidas.

### Criterios de aceptación
- Cada ítem del pedido tiene un estado visible(pendiente, en preparación, entregado)
- El personal puede cambiar el estado de cada ítem individualmente
- El cambio de estado se guarda correctamente
- Se puede identificar fácilmente qué ítems están pendientes o listos

---

## US-13 - Mejora visual de la pantalla de inicio de sesión

### Actores
- Admin
- Mozo
- Cocina

### Descripción
Como usuario del establecimiento quiero una manera de cerrar mi sesión de perfil actual para evitar dejarla abierta o cambiar a otra.

### Valor que aporta
- Mejora la experiencia de uso.
- Facilita la identificación de los campos requeridos.
- Refuerza la identidad visual de la aplicación.

### Criterios de aceptación
- Se visualiza el logo de la aplicación en la pantalla de inicio de sesión.
- Se muestran etiquetas o textos descriptivos para los campos de usuario y contraseña.
- Los campos de ingreso son fácilmente identificables.
- La interfaz permite comprender claramente el propósito de cada campo.


---

## US-14 - Mejora de UI en menú

### Actores
- Cliente

### Descripción
Como usuario cliente quiero que se resalte el menú para adaptarme mejor al buscarlo en pantalla.

### Valor que aporta
- Ayuda al usuario a diferenciar si se encuentra en el menú.

### Criterios de aceptación
- Ver una separación clara visualmente de donde comienza el menú

---

## US-15 - Filtro para categorias

### Actores
- Cliente

### Descripción
Como cliente quiero filtrar las comidas del menú por categorías para visualizar únicamente las comidas de las categorías en las que estoy interesado.

### Valor que aporta
- Mejora la experiencia de usuario permitiéndole filtrar el menú según sus necesidades.

### Criterios de aceptación
- Visualizar una lista de categorías disponibles para filtrar las comidas.
- Mostrar únicamente las comidas pertenecientes a esa categoría filtrada.
- El menú debe actualizarse mostrando las comidas de la nueva categoría seleccionada.
- Se puede seleccionar varias categorías a filtrar
- Al quitar todos lo filtros se debe volver a mostrar todas las comidas del menú.
- Mostrar que no hay comidas disponibles si una categoría no tiene comidas.

---

## US-16 - Bloquear pedidos tras pedido de cuenta

### Actores
- Establecimiento

### Descripción
Como establecimiento, quiero bloquear nuevos pedidos luego de solicitar la cuenta para evitar modificaciones posteriores al cierre.

### Valor que aporta
- Evitar que el cliente solicite más comidas si ya ha solicitado el pedido de cuenta.

### Criterios de aceptación
- No deben aceptarse nuevos pedidos tras solicitar la cuenta.
- Si se intenta agregar un nuevo pedido, debe mostrarse un mensaje de error al cliente.
- Los pedidos anteriores deben seguir visibles.
- El sistema debe informar que la mesa se encuentra en proceso de cierre.

---

## US-17 - Visualizar pedidos de cuenta del lado del staff

### Actores
- Mozo(Staff)

### Descripción
Como empleado del establecimiento, quiero ver las solicitudes de cuenta de las mesas para responder rápidamente.

### Valor que aporta
- Responder rápido cuando una mesa solicita la cuenta
- Poder cerrar la cuenta una vez terminado la parte del pago

### Criterios de aceptación
- Ver las solicitudes de cuenta de las mesa
- Poder cerrar un pedido de cuenta de una mesa
- El estado de la solicitud debe permanecer visible hasta resolverse.

---

## US-18 - Separación Cliente y Establecimiento

### Actores
- Cliente
- Establecimiento

### Descripción
El cliente accede solamente por QR dado por el admin(por ahora)

### Valor que aporta
- Permite ofrecer experiencias diferenciadas para clientes y personal del establecimiento.
- Facilita la escalabilidad futura del sistema al separar responsabilidades y funcionalidades según el perfil.
- Refuerza la seguridad y el control de acceso a las herramientas internas del negocio.

### Criterios de aceptación
- El personal accede mediante autenticación.
- El personal visualiza funcionalidades operativas internas.
- La navegación del establecimiento es independiente de la experiencia del cliente.
- El usuario accede a la experiencia mediante un código QR.
- El usuario visualiza únicamente funcionalidades relacionadas al cliente.
- El cliente no puede acceder a las herramientas administrativas.
- La navegación del cliente está separada de la experiencia interna del establecimiento.