### Modelos
1. Cada modelo debe tener una función __str__, de forma que pueda ser identificado fácilmente dentro del admin. Pues este nos permite que la instancia de los objetos se muestren en forma de string. 
2. Todos los modelos que tengan campo **CharField** pueden tener una extensión máxima de hasta 255 caracteres para evitar la extensión innecesaria y que el texto se pueda visualizar bien una vez se muestren. Por ejemplo, los productos cuando se muestran en los templates.
3. Para los modelos que requieran el subir una imagen, siempre indicar en el campo del modelo donde se debe subir la imagen. Además, el campo se debe inicializar como **null** pues esto nos permite tener trabajar con los modelos, cuando aún no se ha definido cuál será la imagen y sin problema agregarla después. 

### Vistas
1. Cada vista debe tener asociado un template (archivo .html).
2. Usar class-based views (CBVs) en lugar de funciones cuando sea posible.
3. Cada vista debe tener asociada una URL.
4. En las vistas que lo requieran, deben ir una comprobación de autenticación se usuario. A manera de separar la vista del usuario final y la vista de administrador. 

### Rutas (URLs)
1. A todas las rutas se le deben poner un **alias** de forma que sea más legible cuando las invoquemos en los templates. 
2. Evitar usar URLs estáticas, en vez de eso parametrizarlas, es decir, para cada ruta que requiera un valor (string, entero, ...) utilizar rutas dinámicas. Ejemplo: **'shop/product/<int:id>/**. 
3. Separar el **urlspatterns** en cada app y luego, en la app principal utilizar **include()** en nuestro urls.py de forma que sean más fácil la agrupación de rutas entre las diferentes apps.

### Templates
1. En cada template extender siempre del archivo **base.html**.
2. Referenciar siempre a las URLs bajo el alias que se le puso. 
3. Usar filtros y etiquetas propias de django. Por ejemplo, los ciclos y los condiciones. 
4. Utilizar el **block content** y el **endblock** en cada plantilla para mejorar la modularidad entre plantillas.

### Control de versiones
1. Que cada commit tenga un nombre claro, conciso y descriptivo sobre la funcionalidad implementada. 