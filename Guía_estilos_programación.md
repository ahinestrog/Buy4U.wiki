# 1. Organización general del proyecto
Usar la convención de directorios de django: 
* Dividir el código en apps diferentes según su funcionalidad. 
* Establecer en el settings la ruta donde deben de ir los archivos estáticos y las imágenes. 
* En cada app debe haber un directorio llamado **templates** para gestionar los templates propios de la app. 
# 2. Estilos de código
* Usar la convención snake_case para variables y funciones. Utilizar el "_" cuando se requiera. 
* Utilizar **PascalCase** o **camelCase** para nombrar clases.
* Usar nombres claros, concisos y descriptivos para variables, funciones y clases. 
# 3. Modelos y bases de datos
* Cada modelo debe representar una y solo una tabla en la base de datos. 
* En cada modelo crear la función **__str__** para que sea identificable a la hora de ver una instancia. 
* Establecer valores **default** siempre que sea necesario. 
* En los campos que sean de tipo **Char.Field** no exceder los 255 caracteres.
* Antes de hacer commit hacer las migraciones con **makemigrations** y luego aplicarlas con **migrate** para que se suban esos cambios a la base de datos, y **OJO** revisar muy bien los cambios antes de subirlos. 
# 4. Vistas
* Usar **Class-Based Views (CBVs)** en las vistas que son reutilizadas y con una lógica estructurada. 
* Usar **Function-Based Views (FBVs)** en las vistas que sean realmente muy simples y que tengan una funcionalidad muy pequeña y no reutilizable. 
# 5. Rutas y URL´s
* Dentro de cada app crear el archivo **urls.py** y gestionar las rutas propias de la app ahí. 
* Gestionar el nombre de las rutas en cada archivo bajo el nombre de una lista **urlpatterns = []**.
* En cada url tener un alias para que sea más identificable.
* Usar **include()** en la configuración de las urls principales en la app principal.
# 5. Templates y estilos
* Todos los templates heredan de **base.html**
* Crear una carpeta de archivos estáticos **static/** para le gestión del CSS y el JavaScript, siempre que este involucre a los estilos generales de la página. 
* Usar **{% block content %}** para definir secciones modificables en las plantillas. 
# 6. Buenas prácticas y principios
* Aplicar los principios **DRY (DON´T REPEAT YOURSELF)**. Esto con la reutilización de plantillas con herencia, tal como con el base.html, o la reutilización de código en las vistas (cuando sea viable) o el uso de interfaces. 
* Aplicar los principios **ETC (EASY TO CHANGE)**. Esto con el uso de interfaces y abstracción y separando las configuraciones dentro de las diferentes apps. 

