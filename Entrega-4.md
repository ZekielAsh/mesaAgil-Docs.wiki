# Resumen Ejecutivo

## Qué se agregó/modificó en esta iteración

Durante esta iteración se realizaron mejoras enfocadas en optimizar las herramientas de administración del restaurante, fortalecer el flujo de trabajo del personal de atención y mejoras visuales dentro de la app.

En el módulo de estadísticas se incorporaron nuevas capacidades de análisis, incluyendo el período anual, mejoras en la visualización e interacción de los gráficos y la posibilidad de exportar la información en formato PDF para facilitar su consulta y conservación.

Por otra parte, se rediseñó parte del sistema de gestión de mesas y sesiones, permitiendo al personal administrar únicamente las mesas bajo su responsabilidad, mejorar el monitoreo del estado del salón y mantener sincronizadas las acciones realizadas entre el staff y los clientes mediante WebSockets.

Del lado del cliente se mejoro la UI del resumen de orden, se agrego la posibilidad de cancelar ordenes y además ahora el staff podrá cancelar un pedido de cuenta de una mesa.

En los formularios del lado de administración se mejoro la UI/UX y además se implemento la posibilidad de adjuntar una imagen de tu dispositivo.

### Principales funcionalidades incorporadas

- Gestión de asignación y desasignación de mesas para el personal.
- Visualización gráfica del estado actual de todas las mesas del establecimiento.
- Mejoras en la gestión del ciclo de vida de las sesiones de las mesas.
- Restricciones para evitar que un miembro del staff interfiera con las tareas de otro.
- Sincronización en tiempo real de acciones relacionadas con mesas y sesiones mediante WebSockets.
- Incorporación del período anual dentro del módulo de estadísticas.
- Mejoras de visualización e interacción en los gráficos estadísticos.
- Exportación de estadísticas en formato PDF.
- Adjuntar imagen de tu dispositivo local.
- Mejoras de visualización en formularios de administración.
- Mejoras de visualización del resumen de orden del cliente.
- Cancelar comandas pendientes del lado del cliente.
- Poder cancelar un pedido de cuenta de una mesa por parte del personal.
- Se corrigió el horario utilizado localmente.

---

## Decisiones tomadas

### Incorporación de exportación en PDF

Se decidió incorporar la descarga de estadísticas para que el administrador pueda conservar registros históricos, compartir información o realizar análisis externos sin depender de la aplicación.

Para ello se integró la librería **OpenPDF**, utilizada para generar documentos PDF a partir de la información disponible en el panel de estadísticas.

### Simplificación del modelo de sesiones

Durante el desarrollo se observó que algunos datos mantenidos por las sesiones resultaban redundantes para la operación del sistema.

Como consecuencia, se simplificó el modelo de sesiones y se redefinió su ciclo de vida para facilitar su administración y reducir la complejidad del mantenimiento de estados.

### Restricciones en la gestión de mesas

Se decidió limitar determinadas acciones del personal para que cada miembro del staff pueda operar únicamente sobre las mesas que tiene asignadas.

Esta decisión busca evitar conflictos cuando múltiples usuarios utilizan la aplicación simultáneamente y mejorar la organización del trabajo dentro del salón.

### Revisión de la experiencia de uso de estadísticas

Se realizaron modificaciones sobre la visualización de los gráficos para mejorar la lectura de la información, reducir la sobrecarga visual y facilitar la interacción con los distintos indicadores.

### Ampliación de incorporación de imágenes en formularios

Se agrego la posibilidad de adjuntar imágenes en formularios del front por lo que se decidió en el back guardar esas imagenes en una carpeta localmente y crear una URL para poder acceder hacia esa imagen.

---

## Desafíos técnicos encontrados

### Personalización de los gráficos estadísticos

La librería **React Native Gifted Charts** presentó limitaciones respecto al nivel de personalización requerido por el proyecto.

Fue necesario adaptar parte del comportamiento de los componentes e implementar soluciones adicionales para conseguir la interacción y presentación visual esperadas.

### Generación de documentos PDF

La generación de reportes requirió construir manualmente la estructura de los documentos utilizando OpenPDF, adaptando los datos estadísticos a un formato adecuado para impresión y conservación.

### Consistencia de la gestión de mesas

La incorporación de restricciones para el personal implicó modificar la lógica de asignación, liberación y administración de mesas, garantizando que las acciones realizadas por un usuario no afectaran el trabajo de otros miembros del staff.

### Sincronización de sesiones en tiempo real

Fue necesario extender la comunicación mediante WebSockets para garantizar que los cambios realizados sobre las sesiones de una mesa se reflejaran inmediatamente tanto para el personal como para los clientes asociados.

### Arreglo de horario local de la app

Anteriormente la app usaba para los parámetros de tiempo un tipo de dato que no guardaba el horario según la localización por lo que se tuvo que refactorizar todas las partes dentro del back donde se utilizaran datos de fechas o tiempo.

---

# User Stories

## Actores

- **Admin**: usuario encargado de la administración general del establecimiento y consulta de estadísticas.
- **Staff**: usuario encargado de la atención de mesas y gestión operativa del salón.
- **Cliente**: usuario que realiza pedidos desde una mesa del establecimiento.

---

# US-22 - Gestión operativa de mesas y sesiones

## Actores

- Staff
- Admin
- Cliente

## Descripción

