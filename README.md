# Sistema de gestión agrícola — Agronomía Celso Espinoza

Aplicación web para registrar y consultar información operativa de Agronomía Celso Espinoza, negocio ubicado en Chota, Cajamarca. Gestiona productos, inventario, proveedores, recursos, personal, pagos, reportes y administración, reuniendo estos registros en una interfaz MVC. El alcance fue validado con el propietario durante el desarrollo.

**Aplicación desplegada:** [Railway](https://proyectoagronoespinoza2026-production-c3289096.up.railway.app) · **Repositorio:** [GitHub](https://github.com/EtuWuachin/ProyectoAgronoEspinoza_2026)

## Objetivos

- Centralizar la información de productos iniciales y finales y su inventario.
- Mantener registros de proveedores, recursos recibidos y personal.
- Registrar pagos y métodos de pago.
- Consultar reportes y asociar información operativa mediante registros de administración.
- Gestionar el acceso con inicio de sesión y roles de Administrador y Trabajador.

## Tecnologías y herramientas

| Área | Tecnología |
|---|---|
| Lenguaje y plataforma | C#, .NET 10 / ASP.NET Core MVC |
| Interfaz | Razor, HTML, CSS, JavaScript, Bootstrap, jQuery |
| Persistencia | Entity Framework Core 10, proveedor `MySql.EntityFrameworkCore` 10.0.9 |
| Base de datos | MySQL |
| Autenticación | ASP.NET Core Identity para cookies; modelo de usuario y roles del proyecto |
| Pruebas | MSTest; proyecto actual `AggronomyProject.Tests2` |
| Contenedores | Docker, imagen multi etapa basada en imágenes oficiales de .NET 10 |
| Despliegue | Railway: [aplicación publicada](https://proyectoagronoespinoza2026-production-c3289096.up.railway.app); el código contempla `PORT` y cabeceras de proxy |

## Estructura del proyecto

```text
.
├── AggronomyProject.slnx             # Solución .NET
├── AggronomyProject/                  # Aplicación ASP.NET Core MVC
│   ├── Controllers/                  # Acciones y coordinación de solicitudes
│   ├── Data/ApplicationDbContext.cs  # EF Core, relaciones y datos iniciales
│   ├── Migrations/                   # Migraciones del esquema
│   ├── Models/                       # Entidades del dominio
│   ├── ViewModels/                   # Modelos específicos de las vistas
│   ├── Views/                        # Vistas Razor agrupadas por módulo
│   ├── wwwroot/                      # CSS, JavaScript y bibliotecas del cliente
│   ├── Program.cs                    # Configuración y pipeline de la aplicación
│   ├── appsettings*.json             # Configuración por entorno
│   └── AggronomyProject.csproj       # Framework y dependencias
├── AggronomyProject.Tests2/           # Pruebas MSTest de la versión refactorizada
├── AggronomyProject.Tests/            # Proyecto de pruebas de una iteración inicial/legada
├── ProyectoAgroEspinosa_2026/         # Iteración inicial/legada previa a la refactorización
├── Dockerfile                         # Construcción y ejecución en contenedor
├── env.example                        # Ejemplo de variables MySQL/entorno
└── .gitignore                         # Archivos excluidos de Git
```

`ProyectoAgroEspinosa_2026/` y `AggronomyProject.Tests/` corresponden a iteraciones iniciales/legadas previas a la refactorización hacia `AggronomyProject/` y `AggronomyProject.Tests2/`. La carpeta `packages/` también está presente; contiene paquetes auxiliares del repositorio.

## Módulos y roles

| Módulo | Funcionalidad visible en el código |
|---|---|
| Inicio | Página principal y panel/resumen |
| Usuarios | Consulta, creación, edición y asignación de roles |
| Trabajadores | Registro y consulta de trabajadores |
| Productos iniciales y finales | Mantenimiento de productos e información de ingreso/producción |
| Inventario | Consulta, edición y ajuste de stock |
| Proveedores y recursos | Registro de proveedores y recursos recibidos |
| Recursos de administración | Registro y seguimiento de recepción de recursos |
| Pagos y métodos de pago | Registro y consulta de pagos y sus métodos |
| Reportes | Creación y consulta de reportes |
| Administración | Registro que relaciona reporte, trabajador, inventario, método de pago y recursos recibidos |

Roles definidos como datos iniciales y alcance funcional:

- **Administrador:** acceso total a dashboard, gestión de trabajadores, métodos de pago, proveedores, recepción administrativa, inventario, reportes y usuarios/roles.
- **Trabajador:** acceso operativo restringido a productos iniciales (insumos), productos finales (cosechas), ingreso de recursos y registro de pagos.

La verificación de que las restricciones estén aplicadas en todas las acciones de los controladores sigue pendiente; consulta [Accesibilidad y seguridad](#accesibilidad-y-seguridad).

## Base de datos

`ApplicationDbContext` hereda de `IdentityDbContext` y define entidades para usuarios de Identity y para los módulos del dominio. Relaciones configuradas explícitamente:

- `Usuario` → `Rol`: cada usuario referencia un rol; el borrado del rol relacionado está restringido.
- `Proveedor` → `Recurso`: un proveedor puede tener varios recursos.
- `Recurso` → `RecursosAdministrador`: un recurso puede aparecer en varios registros de recepción/administración.
- `ProductoInicial` y `ProductoFinal` → `Inventario`: cada inventario referencia ambos productos; cada producto puede asociarse a varios inventarios.
- `Pago` → `MetodoPago`: un pago puede asociarse a varios métodos según la colección definida en el modelo.
- `Reporte`, `Trabajador`, `Inventario`, `MetodoPago` y `RecursosAdministrador` → `Administracion`: cada administración guarda las claves foráneas a esos registros.

Entidades principales: `Administracion`, `Inventario`, `MetodoPago`, `Pago`, `ProductoFinal`, `ProductoInicial`, `Proveedor`, `Recurso`, `RecursosAdministrador`, `Reporte`, `Trabajador`, `Usuario` y `Rol`. Las tablas de Identity también se gestionan mediante el contexto. Los nombres SQL efectivos dependen de las convenciones y migraciones de EF Core.

El contexto incluye datos iniciales de demostración (incluidos registros de ejemplo y usuarios). Antes de publicar o desplegar, revisar y sustituir esos datos; no usar las credenciales de demostración en un entorno real.

## Organización del código

El proyecto sigue el patrón MVC de ASP.NET Core:

1. **Modelos** (`Models/`): entidades y propiedades del dominio.
2. **Datos** (`Data/`): contexto EF Core, relaciones y datos semilla.
3. **Controladores** (`Controllers/`): reciben solicitudes, interactúan con el contexto y seleccionan vistas.
4. **Vistas** (`Views/`): páginas Razor organizadas por controlador/módulo.
5. **ViewModels** (`ViewModels/`): datos preparados para formularios, filtros y paneles.
6. **Cliente** (`wwwroot/`): estilos, scripts y bibliotecas estáticas.

## Pruebas y relación con requisitos

Los requerimientos funcionales están identificados como RF-01 a RF-15, los no funcionales como RNF-01 a RNF-08 y las reglas de negocio como RN-01 a RN-08. En conjunto especifican aspectos como control de stock, unicidad de RUC/DNI, integridad referencial, montos positivos, acceso por rol y rendimiento. Su verificación se distribuye entre las pruebas unitarias de controladores y modelos, los casos funcionales de Katalon Recorder y la prueba de carga; el detalle se resume en la tabla. No se desglosa aquí cada requerimiento individualmente.

| Tipo | Estado y resultados |
|---|---|
| Unitarias | MSTest con EF Core InMemory: **103 pruebas aprobadas** (82 en controladores y 21 en modelos). Cubren reglas y comportamientos de los módulos mediante sus controladores y entidades. |
| Funcionales | Katalon Recorder: **13 casos aprobados** en la suite `PruevasFuncionamiento`, cubriendo todos los módulos. |
| Carga | Apache JMeter, plan `Grupo de Hilos.jmx`, contra `/Account/Login` en Railway: pruebas con 50 y 500 usuarios concurrentes sin pausas. El sistema funciona en uso normal, pero cierra conexiones con `Socket closed` bajo ráfagas continuas. |
| Análisis estático | SonarQube Cloud: aproximadamente 5,1 mil líneas analizadas; 0 incidencias abiertas en seguridad, fiabilidad y mantenibilidad tras corregir 3, 63 y 4 respectivamente; calificación A, 5 incidencias aceptadas con justificación y 3,6 % de duplicación. |

Las pruebas unitarias y funcionales comprueban los módulos y comportamientos asociados a los RF y RN; los casos del dominio cubren reglas como stock, datos únicos, referencias y montos. Los permisos se relacionan con los escenarios de acceso por rol. La suite de carga aporta evidencia del requisito de rendimiento bajo las condiciones probadas; el resultado de `Socket closed` limita esa conclusión para ráfagas continuas.

Para ejecutar las pruebas MSTest desde la raíz:

```bash
dotnet test AggronomyProject.Tests2/AggronomyProject.Tests2.csproj
```

Los casos de Katalon Recorder, el plan JMeter y el análisis SonarQube Cloud se ejecutan con sus herramientas y artefactos respectivos; sus configuraciones deben consultarse en la suite `PruevasFuncionamiento`, `Grupo de Hilos.jmx` y el proyecto de SonarQube Cloud.

## Accesibilidad y seguridad

### Implementado y verificado

- Interfaz Razor con estilos Bootstrap y herramientas propias de accesibilidad (`wwwroot/js/accessibility.js`, `Views/Shared/_AccessibilityTools.cshtml`), implementadas en Razor/CSS/JavaScript sin UserWay.
- En `/Account/Login`, WAVE registró **0 errores, 0 alertas y AIM Score 10/10**. PageSpeed Insights en móvil registró **100/100 en accesibilidad y rendimiento**.
- WCAG 2.2 AA se tomó como referencia de diseño. Estos resultados corresponden únicamente a `/Account/Login`; no representan conformidad total de todo el sistema, pues faltan las vistas internas y la revisión en escritorio.
- Inicio de sesión basado en cookies, rutas de acceso/denegación, expiración de cookie y expiración deslizante.
- Redirección HTTPS y HSTS fuera del entorno de desarrollo; soporte para cabeceras reenviadas detrás de proxy.
- Las contraseñas de Identity usan la infraestructura de Identity. El modelo de dominio `Usuario`, sin embargo, contiene una propiedad `Contrasena`; no asumir que ese campo se cifra o participa en Identity sin revisar el flujo correspondiente.

### Pendiente de verificar o completar

- Verificar la aplicación de `[Authorize]` y la autorización por rol en todos los controladores y acciones.
- Validar en servidor que `Usuario.IdRol` no acepte `0`.
- Auditar las pantallas internas y revisar accesibilidad también en escritorio; documentar las correcciones necesarias.
- Retirar credenciales y datos de demostración, almacenar secretos fuera de configuración versionada y definir la gestión segura de usuarios.
- Revisar la exposición del puerto y la configuración TLS/proxy antes de producción.
- Ajustar los recursos y el pool de conexiones en Railway para mejorar la concurrencia, especialmente ante ráfagas continuas.
- Definir política de copias de seguridad, actualización de dependencias y monitoreo.

## Instalación y ejecución

### Requisitos

- SDK de .NET 10.
- Servidor MySQL accesible.
- Git (opcional, para clonar el repositorio).

### Pasos en desarrollo

1. Clona el repositorio y entra a la carpeta:

   ```bash
   git clone https://github.com/EtuWuachin/ProyectoAgronoEspinoza_2026.git
   cd ProyectoAgronoEspinoza_2026
   ```

2. Crea una base de datos MySQL, por ejemplo `CP_AggronomyProject`.
3. Configura la conexión `MySQL` en `AggronomyProject/appsettings.Development.json` o mediante secretos de usuario. El formato usado por el proyecto es:

   ```text
   Server=localhost;Port=3306;Database=CP_AggronomyProject;Uid=TU_USUARIO;Pwd=TU_CLAVE;
   ```

   No guardes claves reales en archivos versionados.
4. Desde la raíz, restaura y compila:

   ```bash
   dotnet restore AggronomyProject.slnx
   dotnet build AggronomyProject.slnx
   ```

5. Inicia la aplicación:

   ```bash
   dotnet run --project AggronomyProject/AggronomyProject.csproj
   ```

6. Abre la dirección local que indique la consola. Al iniciar, la aplicación ejecuta `Database.Migrate()` para aplicar migraciones; la conexión y los permisos de la base de datos deben estar listos.

### Contenedor

Hay un `Dockerfile` para construir la aplicación. En la raíz:

```bash
docker build -t agro-espinoza .
docker run --rm -p 8080:8080 -e PORT=8080 agro-espinoza
```

La aplicación requiere una cadena de conexión MySQL para ejecutarse dentro del contenedor. El `Dockerfile` no inicia MySQL; la URL concreta de base de datos debe proporcionarse como configuración segura (`ConnectionStrings__MySQL`).

## Uso de inteligencia artificial

El único uso de IA con registro verificable fue el apoyo al análisis y diseño de accesibilidad tomando WCAG 2.2 AA como referencia. La implementación se realizó con componentes propios en Razor, CSS y JavaScript, sin UserWay, y fue revisada y probada por el equipo.

Para requerimientos, estructuración del proyecto, diseño general, desarrollo y pruebas no hubo registro formal de prompts; esas etapas se documentan como trabajo directo del equipo. No se atribuyen a IA tareas de esas etapas sin evidencia.

## Limitaciones y mejoras futuras

- Mantener trazabilidad entre RF-01 a RF-15, RNF-01 a RNF-08 y RN-01 a RN-08 y ampliar la cobertura donde sea necesario.
- Mejorar la concurrencia ajustando recursos y pool de conexiones de Railway; investigar los cierres `Socket closed` observados bajo ráfagas continuas.
- Verificar la autorización por rol en cada controlador y validar en servidor que `Usuario.IdRol` no acepte `0`.
- Revisar el modelo de autenticación para evitar confusiones entre Identity y la entidad propia `Usuario`, y definir manejo seguro de credenciales.
- Completar auditorías de accesibilidad de pantallas internas y escritorio usando WCAG 2.2 AA como referencia.
- Mover la cadena de conexión y demás secretos a configuración segura por entorno.
- Revisar y sustituir los datos semilla de demostración antes de producción.
- Definir procedimientos de copias de seguridad, actualización de dependencias y monitoreo.

## Autores

Curso: **Calidad y Pruebas de Software** — Ingeniería de Sistemas Computacionales, UPN Cajamarca (2026-2).

Integrantes (orden alfabético):

- Angel Renato Cortez Diaz
- Espinoza Edquen, Jhonatan Yampier
- Guerrero Cruz, Felix Anderson
- Sánchez Figueroa, José Mariano
- Roncal Vasquez, Johel Nadab

---

> Sistema web de gestión agrícola para Agronomía Celso Espinoza, en Chota, Cajamarca. Reúne en una sola aplicación la administración de productos, inventario, recursos, proveedores, personal, pagos y reportes, con acceso organizado según los roles de Administrador y Trabajador.
