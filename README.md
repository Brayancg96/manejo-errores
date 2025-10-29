
<section>
  <h1>⚠️ Proyecto de Estudio: Manejo de Excepciones en Spring Boot</h1>

  <p>
    Este proyecto tiene como objetivo comprender y aplicar las mejores prácticas en el 
    <strong>manejo de excepciones en Spring Boot</strong>. 
    A través de la creación de un <strong>controlador</strong>, un <strong>servicio</strong> y un <strong>modelo</strong>, 
    se implementan diferentes estrategias para capturar, personalizar y responder adecuadamente ante errores en tiempo de ejecución.  
    Además, se estudia el uso de la anotación <code>@ControllerAdvice</code> para el manejo global de excepciones, 
    la creación de <strong>excepciones personalizadas</strong> y la personalización de errores comunes como 
    <code>404 Not Found</code>, <code>NumberFormatException</code> y <code>NullPointerException</code>.
  </p>

  <hr />

  <h2>🎯 Objetivos de aprendizaje</h2>
  <ul>
    <li>Comprender cómo Spring Boot gestiona las excepciones dentro de su flujo MVC.</li>
    <li>Crear una <strong>clase de excepción personalizada</strong> para errores específicos del dominio.</li>
    <li>Implementar un <strong>manejador global</strong> con <code>@ControllerAdvice</code> y <code>@ExceptionHandler</code>.</li>
    <li>Personalizar respuestas de error para distintos tipos de excepciones.</li>
    <li>Configurar una vista de error <strong>404 personalizada</strong>.</li>
  </ul>

  <h2>🧱 Estructura del proyecto</h2>
  <pre><code>src/
 └─ main/
    ├─ java/com/miapp/
    │  ├─ controller/       # Controlador principal y excepciones
    │  ├─ exception/        # Clases personalizadas de excepción
    │  ├─ model/            # Clases de dominio
    │  ├─ service/          # Lógica de negocio y validaciones
    └─ advice/           # Manejador global con @ControllerAdvice
</code></pre>


  <h2>📝 Conclusiones</h2>
  <ul>
    <li>Spring Boot permite centralizar el manejo de excepciones con <code>@ControllerAdvice</code>.</li>
    <li>Las excepciones personalizadas mejoran la legibilidad y el control del flujo de errores.</li>
    <li>La personalización de vistas de error mejora la experiencia del usuario.</li>
    <li>Controlar excepciones comunes como <code>NumberFormatException</code> o <code>NullPointerException</code> 
        evita interrupciones inesperadas en la aplicación.</li>
  </ul>

  <hr />
  <p><em>Este proyecto fue desarrollado con fines educativos para dominar el manejo de excepciones en Spring Boot. Si te resultó útil, ¡déjame una ⭐ en el repositorio!</em></p>
'''
</section>
