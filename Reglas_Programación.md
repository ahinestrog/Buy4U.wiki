### Modelos
1. Cada modelo debe tener una función __str__, de forma que pueda ser identificado fácilmente dentro del admin. Pues este nos permite que la instancia de los objetos se muestren en forma de string. 
2. Todos los modelos que tengan campo **CharField** pueden tener una extensión máxima de hasta 255 caracteres para evitar la extensión innecesaria y que el texto se pueda visualizar bien una vez se muestren. Por ejemplo, los productos cuando se muestran en los templates.
3. Para los modelos que requieran el subir una imagen, siempre indicar en el campo del modelo donde se debe subir la imagen. Además, el campo se debe inicializar como **null** pues esto nos permite tener trabajar con los modelos, cuando aún no se ha definido cuál será la imagen y sin problema agregarla después. 

### Vistas
1. Cada vista debe tener asociado un template (archivo .html).
2. Usar class-based views (CBVs) en lugar de funciones cuando sea posible.
3. 