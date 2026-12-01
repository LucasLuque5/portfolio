# Lucas Luque · Desarrollador Full Stack Junior

**Vue.js · NestJS · Node.js · TypeScript · PostgreSQL · SQL Server**

📍 San Francisco, Córdoba, Argentina &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/lucas-luque-17889a384/) &nbsp;·&nbsp; [GitHub](https://github.com/LucasLuque5)

Estudiante avanzado de la **Tecnicatura Universitaria en Programación (UTN · Facultad Regional San Francisco)**. Terminé el cursado con todas las materias aprobadas y defiendo el trabajo final en febrero de 2027.

Antes de programar software, pasé más de 9 años programando máquinas CNC. Allí fui encargado de sector, capacité a un equipo y me reconocieron por optimizar tiempos de producción. Esa forma de trabajar, con precisión, mejora continua y mucha atención al detalle, es la que hoy aplico en el desarrollo web.

Acá muestro dos sistemas que construí, con un video demo de cada uno.

> El código de estos proyectos no es público: uno pertenece a un cliente y el otro es un trabajo académico en equipo. Si querés ver cómo están hechos, con gusto te los muestro y te los explico en una entrevista.

---

## 1. Sistema de gestión de clientes para una óptica

**Proyecto a medida para un cliente real · Desarrollo individual · En producción · 2026**

![Demo del sistema de la óptica](assets/optica-demo.gif)

▶️ **Video completo (1:36):**

https://github.com/user-attachments/assets/67791f35-3010-486f-8197-f37202f7f1fd

> En la demo se usan **datos ficticios**: los datos reales de los clientes nunca salen del entorno productivo.

### El problema
La óptica llevaba su cartera de clientes a mano. Buscar un cliente llevaba tiempo, había registros duplicados y no quedaba constancia de quién cambiaba qué.

### La solución
Una aplicación web a la que se entra desde cualquier dispositivo y que permite:

- Registrar, editar y dar de baja clientes, con validación de datos y prevención de duplicados.
- Buscar al instante por nombre, apellido o teléfono, sin importar acentos ni mayúsculas, y filtrar por obra social.
- Ver un panel de inicio con indicadores que se actualizan solos.
- Trabajar con usuarios y roles, con auditoría completa de quién hizo qué y cuándo.

### Cómo está construido

| Capa | Tecnologías |
| --- | --- |
| Frontend | Vue 3 (Composition API), Pinia, Vue Router, Vite, Axios |
| Backend | Node.js, TypeScript, Express |
| Base de datos | PostgreSQL, con migraciones SQL versionadas |
| Infraestructura | Railway con deploy continuo desde Git, dominio propio y HTTPS |
| Calidad | Vitest, node:test + Supertest, Prettier |

**Arquitectura en capas** (rutas → servicios → repositorios), con patrón Repository, transacciones y manejo centralizado de errores.

### Seguridad
- Autenticación con JWT respaldada por sesiones en el servidor, que se pueden revocar al instante.
- Contraseñas con hash bcrypt, límite de intentos contra fuerza bruta y consultas SQL parametrizadas.
- Cabeceras de seguridad y política de contenido (CSP).
- Registro de auditoría, incluidos los intentos de acceso fallidos.
- Backups automáticos de la base de datos, con la restauración probada.

### Cómo trabajé
- **Iteraciones cortas**, validando cada entrega con el cliente.
- **Código limpio y refactorización continua:** funciones chicas, reglas de negocio en un solo lugar y componentes reutilizables.
- **Tests automatizados** en el frontend y el backend.
- **Documentación operativa** para el deploy, los backups y la gestión de usuarios.

---

## 2. Sistema Integral de Gestión Hospitalaria

**Proyecto Final Integrador · UTN FRSF · Equipo de 6 personas · Aprobado · 2026**

![Demo del sistema hospitalario](assets/hospital-demo.gif)

▶️ **Video completo (1:02):**

https://github.com/user-attachments/assets/53a03186-9de6-4ac9-b9bc-b84d0b8536d0

### Qué es
Un sistema web que acompaña al paciente en todo su paso por el hospital: el turno o el ingreso por guardia, la historia clínica, la internación en una cama, los cuidados de enfermería y la facturación. Trabaja con **5 roles** (Administrador, Médico, Enfermero, Recepcionista y Paciente), y cada uno ve y hace solo lo que le corresponde.

### Mi aporte
Desarrollé el **backend de turnos y de gestión de camas**, la parte donde la concurrencia es crítica:

- **Turnos:** si dos recepcionistas intentan reservar el mismo turno en el mismo instante, solo una lo consigue. Lo resolví con **bloqueo pesimista**.
- **Camas:** la asignación usa **bloqueo optimista** y una máquina de estados, para que una cama nunca quede asignada a dos pacientes.
- **Estados del turno** modelados con el **patrón State**.

### Cómo lo construimos

| Capa | Tecnologías |
| --- | --- |
| Frontend | Vue 3, TypeScript, Pinia, Vue Router |
| Backend | API REST en NestJS, TypeScript y TypeORM |
| Base de datos | SQL Server |
| Calidad | Vitest, Supertest, Swagger |

**Arquitectura por componentes:** seis módulos (Identidad y Accesos, Historia Clínica, Admisión, Enfermería, Recursos y Facturación), organizados igual en el backend y en el frontend.

### Lo más interesante del proyecto
- **Patrones de diseño:** State (turnos), Builder (protocolos de atención), Strategy (costos según la cobertura) y Observer (eventos entre módulos).
- **Integración por eventos:** al administrar una medicación, el inventario se descuenta y el cargo se factura solos, sin que los módulos se conozcan entre sí.
- **Tiempo real:** las alertas y el mapa de camas se actualizan al instante en todas las pantallas, con Server-Sent Events.
- **Seguridad:** JWT y permisos por rol en cada ruta del servidor.
- **Metodología:** casos de uso, historias de usuario con escenarios Gherkin, pruebas de punta a punta de cada historia y API documentada con Swagger.

---

## Cómo uso la IA en mi trabajo

Uso **Claude Code** como herramienta de desarrollo asistido por IA para acelerar tareas repetitivas, explorar alternativas y revisar código. Las decisiones de diseño, la arquitectura y la validación final las tomo yo: entiendo, pruebo y me hago responsable de cada línea que entrego.

## Stack técnico

| Área | Tecnologías |
| --- | --- |
| Frontend | Vue 3, Pinia, Vue Router, TypeScript, JavaScript (ES6+), HTML5, CSS3, Vite · React (en formación) |
| Backend | Node.js, NestJS, Express, TypeORM, APIs REST, JWT, Server-Sent Events |
| Bases de datos | PostgreSQL, SQL Server |
| Calidad | Vitest, Supertest, Swagger, Clean Code, patrones de diseño |
| Herramientas | Git, GitHub, Railway, Claude Code |

## Contacto

Estoy buscando mi **primera experiencia en IT**. Si te interesa mi perfil, escribime:

- 💼 [LinkedIn](https://www.linkedin.com/in/lucas-luque-17889a384/)
- ✉️ luquelucas96@gmail.com
