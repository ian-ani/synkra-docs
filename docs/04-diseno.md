# 4. Diseño de la solución

## 4.1. Diseño general de la aplicación

La solución propuesta estará formada por dos partes principales:

1. **Aplicación web y móvil:** destinada principalmente al profesorado. Permitirá consultar la disponibilidad de los días moscosos, realizar solicitudes y consultar su estado, asimismo también pueden ver el calendario escolar y cambiar la contraseña de usuario.

2. **Programa de escritorio en .NET:** destinado al equipo directivo para revisar, aprobar o rechazar las solicitudes. Además, tanto el equipo directivo como el gestor podrán bloquear rangos e importar calendarios.

## 4.2. Diseño de la interfaz

La interfaz deberá facilitar el uso de las funcionalidades principales según el perfil de cada usuario.  
El diseño de las interfaces puede verse sujeto a cambios y no reflejar el aspecto de las pantallas definitivas.

### 4.2.1. Diseño de la interfaz de escritorio

<details>
  <summary>Mockup de la interfaz (haz clic para ver)</summary>
  <br>
  <table style="width:100%; border:none;">
    <tr>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/escritorio/mockups/escritorio_login.png" class="glightbox">
          <img src="../assets/escritorio/mockups/escritorio_login.png" alt="Inicio de sesión">
        </a>
        <br><b>Inicio de sesión</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/escritorio/mockups/escritorio_calendario.png" class="glightbox">
          <img src="../assets/escritorio/mockups/escritorio_calendario.png" alt="Calendario del director">
        </a>
        <br><b>Calendario del director</b>
      </td>
    </tr>
    <tr>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/escritorio/mockups/escritorio_calendario2.png" class="glightbox">
          <img src="../assets/escritorio/mockups/escritorio_calendario2.png" alt="Calendario del gestor">
        </a>
        <br><b>Calendario del gestor</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/escritorio/mockups/escritorio_solicitud.png" class="glightbox">
          <img src="../assets/escritorio/mockups/escritorio_solicitud.png" alt="Solicitud del día moscoso">
        </a>
        <br><b>Solicitud del día moscoso</b>
      </td>
    </tr>
  </table>
</details>

<details>
  <summary>Imágenes funcionales de la interfaz (haz clic para ver)</summary>
  <br>
  <table style="width:100%; border:none;">
    <tr>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/escritorio/real/escritorio_login.png" class="glightbox">
          <img src="../assets/escritorio/real/escritorio_login.png" alt="Inicio de sesión">
        </a>
        <br><b>Inicio de sesión</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/escritorio/real/escritorio_calendario.png" class="glightbox">
          <img src="../assets/escritorio/real/escritorio_calendario.png" alt="Calendario del director">
        </a>
        <br><b>Calendario del director</b>
      </td>
    </tr>
    <tr>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/escritorio/real/escritorio_calendario2.png" class="glightbox">
          <img src="../assets/escritorio/real/escritorio_calendario2.png" alt="Calendario del gestor">
        </a>
        <br><b>Calendario del gestor</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/escritorio/real/escritorio_profesores.png" class="glightbox">
          <img src="../assets/escritorio/real/escritorio_profesores.png" alt="Listado de profesores (director)">
        </a>
        <br><b>Listado de profesores (director)</b>
      </td>
    </tr>
  </table>
</details>

### 4.2.2. Diseño de la interfaz móvil y web

<details>
  <summary>Mockups de la interfaz (haz clic para ver)</summary>
  <br>
  <table style="width:100%; border:none;">
    <tr>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/mockups/app1.png" class="glightbox">
          <img src="../assets/movil/mockups/app1.png" alt="Conjunto de mockups">
        </a>
        <br><b>Conjunto de mockups</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/mockups/app2.png" class="glightbox">
          <img src="../assets/movil/mockups/app2.png" alt="Conjunto de mockups">
        </a>
        <br><b>Conjunto de mockups</b>
      </td>
    </tr>
  </table>
</details>

<details>
  <summary>Imágenes funcionales de la interfaz (haz clic para ver)</summary>
  <br>
  <table style="width:100%; border:none;">
    <tr>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/real/splash_screen.png" class="glightbox">
          <img src="../assets/movil/real/splash_screen.png" alt="Pantalla de splash">
        </a>
        <br><b>Pantalla de splash</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/real/login_screen.png" class="glightbox">
          <img src="../assets/movil/real/login_screen.png" alt="Inicio de sesión">
        </a>
        <br><b>Inicio de sesión</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/real/main_screen.png" class="glightbox">
          <img src="../assets/movil/real/main_screen.png" alt="Pantalla principal">
        </a>
        <br><b>Pantalla principal</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/real/centro_screen.png" class="glightbox">
          <img src="../assets/movil/real/centro_screen.png" alt="Pantalla del centro">
        </a>
        <br><b>Pantalla del centro</b>
      </td>
    </tr>
    <tr>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/real/perfil_screen.png" class="glightbox">
          <img src="../assets/movil/real/perfil_screen.png" alt="Pantalla de perfil">
        </a>
        <br><b>Pantalla de perfil</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/real/perfil_screen_sesiones.png" class="glightbox">
          <img src="../assets/movil/real/perfil_screen_sesiones.png" alt="Pantalla de perfil - sesiones">
        </a>
        <br><b>Pantalla de perfil - sesiones</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/real/solicitud_calendario_screen.png" class="glightbox">
          <img src="../assets/movil/real/solicitud_calendario_screen.png" alt="Calendario de solicitudes">
        </a>
        <br><b>Calendario de solicitudes</b>
      </td>
      <td style="text-align:center; border:none; padding: 10px;">
        <a href="../assets/movil/real/calendario_escolar_screen.png" class="glightbox">
          <img src="../assets/movil/real/calendario_escolar_screen.png" alt="Calendario escolar">
        </a>
        <br><b>Calendario escolar</b>
      </td>
    </tr>
  </table>
</details>

## 4.3. Diagramas

Se incorporarán los diagramas necesarios para representar el funcionamiento de la aplicación:

- Diagrama de casos de uso.
- Diagramas de actividades o procesos.
- Diagramas de secuencia, si procede.

**Pendiente:** elaborar e incorporar los diagramas.

## 4.4. Flujos de trabajo

Se documentarán los principales procesos de la aplicación:

### 4.4.1. Solicitud de un día moscoso

1. El profesor accede a la aplicación.
2. Consulta los días disponibles.
3. Selecciona el día que desea solicitar.
4. Realiza la solicitud.
5. Consulta posteriormente el estado de la solicitud.

### 4.4.2. Gestión de solicitudes

1. El equipo directivo accede al programa de gestión.
2. Consulta las solicitudes recibidas.
3. Revisa la información de cada solicitud.
4. Aprueba o rechaza la solicitud.
5. En caso de rechazo, indica el motivo correspondiente.

### 4.4.3. Importación de calendarios

1. El gestor o el equipo directivo accede a las funciones de gestión.
2. Selecciona el calendario escolar que desea importar o hace el bloqueo de rangos correspondiente.
3. Realiza la importación o dicho bloqueo.