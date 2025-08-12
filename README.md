# AppBooks 📚✨

> Una app Android moderna para **explorar, subir y leer libros (PDF)** con **autenticación**, **sincronización en la nube** y **UI 100% Jetpack Compose**.

AppBooks combina lo mejor del ecosistema Android actual: **Compose**, **Hilt**, **Navigation**, **Firebase** (Auth, Firestore/Realtime Database, Storage), **Cloudinary** para media y **un visor PDF** integrado. Ideal como base para proyectos educativos, bibliotecas digitales o catálogos de documentos.

---

## ✨ Características

- 🔐 **Autenticación**: inicio de sesión con **Google** (Firebase Auth).
- ☁️ **Sincronización en la nube**: datos de libros y usuarios en **Firebase** (Firestore y/o Realtime Database).
- 🗂️ **Subida/descarga** de archivos a **Firebase Storage** y **gestión de media** con **Cloudinary** (miniaturas, optimizaciones).
- 📄 **Lector PDF in‑app** (sin salir de la app).
- 🧭 **Navegación** con **Navigation Compose**.
- ⚡ **DI con Hilt**, **Kotlin coroutines/Flow**, arquitectura **MVVM**.
- 🎨 **Material 3 + Compose**: UI moderna, accesible y responsiva.
- 🖼️ **Carga de imágenes** con **Coil** (portadas, autores, etc.).

---

## 🧱 Stack técnico

- **Lenguaje**: Kotlin (JDK 17)
- **UI**: Jetpack Compose (Material 3)
- **DI**: Hilt
- **Navegación**: Navigation Compose
- **Imágenes**: Coil
- **Backend as a Service**: Firebase (Auth, Firestore/Realtime Database, Storage)
- **Media**: Cloudinary Android SDK
- **PDF**: `android-pdf-viewer` (fork activo `com.github.mhiew`)
- **Build**: Gradle (Kotlin DSL), AGP reciente

---

## 🧭 Arquitectura (alto nivel)

```mermaid
flowchart TD
    UI[Compose UI] --> VM[ViewModel (MVVM)]
    VM --> Repo[Repository]
    Repo -->|Auth/DB/Storage| Firebase[(Firebase)]
    Repo -->|Media| Cloudinary[(Cloudinary)]
    UI --> Nav[Navigation]
    VM --> DI[Hilt DI]
```
- **UI** desacoplada de la lógica (VM).
- **Repositorios** como capa de acceso a datos (Firebase / Cloudinary).
- **Inyección** de dependencias con **Hilt**.

---

## 🚀 Empezar

### 1) Requisitos
- **Android Studio Jellyfish** (o más reciente)
- **JDK 17** (en *Settings → Build Tools → Gradle → Gradle JDK*)
- **Emulador ARM64** o **dispositivo físico** (recomendado)

### 2) Clonar el repo
```bash
git clone https://github.com/ajoca/AppBooks.git
cd AppBooks
```

