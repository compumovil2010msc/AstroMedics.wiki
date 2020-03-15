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
               Si el usuario realiza el proceso de ingreso de correo, usuario y clave, pero no contesta las preguntas de valoración, el registro queda anulado.
          </td>
     </tr>
</table>