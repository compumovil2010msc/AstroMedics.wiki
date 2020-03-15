<h1>Casos de uso</h1>
<table>
     <tr>
          <td width=20%>
               Caso de uso 1
          </td>
          <td>
               Inicio de Sesión 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
               Paciente, terapeuta
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al abrir la aplicación y seleccionar la opción INICIAR SESION, se debe abrir una ventana para el ingreso de usuario y clave, al ingresarlas se pasara a la pagina de agenda.
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Ninguna
          </td>
     </tr>
     <tr>
          <td>
               Flujo alternativo 1
          </td>
          <td>
               Si se ingresa usuario y contraseña erróneos, se le notifica al usuario y no se permite el ingreso.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 2
          </td>
          <td>
               Registro de usuario 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
               Paciente
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al abrir la aplicación y seleccionar la opción REGISTRO, se debe abrir una ventana para el ingreso de correo, usuario y clave. Una vez ingresados se redirige al usuario a una pagina donde deberá responder unas preguntas para realizar una valoración inicial. 
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Ninguna
          </td>
     </tr>
     <tr>
          <td>
               Flujo alternativo 1
          </td>
          <td>
               Si el usuario realiza el proceso de ingreso de correo, usuario y clave, pero no contesta las preguntas de valoración, el registro queda anulado.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 3
          </td>
          <td>
               Registro de usuario 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
               Terapeuta
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al abrir la aplicación y seleccionar la opción REGISTRO DE TERAPEUTA, se debe abrir una ventana para el ingreso de correo, usuario y clave. Una vez ingresados se redirige al usuario a una pagina donde deberá subir los documentos necesarios para acreditarse como un terapeuta profesional (Acta de grado, diploma de grado, registro RETHUS y tarjeta profesional). 
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Ninguna
          </td>
     </tr>
     <tr>
          <td>
               Flujo alternativo 1
          </td>
          <td>
               Si el usuario realiza el proceso de ingreso de correo, usuario y clave, pero no realiza la carga de los documentos solicitados, el registro queda anulado.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 4
          </td>
          <td>
               Ver agenda 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
               Paciente, Terapeuta
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al abrir la aplicación, y después de realizar el inicio de sesión, se mostrará la pagina de agenda, en donde se verán las consultas próximas, tanto para pacientes como para terapeutas.
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Caso de uso 1, inicio de sesión.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 5
          </td>
          <td>
               Agendamiento de cita 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
               Paciente
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al estar en la agenda y dar click en el boton de nueva consulta, se mostrará la pagina de solicitud de consulta, en donde deberá realizar los siguientes pasos.
<br /> - Seleccionar la ubicación donde se tomara la consulta.
<br /> - Seleccionar el tipo de consulta (fonoaudiologia, fisioterapia o psicologia) y un rango de fechas para la búsqueda de consultas.
<br /> - Seleccionar el especialista con el que desea tomar la consulta.
<br /> - Aceptar la consulta.
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Caso de uso 1, inicio de sesión.
          </td>
     </tr>
     <tr>
          <td>
               Flujo alternativo 1
          </td>
          <td>
               Si el paciente no completa en su totalidad los pasos para el agendamiento de la consulta, esta quedara anulada.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 6
          </td>
          <td>
               Consultar cita 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
               Paciente, terapeuta
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al estar en la agenda y dar click en una consulta se mostrarán los detalles de la consulta.
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Caso de uso 1, inicio de sesión.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 7
          </td>
          <td>
               Cancelación de cita 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
               Paciente
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al estar en la pantalla de consulta de cita y oprimir en la opción cancelar, se mostrara un dialogo de confirmación y un campo para escribir la causa de cancelación. Una vez cancelada la cita, no aparecerá en la agenda del paciente ni del terapeuta.
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Caso de uso 1, inicio de sesión.
               Caso de uso 6, consulta de cita.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 8
          </td>
          <td>
               Iniciar consulta 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
              Terapeuta
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al estar en la pantalla de consulta de cita y oprimir en la opción iniciar consulta, se mostrara un dialogo de confirmación, al aceptarlo se iniciará la cita.
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Caso de uso 1, inicio de sesión.
               Caso de uso 6, consulta de cita.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 9
          </td>
          <td>
               Terminar consulta 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
              Terapeuta
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al estar en la pantalla de consulta de cita, de una cita ya iniciado, y oprimir en la opción terminar consulta, se mostrara un dialogo de confirmación. Una vez aceptado la cita terminará y se mostrará en la pestaña de evoluciones del terapeuta.
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Caso de uso 1, inicio de sesión.
               Caso de uso 6, consulta de cita.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 10
          </td>
          <td>
               Evolucionar paciente 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
              Terapeuta
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al terminar una consulta y abrir la pestaña de evoluciones, se abrirá una pantalla para la descripcion del proceso terapéutico llevado a cabo en la sesión, y la creación de un informe para el paciente. Una vez el informe sea creado, se mostrará en el histórico del paciente.
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Caso de uso 1, inicio de sesión.
               Caso de uso 9, terminar consulta.
          </td>
     </tr>
     <tr>
          <td>
               Flujo alternativo 1
          </td>
          <td>
               Si el terapeuta realiza la evolución, pero no el informe. Solo se mostrara la cita terminada en el histórico del paciente, sin ningún informe.
          </td>
     </tr>
</table>
<br />
<br />
<table>
     <tr>
          <td width=20%>
               Caso de uso 11
          </td>
          <td>
               Consultar informes 
          </td>
     </tr>
     <tr>
          <td>
               Actor
          </td>
          <td>
              Paciente
          </td>
     </tr>
     <tr>
          <td colspan=2>
               Al estar en la pantalla de agenda y hacer click en la pestaña de histórico, se mostrará la pantalla de consultas históricas del paciente. Al hacer click en una consulta histórica se mostrarán los detalles de esta.
          </td>
     </tr>
     <tr>
          <td>
               Precondicion
          </td>
          <td>
               Caso de uso 1, inicio de sesión.
               Caso de uso 9, terminar consulta.
               Caso de uso 10, evolucionar paciente. 
          </td>
     </tr>
     <tr>
          <td>
               Flujo alternativo 1
          </td>
          <td>
               Si el terapeuta realiza la evolución, pero no el informe. Solo se mostrara la cita terminada en el histórico del paciente, sin ningún informe.
          </td>
     </tr>
</table>