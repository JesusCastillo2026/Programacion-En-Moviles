# TECSUP Store · Laboratorio 17

Continuidad del proyecto de [Semana 06](../../Semana_06/Lab06TecsupStore), implementada con Kotlin, Jetpack Compose y Material 3.

## Funciones

- Catálogo con búsqueda y filtros por categoría.
- Menú ⋮ en cada producto con opciones de Favoritos, Compartir y Reportar.
- Navigation Drawer con Inicio, Mis pedidos, Favoritos y Perfil.
- Formulario para agregar productos y registro local de pedidos.
- La rama `mejora-ia` también muestra un badge con el número de favoritos únicos.

## Archivos principales

- `MainActivity.kt`: punto de entrada.
- `StoreApp.kt`: estado general, Scaffold y Navigation Drawer.
- `StoreState.kt`: catálogo, favoritos, pedidos e interacciones.
- `ProductCard.kt`: tarjeta y menú contextual.
- `StoreScreens.kt`: pantallas de la aplicación.
- `StoreRules.kt`: validaciones y reglas de favoritos.
- `Producto.kt`: modelos de producto y pedido.

## Ejecución

Abre esta carpeta en Android Studio, sincroniza Gradle y ejecuta la configuración `app`. El estado de demostración se mantiene durante la sesión y se reinicia al cerrar la aplicación.

## Prueba rápida

1. Usa el botón **+** para agregar un producto.
2. Abre ⋮ en una tarjeta y prueba Favoritos, Compartir y Reportar.
3. Abre ☰ para navegar por las secciones.
4. Registra un pedido de demostración y consulta Mis pedidos.
5. En la rama `mejora-ia`, marca y quita favoritos para comprobar el badge.

El directorio `evidencias/` contiene el PDF correspondiente a la rama actual.
