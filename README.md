# Chambitos

App de horarios y reservas para **Autobuses Chambitos**. Es nuestro proyecto intermodular de 2º DAM: se pueden consultar los horarios de las líneas 1 y 2, reservar plaza y llevar el billete en el móvil. También tiene una parte de administrador para ver la ocupación y gestionar los autobuses. Funciona en el móvil y en la web desde el ordenador.

## Tecnologías

- **App:** React Native con Expo SDK 57 (móvil y web)
- **API:** Spring Boot 3.4 (Java 17)
- **Base de datos:** MySQL (XAMPP en local)

## Carpetas

- `chambitos-app/` → la app (Expo)
- `chambitos-api/` → el servidor (Spring Boot)
- `prototipo/` → el prototipo en HTML y el logo
- `presentacion/` → la presentación del proyecto

## Cómo arrancarlo en local

1. Abre XAMPP y arranca **MySQL**. La base de datos `chambitos` se crea sola la primera vez, con datos de ejemplo.
2. Arranca la API:
   ```
   cd chambitos-api
   .\mvnw.cmd spring-boot:run
   ```
   Queda en http://localhost:8080
3. Arranca la app (la primera vez haz antes `npm install`):
   ```
   cd chambitos-app
   npx expo start --web
   ```
   Se abre en http://localhost:8081

O directamente haz doble clic en `arrancar.bat` (y `parar.bat` para pararlo todo).

## Probarla en un móvil Android

1. Instala **Expo Go** desde la Play Store (la app usa Expo SDK 58, el mismo que Expo Go).
2. El móvil y el PC tienen que estar en la misma red Wi-Fi.
3. Arranca MySQL y la API como arriba, y luego la app sin `--web`:
   ```
   cd chambitos-app
   npx expo start
   ```
4. Escanea el QR desde Expo Go. La app coge sola la IP del PC para hablar con la API (puerto 8080), así que no hay que tocar `src/api.js`.
5. Si el móvil no conecta, el cortafuegos de Windows tiene que dejar entrar los puertos 8080 y 8081 en redes privadas. Si la red no deja que los aparatos se vean (pasa en algunas redes de clase), usa `npx expo start --tunnel` o la API subida a AWS.

## Cuentas de prueba

| Rol | Correo | Contraseña |
|---|---|---|
| Viajero | viajero@chambitos.com | Viajero2026! |
| Administrador | admin@chambitos.com | Admin2026! |

## Despliegue en AWS

Los pasos para subirlo a AWS están en [chambitos-api/bd/GUIA-AWS.md](chambitos-api/bd/GUIA-AWS.md).
