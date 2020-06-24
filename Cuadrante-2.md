## <b>Levantamiento de requisitos </b>
<b>Actores:Usuario<b>
### <b>Requisitos funcionales</b>
> <p>o Los jóvenes y adultos necesitan desarrollar habilidades de sentir y expresarse positivamente y adecuado permitiendo tener mayor inteligencia emocional para mejorar las relaciones sociales.</p>
> <p>o Preguntar al usuario unos días después del registro si trabaja, estudia o que hace para conocerlo.</p>
> <p>o Las personas quieren mejorar su forma de afrontar las cosas de manera sencilla.</p>
> <p>o Estrategias para mejorar el estado de ánimo (actividades lúdicas).</p>
> <p>o Reporte semanal al usuario del progreso de sus estados de ánimo durante la semana.</p>
> <p>o Test del usuario después de registrarse para ver su estado de ánimo.</p>
> <p>o Diversas opciones de música para el usuario y que se sienta cómodo.</p>
> <p>o Preguntas al usuario acerca de sus actividades para que se sienta en confianza.</p>
> <p>o Mensajes emergentes con recordatorios, tips y mensajes positivos.</p>
> <p>o Temporizador para realizar actividades y pausas activas colocados por el usuario.</p>
> <p>o Sincronizar con otra aplicación para eventos importantes del usuario.</p>

### <b>Requisitos no funcionales</b>
> <p>o Aplicación dinámica y fácil de usar.</p>
> <p>o Interfaz del usuario con colores suaves y amigables.</p>
> <p>o Trato de la app al usuario que le resulte familiar.</p>
> <p>o Buena seguridad de los datos.</p>
> <p>o Interfaz con poco texto</p>

### <b>Como se va a hacer</b>
> <p>o Aprendizaje autónomo de la IA.</p>
> <p>o Usar base de datos para almacenar las respuestas del usuario.</p>

## <b>Casos de uso</b>

### <b>• Actores</b>

> <p>o Usuarios registrados </p>
> <p>o Usuarios no registrados</p>
> <p>o Administrador</p>
> <p>o Sistema</p>

### <b>• Casos de uso</b>
> <p>o Ver página principal </p>
> <p>o Realizar registro </p>
> <p>o Realizar Log in</p>
> <p>o Responder encuesta inicial </p>
> <p>o Responder las preguntas diarias </p>
> <p>o Realizar actividades interactivas </p>
> <p>o Ir a otra sección </p>
> <p>o Ver Tips/mensajes positivos</p>
> <p>o Ver reporte semanal</p>
> <p>o Programar temporizador</p>
> <p>o Responder encuesta evaluando sistema</p>

### <b>Diagrama casos de uso</b>

