## Diagrama de casos de uso

<img width="676" height="730" alt="Entrega_uno" src="https://github.com/user-attachments/assets/e6bd1cfa-555e-4020-88b5-2a60bc53cb0a" />

> 🟠 Funcionalidad editada
> 🟢 Funcionalidad nueva
> ⚫ Funcionalidad sin modificación

## Descripción de casos de uso


***


### Actores
* Cliente: representa al usuario que es cliente del restaurante
* Admin: representa al usuario que podrá administrar la app del restaurante


***


## Modificados
* Ver menu
  * El cliente al usar la app lo primero que ve es la pantalla del menu
  * **[Modificado]** El cliente solo ve el menu con comidas (antes veia menu de comidas con carrito)
  * **[Modificado]** El cliente al hacer click en "agregar" el carrito se expandira hacia arriba si es la primera vez y sino solo subira un poco y bajara dando una ayuda visual al usuario de que se agrego al carrito.

* Agregar comidas al carrito
  * **[Modificado]** El cliente ve un bottom sheet en la parte inferior de la pantalla de menu
  * **[Modificado]** El cliente puede desplegar el carrito hacia arriba
  * **[Modificado]** El cliente vera un boton para limpiar todo el carrito
  * **[Modificado]** El cliente vera una imagen del producto que agrego al carrito y un subtotal precio segun la cantidad agregada de esa comida

* Administrar comidas
  * El admin puede crear, editar, modificar y eliminar comidas del menu

* Administrar categorias de comidas
  * El admin puede crear, editar, modificar y eliminar categorias para las comidas

* Habilitar/Deshabilitar comidas
  * El admin puede habilitar y deshabilitar las comidas que se mostraran en el menu