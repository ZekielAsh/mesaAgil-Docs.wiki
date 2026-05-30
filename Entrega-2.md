## Resumen Ejecutivo

### Qué se agregó/modificó en esta iteración

Para esta segunda entrega con ayuda de la retroalimentación recibida en la entrega 1 nos enfocamos principalmente en terminar las Historias de Usuario que adeudábamos de la entrega 1 que es la separación en perfiles, además de eso agregamos filtro de ordenes, acceso a la mesa mediante QR, pedir cuenta ahora funciona con un flujo completo y varios pequeños cambios que mejoraran la experiencia de usuario.

- **Administración mesas**: permite crear, modificar mesas.
- **Filtro de ordenes**: facilita al cliente la búsqueda de comidas.
- **Pedido de cuenta como cliente**: se modifico permitiendo ahora que cuando el cliente pida la cuenta no le permita sumar mas comidas al pedido.
- **Manejo de pedidos de cuentas de mesas**: permite a los empleados(mozos) visualizar que mesas piden la cuenta.
- **Cambio de estado de comidas**: ahora del lado de la cocinas se puede visualizar las peticiones de comidas de las mesas y modificar su estado.
- **Mejora de UX/UI**: ahora queda mas claro la pantalla de Login y además se resalto el menú para que se distinga cual es el menú.
- **Habilitar/Deshabilitar mesas**: ahora el administrador podrá modificar las mesas para mostrar algunas y otras no.
- **Acceso del cliente por QR**: permite al cliente acceder a la mesa atreves de un QR dado por el personal del establecimiento.
- **Eliminación de herramientas temporales de testing**: Se eliminó el sistema ProfileSwitcher utilizado durante etapas tempranas de desarrollo para simular perfiles dentro de una misma experiencia. La nueva arquitectura separada volvió innecesaria esta herramienta debido a la existencia de flujos reales diferenciados.

### Decisiones tomadas

### Arquitectura basada en QR

Se decidió utilizar códigos QR como núcleo del flujo de ingreso de clientes para simplificar el acceso al sistema y evitar procesos manuales de autenticación.

### Persistencia histórica de mesas

Se decidió no implementar eliminación física de mesas debido a que las mismas estarán vinculadas a estadísticas e información histórica del establecimiento.
Como alternativa se implementó un sistema de habilitación y deshabilitación.

### Separación definitiva de experiencias

Se optó por abandonar el enfoque inicial de experiencia unificada y avanzar hacia una separación completa entre cliente y establecimiento.
Se decidió mantener una arquitectura Progressive Web App (PWA) para permitir acceso inmediato desde dispositivos móviles sin requerir instalación obligatoria. Esto resulta especialmente útil para el flujo de ingreso mediante QR.

### Desafíos técnicos encontrados

- Separar correctamente los flujos de cliente y establecimiento sin duplicar lógica de navegación.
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

## US-01 - Acceso a perfil admin con credenciales(deuda de anterior entrega)

### Actores
- Admin

### Descripción
Como administrador quiero iniciar sesión para acceder a funcionalidades de gestión.

### Valor que aporta
- Permite acceder al perfil admin
- Como admin se puede modificar el menú, crear categorías, comidas, ver estadísticas y habilitar mesas.

### Criterios de aceptación
- El administrador puede ingresar usuario y contraseña

Ambos campos son obligatorios
- Si las credenciales son correctas se redirige al panel de administración
- Si son incorrectas se muestra un mensaje de error claro
- La sesión se mantiene activa mientras el usuario navega
- Existe opción para cerrar sesión

---

## US-02 - Acceso a perfil cocinas con credenciales(deuda de anterior entrega)

### Actores
- Cocinas

### Descripción
Como empleado del lado de cocina quiero iniciar sesión en el sistema para acceder a las funcionalidades según mi rol.

### Valor que aporta
- Permite acceder al perfil de Cocina
- Como Cocina se puede ver los pedidos de comidas de las mesas y modificar su estado.

### Criterios de aceptación
- El empleado de cocina puede ingresar usuario y contraseña

