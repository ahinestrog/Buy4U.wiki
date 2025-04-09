# Actividad 5.
## Patron Singleton:
### Se elige el patrón Singleton para la clase Cart porque resuelve la necesidad de mantener una única instancia del carrito por usuario durante su sesión activa.

## Mejoras De Implementacion:
### Todas las operaciones (agregar, eliminar, actualizar productos) trabajan sobre la misma instancia almacenada en la sesión del usuario.
### No es necesario crear o pasar múltiples referencias del carrito; ya que solo se necesita Cart(request) en cualquier vista.

#### Los cambios fueron realizados añadiendo shop/cart.py y modificando las vistas de class CartView(View), class CartUpdateQuantityView(View) y class CartRemoveView(View)