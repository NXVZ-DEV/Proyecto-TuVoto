# TuVoto - Aplicación iOS (SwiftUI)

**TuVoto** es una aplicación móvil nativa para iOS desarrollada con **SwiftUI**. Su objetivo principal es empoderar a los ciudadanos proporcionando información centralizada, transparente y accesible sobre procesos electorales, perfiles de candidatos y estadísticas relevantes, fomentando así un voto informado.

## 🚀 Características Principales

- **Autenticación Segura (Firebase):** Los usuarios pueden registrarse e iniciar sesión de forma segura utilizando correo electrónico y contraseña, o mediante integraciones de terceros como **Google Sign-In** y **Facebook Login**.
- **Perfiles de Candidatos:** Explora información detallada de los distintos candidatos políticos, incluyendo sus antecedentes y propuestas principales (`DetalleCandidatoView`).
- **Estadísticas y Datos:** Visualización de estadísticas y tendencias electorales en tiempo real para mantener al usuario informado sobre el panorama político (`EstadisticaVistaView`).
- **Calendario Electoral:** Un calendario integrado para que los usuarios puedan hacer seguimiento de las fechas clave, debates y días de votación (`CalendarView`).
- **Gestión de Perfil de Usuario:** Los usuarios tienen una sección dedicada para gestionar su cuenta y editar su información personal (`PerfilUserView`, `EditarPerfilView`).
- **Datos en Tiempo Real:** La aplicación consume APIs externas (`Consumo_Api`) para garantizar que la información de los candidatos y las estadísticas estén siempre actualizadas.

## 🛠️ Tecnologías Utilizadas

- **Lenguaje:** Swift
- **Framework UI:** SwiftUI
- **Backend as a Service (BaaS):** Firebase (Authentication, Core)
- **SDKs de Terceros:** 
  - Google Sign-In SDK
  - Facebook SDK (FBSDKCoreKit)
- **Arquitectura:** MVVM (Model-View-ViewModel) para una clara separación de la lógica de negocio y la interfaz de usuario.

## 📂 Estructura del Proyecto

El proyecto está organizado de manera modular siguiendo el patrón MVVM:

- **/View:** Contiene todas las pantallas e interfaces de usuario desarrolladas en SwiftUI (ej. `HomeView`, `ConsultasView`, pantallas de login/registro).
- **/ViewModel:** Archivos encargados de la lógica de presentación y de conectar la vista con los datos y servicios externos (ej. `FirebaseViewModel`).
- **/models:** Definición de las estructuras de datos clave utilizadas en la aplicación (ej. `CandidatosModel`, `UserModel`).

## ⚙️ Requisitos de Instalación

Para compilar y ejecutar este proyecto de manera local, necesitarás:

1. **macOS** ejecutando la última versión.
2. **Xcode 14** o superior.
3. Un archivo `GoogleService-Info.plist` válido. Asegúrate de generar este archivo desde la consola de Firebase y colocarlo en el directorio correspondiente del proyecto (`/Protitpo final/`) para que los servicios de autenticación funcionen correctamente.
4. **CocoaPods / Swift Package Manager:** Asegúrate de resolver las dependencias de Firebase, Google Sign-In y Facebook SDK antes de compilar.

## 📲 Cómo Ejecutar el Proyecto

1. Clona o descarga el repositorio en tu máquina local.
2. Abre el archivo `.xcodeproj` o `.xcworkspace` (si usas CocoaPods) usando Xcode.
3. Asegúrate de que el archivo `GoogleService-Info.plist` esté configurado correctamente con las credenciales de tu proyecto de Firebase.
4. Selecciona un simulador de iPhone o conecta un dispositivo físico.
5. Presiona **Run** (`Cmd + R`) para compilar y ejecutar la aplicación.

---
*Desarrollado para fomentar la participación cívica y el voto informado.*
