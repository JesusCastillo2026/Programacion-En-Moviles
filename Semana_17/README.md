# Semana 17 · TECSUP Store

Esta semana continúa el trabajo de la tienda desarrollado en [Semana 06](../Semana_06/README.md). El proyecto está en `Lab17TecsupStore/` y utiliza Kotlin, Jetpack Compose y Material 3.

## Versiones

| Rama | Contenido |
|---|---|
| `main` | Catálogo, menú contextual por producto y Navigation Drawer funcional. |
| `mejora-ia` | Las mismas funciones, más un badge que muestra el número de favoritos únicos. |

## Abrir y ejecutar

1. Selecciona la rama que deseas revisar.
2. En Android Studio, abre `Lab17TecsupStore/`.
3. Espera la sincronización de Gradle y ejecuta la configuración `app`.

## Funciones

- Catálogo de productos con búsqueda y filtros por categoría.
- Menú ⋮ por producto con Guardar/Quitar de Favoritos, Compartir y Reportar.
- Navigation Drawer con Inicio, Mis pedidos, Favoritos y Perfil.
- Formulario para agregar productos de demostración.
- Registro local de pedidos y pantalla de favoritos.
- En `mejora-ia`, el badge del drawer se actualiza al guardar o quitar favoritos.

## Recorrido de prueba

1. En Inicio, busca un producto o selecciona una categoría.
2. Abre ⋮ en una tarjeta y prueba las opciones del menú.
3. Entra en Favoritos desde el drawer y revisa los productos guardados.
4. Registra un pedido de demostración y consulta Mis pedidos.
5. Usa el botón **+** para agregar un producto durante la sesión.
6. En la rama `mejora-ia`, verifica que el badge muestre el total de favoritos únicos.

## Archivos principales

- `MainActivity.kt`: inicia la aplicación.
- `StoreApp.kt`: Scaffold, estado general y navegación.
- `StoreState.kt`: catálogo, favoritos, pedidos y acciones.
- `ProductCard.kt`: tarjeta y menú contextual.
- `StoreScreens.kt`: pantallas de catálogo, favoritos, pedidos, perfil y formulario.
- `StoreRules.kt`: validaciones y reglas de favoritos.
- `Producto.kt`: modelos de producto y pedido.

Los datos se mantienen localmente durante la sesión y se reinician al cerrar la aplicación.

## Evidencias

- [PDF de la rama main](evidencias/Evidencias_TecsupStore_Rama_Main.pdf)
- [PDF de la rama mejora-ia](evidencias/Evidencias_TecsupStore_Rama_Mejora_IA.pdf)
- [Documento del examen](evidencias/ER-JesusCastillo-C24D.pdf)
- [PDF de main dentro de la carpeta del proyecto](Lab17TecsupStore/evidencias/Evidencias_TecsupStore_Rama_Main.pdf)
