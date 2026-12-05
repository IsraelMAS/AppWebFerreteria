# AppWebFerretería — ASP.NET MVC en 4 capas

> 📄 **Documentación técnica (formato CIBERTEC):** [docs/Documentacion_Tecnica.pdf](docs/Documentacion_Tecnica.pdf) — requerimientos, historias de usuario, arquitectura, modelo de datos, rutas MVC, seguridad, plan de pruebas y despliegue.

Aplicación web para administrar el catálogo y el inventario de una ferretería.

- **Plataforma:** C# · .NET Framework 4.7.2 · ASP.NET MVC 5 · Razor · Bootstrap 5
- **Arquitectura:** Dominio (entidades e interfaces) → Datos (ADO.NET) → Negocio (servicios) → Web (MVC)
- **Base de datos:** SQL Server, acceso solo por procedimientos almacenados (`usp_*`)
- **Implementado:** login, categorías y marcas (listar, buscar, crear, editar, eliminar)
- **En desarrollo:** productos, unidades, proveedores, entradas, salidas, kárdex y bitácora

## Ejecutar
1. Abrir `AppWebFerreteria.sln` en Visual Studio 2022 y restaurar paquetes NuGet.
2. Crear la base `DBFerreteria` con sus tablas y procedimientos.
3. Ajustar la cadena de conexión `cadena` en `FerreteriaAppWeb/Web.config`.
4. Ejecutar `FerreteriaAppWeb` (F5).

Autor: Israel Angulo Salas · CIBERTEC – Computación e Informática
