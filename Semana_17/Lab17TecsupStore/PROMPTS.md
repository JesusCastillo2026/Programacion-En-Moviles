# Prompts de la mejora asistida por IA

## Prompt 1 · Revisar la continuidad del proyecto

> Revisa la guía del examen y el repositorio de Programación en Móviles. Ubica la TECSUP Store de la Semana 06 y úsala como base para la entrega de Semana 17. Implementa el menú contextual por producto y el Navigation Drawer requerido, con navegación funcional y una estructura clara.

## Prompt 2 · Conectar Favoritos con el drawer

> En la rama mejora-ia, agrega un badge numérico en el ítem Favoritos del Navigation Drawer. El número debe reflejar los productos marcados desde el DropdownMenu de cada tarjeta. Mantén un único estado compartido, evita duplicados y permite quitar un favorito para que el conteo se actualice.

## Prompt 3 · Revisar consistencia y documentación

> Revisa la aplicación para que los destinos del drawer abran sus pantallas, las tarjetas usen callbacks para sus acciones, y el README documente cómo ejecutar y comprobar la mejora. Explica cualquier ajuste necesario en el código.

## Revisión aplicada

- Se mantuvo el conjunto de identificadores favoritos en `StoreState`, elevado por encima de tarjetas, pantalla Favoritos y drawer.
- El badge se calcula a partir de productos existentes que están en ese conjunto, por lo que no necesita un contador duplicado.
- Marcar y desmarcar actualiza el mismo estado observado por el drawer.
- La rama `mejora-ia` preexistía y tenía historial de otras semanas. Se conservó ese historial y se añadió la entrega aquí sin reescribir ni forzar la rama.
