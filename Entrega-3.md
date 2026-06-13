# Resumen Ejecutivo

## Qué se agregó/modificó en esta iteración

Durante esta tercera iteración el equipo se enfocó en mejorar la comunicación en tiempo real entre los distintos actores del sistema, fortalecer el control operativo de las mesas y agregar herramientas de análisis para la administración del establecimiento.

Como resultado, se incorporó una arquitectura basada en WebSockets para mantener sincronizada la información entre clientes y personal del restaurante, se implementó un sistema de sesiones activas por mesa que permite controlar la ocupación y el ciclo de uso de cada mesa, y se desarrolló un módulo de estadísticas con gráficos interactivos destinados a la toma de decisiones por parte del administrador.

Principales funcionalidades incorporadas:

* **Panel de estadísticas para administradores** con métricas visuales del funcionamiento del establecimiento.
* **Gráficos interactivos de ingresos, ventas y rendimiento** para facilitar el análisis de información histórica.
* **Comunicación en tiempo real mediante WebSockets** entre clientes y personal del establecimiento.
* **Actualización automática de pedidos, estados y solicitudes** sin necesidad de refrescar la aplicación.
* **Sistema de sesiones activas por mesa** para controlar la ocupación del salón.
* **Gestión de ocupación de mesas** permitiendo conocer qué mesas se encuentran en uso y cuántos clientes participan de cada sesión.
* **Mejoras de experiencia de usuario** derivadas de la sincronización en tiempo real de la información.

## Decisiones tomadas

### Incorporación de WebSockets

Se decidió implementar comunicación en tiempo real mediante WebSockets para evitar consultas constantes al servidor y mejorar la experiencia de uso de todos los actores del sistema.

Para ello se incorporó la librería **STOMP**, permitiendo administrar eventos entre clientes y personal del establecimiento de forma desacoplada y escalable.

### Sistema de sesiones por mesa

Se decidió extender el modelo de sesiones incorporado en la iteración anterior para representar el ciclo completo de ocupación de una mesa. Esto permite identificar mesas activas y conocer la cantidad de clientes asociados a cada sesión.

### Implementación del módulo de estadísticas

Se decidió incorporar un panel de estadísticas orientado al administrador para proporcionar información relevante sobre el desempeño del establecimiento.

El objetivo es permitir una toma de decisiones basada en datos reales obtenidos a partir de la operación diaria del restaurante.

### Migración de librerías de gráficos

Durante el desarrollo del módulo de estadísticas se evaluaron distintas alternativas para la visualización de datos.

Inicialmente se intentó implementar las librerías:

* Victory Native
* React Native Chart Kit

Sin embargo, ambas presentaron limitaciones de compatibilidad y flexibilidad para los requerimientos del proyecto.

Finalmente se decidió migrar a **React Native Gifted Charts**, que ofreció mejores resultados visuales, mayor estabilidad y una integración más sencilla con la arquitectura existente.

## Desafíos técnicos encontrados

### Comunicación en tiempo real

La implementación de WebSockets requirió diseñar mecanismos de sincronización entre múltiples actores del sistema (Cliente, Cocina, Staff y Administrador), garantizando la consistencia de la información mostrada en cada dispositivo.

### Gestión de sesiones activas

Fue necesario adaptar el modelo de mesas para soportar sesiones activas, ocupación simultánea de clientes y cierre controlado de sesiones sin afectar la integridad de los pedidos asociados.

### Integración de librerías de gráficos

Se realizaron múltiples pruebas con diferentes librerías de visualización de datos antes de encontrar una solución adecuada para dispositivos móviles.

La migración entre alternativas implicó rehacer parte del trabajo realizado y adaptar la estructura de los datos consumidos por los componentes gráficos.

### Sincronización de eventos

Uno de los principales desafíos fue asegurar que cambios realizados por un actor (por ejemplo, solicitudes de cuenta, cambios de estado o cierre de sesiones) se reflejaran inmediatamente en todos los usuarios involucrados.

---

# User Stories

## Actores

* **Cliente**: usuario que consume dentro del establecimiento y realiza pedidos desde una mesa.
* **Admin**: usuario encargado de la administración general del establecimiento y consulta de estadísticas.
* **Mozo (Staff)**: usuario encargado de la atención de mesas y gestión operativa del salón.
* **Cocina**: usuario encargado de la preparación de pedidos.

---

# US-19 - Análisis estadístico del establecimiento

## Actores

* Admin

## Descripción

Como administrador quiero acceder a un panel de estadísticas que me permita analizar el rendimiento operativo y comercial del restaurante para comprender el comportamiento del negocio y facilitar la toma de decisiones.

## Valor que aporta

