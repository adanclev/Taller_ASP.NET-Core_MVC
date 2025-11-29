# Proyecto ASP.NET Core - Lista de Tareas Personalizada

Este repositorio contiene el proyecto desarrollado durante el webinar **"Uso de ASP.NET Core"**, donde se implementea una aplicación web completa utilizando el patrón **Modelo-Vista-Controlador (MVC)**.

## Caraterísticas principales
- Aplicación web construida con **ASP-NET Core MVC**.
- **Autenticación de usuarios** (cada usuario accede a su cuenta).
- Gestión de **listas de tareas personalizadas** por usuario.
- Funcionalidades **CRUD**:
    - Crear nuevas tareas.
    - Leer y visualizar tareas.
    - Actualizar tareas existentes.
    - Eliminar tareas.
- **Filtrado por prioridad y orden** para organizar las tareas.

## Instrucciones para ejecutar el proyecto
### 1. Clonar el repositorio
```bash
git clone https://github.com/adanclev/Taller_ASP.NET-Core_MVC.git
```
### 2. Abrir el proyecto
- Abre la solución en **Visual Studio** o **Visual Studio Code**.
### 3. Configurar la base de datos
- Actualiza la cadena de conexión en `appsetings.json` según su entorno.
- Ejecuta las migraciones:
```bash
dotnet ef database update
```
### 4. Ejecutar la aplicación
```bash
dotnet run
```

Accede a la aplicación en <https://localhost:7236/>

## Tecnologías utilizadas
- **ASP.NET Core 7.0**
- **Entity Framework Core**
- **SQLite**
- **Bootstrap** para diseño responsivo

## Estructura del proyecto
```text
Taller ASP.NET Core/
│
├── Controllers/        # Controladores MVC
├── Models/             # Modelos de datos
├── Views/              # Vistas Razor
├── wwwroot/            # Recursos estáticos (CSS, JS)
├── appsettings.json    # Configuración
└── README.md           # Documentación del proyecto
```