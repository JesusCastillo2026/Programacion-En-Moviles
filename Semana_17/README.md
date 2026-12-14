# Semana 17 · Menú contextual y navegación lateral

## Entrega

- `Lab17TecsupStore/`: continuidad de la TECSUP Store trabajada en la Semana 06.
- `main`: DropdownMenu en cada producto y Navigation Drawer funcional.
- `mejora-ia`: badge de favoritos sincronizado con las acciones del menú contextual; prompts en `PROMPTS.md`.

## Abrir

Abre `Lab17TecsupStore/` desde Android Studio. Selecciona la rama que deseas revisar antes de abrir el proyecto.

## Procedimiento

1. Revisa `Producto.kt` y los datos de demostración en `StoreState.kt`.
2. Ejecuta la aplicación y agrega un producto desde el botón **+**.
3. Abre ⋮ y prueba Favoritos, Compartir y Reportar.
4. Abre ☰ y navega por Inicio, Mis pedidos, Favoritos y Perfil.
5. En `mejora-ia`, marca y desmarca productos y comprueba el badge.

## Verificación manual

- Menú contextual por tarjeta, con íconos y separador.
- Drawer con datos de perfil, cuatro destinos e íconos.
- El destino activo se resalta y abre su pantalla.
- Inicio muestra búsqueda, categorías horizontales y productos desplazables.
- Favoritos refleja los productos que se marcaron desde las tarjetas.
- El badge de `mejora-ia` muestra el total de productos únicos guardados.

## Reflexión

1. El menú se declara junto a su botón dentro de un Box para anclarlo a la tarjeta que lo abre.
2. El DropdownMenu actúa sobre un producto; el Navigation Drawer cambia la sección global.
3. El estado se centraliza en `StoreState` y se comparte mediante callbacks.
4. La revisión de la mejora confirma que el badge deriva del mismo conjunto de identificadores que usa la pantalla Favoritos.
