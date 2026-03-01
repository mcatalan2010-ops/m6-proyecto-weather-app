# m6-proyecto-weather-app
Esta es una app para ver el clima de la novena region de chile con vista de 6 ciudades tipicas.
Puede mostrar el clima y el detalle por ciudad para tres dias. Debido al termino de gratuidad de appweather. Pero con una suscripcion seria capaz de mostrar el clima para una mayor cantidad de dias.
git
- La app pasa a ser una SPA con Vue.js
- La navegacion entre Home y Detalle debe hacerse sin recargar la pagina -> usar Vue Router
- Incluir al menos una interacción con formularios usando v-model (por ejemplo, buscar un lugar por nombre o cambiar de unidad).

## Requisitos Funcionales Minimos
- [X] Home:
  - [X] Mostrar un listado de ≥ 5 lugares con su información básica de clima.
  - [X] Permitir seleccionar un lugar (click en card, botón o enlace) para ver su detalle.
- [X] Detalle:
  - [X] Mostrar información del lugar seleccionado (nombre, clima actual).
  - [X] Mostrar el pronóstico de varios días.
  - [X] Mostrar las estadísticas de la semana calculadas en módulos anteriores (min,
max, promedio, etc.).
- [X] Interaccion:
  - [X] Incluir al menos una interacción con formularios usando v-model (por ejemplo, buscar un lugar por nombre o cambiar de unidad).
- [x] Navegacion:
  - [X] La app debe tener rutas diferenciadas para Home y Detalle, manejadas por Vue
Router.
  - [X] Debe ser posible volver desde el Detalle al Home (link, botón, etc.).

  

## Project Setup



### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```
