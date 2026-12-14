# Semana 17 · Menú contextual y navegación lateral

## Entrega

- `Lab17TecsupStore/`: continuidad de la TECSUP Store trabajada en la Semana 06.
- `main`: DropdownMenu en cada producto y Navigation Drawer funcional.
- `mejora-ia`: badge de favoritos sincronizado con las acciones del menú contextual.

## Abrir

Abre `Lab17TecsupStore/` desde Android Studio. Selecciona la rama que deseas revisar antes de abrir el proyecto.

## Procedimiento

1. Revisa el modelo `Producto` y los datos de demostración en `StoreState.kt`.
2. Ejecuta la aplicación y usa el botón **+** para agregar un producto.
3. Abre el menú ⋮ de una tarjeta y prueba Favoritos, Compartir y Reportar.
4. Abre ☰ y navega por Inicio, Mis pedidos, Favoritos y Perfil.
5. En `mejora-ia`, marca y desmarca productos y comprueba el badge del drawer.

## Verificación manual

- Cada tarjeta muestra su menú contextual de tres puntos.
- Las opciones tienen íconos y el menú usa un separador.
- El drawer muestra iniciales y datos del perfil, cuatro destinos e íconos.
- El destino activo queda resaltado y cada opción abre una pantalla distinta.
- La selección de Favoritos se refleja en la pantalla de favoritos.
- En `mejora-ia`, el badge cambia al marcar o quitar un favorito y cuenta productos únicos.
- Inicio conserva una lista vertical y categorías desplazables horizontalmente.

## Preguntas de reflexión

1. El DropdownMenu se declara junto a su botón dentro de un Box para que Compose lo ancle al elemento que lo abre y cada tarjeta controle su expansión.
2. El menú contextual afecta a un producto. El Navigation Drawer cambia la sección general de la aplicación.
3. El estado de favoritos vive en `StoreState` y se comparte con tarjetas, pantalla Favoritos y drawer.
4. Al revisar el badge, se comprueba que use el mismo estado de favoritos y que el número represente identificadores únicos, sin un contador independiente.

## Observaciones

- En el proyecto de la Semana 06 ya había una estructura inicial de menú y drawer, pero algunas acciones no modificaban un estado compartido y varios destinos solo mostraban texto.
- La entrega conserva la continuidad de la tienda, organiza el catálogo por categorías y da comportamiento a las opciones principales.
- La rama `mejora-ia` ya existía por entregas anteriores. Se mantuvo su historial y se añadió en ella la versión de Semana 17.

## Conclusiones

- El menú contextual permite dejar acciones locales dentro de cada tarjeta sin sobrecargar la pantalla. El Box ubica el menú junto al botón que lo activa.
- El drawer agrupa la navegación general y resalta el destino activo, lo que facilita reconocer en qué sección está el usuario.
- El badge conecta las acciones de las tarjetas con la navegación global. En esta preparación se utilizó asistencia de IA; los commits describen hitos técnicos, no un proceso individual sin IA.
