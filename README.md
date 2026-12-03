# Sistema Web de Pago Digital con Código de Verificación

Proyecto del curso **(ISB-16) Programación III** – Universidad Internacional San Isidro Labrador (UISIL).
Docente: Jonathan Guido Campos.

Aplicación web en ASP.NET Core MVC donde un **Cliente** recarga saldo ficticio y paga a un **Conductor**
usando un código de 6 dígitos. El Conductor crea los cobros, valida los pagos recibidos y consulta reportes.

> **Modo de pruebas:** todo el dinero del sistema es ficticio. No se usan tarjetas, bancos ni servicios de pago reales.

## Integrantes

| Nombre | Correo | Usuario de GitHub |
|--------|--------|-------------------|
| Frander Rojas | 208470192 | RojasM20 |
| Raynier Madrigal | 402670103 | Raynier-glitch |

## Tecnologías

- C# con ASP.NET Core MVC (.NET 10 LTS) y vistas Razor
- Entity Framework Core 10 con migraciones
- SQL Server (administrado con SQL Server Management Studio 22)
- Autenticación por cookies con roles y `[Authorize]`; contraseñas con hash y sal (`PasswordHasher` de ASP.NET Core Identity)
- Bootstrap 5 para el diseño responsivo
- Git y GitHub

## Estructura del proyecto

```
SistemaPagoDigital/
├── Controllers/   Acceso, Cliente, Conductor y Home (controladores delgados)
├── Data/          AppDbContext y DbInicializador (usuarios de prueba)
├── Models/        Entidades: Usuario, Cuenta, Recarga, Cobro, Pago, Movimiento, Bitacora
├── Services/      Lógica de negocio: Usuario, Cuenta, Cobro, Pago, Reporte y Bitacora
├── ViewModels/    Datos que reciben y muestran las vistas
├── Views/         Vistas Razor de cada rol
├── wwwroot/       CSS y librerías (Bootstrap, jQuery Validation)
└── Program.cs     Configuración de servicios, autenticación y base de datos
```

## Requisitos

- Visual Studio 2026 con la carga de trabajo "Desarrollo de ASP.NET y web"
- .NET 10 SDK
- SQL Server (Express o Developer) y SQL Server Management Studio 22

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/RojasM20//SistemaPagoDigital.git
```

Abrir `SistemaPagoDigital.slnx` en Visual Studio.

### 2. Configurar la cadena de conexión (User Secrets)

La cadena de conexión **no** está en `appsettings.json` para no subirla al repositorio.
En Visual Studio: clic derecho sobre el proyecto → **Administrar secretos de usuario** y pegar:

```json
{
  "ConnectionStrings": {
    "ConexionSql": "Server=localhost\\SQLEXPRESS;Database=SistemaPagoDigital;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

Cambiar `localhost\\SQLEXPRESS` por el nombre del servidor que aparece al conectarse en SSMS
(por ejemplo `localhost` si se instaló SQL Server Developer).

También se puede hacer desde la terminal, dentro de la carpeta del proyecto:

```bash
dotnet user-secrets set "ConnectionStrings:ConexionSql" "Server=localhost\SQLEXPRESS;Database=SistemaPagoDigital;Trusted_Connection=True;TrustServerCertificate=True"
```

### 3. Crear la base de datos con migraciones

En Visual Studio: **Herramientas → Administrador de paquetes NuGet → Consola del Administrador de paquetes**:

```powershell
Add-Migration Inicial
Update-Database
```

(La primera vez se crea la migración `Inicial`. Si la carpeta `Migrations` ya existe, solo se ejecuta `Update-Database`.)

### 4. Ejecutar

Presionar **F5**. Al iniciar, el sistema aplica las migraciones pendientes y crea los usuarios de prueba.

## Usuarios de prueba

| Rol | Correo | Contraseña |
|-----|--------|------------|
| Cliente | ana@prueba.com | Cliente123 |
| Cliente | maria@prueba.com | Cliente123 |
| Conductor | carlos@prueba.com | Conductor123 |

Las cuentas inician con saldo $0.00.

## Flujo principal

1. El Cliente recarga saldo (de $1 a $500) y lo confirma en la pasarela de prueba.
2. El Conductor crea un cobro con monto y descripción; el sistema genera un código de 6 dígitos con vigencia de 5 minutos.
3. El Cliente ingresa el código, revisa el detalle y confirma el pago.
4. El sistema descuenta al Cliente y acredita al Conductor en una sola transacción.
5. El Conductor marca el cobro como Validado.
6. El Conductor consulta los reportes y exporta el detalle a CSV.

## Decisiones de diseño

- **Vigencia del código:** 5 minutos. **Recargas:** de $1 a $500. **Cobros:** de $1 a $1000.
- **Intentos fallidos:** máximo 5 códigos inválidos en 10 minutos por cliente.
- **Cuenta del conductor:** el Conductor también tiene una cuenta interna para recibir los pagos (no puede recargar).
- **Tabla Bitacora (adicional):** registra con fecha y usuario cada recarga, pago y cambio de estado (RNF-09) y los intentos fallidos (RNF-06).
- **Concurrencia:** las tablas Cuentas y Cobros tienen una columna `RowVersion`; si dos solicitudes intentan pagar el mismo código, solo la primera se guarda. Además `Pagos.CobroId` es único.
- **Moneda:** dólares ficticios.
