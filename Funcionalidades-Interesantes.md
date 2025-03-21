# Funcionalidades de la Tienda (Buy4U)

Este documento describe algunas funcionalidades clave implementadas en la tienda en línea **Buy4U**.

## 1. Búsqueda por Filtros

Esta funcionalidad permite a los usuarios buscar productos aplicando filtros como:  
- **Nombre**  
- **Marca**  
- **Precio mínimo**  
- **Precio máximo**  
- **Tipo de producto** (seleccionable desde una lista desplegable)  

### Ubicación en el código  
📂 **Archivo:** `Buy4U/shop/views.py`  
- **Clase `ProductFilterForm`** → Comienza en la línea **16**  
- **Clase `ShopView`** → Comienza en la línea **33**  

---

## 2. Indicar "Sold Out" y Deshabilitar el Botón de Compra

Cuando un producto tiene una cantidad **igual a 0**, se implementan dos cambios visuales:  
1. Se superpone una imagen de **"Sold Out"** sobre la imagen del producto.  
2. Se **deshabilita el botón de "Agregar al carrito"**, evitando que el usuario intente comprarlo.  

### Ubicación en el código  
📂 **Archivo:** `Buy4U/shop/shop.html`  
- **Funcionalidad "Sold Out"** → Implementada a partir de la línea **45**  
- **Deshabilitar botón de compra** → Se encuentra a partir de la línea **58**  

---

## 3. Buscar y Ver el Estado de una Orden

Esta funcionalidad permite a los usuarios ingresar el **ID de su orden** y ver en qué estado se encuentra dentro del sistema.  

### Ubicación en el código  
📂 **Archivo:** `Buy4U/orders/views.py`  
- **Clase `OrderStatusView`** → Comienza en la línea **93**  

## 4. El administrador

Esta funcionalidad permite al administrador agregar nuevos productos al carro con sus respectivos atributos.

### Ubicación en el código  
📂 **Archivo:** `Buy4U/shop/views.py`  
- **Clase `admin_product_view`** → Comienza en la línea **160**