### 3) Configurar Firebase
1. Crea un proyecto en [Firebase Console](https://console.firebase.google.com/).
2. Agrega una app Android con `applicationId` **com.program.bookss**.
3. Descarga **`google-services.json`** y colócalo en **`app/google-services.json`** *(no lo subas al repo)*.
4. Habilita:
   - **Authentication → Sign‑in method → Google**
   - **Firestore** (o **Realtime Database**, según uses)
   - **Storage**

> El repo ignora `app/google-services.json` por seguridad.

### 4) Configurar Cloudinary
En tu `Application` o en tu `MainActivity` (onCreate):

```kotlin
import com.cloudinary.android.MediaManager

val cloudConfig = hashMapOf(
    "cloud_name" to "TU_CLOUD_NAME" // 👉 configura el tuyo
)
MediaManager.init(applicationContext, cloudConfig)
```

> No expongas **API Key/Secret** en el cliente. Para cargas autenticadas seguras, usa reglas de Firebase Storage o un backend propio.

### 5) Sincronizar y ejecutar
- Abre el proyecto en Android Studio.
- **Sync Project with Gradle Files**.
- Selecciona tu **AVD ARM64** o tu **dispositivo físico**.
- **Run ▶**.

---

## 🛠️ Configuración de build (resumen)

- **Gradle / Kotlin DSL** con:
  - **JDK 17**
  - **Compose** habilitado
  - **Hilt** + `kapt`
  - **JitPack** agregado en `settings.gradle` (para el PDF viewer)

**Dependencias clave:**
```kotlin
// PDF Viewer (JitPack)
implementation("com.github.mhiew:android-pdf-viewer:3.2.0-beta.1")

// Cloudinary Android (Maven Central)
implementation("com.cloudinary:cloudinary-android:2.5.0")
```

**AndroidX/Jetifier** en `gradle.properties`:
```
android.useAndroidX=true
android.enableJetifier=true
```

---

## 🧪 Flujo típico en la app

1. **Login con Google** → se crea/recupera el perfil del usuario en Firebase.
2. **Listar libros** → consulta a Firestore/Realtime Database; carga de portadas con Coil.
3. **Subir libro** → metadata a Firestore + archivo a Storage/Cloudinary.
4. **Leer libro** → abre el **PDF viewer** integrado.
5. **Sincronización** → cambios reflejados en tiempo real según el backend.

---

## 📁 Estructura (orientativa)

```
app/
  src/main/
    java/com/program/bookss/
      di/            # Módulos Hilt
      data/          # Repositorios, fuentes de datos
      domain/        # Modelos y casos de uso (si aplica)
      ui/            # Pantallas Compose, estados, eventos
      nav/           # Gráfica de navegación
      util/          # Helpers, extensiones
    res/
      values/
      drawable/
      ...
```

---

## 🧩 Snippets útiles

**Abrir un PDF (ejemplo básico):**
```kotlin
// Con un archivo local/Uri, integra el PDFView con AndroidView (Compose)
AndroidView(
    factory = { context ->
        com.github.barteksc.pdfviewer.PDFView(context, null)
    },
    update = { pdfView ->
        pdfView.fromUri(uri)          // tu Uri de PDF
            .enableSwipe(true)
            .swipeHorizontal(false)
            .load()
    }
)
```

**Cargar imagen de portada con Coil:**
```kotlin
Image(
    painter = rememberAsyncImagePainter(model = portadaUrl),
    contentDescription = null
)
```

---

## 🧯 Troubleshooting

- **KAPT / IllegalAccessError con JDK 21**  
  Usa **JDK 17** (Android Studio → Gradle JDK = Embedded JDK/JDK17).

- **“Duplicate class … com.android.support”**  
  Asegúrate de usar AndroidX y Jetifier; excluye `com.android.support`:
  ```kotlin
  configurations.all { exclude(group = "com.android.support") }
  ```

- **No corre en emulador x86/x86_64**  
  Crea un **AVD ARM64 (arm64‑v8a)** desde *Device Manager*.

- **No resuelven dependencias del visor PDF**  
  Agrega **JitPack** en `settings.gradle`:
  ```kotlin
  dependencyResolutionManagement {
      repositories {
          google()
          mavenCentral()
          maven { url = uri("https://jitpack.io") }
      }
  }
  ```

---

## 🗺️ Roadmap

- [ ] Búsqueda y filtrado avanzado (autor, género, etiquetas)
- [ ] Marcar como favorito/leer más tarde
- [ ] Progreso de lectura y notas
- [ ] Modo offline (cache de libros recientes)
- [ ] Theming dinámico (Material You)
- [ ] Pruebas UI (Compose Testing) y unitarias

---

## 🤝 Contribuir

¡Los PRs son bienvenidos!
1. Haz un fork
2. Crea una rama `feature/tu-feature`
3. Abre un PR describiendo cambios y pruebas

---

## 🔒 Seguridad

- No subas `google-services.json` ni keystores (`.jks`).
- No incluyas llaves secretas en el cliente.
- Revisa reglas de **Firebase Security** antes de ir a producción.

---

## 📄 Licencia

Este repositorio **no incluye licencia**. Si quieres abrirlo como open source, agrega una (p. ej., MIT/Apache-2.0) en `LICENSE`.

---

## 💬 Contacto

Si te sirve como base o tenés dudas/mejoras, ¡abrí un issue o PR! 🙌