Ambos campos son obligatorios
- Si las credenciales son correctas se redirige al panel de cocina
- Si son incorrectas se muestra un mensaje de error claro
- La sesión se mantiene activa mientras el usuario navega
- Existe opción para cerrar sesión

---

## US-03 - Acceso a perfil mozo con credenciales(deuda de anterior entrega)

### Actores
- Mozo

### Descripción
Como empleado del lado de mozo quiero iniciar sesión en el sistema para acceder a las funcionalidades según mi rol.

### Valor que aporta
- Permite acceder al perfil de Staff
- Como Staff se puede ver las solicitudes de pedido de cuenta y cerrarlos

### Criterios de aceptación
- El empleado de mozo puede ingresar usuario y contraseña

Ambos campos son obligatorios
- Si las credenciales son correctas se redirige al panel de staff
- Si son incorrectas se muestra un mensaje de error claro
- La sesión se mantiene activa mientras el usuario navega
- Existe opción para cerrar sesión

---

## US-04 - Visualización de órdenes de comidas activas

### Actores
- Cocina

### Descripción
Como empleado de cocina quiero visualizar las órdenes de comidas activas para poder gestionar su preparación.

### Valor que aporta
- Permite a cocina conocer las órdenes pendientes de preparación.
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

## US-05 - Visualización del menú agrupado por categorías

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

## US-06 - Cambiar estado de orden de comida

### Actores
- Cocina

### Descripción
Como personal de cocina quiero cambiar el estado de los ítems de un pedido para poder gestionar su preparación.

### Valor que aporta
- Ahora del lado de cocina se puede ver las ordenes de comidas de todas las mesas
- Permite modificar el estado de las comidas.

### Criterios de aceptación
- Cada ítem del pedido tiene un estado visible(pendiente, en preparación, entregado)
- El personal puede cambiar el estado de cada ítem individualmente
- El cambio de estado se guarda correctamente
- Se puede identificar fácilmente qué ítems están pendientes o listos

---

## US-07 - Mejora visual de la pantalla de inicio de sesión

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

## US-08 - Cierre de sesión de usuario del establecimiento

### Actores
- Admin
- Mozo
- Cocina

### Descripción
Como usuario del establecimiento quiero cerrar la sesión de mi perfil actual para evitar dejarla abierta o acceder con otro perfil.

### Valor que aporta
- Permite cambiar de perfil sin inconvenientes.
- Evita accesos no deseados a sesiones activas.

### Criterios de aceptación
- Existe un botón para cerrar sesión visible desde la aplicación.
- Al seleccionar el botón se finaliza la sesión actual.
- Luego de cerrar sesión el usuario es redirigido a la pantalla de inicio de sesión.
- El usuario no puede acceder a funcionalidades protegidas sin volver a autenticarse.

---

## US-09 - Mejora de UI en menú

### Actores
- Cliente

### Descripción
Como usuario cliente quiero que se resalte el menú para adaptarme mejor al buscarlo en pantalla.

### Valor que aporta
- Ayuda al usuario en diferenciar que o donde esta el menú.

### Criterios de aceptación
- Ver una separación clara visualmente de donde comienza el menú

---

## US-10 - Filtro para categorias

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

## US-11 - Bloquear pedidos tras pedido de cuenta

### Actores
- Establecimiento

### Descripción
Como establecimiento, quiero bloquear nuevos pedidos luego de solicitar la cuenta para evitar modificaciones posteriores al cierre.

### Valor que aporta
- Evitar que el cliente solicite mas comidas si ya ha solicitado el pedido de cuenta.

### Criterios de aceptación
- No deben aceptarse nuevos pedidos tras solicitar la cuenta.
- Si se intenta agregar un nuevo pedido debe mostrarse un mensaje de error al cliente.
- Los pedidos anteriores deben seguir visibles.
- El sistema debe informar que la mesa se encuentra en proceso de cierre.

---

## US-12 - Visualizar pedidos de cuenta del lado del Staff

### Actores
- Mozo(Staff)

