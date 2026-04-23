# Arquitectura

## Caso de uso: Realizar un pedido

<img width="1359" height="554" alt="Arquitectura Pedido" src="https://github.com/user-attachments/assets/2c5e3402-9fef-41f4-b5b8-27e609cd25c6" />

## Componentes

### Frontend

- MenuScreen

  - Muestra el menú y las opciones disponibles.
  - Permite al usuario seleccionar comidas y realizar el pedido.

- OrderScreen

  - Permite seguir el estado del pedido.

- OrderService (Frontend)

  - Recibe información del pedido del backend. 

### Backend

- OrderController

  - Recibe las peticiones del Frontend. Se encarga de guardar los detalles del pedido.
  - Dispacha las respuestas del Backend. En este caso, actualiza el estado de los items en el pedido.

- OrderService (Backend)

  - Ejecuta la comunicación con la base de datos. Almacena los datos de un pedido.
  - Recibe los cambios del pedido desde de la base de datos.

### Base de datos

- Trabaja con PostgreSQL