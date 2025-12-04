a. ¿Cómo instalar el ambiente de desarrollo?

Instalar JDK 17+

Instalar NetBeans (o IntelliJ/Eclipse)

Clonar el repositorio:

git clone https://github.com/usuario/frutimania.git

Abrir el proyecto desde tu IDE

b. ¿Cómo ejecutar pruebas manualmente?

Ejecuta la clase principal Main.java

Verifica el inicio de sesión

Prueba el módulo de inventario:

Agregar productos

Editar cantidad

Registrar entradas y salidas

c. ¿Cómo implementar la solución en producción?

Ambiente local:

Generar un .jar desde NetBeans

Ejecutarlo con:

java -jar Frutimania.jar


En la nube (ej. Heroku):
El proyecto actualmente no está preparado para despliegue web, pero es adaptable si se migra la UI a un backend web (como Spring Boot).