### Descripción
Como empleado del establecimiento, quiero ver las solicitudes de cuenta de las mesas para responder rápidamente.

### Valor que aporta
- Responder rápido cuando una mesa solicita la cuenta
- Poder cerrar la cuenta una vez terminado la parte del pagó

### Criterios de aceptación
- Ver las solicitudes de cuenta de las mesa
- Poder cerrar un pedido de cuenta de una mesa
- El estado de la solicitud debe permanecer visible hasta resolverse.

---

## US-13 - Generar código QR

### Actores
- Admin

### Descripción
Como administrador del establecimiento, quiero que cada mesa posea un código QR único para permitir que los clientes accedan rápidamente a su sesión desde dispositivos móviles.

### Valor que aporta
- Permite generar QR por mesas

### Criterios de aceptación
- El sistema debe generar un QR único por mesa.
- El QR debe permanecer asociado a la mesa aunque se reinicie la sesión.
- El administrador debe poder visualizar o descargar el QR.
- El QR debe redirigir a la sesión correspondiente de la mesa.

---

## US-14 - Acceder a sesión de mesa con QR

### Actores
- Cliente

### Descripción
Como cliente, quiero acceder automáticamente a la sesión de una mesa escaneando su QR para visualizar el menú y realizar pedidos.

### Valor que aporta
- Acceder a la mesa mediante QR
- Acceder rápidamente a la mesa

### Criterios de aceptación
- Al escanear el QR, el cliente debe ingresar a la sesión de la mesa.
- El cliente debe visualizar el menú asociado al establecimiento.
- El cliente debe de poder realizar pedidos de comidas y/o pedir a cuenta
- El sistema debe identificar correctamente la mesa vinculada.

---

## US-15 - Crear y modificar mesa

### Actores
- Admin

### Descripción
Crear y modificar mesas para poder gestionar el salón del restaurante.

### Valor que aporta
- Permite crear nuevas mesas para clientes
- Permite editar las mesas

### Criterios de aceptación
- El administrador debe poder agregar mesas
- Las mesas se diferencian por un código o identificador
- El identificador es obligatorio
- No se permiten mesas duplicadas
- La mesa se guarda correctamente
- Se muestra confirmación al crear
- El administrador puede editar una mesa
- Se muestra confirmación antes de editar

---

## US-16 - Crear y modificar mesa

### Actores
- Admin

### Descripción
Como administrador, quiero habilitar o cerrar mesas para controlar su disponibilidad dentro del establecimiento.

### Valor que aporta
- Permite al administrador habilitar una mesa o deshabilitar para en caso de que una mesa se agregue o no deba usarse

### Criterios de aceptación
- El personal autorizado debe poder habilitar mesas.
- El personal autorizado debe poder cerrar mesas.
- Las mesas cerradas no deben aceptar nuevas sesiones.
- El estado debe reflejarse visualmente en el sistema.

---

## US-17 - Crear sesión por mesa

### Actores
- Admin

### Descripción
Como administrador quiero que se inicie una sesión para pedir comidas al crear una mesa.

### Valor que aporta
- Al crear una mesa ahora se crea una sesión para el cliente.

### Criterios de aceptación
- Se debe crear una sesión cuando el administrador crea una mesa.
- La sesión es única para la mesa.
- Se debe mostrar en pantalla si la mesa no posee una sesión.

---

## US-18 - Separación Cliente y Establecimiento

### Actores
- Cliente
- Establecimiento

### Descripción
El cliente accede solamente por QR dado por el admin(por ahora)

### Valor que aporta
- Separación clara de que para vera cliente y que parte los empleados del establecimiento.

### Criterios de aceptación
- El personal accede mediante autenticación.
- El personal visualiza funcionalidades operativas internas.
- La navegación del establecimiento es independiente de la experiencia del cliente.
- El usuario accede a la experiencia mediante un código QR.
- El usuario visualiza únicamente funcionalidades relacionadas al cliente.
- El cliente no puede acceder a las herramientas administrativas.
- La navegación del cliente está separada de la experiencia interna del establecimiento.