![](https://github.com/Anghy1910/Equipo1_FO_PPI2020/blob/master/imgdoc/Diagramacasosdeuso.png)
### <b>Especificación casos de uso</b>

<table>
<tr>
  <td><b>Designación</b>bgcolor=#E6ACD9</td>
  <td>Caso de uso #1</td>
</tr>
<tr>
  <td><b>Nombre</b></td>
  <td>Ingresar a la pagina web</td>
</tr>
<tr>
  <td><b>Descripción</b></td>
  <td><p>1. El usuario/administrador pone la dirección/da clic al hipervínculo de la página y llega a la pantalla principal</p>
<p>2. En la página principal puede observar la información acerca de la inteligencia emocional, el objetivo del proyecto, 
      la información de sus desarrolladores y el botón para registrarse y log in</p>
<p>3. Puede dar clic al botón registrarse para llenar el formulario de registro y luego ingresar con su cuenta</p>
</td>
</tr>
<tr>
  <td><b>Actores</b></td>
  <td>• Usuario no registrado
<p>• Usuario registrado</p>
<p>• Administrador</p>
</td>
</tr>
<tr>
  <td><b>Flujos alternos y excepcionales</b></td>
  <td><p>1. a. Cancela la carga de la página y no entra</p>
<p> b. El hipervínculo no funciona/no le da</p>
<p>3. a. En caso de ya estar registrado, da clic al botón ingresar y pone su usuario y contraseña</p>
<p>   b. No completa el registro con éxito por no ingresar los datos completos/le falta un espacio o fallo del servidor</p>
</td>
</tr>
<tr>
  <td><b>Precondiciones</b></td>
  <td> • Tener internet y un explorador</td>
</tr>
<tr>
  <td><b>Postcondiciones</b></td>
  <td>El usuario ve con éxito la página y/o se registra/ingresa con éxito</td>
</tr>
</table>

<table>
<tr>
  <td><b>Designación</b></td>
  <td>Caso de uso #2</td>
</tr>
<tr>
  <td><b>Nombre</b></td>
  <td>Guardar registro</td>
</tr>
<tr>
  <td><b>Descripción</b></td>
  <td><p>1. Dar clic al botón registrarse</p>
<p>2. Rellenar todos los campos pedidos en el formulario</p>
<p>3. Ver ventana emergente con mensaje de verificación</p>
<p>4. Dar aceptar en la ventana emergente</p>
<p>5. Guardar registro con éxito</p>
</td>
</tr>
<tr>
  <td><b>Actores</b></td>
  <td><p>• Usuario no registrado</p>
<p>• Administrador</p>
</td>
</tr>
<tr>
  <td><b>Flujos alternos y excepcionales</b></td>
  <td><p>1.a. No ingresar al formulario de registro</p>
<p> 2.a No relleno todos los campos pedidos</p>
<p>4.a. Cancelar el mensaje de verificación</p>
<p>5.a. Fallo en el registro</p>
</td>
</tr>
<tr>
  <td><b>Precondiciones</b></td>
  <td><p>• Haber ingresado a la pagina</p>
<p>• Haber ingresado al formulario de registro</p>
</td>
</tr>
<tr>
  <td><b>Postcondiciones</b></td>
  <td>El usuario queda registrado correctamente en la base de datos y puede ingresar a la plataforma y sus actividades</td>
</tr>
</table>

<table>
<tr>
  <td><b>Designación</b></td>
  <td>Caso de uso #3</td>
</tr>
<tr>
  <td><b>Nombre</b></td>
  <td>Guardar encuesta inicial</td>
</tr>
<tr>
  <td><b>Descripción</b></td>
  <td><p>1. Haberse registrado correctamente</p>
<p>2. Ver la encuesta luego del registro</p>
<p>3. Rellenar todos los campos pedidos por la encuesta</p>
<p>4. Enviar encuesta correctamente</p>
</td>
</tr>
<tr>
  <td><b>Actores</b></td>
  <td>• Usuario registrado</td>
</tr>
<tr>
  <td><b>Flujos alternos y excepcionales</b></td>
  <td><p>2.a. Falla del sistema haciendo que no aparezca la encuesta</p>
<p>3.a. No haber rellenado todo lo solicitado</p>
<p>4.a. Error al enviarse</p>
<p>a. Reenviar</p>
</td>
</tr>
<tr>
  <td><b>Precondiciones</b></td>
  <td><p>• Haberse registrado correctamente</p>
</td>
</tr>
<tr>
  <td><b>Postcondiciones</b></td>
  <td>El usuario queda oficialmente como miembro de la plataforma e inicia su experiencia personalizada</td>
</tr>
</table>

<table>
<tr>
  <td><b>Designación</b></td>
  <td>Caso de uso #4</td>
</tr>
<tr>
  <td><b>Nombre</b></td>
  <td>Realización de las actividades</td>
</tr>
<tr>
  <td><b>Descripción</b></td>
  <td><p>1. Ingresar con usuario y contraseña</p>
<p>2. Ir a la sección de actividades</p>
<p>3. Escoger el tipo de actividad que le gustaría realizar/que se le fue sugerida</p>
<p>4. Realizar la actividad</p>
</td>
</tr>
<tr>
  <td><b>Actores</b></td>
  <td><p>• Usuario registrado</p>
<p>• Sistema</p>
</td>
</tr>
<tr>
  <td><b>Flujos alternos y excepcionales</b></td>
  <td><p>1.a. Ingreso fallido</p>
<p>3.a Al escoger la actividad lo lleva a la que no es por fallo del sistema</p>
<p>b. El usuario se retracta y desea escoger otra actividad</p>
</td>
</tr>
<tr>
  <td><b>Precondiciones</b></td>
  <td><p>• Iniciar sesión</p>
</td>
</tr>
<tr>
  <td><b>Postcondiciones</b></td>
  <td>El usuario termina su actividad satisfactoriamente </td>
</tr>
</table>

<table>
<tr>
  <td><b>Designación</b></td>
  <td>Caso de uso #5</td>
</tr>
<tr>
  <td><b>Nombre</b></td>
  <td>Ver reporte semanal </td>
</tr>
<tr>
  <td><b>Descripción</b></td>
  <td><p>1. Inicia sesión</p>
<p>2. Va a la pantalla de reporte</p>
<p>3. Ve las estadísticas según la información recolectada por el sistema</p>
</td>
</tr>
<tr>
  <td><b>Actores</b></td>
  <td><p>• Usuario registrado</p>
<p>• Administrador</p>
<p>• Sistema</p>
</td>
</tr>
<tr>
  <td><b>Flujos alternos y excepcionales</b></td>
  <td><p>1.a. Error al iniciar sesión</p>
<p>3.a. No ve estadísticas porque no lleva lo suficiente usando la plataforma</p>
</td>
</tr>
<tr>
  <td><b>Precondiciones</b></td>
  <td><p>• Iniciar sesión</p>
<p>• Llevar mínimo una semana usando el sistema</p>
</td>
</tr>
<tr>
  <td><b>Postcondiciones</b></td>
  <td>El usuario ve su progreso e identifica lo que ha hecho y sus actitudes a lo largo de la semana</td>
</tr>
</table>