## Resumen Ejecutivo

### Qué se agregó/modificó en esta iteración

Para esta primera entrega con ayuda de la retroalimentación recibida en la PoC decidimos mejorar la UI/UX del menú y el carrito, por otra parte agregamos perfiles para usuario que consuma la app y del lado del restaurante, además se incluyo poder administrar categorías y comidas por parte del administrador y por último poder habilitar/deshabilitar comidas que quieras que se vean o no en el menú.

- **Administración de comidas**: permite crear, modificar, eliminar comidas.
- **Administración de categorías**: permite crear, modificar, eliminar categorías.
- **Mejora de UX/UI del menú**: ahora tiene mejor aspecto y ofrece ayuda visual al usuario al agregar una comida al carrito
- **Mejora de UX/UI del carrito**: ahora tiene mejor aspecto, una posición en pantalla mejor y ofreciendo una ayuda visual cuando una comida es agregada por primera vez.
- **Habilitar/Deshabilitar comidas**: ahora el administrador podrá modificar el menú de comidas para mostrar algunas y otras no.

### Decisiones tomadas

#### Separación en componentes

Como primera entrega(PoC) hicimos un solo componente por screen por ende ahora que extendimos las funcionalidades y para le futuro, nos pusimos a separar en componentes el screen de menú.

### Desafíos técnicos encontrados

- Problemas de scroll dentro del BottomSheet.

---

# User stories

## Actores

- **Cliente**: representa al usuario que consume en el restaurante y utiliza la aplicación para visualizar el menú y gestionar su pedido.
- **Admin**: representa al usuario  encargado de administrar el contenido y configuración de la aplicación del restaurante.
- **Mozo**: representa al usuario encargado de administrar las mesas y pedidos de cuenta.
- **Cocina**: representa al usuario encargado de administrar pedidos de comidas de las mesas.

---

## US-01 - Administración de comidas

### Actores
- Admin

### Descripción
El administrador puede gestionar las comidas del menú, permitiéndole crear, editar y eliminar comidas según las necesidades del restaurante.

### Valor que aporta
- Permite actualizar productos sin modificar la aplicación manualmente.
- Reduce dependencia técnica para cambios simples.

### Criterios de aceptación
- El administrador puede crear comidas.
- El administrador puede editar comidas existentes.
- El administrador puede eliminar comidas.
- No se permiten comidas con nombre duplicados.
- Los cambios realizados impactan en el menú visible para clientes.

---

## US-02 - Administración de categorías

### Actores
- Admin

### Descripción
El administrador puede gestionar categorías para organizar las comidas del menú.

### Valor que aporta
- Facilita la búsqueda de productos.

### Criterios de aceptación
- El administrador puede crear categorías.
- El administrador puede editar categorías.
- El administrador puede eliminar categorías.
- No se permiten categorías con nombres duplicados.
- Solo se puede eliminar categorías sin comidas ligadas a esa categoría.
- Las comidas pueden asociarse a categorías.

---

## US-03 - Habilitar/Deshabilitar comida

### Actores
- Admin

### Descripción
El administrador puede habilitar o deshabilitar comidas para controlar qué productos se muestran en el menú.

### Valor que aporta
- Permite manejar disponibilidad temporal de productos.
- Evita eliminar comidas que podrían volver a utilizarse.

### Criterios de aceptación
- El administrador puede habilitar comidas.
- El administrador puede deshabilitar comidas.
- Las comidas deshabilitadas no son visibles para clientes.
- Las comidas deshabilitadas solo son visibles en el panel de administración
- El estado de disponibilidad se guarda correctamente.

---

## US-04 - Mejora de UX/UI del menú

## Actores
- Cliente

### Descripción
En esta iteración se modificó la experiencia de usuario al agregar comidas al carrito el cuál resalta la existencia del carrito inicialmente al agregar una primera comidas, además se mejoro las comidas del menú visualmente.

### Valor que aporta
- Mejora la experiencia visual del usuario.
- Hace más clara la existencia del carrito y posición del mismo.

### Criterios de aceptación
- El cliente visualiza el menú al ingresar a la aplicación.
- El menú muestra las comidas disponibles.
- Al agregar tu primera comida al carrito este resaltara visualmente.

---

## US-05 - Mejora de UX/UI del carrito

### Actores
- Cliente

### Descripción
El carrito fue rediseñado utilizando un Bottom Sheet ubicado en la parte inferior de la pantalla, permitiendo una interacción más intuitiva y moderna.
Además, se agregaron mejoras visuales para indicar cuándo una comida fue agregada correctamente.

### Valor que aporta
- Mejora la experiencia al agregar comidas al carrito.
- Facilita la interacción con el carrito.
- Proporciona retroalimentación visual inmediata al agregar comidas.

### Criterios de aceptación
- El cliente puede agregar comidas al carrito.
- El carrito se despliega automáticamente la primera vez que se agrega un producto.
- Cuando el carrito ya contiene productos, realiza una animación visual al agregar nuevas comidas que no estén ya en el carrito.
- El cliente puede expandir manualmente el carrito.
- El cliente puede limpiar completamente el carrito.
- El total del carrito se actualiza automáticamente junto al botón de pedir comidas.

---

## US-06 - Separación en perfiles

## Actores
- Cliente
- Admin
- Mozo
- Cocina

## Descripción
Se realizó una separación visual y funcional entre perfiles de cliente y personal del establecimiento en el frontend de la aplicación.

## Valor que aporta
- Evita accesos incorrectos a herramientas administrativas.
- Facilita futuras extensiones de permisos y autenticación.

## Criterios de aceptación
- El cliente solo visualiza funcionalidades correspondientes al menú y carrito.
- El administrador visualiza funcionalidades de gestión, como administrar comidas, categorias y habilitar/deshabilitar comidas.
- Las vistas están separadas correctamente en el frontend.

---