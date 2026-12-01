# The Coffee House — Android app

Aplicación Android para explorar productos de una cafetería y gestionar pedidos desde el móvil. Es un proyecto académico desarrollado en Kotlin.

## Funcionalidades

- Registro e inicio de sesión de clientes.
- Catálogo por categorías (café, té y pasteles).
- Carrito de compras y envío de pedidos.
- Historial de compras.
- Comunicación con una API REST mediante Retrofit y OkHttp.

## Tecnologías

- Kotlin y Android SDK 34
- AndroidX y Material Components
- Retrofit, OkHttp y Gson

## Requisitos

- Android Studio con Android SDK 34.
- Emulador o dispositivo con Android 14 o posterior (el `minSdk` configurado es 34).
- Servicio backend disponible para las operaciones de clientes, productos, pedidos e historial.

## Ejecutar

1. Clona este repositorio y ábrelo en Android Studio.
2. Espera a que Gradle sincronice las dependencias.
3. Configura la URL base del servicio REST para que el emulador o dispositivo pueda alcanzarlo.
4. Ejecuta el módulo `app` en un emulador o dispositivo compatible.

El backend del proyecto está en [BackEnd - The Coffee House](https://github.com/Fer140421/BackEnd---THE-COFFE-HOUSE).

## API utilizada

La aplicación consume rutas para registro e inicio de sesión, consulta de productos por categoría, creación de pedidos e historial de compras.

## Estructura

- `app/src/main/java/`: pantallas, modelos, adaptadores y cliente de API.
- `app/src/main/res/`: recursos Android y layouts.
- `app/build.gradle.kts`: configuración del módulo y dependencias.

## Seguridad

No guardes contraseñas, tokens ni credenciales reales en el código. Usa configuración local para las URL o secretos necesarios.