* Permite analizar la evolución de ingresos del establecimiento.
* Facilita la identificación de mesas con mayor actividad y rentabilidad.
* Permite conocer cuáles son las comidas más solicitadas por los clientes.
* Ayuda a identificar categorías de productos con mejor desempeño.
* Proporciona indicadores resumidos para evaluar rápidamente el estado general del negocio.
* Mejora la toma de decisiones basada en información histórica.

## Criterios de aceptación

### Indicadores comerciales

* El administrador puede visualizar indicadores resumidos de ingresos.
* El administrador puede visualizar la cantidad de órdenes registradas.
* El administrador puede visualizar el ticket promedio generado por las ventas.

### Evolución temporal

* El administrador puede visualizar la evolución de los ingresos mediante gráficos temporales.
* La información puede consultarse en distintos períodos de tiempo.

### Desempeño de comidas

* El administrador puede visualizar rankings de comidas más vendidas.
* El administrador puede visualizar la participación de cada categoría dentro de las ventas totales.
* La información se presenta mediante gráficos adecuados para facilitar su interpretación.

### Utilización de mesas

* El administrador puede visualizar rankings de mesas con mayor cantidad de pedidos.
* El administrador puede visualizar las mesas que generan mayores ingresos.
* La información se representa gráficamente para facilitar comparaciones.

### Navegación de estadísticas

* Existe un selector de períodos accesible desde cualquier sección de estadísticas.
* Al cambiar el período se actualizan automáticamente todos los datos mostrados.
* El cambio de período no altera la posición actual del usuario dentro de la pantalla.

---

# US-20 - Gestión operativa de mesas y sesiones

## Actores

* Staff
* Cocina

## Descripción

Como personal del establecimiento quiero gestionar el estado operativo de las mesas y las sesiones asociadas para mantener un control preciso sobre la ocupación, disponibilidad y actividad de los clientes dentro del restaurante.

## Valor que aporta

* Permite conocer el estado actual del salón.
* Facilita la administración de mesas ocupadas y disponibles.
* Mejora el seguimiento de clientes activos.
* Favorece la organización operativa del personal.

## Criterios de aceptación

### Monitoreo de mesas

* El personal puede visualizar el estado actual de cada mesa.
* Una mesa puede encontrarse libre, ocupada o cerrada.
* Los estados son fácilmente identificables visualmente.

### Gestión de ocupación

* El personal puede visualizar las sesiones activas asociadas a las mesas.
* El personal puede consultar la cantidad de clientes asociados a cada sesión.
* Una sesión se cierra cuando el personal completa la solicitud de pedido de cuenta de esa sesión.
* Se abre una nueva sesión cuando un cliente se une a la mesa tras terminar la sesión previa.
* Los cambios se reflejan correctamente en el estado operativo de la mesa.

### Consistencia de pedidos

* Los nuevos pedidos de una comida no se agrupan con pedidos anteriores de la misma comida.
* Cada solicitud realizada por los clientes conserva su identidad individual dentro del flujo de trabajo de cocina.

---

# US-21 - Comunicación en tiempo real entre clientes y personal

## Actores

* Cliente
* Staff
* Cocina

## Descripción

Como usuario del sistema quiero recibir actualizaciones automáticas de los eventos relevantes del restaurante para mantener la información sincronizada y evitar acciones manuales de actualización.

## Valor que aporta

* Reduce tiempos de espera.
* Mejora la experiencia de usuario.
* Mantiene sincronizada la información entre todos los actores.
* Permite una operación más eficiente del restaurante.
* Evita inconsistencias producidas por información desactualizada.

## Criterios de aceptación

### Actualización de pedidos en cocina

* Los nuevos pedidos realizados por los clientes aparecen automáticamente en la pantalla de cocina.
* No es necesario actualizar manualmente la aplicación para visualizar nuevas órdenes.

### Actualización de estados para clientes

* Los clientes visualizan automáticamente los cambios de estado de sus comidas.
* Los estados se actualizan cuando cocina modifica el progreso de preparación.

### Notificaciones para Staff

* Las comidas marcadas como preparadas por cocina aparecen automáticamente en la pantalla de Staff.
* El personal puede identificar rápidamente qué comidas están listas para entregar.
* Existe una sección diferenciada para visualizar comidas preparadas.
* El personal puede actualizar el estado de una comida preparada a entregada.

### Solicitudes de cuenta

* Las solicitudes de cuenta aparecen automáticamente para el personal de atención.
* El personal puede identificar qué mesa realizó la solicitud.
* Las solicitudes permanecen visibles hasta ser atendidas.

### Cierre de cuenta

* Los clientes reciben una notificación cuando la cuenta es cerrada por el establecimiento.
* Todos los clientes asociados a la misma mesa perciben el mismo comportamiento.
* Una vez cerrada la cuenta, no es posible continuar realizando pedidos.

### Sincronización general

* Los cambios realizados por un actor se reflejan automáticamente en los usuarios involucrados.
* No es necesario recargar manualmente la aplicación para visualizar actualizaciones.
