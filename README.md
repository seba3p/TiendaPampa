# TiendaPedidos

Web de pedidos (sin pagos) hecha con **ASP.NET Core MVC (.NET 8)**, **Entity Framework Core + SQLite** e **Identity** (roles Admin / Cliente).

## Cómo ejecutarla

Requisitos: [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

```bash
cd TiendaPedidos
dotnet restore
dotnet run
```

Abrí la dirección que muestre la consola (por ejemplo https://localhost:5001).
La primera vez se crea solo el archivo `tienda.db` con 3 productos de ejemplo.

## Usuarios

- **Administrador** (se crea solo): `admin@tienda.com` / `Admin1234`
  (se cambia en `appsettings.json`, sección `Admin`, antes de la primera ejecución)
- **Cliente**: se registra desde "Creá tu cuenta" (pide nombre, email, teléfono, DNI, dirección).

## Qué hace cada rol

| Rol | Puede |
|---|---|
| Visitante | Ver catálogo, buscar, ver detalle, armar el carrito |
| Cliente | Todo lo anterior + confirmar pedidos (con datos de envío) + ver sus **últimos 5 pedidos** |
| Admin | Crear / editar / eliminar productos (ID, nombre, precio, stock) + ver todos los pedidos y cambiar su estado |

## Estructura

```
Controllers/   ProductosController (catálogo), AdminProductosController, AdminPedidosController,
               CarritoController, PedidosController, CuentaController (login/registro)
Models/        Producto, Pedido, PedidoItem, CarritoItem, ApplicationUser, ViewModels
Data/          ApplicationDbContext, Seed (crea roles, admin y productos de ejemplo)
Helpers/       Formato (precios $ 64.500), SesionExtensions (carrito en sesión)
Views/         Páginas Razor
wwwroot/css/   site.css (estilo amarillo tipo Mercado Libre)
```

## Notas importantes

- **Base de datos:** se crea con `EnsureCreated`. Si más adelante agregás campos a un modelo, borrá `tienda.db`
  para que se regenere, o pasá a *migraciones* (`dotnet tool install --global dotnet-ef`,
  `dotnet ef migrations add Inicial`, y cambiar `EnsureCreatedAsync()` por `MigrateAsync()` en `Data/Seed.cs`).
- **Carrito:** se guarda en la sesión del navegador (no en la base de datos).
- **Stock:** se descuenta al confirmar el pedido y vuelve al producto si el admin lo marca como *Cancelado*.
- **Precio del pedido:** se guarda el precio del momento; si el admin lo cambia después, los pedidos viejos no se alteran.
