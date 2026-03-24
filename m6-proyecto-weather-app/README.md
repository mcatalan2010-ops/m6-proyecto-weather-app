# M7-proyecto-weather-app
Esta es una app para ver el clima de la novena region de chile con vista de 6 ciudades tipicas.
Puede mostrar el clima y el detalle por ciudad para tres dias. Debido al termino de gratuidad de appweather. Pero con una suscripcion seria capaz de mostrar el clima para una mayor cantidad de dias.
Se agrega a la App de Clima un sistema básico de usuarios (registro/login) utilizando Vue, Vue Router,Firebase y Vuex para manejar el estado global de autenticación y las preferencias de cada
usuario, usando email y password.
En esta iteración el foco está en autenticación y personalización: que la aplicación “reconozca” a la persona que inicia sesión y muestre parte de la información ajustada a ese usuario.

## Objetivos
- Implementar pantallas de registro e inicio de sesión en una SPA hecha con Vue.
- Utilizar Vuex para almacenar el estado de autenticación y los datos básicos del usuario.
- Proteger secciones de la aplicación mediante rutas que requieren estar logueado.
- Ajustar parte de la interfaz según el usuario autenticado (preferencias, lugares favoritos, etc.).
- Mantener el proyecto versionado en Git/GitHub con commits descriptivos.

## Alcance
Sobre la base de la SPA en Vue (M6): 
- [x] Añadir al menos estas rutas/vistas:
    [x] /login: formulario de inicio de sesión.
    [x] /registro (opcional según diseño): formulario de creación de cuenta o alta de usuario simulado.

- [x] Definir un flujo de autenticación sencillo:
    [x] Usuario ingresa credenciales.
    [x] Si el login es correcto, se guarda la información del usuario en Vuex y la app redirige a Home (o a la última ruta visitada).
    [x] Si el login falla, se muestra un mensaje de error.
    [x] Algunas secciones deben ser “solo para usuarios autenticados”

## Requisitos Funcionales Minimos
- [x] Login:
    [x] Vista con formulario de login (correo/usuario + contraseña).
    [x] Validar caso de éxito y de error:
      [x] Éxito: guarda usuario en Vuex y redirige a Home o sección principal.
      [x] Error: muestra mensaje claro (“Usuario o contraseña incorrectos”).
- [x] Estado de usuario:
    [x] Una vez logueado, la interfaz debe mostrar algún indicio de sesión activa, por ejemplo:
      [x] Nombre del usuario en el header/navbar.
      [x] Botón de “Cerrar sesión”.
    [x] Al cerrar sesión:
      [x] Se limpia el estado de usuario en Vuex.
      [x] Se redirige a Login o Home pública.
- Personalización mínima:
  [x] Al menos una sección de la app debe depender del usuario conectado. Ejemplos:
      [x] Lista de lugares favoritos del usuario.
      [x] Preferencias de clima (unidad °C/°F, tema claro/oscuro, etc.).
  [x] Esas preferencias/favoritos deben leerse desde Vuex (no “quemadas”).
- Rutas protegidas:
  [x] Al menos una ruta (por ejemplo, /favoritos o /perfil) debe requerir que el usuario esté
logueado:
    [x] Si no está logueado y entra a esa ruta, se redirige a /login o se muestra un
mensaje de acceso restringido.

  

## Project Setup



### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```