Como personal del establecimiento quiero administrar las mesas y las sesiones asociadas para organizar la atención del salón, gestionar únicamente las mesas bajo mi responsabilidad y mantener sincronizados los cambios con los clientes.

## Valor que aporta

- Mejora la organización del trabajo del personal.
- Facilita el monitoreo del estado del salón.
- Evita interferencias entre distintos miembros del staff.
- Mantiene sincronizada la información entre clientes y personal.
- Simplifica la administración de las sesiones de cada mesa.

## Criterios de aceptación

### Gestión de mesas

- El staff puede asignarse mesas disponibles para ofrecer servicio.
- El staff puede visualizar las mesas que tiene asignadas.
- Cada mesa asignada muestra información relevante sobre la orden y las comandas asociadas.

### Monitoreo del salón

- El personal puede visualizar una grilla con todas las mesas del establecimiento.
- Cada mesa refleja visualmente su estado mediante un código de colores.
- El estado de las mesas se actualiza correctamente durante la operación del restaurante.

### Gestión de sesiones

- Las mesas inician automáticamente una sesión al ser creadas.
- El staff puede cerrar y reabrir las sesiones de las mesas que tiene asignadas.
- El estado de la sesión permanece sincronizado con el estado operativo de la mesa.

### Sincronización en tiempo real

- Cuando una sesión es cerrada de manera forzada, los clientes asociados visualizan automáticamente la pantalla de espera.
- Los cambios realizados sobre las sesiones se reflejan inmediatamente en los usuarios involucrados.

---

# US-23 - Mejora del módulo de estadísticas

## Actores

- Admin

## Descripción

Como administrador quiero disponer de herramientas de visualización, interacción y exportación de estadísticas para comprender el desempeño del establecimiento y facilitar el análisis de la información obtenida.

## Valor que aporta

- Mejora la interpretación de la información estadística.
- Facilita el análisis de tendencias a largo plazo.
- Permite conservar y compartir reportes del establecimiento.
- Reduce la sobrecarga visual de los gráficos.
- Favorece la toma de decisiones basada en datos.

## Criterios de aceptación

### Períodos de consulta

- El administrador puede seleccionar el período correspondiente al último año.
- La información mostrada corresponde a los últimos doce meses.
- Los gráficos temporales representan como máximo doce puntos de información.

### Visualización de rankings

- Los rankings muestran inicialmente los cinco elementos con mejor desempeño.
- El administrador puede expandir el ranking para visualizar la información completa.
- El administrador puede volver a la vista resumida cuando lo desee.
- Si un ranking posee cinco elementos o menos, no se muestran controles de expansión.

### Interacción con gráficos

- El administrador puede seleccionar un punto del gráfico de evolución para consultar su información.
- Se muestra la fecha y el valor correspondiente al punto seleccionado.
- El punto seleccionado se destaca visualmente.
- Es posible cerrar la información seleccionando nuevamente el mismo punto.

### Navegación

- El nombre del gráfico actualmente en foco permanece visible durante la navegación.
- El título cambia automáticamente cuando el usuario se desplaza hacia otro gráfico.

### Exportación

- El administrador dispone de una opción para descargar las estadísticas.
- El reporte se genera en formato PDF.
- El documento incluye la información estadística correspondiente a los períodos disponibles.

# US-24 - Detalles de pedidos en resumen de orden

## Actores

- Cliente

## Descripción

Como cliente quiero ver los detalles de cada pedido que hago y poder cancelarlos.

## Valor que aporta

- Visualizar detalladamente nombre de comida, cantidad, precio, estado, y acciones a realizar sobre cada comida.
- Dar la posibilidad al cliente de cancelar una comanda que no haya sido preparada por cocina aún.

## Criterios de aceptación

### Mejoras visuales del resumen de orden

- El título ahora resalta más y da información acerca de lo que se esta mostrando en esa pantalla
- El estado de una comanda ahora se diferencian con colores

### Acción de cancelar comanda

- Ahora el cliente puede cancelar una comanda si y solo si esta en estado pendiente

# US-25 - Mejora visual de formularios y posibilidad de adjuntar imagen

## Actores

- Admin

## Descripción

- Como administrador quiero poder distinguir mejor los formularios y poder adjuntar además de URL una imagen local al llenarlos para entender que formulario estoy llenando.

## Valor que aporta

- Una mejora de experiencia de usuario para el administrador a la hora de llenar formularios y además la posibilidad de adjuntar imágenes que tengas localmente en tu dispositivo.

## Criterios de aceptación

### Mejoras visuales en formularios

- Ahora la paleta de colores de los formularios sigue la misma que la de la app.
- Se distinguen cada campo de dentro de un formulario con titulo sobre cada uno.

### Adjuntar imagen en formularios

- Ahora en el formulario de editar y crear una comida esta la posibilidad de agregar imagen por URL o con una imagen de tu dispositivo local.

# US-26 - Cancelar pedidos de cuenta

## Actores

- Staff

## Descripción

- Como Staff quiero poder cancelar un pedido de cuenta del cliente para permitir al cliente seguir pidiendo por si fue un error.

## Valor que aporta

- Da la posibilidad al cliente de reanudar su cuenta y seguir pidiendo comidas si pidió la cuenta por error o se arrepintió.

## Criterios de aceptación

- Visualizar un botón para cancelar un pedido de cuenta.
- Al cancelar el pedido de cuenta ese mismo cliente debe poder seguir pidiendo mas comandas.

