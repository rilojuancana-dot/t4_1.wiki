# Acciones del usuario principales

## Consultar información

En la pantalla principal, [`HomeScreen.dart`](https://github.com/rilojuancana-dot/t4_1/blob/main/lib/view/HomeScreen.dart), podemos comprobar la información de los pedidos registrados en la aplicación así como un detalle clicando encima de cada uno. También podremos ver un detalle de un `Pedido` que esté en proceso de creación clicando en *Ver detalle*.

## Crear datos nuevos

Para crear nuevos pedidos, podemos clicar en *añadir producto* en la pantalla principal, la cual nos llevará a la venta de creación de pedidos. Desde ahí podremos asignar un `ID` al `Pedido`, así como los productos presionando el botón *Añadir productos al pedido*. Tener en cuenta que el proyecto no cuenta con una función de persistencia.

# Tareas de la aplicación

## Calcular total de los pedidos

En todas las ventanas de consulta de datos; `HomeScreen.dart`, `PedidoScreen.dart` y `PedidoScreenDetalle.dart`, se calculan de forma automática los totales de los pedidos, teniendo en cuenta precio/ud y cantidades.

## Prevención de errores

En cualquier momento del transcurso de la aplicación tenemos opciones para volver a la pestaña anterior sin alterar el correcto funcionamiento de la misma. Además, hay comprobaciones como que el `ID` asignado a un `Pedido` sea válido o que no se cree uno vacío.

