# TECSUP Store · Laboratorio 17

Continuidad de `Semana_06/Lab06TecsupStore`, implementada con Kotlin, Jetpack Compose y Material 3.

## Funciones

- Catálogo con búsqueda y categorías horizontales.
- Menú ⋮ en cada producto con Favoritos, Compartir y Reportar, íconos y separador.
- Navegación lateral con Inicio, Mis pedidos, Favoritos y Perfil.
- Encabezado de usuario e ítem activo resaltado.
- Productos de demostración, alta de producto y registro local de pedidos.
- Badge con el número de favoritos únicos en el destino Favoritos del drawer.

## Archivos principales

- `StoreApp.kt`: estado general, Scaffold y Navigation Drawer.
- `StoreState.kt`: catálogo, favoritos, pedidos e interacciones.
- `ProductCard.kt`: tarjeta y DropdownMenu contextual.
- `StoreScreens.kt`: catálogo, favoritos, pedidos, perfil y formulario.
- `StoreRules.kt`: reglas de validación y favoritos.
- `Producto.kt`: modelos de producto y pedido.

## Ejecución y prueba

Abre esta carpeta en Android Studio, sincroniza Gradle y ejecuta `app`. El estado es local y se reinicia al cerrar la aplicación.

1. Agrega un producto desde el botón **+**.
2. En una tarjeta abre ⋮ y marca Guardar en Favoritos.
3. Observa que el contador de Favoritos aumenta.
4. Entra en Favoritos desde ☰ y verifica el producto.
5. Quita un favorito y confirma que el contador disminuye sin contar duplicados.
6. Prueba Compartir, Reportar, Registrar pedido demo, Perfil y Mis pedidos.
