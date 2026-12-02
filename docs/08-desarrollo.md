# 8. Desarrollo e implementación

## **8.1. Preparación del entorno de desarrollo**

Para preparar el entorno de desarrollo de Synkra, se han configurado los distintos proyectos que componen el sistema y se ha preparado la base de datos necesaria para su funcionamiento.

### **8.1.1. Preparación de la base de datos**

La base de datos utilizada por el sistema se gestiona mediante **MySQL**. Para su preparación, se ha creado una base de datos con el nombre de `moscosos` destinada a almacenar la información de Synkra.

La conexión con esta base de datos se configura desde la **API** desarrollada con **Spring Boot**. A través de **Spring Data JPA** y **Hibernate**, se realiza la comunicación con **MySQL** y la gestión de las entidades y sus correspondientes tablas.

Para más información ver los apartados [6. Modelo de datos](06-modelo_datos.md), [7. Arquitectura y tecnologías](07-arquitectura.md) y [8.5.2. Archivos de configuración de dependencias](08-desarrollo.md/#852-archivos-de-configuración-de-dependencias).

### **8.1.2. Configuración inicial de los proyectos**

Cada uno de los módulos del sistema dispone de su propia configuración para poder ejecutarse en el entorno de desarrollo.

La API se configura mediante los archivos de propiedades de **Spring Boot**, donde se establecen los parámetros necesarios para su funcionamiento y la conexión con la base de datos.

Por su parte, las aplicaciones de escritorio y móvil/web se configuran para comunicarse con la **API REST**, que actúa como intermediaria entre los clientes y la base de datos.

De nuevo, para más información, ver los apartados [7. Arquitectura y tecnologías](07-arquitectura.md) y [8.5.2. Archivos de configuración de dependencias](08-desarrollo.md/#852-archivos-de-configuración-de-dependencias).

## 8.2. Estructura del proyecto

Para garantizar una correcta separación de responsabilidades y facilitar el mantenimiento, cada uno de los módulos de **Synkra** se organiza de forma independiente siguiendo los patrones arquitectónicos propios de su tecnología.

### 8.2.1. API (Spring Boot / Java)

<details>
  <summary>Clic para ver</summary>

```console
api/
├── ApiApplication.java   # Entrypoint de la API
├── config/
│   ├── DataInitializer.java   # Crea un director
│   └── OpenApiConfig.java   # Token JWT
├── controller/
│   ├── AuthController.java   # Controlador para el inicio de sesión
│   ├── BloqueCalendarioController.java   # Controlador para la gestión del bloqueo de calendario
│   ├── GrupoAlumnadoController.java   # Controlador para la gestión del grupo de alumnado
│   ├── ProfesorController.java   # Controlador para la gestión del profesor
│   └── SesionHorarioController.java   # Controlador de la sesión de horario del profesor
├── domain/
│   ├── BloqueoCalendario.java   # Entidad de bloqueo_calendario
│   ├── GrupoAlumnado.java   # Entidad grupo_alumnado
│   ├── Profesor.java   # Entidad profesores
│   ├── SesionHorario.java   # Entidad horarios
│   └── Solicitud.java   # Entidad solicitudes (por completar)
├── enums/
│   ├── Estado.java   # Estado de la solicitud
│   ├── Rol.java   # Roles de usuarios
│   └── Tipo.java   # Tipo de días bloqueados
├── exception/
├── repository/
│   ├── BloqueoCalendarioRepository.java
│   ├── GrupoAlumnadoRepository.java
│   ├── ProfesorRepository.java
│   └── SesionHorarioRepository.java
├── security/
│   ├── JwtAuthFilter.java   # Marca si el usuario es autenticado o no
│   ├── JwtService.java   # Crea y valida los tokens JWT
│   ├── ProfesorUserDetailsService.java   # Busca y carga un usuario
│   └── SecurityConfig.java   # Configuración central de seguridad
└── service/  # CRUDs
    ├── BloqueoCalendarioService.java
    ├── BloqueoCalendarioServiceImpl.java
    ├── GrupoAlumnadoService.java
    ├── GrupoAlumnadoServiceImpl.java
    ├── ProfesorService.java
    ├── ProfesorServiceImpl.java
    ├── SesionHorarioService.java
    └── SesionHorarioServiceImpl.java
```
</details>

*Nota: Este módulo sigue un diseño en capas tradicional de Spring Boot, separando claramente los controladores REST, la lógica de negocio (servicios), el acceso a datos (repositorios) y las entidades de dominio.*

### 8.2.2. Escritorio (C# / .NET)

<details>
  <summary>Clic para ver</summary>

```console
desktop/
├── Converters/
│   └── Converters.cs  # Conversores y formateos
├── Models/
│   ├── DiaCalendario.cs  # Entidad de bloqueo_calendario
│   └── TipoDia.cs  # Tipo de días bloqueados
├── Services/
│   ├── ApiClient.cs  # DTOs y peticiones a la API
│   ├── ApiExceptions.cs  # Excepciones resultantes de la API
│   ├── AuthService.cs  # Inicio y cierre de sesión
│   └── SesionUsuario.cs  # Sesión del usuario y sus permisos
├── ViewModels/
│   └── MainViewModel.cs  # Lógica de la pantalla principal (calendario de bloqueo)
└── Views/
    ├── EditarProfesorView.xaml   # Diseño de la pantalla de edición del profesor
    ├── EditarProfesorView.xaml.cs   # Lógica de la pantalla de edición del profesor
    ├── LoginView.xaml   # Diseño de la pantalla de login
    ├── LoginView.xaml.cs   # Lógica de la pantalla de login
    ├── ProfesoresView.xaml  # Diseño del listado de profesores
    └── ProfesoresView.xaml.cs  # Lógica del listado de profesores
```
</details>

*Nota: El desarrollo de escritorio se apoya en el patrón <abbr title="Model–View–ViewModel">MVVM</abbr>, desacoplando la interfaz de usuario (Views) de la lógica de presentación (ViewModels) y la gestión de datos.*

### 8.2.3. Móvil y web (Flutter)

<details>
  <summary>Clic para ver</summary>

```console
mobile/
├── main.dart  # Definición de tema e idioma, entrypoint de la app
├── models/
│   ├── bloqueo.dart  # Entidad de bloqueo_calendario
│   ├── profesor.dart  # Entidad profesores
│   └── sesion_horario.dart  # Entidad horarios
├── pages/
│   ├── auth_gate.dart  # Comprueba el token guardado contra la API, direcciona a Home o login
│   ├── calendar_screen.dart  # Pantalla de calendario escolar
│   ├── home_screen.dart  # Pantalla principal de la aplicación (una vez el usuario ha logueado)
│   ├── login_screen.dart  # Pantalla de inicio de sesión
│   ├── school_info_screen.dart  # Pantalla con información del centro escolar
│   ├── solicitud_calendar_screen.dart  # Pantalla de calendario que permite solicitar días moscosos
│   ├── solicitud_screen.dart  # Base para la pantalla de solicitud, está sin empezar
│   └── user_screen.dart  # Pantalla con informacion del usuario: nombre, sesiones, etc
├── services/
│   ├── api_client.dart  # Inicio de sesión y endpoints para peticiones a la API
│   ├── api_config.dart  # Configuración de la API (dirección, puerto)
│   ├── auth_service.dart  # Inicio y cierre de sesión 
│   └── token_storage.dart  # Guarda el token JWT
├── utils/
│   └── utils.dart  # Datos de prueba para el calendario
└── widget/
    ├── horario_semanal.dart  # Sesiones de horario de un profesor (perfil)
    ├── nav_bar.dart  # Barra de navegación inferior
    ├── password_change_box.dart  # Caja para el cambio de contraseña (perfil)
    └── password_widget.dart  # Diseño del input de contraseña
```
</details>

*Nota: La estructura de Flutter agrupa los componentes de forma modular por responsabilidades (pages, services, models y widgets), facilitando la reutilización de código entre la versión móvil y web.*

## 8.3. Implementación de las funcionalidades

El desarrollo de Synkra se ha dividido en tres módulos principales: una API encargada de gestionar la lógica y los datos del sistema, una aplicación de escritorio desarrollada en C# y una aplicación multiplataforma desarrollada con Flutter.

A continuación, se describen las principales funcionalidades implementadas en cada uno de estos módulos.

### 8.3.1. API (Spring Boot / Java)

Hasta la fecha, la API tiene como principales funcionalidades la **autenticación de usuarios** y la **gestión de los bloqueos del calendario**. Además, ofrece funcionalidades complementarias que permiten consultar **información relacionada con los profesores**, como sus sesiones de horario, los grupos de alumnado a su cargo y sus datos personales.

Como futura ampliación del sistema, está prevista la implementación de la **gestión de solicitudes de días de libre disposición**, que permitirá completar el proceso de solicitud y administración de estos días.

**Autenticación de usuarios:**

La API dispone de un sistema de autenticación que permite identificar a los usuarios antes de acceder a los recursos protegidos. Para ello, el usuario proporciona sus credenciales mediante el *endpoint* de inicio de sesión. Una vez validadas, se genera un token <abbr title="JSON Web Token">JWT</abbr> que permite autenticar las siguientes peticiones.

**Gestión de bloqueos de calendario:**

La API permite gestionar los días bloqueados del calendario, almacenando la información correspondiente y proporcionando *endpoints* para consultar los bloqueos existentes. Estos datos son posteriormente utilizados por las aplicaciones cliente para representar la disponibilidad del calendario.

### 8.3.2. Escritorio (C# / .NET)

El programa de escritorio permite **gestionar y consultar la información del calendario** mediante una interfaz gráfica desarrollada con .NET.

Como futura ampliación del sistema, está prevista la incorporación de una funcionalidad que permita importar el calendario mediante archivos <abbr title="Extensible Markup Language">XML</abbr>, facilitando así la carga de información en la aplicación.

**Inicio de sesión:**

El acceso al programa se realiza mediante un formulario de autenticación. Las credenciales introducidas se envían a la API para su validación. Una vez iniciada la sesión, el usuario puede acceder a las funcionalidades correspondientes a su rol.

**Visualización del calendario:**

La pantalla principal muestra el calendario con los días bloqueados obtenidos desde la API. El programa interpreta esta información y la representa visualmente, permitiendo distinguir las fechas bloqueadas del resto de días.

Los usuarios autorizados pueden gestionar estos bloqueos, pudiendo añadir nuevos días, desbloquear fechas existentes o modificar la información asociada a los mismos.

**Visualización de profesores:**

El programa también dispone de un apartado en el que se muestra una tabla con los profesores del centro y su información. Actualmente, esta sección permite consultar los datos de los profesores, pero no modificarlos.

### 8.3.3. Móvil y web (Flutter)

La aplicación móvil permite a los profesores **consultar información relacionada con el calendario escolar**, **gestionar sus solicitudes de días de libre disposición** y **acceder a sus datos personales**.

**Inicio de sesión y autenticación:**

El acceso a la aplicación se realiza mediante un sistema de autenticación que permite identificar al profesor y controlar el acceso a su cuenta y a las funcionalidades disponibles.

**Consulta del calendario escolar:**

La aplicación dispone de un calendario escolar en el que se muestran los días festivos, las vacaciones y otros periodos relevantes del curso. Este calendario tiene una finalidad informativa y permite al profesor consultar la distribución del curso escolar.

**Calendario para la solicitud de días:**

Además, cuenta con otro calendario destinado a la solicitud de días de libre disposición. En él se muestran las fechas en las que el profesor puede realizar solicitudes, mientras que los días en los que no está permitido solicitarlos aparecen bloqueados.  
Sin embargo, el proceso de solicitud todavía no está implementado, ya que está pendiente desarrollar la lógica correspondiente tanto en la aplicación móvil como en la API.

**Perfil de usuario:**

La aplicación incluye un apartado de perfil desde el que el profesor puede consultar sus datos personales y modificar su contraseña. También puede consultar sus sesiones de horario y los grupos de alumnos asociados a cada una de ellas.

**Historial de solicitudes:**

El profesor puede consultar un historial de los días de libre disposición que ha solicitado anteriormente.

**Información del centro:**

Por último, se muestra información relacionada con el centro en el que trabaja el profesor.

## 8.4. Código fuente

Se va a proceder a hablar de las funciones y clases más importantes de cada apartado.

### 8.4.1. API (Spring Boot / Java)

#### Seguridad

La implementación de los mecanismos de seguridad de la API se encuentra principalmente en las clases `DataInitializer.java`, `OpenApiConfig.java` y `AuthController.java`, así como en las distintas clases del paquete `security`.

Estas clases se encargan de implementar los distintos componentes relacionados con la autenticación, la autorización y la gestión de tokens JWT.

- **Clase `DataInitializer.java`:**

Esta clase crea un usuario inicial con el rol `DIRECTOR` si la base de datos todavía no contiene ningún profesor y se han configurado las credenciales necesarias. Esto permite disponer de un primer usuario con permisos de gestión para acceder al sistema.

<details>
  <summary>Clic para ver el código fuente de la clase</summary>

```java
@Component
public class DataInitializer implements CommandLineRunner {

    @Autowired
    private ProfesorRepository profesorRepository;

    @Autowired
    private PasswordEncoder passwordEncoder;

    @Value("${app.admin.email:}")
    private String adminEmail;

    @Value("${app.admin.password:}")
    private String adminPassword;

    @Override
    public void run(String... args) {
        if (profesorRepository.count() > 0 || adminEmail.isBlank() || adminPassword.isBlank()) {
            return;
        }
        Profesor director = new Profesor();
        director.setNombre("Admin");
        director.setApellidos("Director");
        director.setEmail(adminEmail);
        director.setContrasena(passwordEncoder.encode(adminPassword));
        director.setRol(Rol.DIRECTOR);
        profesorRepository.save(director);
        System.out.println("Creado el primer DIRECTOR: " + adminEmail);
    }
}
```
</details>

- **Clase `OpenApiConfig.java`:**

Esta clase define la configuración de la documentación de la API, incluyendo su título, versión y descripción. También establece el esquema de seguridad utilizado para la autenticación mediante tokens JWT, indicando que se trata de un mecanismo HTTP de tipo *Bearer*.

- **Clase `AuthController.java`:**

Esta clase implementa los endpoints relacionados con la autenticación de los usuarios.

<details>
  <summary>Clic para ver el código fuente del método login()</summary>

```java
    @PostMapping("/login")
    public LoginResponse login(@RequestBody LoginRequest request) {
        if (request.email() == null || request.contrasena() == null) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Email y contraseña son obligatorios");
        }

        try {
            // Spring busca el profesor por email y compara la contraseña con el hash BCrypt
            authenticationManager.authenticate(
                    new UsernamePasswordAuthenticationToken(request.email(), request.contrasena()));
        } catch (AuthenticationException e) {
            // Mismo mensaje si falla el email o la contraseña, para no revelar qué emails existen
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Credenciales incorrectas");
        }

        Profesor profesor = profesorService.findByEmail(request.email()).orElseThrow();
        return new LoginResponse(
                jwtService.generateToken(profesor),
                profesor.getId(),
                profesor.getNombre(),
                profesor.getRol());
    }
```
</details>

El endpoint `/login` permite iniciar sesión mediante el correo electrónico y la contraseña. Primero comprueba que ambos campos se hayan proporcionado; en caso contrario, devuelve un error `400 (BAD_REQUEST)`. A continuación, utiliza el método `authenticate()` de `AuthenticationManager` para verificar las credenciales. Si la autenticación falla, devuelve un error `401 (UNAUTHORIZED)`. Si es correcta, genera un token JWT y devuelve una respuesta de tipo `LoginResponse` que contiene dicho token, el identificador, el nombre y el rol del profesor.

<details>
  <summary>Clic para ver el código fuente del método me()</summary>

```java
@GetMapping("/me")
    public Profesor me(Authentication authentication) {
        return profesorService.findByEmail(authentication.getName()).orElseThrow();
    }
```
</details>

Por otro lado, el endpoint `/me` permite obtener los datos del profesor autenticado a partir de su correo electrónico, extraído del objeto `Authentication`. Este endpoint requiere un token válido y permite consultar el perfil independientemente del rol del usuario.

- **Clase `JwtService.java`:**

Esta clase se encarga de generar y validar los tokens JWT utilizados para la autenticación (ver extracto de código a continuación). Al generar un token, incluye el correo electrónico del profesor, su rol y las fechas de emisión y caducidad. Además, el token se firma mediante una clave secreta para evitar que pueda ser modificado sin que se detecte.

También proporciona métodos para comprobar la validez del token y extraer de él el correo electrónico del usuario (ver extracto de código a continuación).

<details>
  <summary>Clic para ver el código fuente del método generateToken()</summary>

```java
    public String generateToken(Profesor profesor) {
        Date ahora = new Date();
        return Jwts.builder()
                .subject(profesor.getEmail())
                .claim("rol", profesor.getRol().name())
                .issuedAt(ahora)
                .expiration(new Date(ahora.getTime() + expirationMs))
                .signWith(key)
                .compact();
    }
```
</details>

<details>
  <summary>Clic para ver el código fuente de los métodos isValid() y parse()</summary>

```java
    public boolean isValid(String token) {
            try {
                parse(token);
                return true;
            } catch (JwtException | IllegalArgumentException e) {
                return false;
            }
        }

    private Claims parse(String token) {
        return Jwts.parser().verifyWith(key).build().parseSignedClaims(token).getPayload();
    }
```
</details>

- **Clase `JwtAuthFilter.java`:**

Esta clase se encarga de comprobar si las peticiones recibidas incluyen un token JWT válido en la cabecera `Authorization`. Si el token es válido, extrae el correo electrónico del usuario y lo busca en la base de datos para cargar sus datos y permisos. A continuación, establece su autenticación en el contexto de seguridad de Spring, permitiendo que el sistema identifique al usuario durante el procesamiento de la petición.

Si el token no es válido o el usuario ya no existe, la petición continúa sin autenticar, por lo que se aplicarán las restricciones de acceso correspondientes.

<details>
  <summary>Clic para ver el código fuente del método doFilterInternal()</summary>

```java
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {

        String header = request.getHeader("Authorization");

        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);

            if (jwtService.isValid(token)) {
                try {
                    UserDetails user = userDetailsService.loadUserByUsername(jwtService.extractEmail(token));
                    var auth = new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
                    SecurityContextHolder.getContext().setAuthentication(auth);
                } catch (UsernameNotFoundException ignored) { }
            }
        }

        chain.doFilter(request, response);
    }
```
</details>

- **Clase `SecurityConfig.java`:**

Esta clase centraliza la configuración de seguridad de la API. En ella se establecen las reglas de acceso a los distintos endpoints, indicando cuáles son públicos, cuáles requieren autenticación y qué roles tienen permisos para acceder a cada recurso.

También configura el funcionamiento de la autenticación mediante tokens JWT, estableciendo un sistema sin sesiones en el servidor e incorporando el filtro `JwtAuthFilter` al proceso de seguridad.

<details>
  <summary>Clic para ver el código fuente del método filterChain()</summary>

```java
@Bean
    public SecurityFilterChain filterChain(HttpSecurity http, JwtAuthFilter jwtFilter) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/login").permitAll()

                .requestMatchers("/swagger-ui.html", "/swagger-ui/**", "/v3/api-docs/**").permitAll()

                .requestMatchers(HttpMethod.GET, "/bloqueados/**").authenticated()
                .requestMatchers("/bloqueados/**").hasAnyRole("GESTOR", "DIRECTOR")

                .requestMatchers(HttpMethod.GET, "/sesiones/**").authenticated()
                .requestMatchers("/sesiones/**").hasAnyRole("GESTOR", "DIRECTOR")

                .requestMatchers(HttpMethod.GET, "/grupos/**").authenticated()
                .requestMatchers("/grupos/**").hasAnyRole("GESTOR", "DIRECTOR")

                .requestMatchers("/profesores/**").hasAnyRole( "DIRECTOR")

                .anyRequest().authenticated())
            .exceptionHandling(e -> e.authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)))
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
```
</details>

Por último, define el mecanismo de hash de las contraseñas mediante `BCryptPasswordEncoder`, que utiliza un *salt* para protegerlas antes de almacenarlas en la base de datos.

<details>
  <summary>Clic para ver el código fuente del método passwordEncoder()</summary>

```java
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
```
</details>

#### Dominio (`domain`)

Las clases del paquete `domain` representan las entidades del modelo de datos de la aplicación, definiendo sus atributos, claves primarias, relaciones y demás características. Estas clases se corresponden con las tablas de la base de datos y su estructura se detalla en el apartado [6.3. Diccionario de datos](06-modelo_datos.md/#63-diccionario-de-datos).

Para su implementación se utilizan **JPA** y **Hibernate** para el mapeo objeto-relacional, **Lombok** para reducir código repetitivo (*boilerplate* en inglés) y **Jakarta Validation** para definir restricciones de validación sobre los atributos.

También se incluye un paquete auxiliar `enums` que contienen las enumeraciones utilizar para representar valores como roles o tipos de bloqueo.

#### Repositorios (`repository`) y servicios (`service`)

Los paquetes `repository` y `service` contienen las clases encargadas del acceso a los datos y de la lógica de negocio, respectivamente. En conjunto, permiten realizar las operaciones <abbr title="Create-Read-Update-Delete">CRUD</abbr> necesarias sobre las distintas entidades de la aplicación.

Aunque existen varios repositorios y servicios para gestionar las diferentes funcionalidades del sistema, en este apartado se destacará el servicio `BloqueoCalendarioService`, por ser uno de los más relevantes. En concreto, se explicará el método encargado de registrar y eliminar bloqueos de días en el calendario.

- **Clase `BloqueoCalendarioServiceImpl.java`:**

El método `bloquearCalendario` permite bloquear uno o varios días del calendario dentro de un intervalo de fechas. Para ello, primero valida los parámetros recibidos y comprueba que el intervalo no supere el máximo de días permitido.

A continuación, consulta los días que ya están bloqueados en ese intervalo y genera nuevos registros únicamente para las fechas que todavía no tienen un bloqueo asociado. De esta forma, se evita duplicar bloqueos y se conservan los datos originales de los días que ya estaban bloqueados.

Por último, guarda los nuevos registros en la base de datos mediante el método `saveAll()` del repositorio.

Por su parte, el método `desbloquearDias()` permite eliminar los bloqueos existentes dentro de un intervalo de fechas. Antes de realizar la operación, comprueba que la fecha final no sea anterior a la inicial y, si el intervalo es válido, elimina los registros correspondientes mediante el repositorio.

<details>
  <summary>Clic para ver el código fuente de los métodos bloquearCalendario() y desbloquearDias()</summary>

```java
    @Override
    @Transactional
    public List<BloqueoCalendario> bloquearCalendario(LocalDate inicio, LocalDate fin, Tipo tipo, String comentario) {
        if (inicio == null) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "'fechaInicio' es obligatoria");
        }
        if (fin == null) {
            fin = inicio; // un solo día
        }
        if (fin.isBefore(inicio)) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "'fechaFin' no puede ser anterior a 'fechaInicio'");
        }
        if (tipo == null) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "'tipo' es obligatorio");
        }
        if (inicio.datesUntil(fin.plusDays(1)).count() > MAX_DIAS) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "El rango no puede superar " + MAX_DIAS + " días");
        }

        // Días ya bloqueados dentro del rango: se respetan tal cual (con su tipo y comentario originales)
        Set<LocalDate> yaBloqueados = bloqueoCalendarioRepository
                .findByFechaBetweenOrderByFechaAsc(inicio, fin)
                .stream()
                .map(BloqueoCalendario::getFecha)
                .collect(Collectors.toSet());

        // Una fila por día, saltándose los que ya existen
        List<BloqueoCalendario> nuevos = new ArrayList<>();
        for (LocalDate dia = inicio; !dia.isAfter(fin); dia = dia.plusDays(1)) {
            if (!yaBloqueados.contains(dia)) {
                nuevos.add(new BloqueoCalendario(null, dia, tipo, comentario));
            }
        }

        return bloqueoCalendarioRepository.saveAll(nuevos);
    }

    @Override
    @Transactional
    public void desbloquearDias(LocalDate desde, LocalDate hasta) {
        if (hasta.isBefore(desde)) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "'hasta' no puede ser anterior a 'desde'");
        }
        bloqueoCalendarioRepository.deleteByFechaBetween(desde, hasta);
    }
```
</details>

#### Controladores (`controller`)

El paquete `controller` contiene los controladores REST de la API. Estos se encargan de definir los distintos endpoints y gestionar las peticiones HTTP recibidas desde las aplicaciones cliente, delegando la lógica de negocio en los servicios correspondientes y devolviendo las respuestas adecuadas.

### 8.4.2. Escritorio (C# / .NET)

#### Modelos (`Models`)

El paquete `Models` contiene las clases `DiaCalendario` y `TipoDia`, que representan los datos relacionados con los días del calendario. Su estructura es equivalente a la de las clases correspondientes de la API, por lo que no presentan diferencias relevantes.

#### Servicios (`Services`)

El paquete `Services` contiene las clases encargadas de gestionar la comunicación con la API REST, la autenticación y el estado de la sesión del usuario.

- **Clase `ApiClient.cs`:**

Esta clase centraliza las peticiones HTTP a la API REST. Permite realizar operaciones de autenticación, consultar y modificar los datos de los profesores y gestionar los bloqueos del calendario. También se encarga de incluir el token JWT en las peticiones que requieren autenticación y de gestionar las respuestas y posibles errores del servidor.

Además, contiene los <abbr title="Data Transfer Objects">DTO</abbr> utilizados para representar los datos intercambiados con la API.

<details>
  <summary>Clic para ver el código fuente de los métodos EnviarAsync() y ComprobarRespuesta()</summary>

```csharp
    private async Task<HttpResponseMessage> EnviarAsync(
        HttpMethod metodo, string ruta, object? cuerpo = null, string? token = null)
    {
        using var peticion = new HttpRequestMessage(metodo, ruta);

        if (token != null)
            peticion.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
        if (cuerpo != null)
            peticion.Content = JsonContent.Create(cuerpo, options: JsonOpts);

        try
        {
            return await _http.SendAsync(peticion);
        }
        catch (TaskCanceledException ex)
        {
            throw new ApiException("El servidor no responde (tiempo de espera agotado).", null, ex);
        }
        catch (HttpRequestException ex)
        {
            throw new ApiException("No se pudo conectar con el servidor. Comprueba que la API está en marcha.", null, ex);
        }
    }

    private static void ComprobarRespuesta(HttpResponseMessage resp)
    {
        if (resp.IsSuccessStatusCode) return;

        ApiException error = resp.StatusCode switch
        {
            HttpStatusCode.Unauthorized => new SesionExpiradaException(),
            HttpStatusCode.Forbidden => new SinPermisosException(),
            HttpStatusCode.BadRequest => new ApiException(
                "La API rechazó los datos enviados. Revisa las fechas (el rango máximo es de 366 días).", resp.StatusCode),
            _ => new ApiException($"Error del servidor ({(int)resp.StatusCode}).", resp.StatusCode)
        };
        throw error;
    }
```
</details>

- **Clase `ApiExceptions.cs`:**

Contiene las excepciones personalizadas utilizadas para representar los errores de comunicación con la API, así como los problemas relacionados con la caducidad de la sesión o la falta de permisos.

- **Clase `AuthService.cs`:**

Esta clase centraliza la lógica de autenticación. Permite iniciar sesión, comprobando que el usuario tenga un rol autorizado para utilizar la aplicación, y verificar la validez de la sesión antes de realizar las operaciones.

<details>
  <summary>Clic para ver el código fuente de los métodos LoginAsync() y VerificarSesionAsync()</summary>

```csharp
    public async Task LoginAsync(string email, string contrasena)
    {
        var respuesta = await _api.LoginAsync(email, contrasena);

        if (string.IsNullOrWhiteSpace(respuesta.Token))
            throw new ApiException("La API no devolvió un token válido.");

        if (!Roles.PuedeGestionarCalendario(respuesta.Rol))
            throw new SinPermisosException(
                "Tu usuario no tiene permisos para usar esta aplicación. Solo pueden acceder gestores y directores.");

        SesionUsuario.Actual.Iniciar(respuesta, email);
    }

    public async Task<ResultadoVerificacion> VerificarSesionAsync()
    {
        var sesion = SesionUsuario.Actual;

        if (!sesion.HayToken)
            return new(false, true, "Inicia sesión para continuar.");

        if (sesion.TokenCaducado)
        {
            sesion.Cerrar();
            return new(false, true, "Tu sesión ha caducado. Vuelve a iniciar sesión.");
        }

        try
        {
            var perfil = await _api.PerfilAsync(sesion.Token!);

            if (!Roles.PuedeGestionarCalendario(perfil.Rol))
            {
                sesion.Cerrar();
                return new(false, true, "Tu usuario ya no tiene permisos de gestor o director.");
            }

            sesion.ActualizarRol(perfil.Rol);
            return ResultadoVerificacion.Ok;
        }
        catch (SesionExpiradaException)
        {
            sesion.Cerrar();
            return new(false, true, "Tu sesión ya no es válida. Vuelve a iniciar sesión.");
        }
        catch (ApiException ex)
        {
            return new(false, false, ex.Message);
        }
    }
```
</details>

- **Clase `SesionUsuario.cs`:**

Esta clase mantiene en memoria los datos del usuario autenticado, como su token JWT, identificador, nombre, correo electrónico y rol. También permite iniciar y cerrar la sesión, actualizar el rol y comprobar la fecha de caducidad del token.

<details>
  <summary>Clic para ver el código fuente de los métodos Iniciar() y Cerrar()</summary>

```csharp
    public void Iniciar(LoginRespuesta respuesta, string email)
    {
        Token = respuesta.Token;
        Id = respuesta.Id;
        Nombre = respuesta.Nombre;
        Rol = respuesta.Rol;
        Email = email;
        CaducaEn = LeerCaducidad(respuesta.Token);
    }

    public void Cerrar()
    {
        Token = null;
        Id = 0;
        Nombre = Email = Rol = string.Empty;
        CaducaEn = null;
    }
```
</details>

#### ViewModels (`ViewModels`)

Esta clase actúa como intermediaria entre la interfaz de usuario y los servicios de la aplicación. Gestiona el estado del calendario, las fechas seleccionadas y los bloqueos, además de proporcionar las operaciones necesarias para comunicarse con la API.

<details>
  <summary>Clic para ver el código fuente de los métodos BloquearRangoAsync() y DesbloquearRangoAsync()</summary>

```csharp
    public Task<bool> BloquearRangoAsync(DateTime inicio, DateTime fin, TipoDia? tipo, string descripcion) =>
        EjecutarAsync(async () =>
        {
            if (tipo is null)
            {
                MostrarError("Selecciona el tipo de día.");
                return false;
            }

            var creados = await _api.BloquearAsync(Token, inicio, fin, tipo.Value, descripcion);
            await RecargarBloqueosAsync();

            int nuevos = creados.Count(b => TryFecha(b.Fecha, out var f) && !EsFinDeSemana(f));
            if (nuevos > 0)
                MostrarOk($"{nuevos} días bloqueados");
            else
                MostrarOk("Esos días ya estaban bloqueados (o el rango solo contiene fines de semana)");
            return true;
        });

    public Task<bool> DesbloquearRangoAsync(DateTime inicio, DateTime fin) =>
        EjecutarAsync(async () =>
        {
            int antes = _dias.Values.Count(d =>
                d.Bloqueado && d.Fecha >= inicio.Date && d.Fecha <= fin.Date && !EsFinDeSemana(d.Fecha));

            await _api.DesbloquearAsync(Token, inicio, fin);
            await RecargarBloqueosAsync();

            MostrarOk(antes == 0 ? "No había días bloqueados en el rango" : $"{antes} días desbloqueados");
            return true;
        });
```
</details>

También se encarga de gestionar el listado de profesores y su actualización, controlar la validez de la sesión y mostrar los mensajes de estado y error correspondientes.

<details>
  <summary>Clic para ver el código fuente del método ActualizarProfesorAsync()</summary>

```csharp
    public Task<bool> ActualizarProfesorAsync(ProfesorDto datos, string? nuevaContrasena) =>
    EjecutarAsync(async () =>
    {
        // La API solo permite modificar profesores al rol DIRECTOR: se evita la llamada si no lo es
        if (!Roles.EsDirector(SesionUsuario.Actual.Rol))
        {
            MostrarError("Solo los directores pueden modificar profesores.");
            return false;
        }

        if (string.IsNullOrWhiteSpace(datos.Nombre) || string.IsNullOrWhiteSpace(datos.Apellidos) ||
            string.IsNullOrWhiteSpace(datos.Dni) || string.IsNullOrWhiteSpace(datos.Email))
        {
            MostrarError("Nombre, apellidos, DNI y email son obligatorios.");
            return false;
        }

        if (!datos.Email.Contains('@'))
        {
            MostrarError("El email no es válido.");
            return false;
        }

        var actualizado = await _api.ActualizarProfesorAsync(Token, datos, nuevaContrasena);

        // Se sustituye el profesor en el listado sin volver a descargarlo todo
        RellenarProfesores(Profesores.Select(p => p.Id == actualizado.Id ? actualizado : p).ToList());

        // Si el director se ha editado a sí mismo, la sesión debe reflejar su rol actual
        if (actualizado.Id == SesionUsuario.Actual.Id && !string.IsNullOrEmpty(actualizado.Rol))
            SesionUsuario.Actual.ActualizarRol(actualizado.Rol);

        MostrarOk($"Profesor {actualizado.Nombre} {actualizado.Apellidos} actualizado");
        return true;
    });
```
</details>

Para mantener sincronizada la información con la interfaz, implementa `INotifyPropertyChanged`, notificando los cambios que se producen en sus propiedades.

<details>
  <summary>Clic para ver el código fuente de los métodos EjecutarAsync() y ComprobarSesionAsync()</summary>

```csharp
    private async Task<bool> EjecutarAsync(Func<Task<bool>> accion, bool verificarSesion = true)
    {
        if (_ocupado) return false;
        MostrarOk(string.Empty); // un mensaje de una acción o página anterior no debe quedarse en pantalla
        SetOcupado(true);
        try
        {
            if (verificarSesion && !await ComprobarSesionAsync())
                return false;

            return await accion();
        }
        catch (Exception ex)
        {
            ManejarError(ex);
            return false;
        }
        finally
        {
            SetOcupado(false);
        }
    }

    private async Task<bool> ComprobarSesionAsync()
    {
        var resultado = await AuthService.Instancia.VerificarSesionAsync();
        if (resultado.EsValida) return true;

        if (resultado.RequiereLogin)
            SesionInvalida?.Invoke(this, resultado.Mensaje);
        else
            MostrarError(resultado.Mensaje);
        return false;
    }
```
</details>

#### Vistas (`Views`)

Las vistas contienen los elementos gráficos y los controles con los que interactúa el usuario. Cada una implementa las acciones necesarias para gestionar su correspondiente pantalla.

- **Clase `LoginView.xaml.cs`:**

Esta clase gestiona la pantalla de inicio de sesión. Comprueba que se hayan introducido el correo electrónico y la contraseña y realiza la petición de autenticación mediante `AuthService`. También se encarga de mostrar los posibles errores y notificar cuándo el inicio de sesión se ha completado correctamente.

<details>
  <summary>Clic para ver el código fuente del método IntentarLoginAsync()</summary>

```csharp
    private async Task IntentarLoginAsync()
    {
        var email = TxtEmail.Text.Trim();
        var contrasena = TxtPassword.Password;

        if (email.Length == 0 || contrasena.Length == 0)
        {
            MostrarError("Introduce el email y la contraseña.");
            return;
        }

        Ocupado(true);
        try
        {
            await AuthService.Instancia.LoginAsync(email, contrasena);

            TxtPassword.Clear();
            TxtError.Visibility = Visibility.Collapsed;
            LoginCorrecto?.Invoke(this, EventArgs.Empty);
        }
        catch (ApiException ex)
        {
            TxtPassword.Clear();
            MostrarError(ex.Message);
        }
        catch (Exception ex)
        {
            TxtPassword.Clear();
            MostrarError("Error inesperado al iniciar sesión: " + ex.Message);
        }
        finally
        {
            Ocupado(false);
            if (IsVisible) TxtPassword.Focus(); // tras un error, listo para reintentar
        }
    }
```
</details>

- **Clase `ProfesoresView.xaml.cs`:**

Esta clase gestiona la visualización del listado de profesores. Permite actualizar los datos mostrados y seleccionar un profesor para solicitar su modificación, ya sea mediante el botón correspondiente o haciendo doble clic sobre su fila.

- **Clase `EditarProfesorView.xaml.cs`:**

Esta clase gestiona el formulario de edición de profesores. Carga los datos del profesor seleccionado, permite modificar sus campos y recoge los cambios introducidos para enviarlos al `MainViewModel`, que se encarga de realizar la actualización mediante la API. También permite cancelar la operación sin guardar los cambios.

<details>
  <summary>Clic para ver el código fuente del método BtnGuardar_Click()</summary>

```csharp
    private async void BtnGuardar_Click(object sender, RoutedEventArgs e)
    {
        if (_profesor is null || DataContext is not MainViewModel vm) return;

        int? codigoPostal = null;
        var textoCp = TxtCodigoPostal.Text.Trim();
        if (textoCp.Length > 0)
        {
            if (!int.TryParse(textoCp, out var cp) || cp < 0)
            {
                vm.NotificarError("El código postal debe ser un número.");
                return;
            }
            codigoPostal = cp;
        }

        var datos = _profesor.Copiar();
        datos.Nombre = TxtNombre.Text.Trim();
        datos.Apellidos = TxtApellidos.Text.Trim();
        datos.Dni = TxtDni.Text.Trim();
        datos.Email = TxtEmail.Text.Trim();
        datos.Telefono = NullSiVacio(TxtTelefono.Text);
        datos.Direccion = NullSiVacio(TxtDireccion.Text);
        datos.Localidad = NullSiVacio(TxtLocalidad.Text);
        datos.CodigoPostal = codigoPostal;
        datos.Cuerpo = NullSiVacio(TxtCuerpo.Text);
        datos.Departamento = NullSiVacio(TxtDepartamento.Text);
        datos.Especialidad = NullSiVacio(TxtEspecialidad.Text);
        datos.Rol = CmbRol.SelectedItem as string ?? _profesor.Rol;

        if (await vm.ActualizarProfesorAsync(datos, TxtPassword.Password))
        {
            Limpiar();
            Guardado?.Invoke(this, EventArgs.Empty);
        }
    }
```
</details>

#### Conversores (`Converters`)

El paquete `Converters` contiene los conversores utilizados por la interfaz de usuario para adaptar valores y propiedades a los elementos visuales. Entre ellos se encuentran `DiaBloqueadoOpacidadConverter`, que modifica la opacidad de los días no lectivos o bloqueados; `MinusculasConverter`, que transforma valores a minúsculas; `DiaLectivoHabilitadoConverter`, que impide seleccionar los fines de semana; y `NoNuloConverter`, que comprueba si un valor no es nulo.

### 8.4.3. Móvil y web (Flutter)

#### Modelos (`models`)

El paquete `models` contiene las clases `Bloqueo`, `Profesor` y `SesionHorario`, que representan los datos utilizados por la aplicación móvil/web para gestionar los bloqueos del calendario, la información de los profesores y las sesiones del horario.

#### Pantallas (`pages`)

- **Calendario escolar (`CalendarScreen`):**

Esta pantalla muestra el calendario escolar, incluyendo los días festivos, periodos vacacionales, evaluaciones y otros días no lectivos. Obtiene esta información de la API y permite consultar los eventos asociados a cada día, así como visualizar el calendario en diferentes formatos (mes, dos semanas o semana).

- **Calendario de solicitudes (`SolicitudCalendarScreen`):**

Esta pantalla permite consultar el calendario de días disponibles para solicitar días moscosos. Obtiene de la API los días que ya están bloqueados y los muestra en el calendario para que el usuario pueda identificarlos y evitar seleccionarlos al realizar una solicitud. También permite seleccionar días y acceder al formulario de solicitud, cuya funcionalidad está todavía en desarrollo.

<details>
  <summary>Clic para ver el código fuente del método _check()</summary>

```dart
  Future<void> _loadEvents() async {
    setState(() {
      _loading = true;
      _error = null;
    });
    try {
      final bloqueos = await ApiClient.instance.bloqueos();
      if (!mounted) return;
      setState(() {
        _events = eventosDesdeBloqueos(bloqueos);
        _loading = false;
      });
      // Refresca la lista del día seleccionado con los datos nuevos
      if (_selectedDay != null) {
        _selectedEvents.value = _getEventsForDay(_selectedDay!);
      }
    } on UnauthorizedException {
      // Token caducado: de vuelta al login
      if (!mounted) return;
      Navigator.of(context).pushNamedAndRemoveUntil(
        'login_screen',
        (route) => false,
      );
    } on ApiException catch (e) {
      if (!mounted) return;
      setState(() {
        _error = e.message;
        _loading = false;
      });
    }
  }
```
</details>

<details>
  <summary>Clic para ver el código fuente de enabledDayPredicate dentro de TableCalendar<Event></summary>

```dart
    enabledDayPredicate: (day) {
      // Comprobar si es fin de semana
      final isWeekend = day.weekday == DateTime.saturday || day.weekday == DateTime.sunday;
      if (isWeekend) return false;

      // Dias bloqueados de la API
      final hasEvents = _getEventsForDay(day).isNotEmpty;

      return !hasEvents;
    },
```
</details>

Este bloque de código permite bloquear tanto los fines de semana como los días con eventos (bloqueados) proporcionados por la API.

- **Inicio (`HomeScreen`):**

Esta pantalla actúa como página principal de la aplicación y ofrece acceso a sus funcionalidades principales: solicitar días moscosos, consultar el historial de solicitudes, acceder a los datos del centro y visualizar el calendario escolar. También permite acceder al perfil del usuario.

- **Inicio de sesión (`LoginScreen`):**

Esta pantalla permite al usuario autenticarse mediante su correo electrónico y contraseña. Comprueba que ambos campos estén informados, envía las credenciales al servicio de autenticación y, si el acceso es correcto, redirige al usuario a la pantalla principal. En caso de error, muestra el mensaje correspondiente.

<details>
  <summary>Clic para ver el código fuente del método _login()</summary>

```dart
  Future<void> _login() async {
    if (_loading) return;
    final email = _emailController.text.trim();
    final password = _passwordController.text;

    if (email.isEmpty || password.isEmpty) {
      setState(() => _error = 'Escribe el email y la contraseña');
      return;
    }

    setState(() {
      _loading = true;
      _error = null;
    });

    try {
      await AuthService.instance.login(email, password);
      if (!mounted) return;
      Navigator.of(context).pushReplacementNamed('home_screen');
    } on ApiException catch (e) {
      if (!mounted) return;
      setState(() {
        _error = e.message;
        _loading = false;
      });
    }
  }
```
</details>

- **Control de acceso (`AuthGate`):**

Esta clase comprueba al iniciar la aplicación si existe una sesión guardada y si el token de autenticación sigue siendo válido. En función del resultado, redirige al usuario a la pantalla principal o al inicio de sesión. Si no se puede contactar con el servidor, muestra un aviso y permite reintentar la comprobación.

<details>
  <summary>Clic para ver el código fuente del método _check()</summary>

```dart
  Future<void> _check() async {
    setState(() => _error = null);
    try {
      final valid = await AuthService.instance.restoreSession();
      if (!mounted) return;
      Navigator.of(context).pushReplacementNamed(
        valid ? 'home_screen' : 'login_screen',
      );
    } catch (e) {
      // Sin conexión o servidor caído: no sabemos si el token vale, no se borra
      if (!mounted) return;
      setState(() => _error = e.toString());
    }
  }
```
</details>

- **Perfil de usuario (`UserScreen`):**

Esta pantalla muestra los datos personales y profesionales del profesor autenticado, junto con su horario semanal obtenido de la API. También permite cambiar la contraseña, modificar el tema visual de la aplicación y cerrar la sesión.

<details>
  <summary>Clic para ver el código fuente del método _load()</summary>

```dart
  Future<void> _load() async {
    setState(() {
      _loading = true;
      _error = null;
    });
    try {
      final profesor = await ApiClient.instance.me();
      AuthService.instance.profesor = profesor;

      // El horario es secundario: si falla, el perfil se muestra igualmente
      var sesiones = _sesiones;
      final dni = profesor.dni;
      if (dni != null && dni.isNotEmpty) {
        try {
          sesiones = await ApiClient.instance.sesionesProfesor(dni);
        } on UnauthorizedException {
          rethrow; // lo recoge el catch de abajo y manda al login
        } on ApiException catch (e) {
          debugPrint('Horario: ${e.message} (${e.statusCode})');
        }
      }

      if (!mounted) return;
      setState(() {
        _profesor = profesor;
        _sesiones = sesiones;
        _loading = false;
      });
    } on UnauthorizedException {
      _goToLogin();
    } on ApiException catch (e) {
      if (!mounted) return;
      setState(() {
        _error = e.message;
        _loading = false;
      });
    }
  }
```
</details>

#### Servicios (`services`)

- **Clase `ApiClient`:**

Esta clase centraliza la comunicación entre la aplicación Flutter y la API REST. Se encarga de realizar las peticiones HTTP, incorporar el token JWT en aquellas que requieren autenticación y procesar las respuestas recibidas para convertir los datos en objetos de los modelos correspondientes. También gestiona los errores que pueden producirse durante la comunicación con el servidor.

<details>
  <summary>Clic para ver el código fuente de los métodos _send() y _getAuth()</summary>

```dart
  Future<http.Response> _send(Future<http.Response> Function() request) async {
    try {
      return await request().timeout(ApiConfig.timeout);
    } on TimeoutException {
      throw const ApiException('El servidor no responde. Inténtalo de nuevo.');
    } on SocketException {
      throw const ApiException('No se pudo conectar con el servidor.');
    } on http.ClientException {
      throw const ApiException('No se pudo conectar con el servidor.');
    }
  }

  /// Petición autenticada (cabecera Authorization: Bearer <token>).
  Future<dynamic> _getAuth(String path, [Map<String, String>? query]) async {
    final token = await TokenStorage.read();
    if (token == null) throw const UnauthorizedException();

    final response = await _send(() => http.get(
          _uri(path, query),
          headers: {'Authorization': 'Bearer $token'},
        ));

    if (response.statusCode == 401) {
      await TokenStorage.clear();
      throw const UnauthorizedException();
    }
    if (response.statusCode != 200) {
      throw ApiException('Error del servidor (${response.statusCode})',
          statusCode: response.statusCode);
    }
    return jsonDecode(utf8.decode(response.bodyBytes));
  }
```
</details>

<details>
  <summary>Clic para ver el código fuente del método bloqueos()</summary>

```dart
  Future<List<Bloqueo>> bloqueos() async {
    final json = await _getAuth('/bloqueados') as List<dynamic>;
    return json
        .map((e) => Bloqueo.fromJson(e as Map<String, dynamic>))
        .toList();
  }
```
</details>

<details>
  <summary>Clic para ver el código fuente del método cambiarContrasena()</summary>

```dart
Future<void> cambiarContrasena(String actual, String nueva) async {
    final token = await TokenStorage.read();
    if (token == null) throw const UnauthorizedException();

    final response = await _send(() => http.put(
          _uri('/auth/contrasena'),
          headers: {
            'Content-Type': 'application/json',
            'Authorization': 'Bearer $token',
          },
          body: jsonEncode({
            'contrasenaActual': actual,
            'contrasenaNueva': nueva,
          }),
        ));

    if (response.statusCode == 401) {
      // OJO: si la API lanza un 400 (contraseña actual incorrecta, nueva no
      // válida...), Spring lo reenvía a /error y, como /error no está permitida
      // en SecurityConfig, acaba llegando como 401. Para no echar al usuario
      // por error, se comprueba si el token sigue valiendo con /auth/me.
      try {
        await me();
      } on UnauthorizedException {
        rethrow; // el token sí ha caducado (me() ya lo ha borrado)
      }
      throw const ApiException(
          'No se pudo cambiar: revisa la contraseña actual '
          '(la nueva debe tener 8 caracteres o más y ser distinta)',
          statusCode: 400);
    }
    if (response.statusCode == 400) {
      // La API manda {"message": "..."} (server.error.include-message=always)
      String mensaje = 'No se pudo cambiar la contraseña';
      try {
        final json = jsonDecode(utf8.decode(response.bodyBytes));
        final m = json is Map ? json['message'] : null;
        if (m is String && m.isNotEmpty) mensaje = m;
      } catch (_) {}
      throw ApiException(mensaje, statusCode: 400);
    }
    if (response.statusCode != 204 && response.statusCode != 200) {
      throw ApiException('Error del servidor (${response.statusCode})',
          statusCode: response.statusCode);
    }
  }
```
</details>

- **Clase `AuthService`:**

Esta clase gestiona la sesión del usuario durante el uso de la aplicación. Coordina las operaciones de autenticación con ApiClient y mantiene los datos del profesor autenticado. También permite recuperar una sesión existente al abrir la aplicación y cerrarla cuando el usuario lo solicita.

<details>
  <summary>Clic para ver el código fuente de la clase AuthService</summary>

```dart
class AuthService {
  AuthService._();
  static final AuthService instance = AuthService._();

  Profesor? profesor;

  Future<void> login(String email, String contrasena) async {
    await ApiClient.instance.login(email, contrasena);
    profesor = await ApiClient.instance.me();
  }

  /// Al abrir la app: si hay token guardado, el servidor decide si vale.
  /// Devuelve true si hay sesión válida.
  /// Lanza ApiException si no se pudo comprobar (sin conexión, servidor caído).
  Future<bool> restoreSession() async {
    final token = await TokenStorage.read();
    if (token == null) return false;
    try {
      profesor = await ApiClient.instance.me();
      return true;
    } on UnauthorizedException {
      profesor = null; // token caducado: ApiClient ya lo ha borrado
      return false;
    }
  }

  Future<void> logout() async {
    profesor = null;
    await TokenStorage.clear();
  }
}
```
</details>

- **Clase `TokenStorage`:**

Esta clase se encarga de almacenar de forma persistente el token JWT en el dispositivo mediante `SharedPreferences`. Proporciona métodos para guardar, recuperar y eliminar el token, permitiendo mantener la sesión del usuario entre distintos usos de la aplicación.

- **Clase `ApiConfig`:**

Esta clase centraliza los parámetros de conexión con la API. Define la URL base del servidor en función de la plataforma desde la que se ejecuta la aplicación, permite establecer una dirección alternativa mediante la variable de entorno `API_URL` y establece el tiempo máximo de espera de las peticiones.

#### Útiles (`utils`)

- **Clase `utils`:**

Este archivo contiene funciones auxiliares utilizadas por los calendarios para organizar y representar los eventos obtenidos de la API. También define las constantes `kToday`, `kFirstDay` y `kLastDay`, que establecen la fecha actual y los límites del intervalo temporal que pueden mostrar los calendarios.

*Nota: Por el momento, no se ha implementado la gestión de solicitudes guardadas, por lo que la funcionalidad relacionada con su consulta y representación queda pendiente de desarrollo.*

#### Componentes (`widget`)

- **Clase `HorarioSemanal`:**

Este componente se encarga de mostrar el horario semanal de un profesor a partir de las sesiones recibidas. Agrupa las sesiones por día de la semana y las ordena según su hora de inicio. Para representarlas utiliza componentes `Chip` de Flutter y, si el profesor no tiene sesiones asignadas, muestra un mensaje indicándolo.

<details>
  <summary>Clic para ver el código fuente del método build()</summary>

```dart
  @override
  Widget build(BuildContext context) {
    final textTheme = Theme.of(context).textTheme;

    if (sesiones.isEmpty) {
      return Text('Sin sesiones asignadas', style: textTheme.bodyLarge);
    }

    // Agrupa por día y ordena por hora ("08:30" ordena bien como texto)
    final porDia = <int, List<SesionHorario>>{};
    for (final s in sesiones) {
      porDia.putIfAbsent(s.diaSemana, () => []).add(s);
    }
    for (final lista in porDia.values) {
      lista.sort((a, b) => a.horaInicio.compareTo(b.horaInicio));
    }

    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        for (final dia in _dias.entries)
          if (porDia[dia.key]?.isNotEmpty ?? false)
            Padding(
              padding: const EdgeInsets.only(top: 12),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(dia.value,
                      style: textTheme.titleSmall
                          ?.copyWith(fontWeight: FontWeight.bold)),
                  const SizedBox(height: 6),
                  Wrap(
                    spacing: 8,
                    runSpacing: 8,
                    children: [
                      for (final s in porDia[dia.key]!)
                        Chip(
                          label: Text('${s.horaInicio} · ${s.codGrupo}'),
                        ),
                    ],
                  ),
                ],
              ),
            ),
      ],
    );
  }
```
</details>

- **Clase `NavBar`:**

Este componente implementa la barra de navegación inferior de la aplicación mediante `NavigationBar` de Flutter. Permite desplazarse entre las principales secciones de la aplicación: inicio, calendario de solicitudes y perfil. Recibe como parámetro el índice de la sección actual y actualiza la navegación cuando el usuario selecciona otra opción.

<details>
  <summary>Clic para ver el código fuente de los métodos initState() y build()</summary>

```dart
  @override
  void initState() {
    super.initState();
    currentPageIndex = widget.currentIndex;
  }

  @override
  Widget build(BuildContext context) {
    return NavigationBarTheme(
      // Asi no hay que repetir algunos colores en muchas propiedades
      data: NavigationBarThemeData(
        backgroundColor: Colors.indigoAccent,
        indicatorColor: Colors.amber,
        iconTheme: WidgetStateProperty.resolveWith<IconThemeData>(
          (states) => const IconThemeData(color: Colors.white),
        ),
        labelTextStyle: WidgetStateProperty.resolveWith<TextStyle>(
          (states) => const TextStyle(
            color: Colors.white,
            fontSize: 12,
          ),
        ),
      ),
      child: NavigationBar(
        backgroundColor: Colors.indigoAccent,
        labelBehavior: labelBehavior,
        selectedIndex: currentPageIndex,
        onDestinationSelected: (int index) {
            // Si es el indice actual, no hacer nada
            if (index == currentPageIndex) return;
            currentPageIndex = index;

            if (currentPageIndex == 0) {
              Navigator.pushNamedAndRemoveUntil(
                context,
                'home_screen',
                (route) => false,
              );
            } else if (currentPageIndex == 1) {
              Navigator.pushNamedAndRemoveUntil(
                context, 
                'solicitud_calendar_screen',
                (route) => false,
              );
            } else if (currentPageIndex == 2) {
              Navigator.pushNamedAndRemoveUntil(
                context,
                'user_screen',
                (route) => false,
              );
            }
        },
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.home_outlined),
            selectedIcon: Icon(Icons.home),
            label: 'Inicio',
          ),
          NavigationDestination(
            icon: Icon(Icons.calendar_month_outlined),
            selectedIcon: Icon(Icons.calendar_month),
            label: 'Calendario',
          ),
          NavigationDestination(
            icon: Icon(Icons.person_outline),
            selectedIcon: Icon(Icons.person),
            label: 'Perfil',
          ),
        ],
      )
    );
  }
```
</details>

- **Clase `PasswordDialogBox`:**

Este componente implementa un cuadro de diálogo para cambiar la contraseña del usuario. Solicita la contraseña actual y la nueva contraseña, junto con su repetición, y comprueba que los campos estén completos, que la nueva contraseña tenga al menos ocho caracteres, que ambas contraseñas nuevas coincidan y que la nueva sea distinta de la actual.

Si las comprobaciones son correctas, realiza la petición correspondiente a la API mediante `ApiClient`. También gestiona los posibles errores y muestra el resultado de la operación al usuario.

<details>
  <summary>Clic para ver el código fuente de los métodos dispose() y _cambiar()</summary>

```dart
  @override
  void dispose() {
    _actualController.dispose();
    _nuevaController.dispose();
    _repetirController.dispose();
    super.dispose();
  }

  Future<void> _cambiar() async {
    final actual = _actualController.text;
    final nueva = _nuevaController.text;

    if (actual.isEmpty || nueva.isEmpty) {
      setState(() => _error = 'Rellena todos los campos');
      return;
    }
    if (nueva.length < 8) {
      setState(() => _error = 'La nueva contraseña debe tener al menos 8 caracteres');
      return;
    }
    if (nueva != _repetirController.text) {
      setState(() => _error = 'Las contraseñas nuevas no coinciden');
      return;
    }
    if (nueva == actual) {
      setState(() => _error = 'La nueva contraseña debe ser distinta');
      return;
    }

    setState(() {
      _loading = true;
      _error = null;
    });
  }
```
</details>

- **Clase `PasswordField`:**

Este componente implementa un campo de texto reutilizable para introducir contraseñas. Permite mostrar u ocultar el contenido introducido mediante un botón con un icono de visibilidad y admite recibir un controlador y una función para gestionar el envío del texto.

<details>
  <summary>Clic para ver el código fuente del método build()</summary>

```dart
  @override
  Widget build(BuildContext context) {
    return TextField(
      controller: widget.controller,
      onSubmitted: widget.onSubmitted,
      obscureText: _obscureText,
      cursorColor: Colors.indigoAccent,
      decoration: InputDecoration(
        prefixIcon: Icon(Icons.lock),
        labelText: 'Contraseña', 
        floatingLabelStyle: TextStyle(
          color: Colors.indigoAccent,
        ),
        focusedBorder: UnderlineInputBorder(
          borderSide: BorderSide(color: Colors.indigoAccent),
        ),
        suffixIcon: IconButton(
          icon: Icon(_obscureText ? Icons.visibility : Icons.visibility_off),
          onPressed: () {
            setState(() {
              _obscureText = !_obscureText;
            });
          }
        ),
      )
    );
  }
```
</details>

#### Archivo principal (`main`)

El último, pero no menos importante, es el archivo principal que constituye el punto de entrada (*entrypoint*) de la aplicación Flutter y se encarga de realizar su inicialización y configuración general.

En primer lugar, inicializa los formatos de fecha en español mediante la librería `intl`. A continuación, configura la aplicación mediante `MaterialApp`, definiendo los temas claro y oscuro, el modo visual inicial y las rutas que permiten navegar entre las distintas pantallas. También utiliza un `ValueNotifier` para gestionar los cambios de tema de forma global.

<details>
  <summary>Clic para ver el código fuente del archivo principal</summary>

```dart
final ValueNotifier<ThemeMode> themeNotifier = ValueNotifier(ThemeMode.system);

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Inicializa los formatos de fecha para español
  await initializeDateFormatting('es_ES', null);

  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  static const _dark = Color(0xFF171717);
  static const _light = Color(0xFFFAFAFA);

  @override
  Widget build(BuildContext context) {
    // Aqui se escucha si han habido cambios de tema a nivel global
    return ValueListenableBuilder<ThemeMode>(
      valueListenable: themeNotifier,
      builder: (context, currentThemeMode, child) {
        return MaterialApp(
              theme: ThemeData(
                useMaterial3: true,
                colorSchemeSeed: _light,
              ),
              darkTheme: ThemeData(
                useMaterial3: true,
                brightness: Brightness.dark,
                colorSchemeSeed: _dark,
                scaffoldBackgroundColor: _dark,
              ),
              // En que tema actual se encuentra (oscuro/claro)
              themeMode: currentThemeMode,
              debugShowCheckedModeBanner: false,
              home: HomeScreen(),
              routes: {
                'home_screen': (_) => HomeScreen(),
                'calendar_screen': (_) => CalendarScreen(),
                'solicitud_calendar_screen': (_) => SolicitudCalendarScreen(),
                'user_screen': (_) => UserScreen(),
                'login_screen': (_) => LoginScreen(),
              },
            );
      }
    );
  }
}
```
</details>

## 8.5. Librerías y dependencias

### 8.5.1. Dependencias utilizadas

El detalle completo de las librerías empleadas en cada uno de los módulos del ecosistema Synkra (API, programa de escritorio y aplicación móvil/web), junto con sus respectivas versiones, funciones y justificación técnica, se encuentra recogido en el apartado [7.3. Frameworks y librerías](./07-arquitectura.md/#73-frameworks-y-librerías).

### 8.5.2. Archivos de configuración de dependencias

La gestión y declaración de las dependencias de cada subsistema se realiza a través de los correspondientes archivos de configuración de sus gestores de paquetes:

- **API (Backend - Spring Boot):** Las dependencias se encuentran declaradas en el archivo `pom.xml`, dentro del bloque `<dependencies>`, gestionadas mediante **Maven**.
- **Programa de escritorio:** Su configuración se gestiona a través del archivo de proyecto `CalendarioApp.csproj` (C# / .NET). *Nota: Actualmente el proyecto de escritorio no requiere dependencias externas adicionales a las librerías base del framework.*
- **Aplicación web y móvil (Flutter):** Las dependencias de terceros se especifican en el archivo `pubspec.yaml`, bajo la sección correspondiente de `dependencies`.

## 8.6. Repositorio del proyecto

### 8.6.1. Estructura de repositorios e historial de *commits*

Con el fin de mantener una correcta separación de responsabilidades y modularidad en el desarrollo, el código fuente del proyecto se ha distribuido en cuatro repositorios independientes (tres correspondientes a los distintos módulos del sistema y uno exclusivo para la documentación):

| Función | Enlace al repositorio | Historial de trabajo |
|---------|-----------------------|------------------------|
| Programa de escritorio | [Código fuente](https://github.com/Mokey09/LilBrosTeam-Proyecto2DAM-desktop) | [Historial](https://github.com/Mokey09/LilBrosTeam-Proyecto2DAM-desktop/activity)
| Aplicación móvil y web | [Código fuente](https://github.com/Mokey09/LilBrosTeam-Proyecto2DAM-mobile) | [Historial](https://github.com/Mokey09/LilBrosTeam-Proyecto2DAM-mobile/activity)
| API | [Código fuente](https://github.com/Mokey09/LilBrosTeam-Proyecto2DAM-api) | [Historial](https://github.com/Mokey09/LilBrosTeam-Proyecto2DAM-api/activity)
| Documentación | [Código fuente](https://github.com/ian-ani/synkra-docs) | [Historial](https://github.com/ian-ani/synkra-docs/activity)
| Gestión de tareas | [Tablero del proyecto](https://github.com/users/Mokey09/projects/4) | - |

Adicionalmente, se puede acceder de forma directa a los repositorios principales (escritorio, móvil y API) desde los accesos directos ubicados en la esquina inferior derecha de la interfaz de la documentación web.

### 8.6.2. Control de versiones y ramas del proyecto

Para el desarrollo de Synkra se ha seguido una estrategia de ramificación basada en características, lo que permite aislar el desarrollo de cada funcionalidad antes de unificarla en el código común. 

Las ramas de trabajo principales son las siguientes:

* **`main`**: Rama principal que contiene las versiones estables y definitivas para la entrega de los hitos del proyecto.
* **`develop`**: Rama de integración donde se unifican de forma continua las distintas tareas y módulos desarrollados por el equipo.
* **Ramas de características (*feature*)**: Empleadas de forma temporal para el desarrollo modular de componentes específicos (como `calendarScreen`, `conectar-api`, `LoginScreen`, `solicitud-moscosos`, `tema-oscuro`, entre otras).

Para consultar el estado actualizado, el grafo de commits o la evolución en tiempo real de estas ramas, se puede emplear cualquier cliente de control de versiones como **SourceTree**, revisar directamente los repositorios en el **tablero de GitHub** (ver apartado anterior), o utilizar los comandos nativos de Git (por ejemplo, `git branch -a` o `git log --graph --oneline --all --decorate`).
