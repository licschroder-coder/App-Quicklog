# Quick-Log · App de logueo geológico (Windows + Android)

Misma interfaz del prototipo, empaquetada con **Tauri 2**:

- **Windows:** instalador `.msi` y `.exe` (Windows 10/11).
- **Android:** `.apk` para tablet o celular (Android 7 o superior).
- **Funciona sin internet.** Cada pozo se guarda como un archivo en el propio equipo.
- **Excel:** importa y exporta con el formato de la planilla Quick-Log (Litología, Alteración, Mineralización, Estructuras, Geotécnicos, Códigos).

```
quicklog-app/
├─ src/                     Interfaz (HTML + JS). Acá se cambia el diseño y la lógica.
│  └─ index.html
├─ src-tauri/               Parte nativa (Rust) y configuración
│  ├─ src/lib.rs            Guardado de pozos en archivos
│  ├─ tauri.conf.json       Nombre, versión, identificador e instaladores
│  ├─ capabilities/         Permisos (diálogo de guardar, escritura de archivos)
│  └─ icons/                Íconos
├─ app-icon.png             Ícono base (1024×1024), se puede reemplazar
├─ scripts/copy-vendor.js   Copia la librería de Excel para uso offline
└─ .github/workflows/       Compilación automática en la nube (opcional)
```

---

## Opción A: compilar en la nube con GitHub (sin instalar nada)

La forma más simple si no querés instalar herramientas de programación.

1. Creá una cuenta en github.com y un repositorio nuevo (puede ser **privado**).
2. Subí todo el contenido de esta carpeta. Desde la web sirve "Add file → Upload files"; arrastrá también la carpeta oculta `.github`.
3. Entrá a la pestaña **Actions**, elegí **Compilar Quick-Log** y tocá **Run workflow**.
4. En unos 15–25 minutos, abajo de la ejecución aparecen dos descargas:
   - **QuickLog-Windows:** el `.msi` y el `.exe`.
   - **QuickLog-Android:** el `.apk`.

El APK que sale de acá es de **prueba** (firmado con clave de depuración) y está compilado para tablets/celulares ARM de 64 bits, que son casi todos los actuales. Sirve para instalar y usar en el equipo de campo. Para distribuirlo formalmente, mirá la sección "APK firmado" más abajo.

---

## Opción B: compilar en tu PC con Windows

### 1. Instalar herramientas (una sola vez)

| Herramienta | Dónde | Notas |
|---|---|---|
| Node.js 20 o superior (LTS) | nodejs.org | Instalación por defecto |
| Visual Studio Build Tools | visualstudio.microsoft.com/visual-cpp-build-tools | Marcar **"Desarrollo para el escritorio con C++"** |
| Rust | rustup.rs | Ejecutar `rustup-init.exe`, opción por defecto (MSVC) |
| WebView2 | Ya viene con Windows 10/11 | Solo si falta: developer.microsoft.com/microsoft-edge/webview2 |

Reiniciá la PC después de instalar.

### 2. Instalar dependencias del proyecto

Abrí **PowerShell** en la carpeta del proyecto:

```powershell
npm install
```

### 3. Probar la app

```powershell
npm run dev
```

La primera vez tarda varios minutos porque compila Rust; después es rápido.

### 4. Generar el instalador

```powershell
npm run build
```

Los instaladores quedan en:

```
src-tauri\target\release\bundle\msi\Quick-Log_0.1.0_x64_es-ES.msi
src-tauri\target\release\bundle\nsis\Quick-Log_0.1.0_x64-setup.exe
```

El `.exe` instala sin pedir permisos de administrador. El `.msi` es mejor si TI lo distribuye en varias PCs.

---

## Compilar Android en tu PC

### 1. Instalar Android Studio y componentes

1. Instalar **Android Studio** (developer.android.com/studio).
2. Abrí **More Actions → SDK Manager**:
   - En **SDK Platforms**, marcá **Android 14 (API 34)**.
   - En **SDK Tools**, marcá **Android SDK Build-Tools**, **NDK (Side by side)**, **Android SDK Command-line Tools** y **Android SDK Platform-Tools**.
3. Variables de entorno: en Windows, buscar "Editar las variables de entorno del sistema" → Variables de entorno → Nueva (de usuario):

| Variable | Valor típico |
|---|---|
| `JAVA_HOME` | `C:\Program Files\Android\Android Studio\jbr` |
| `ANDROID_HOME` | `C:\Users\TU_USUARIO\AppData\Local\Android\Sdk` |
| `NDK_HOME` | `%ANDROID_HOME%\ndk\<versión instalada>` |

4. Agregar los destinos Android a Rust (PowerShell):

```powershell
rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
```

### 2. Inicializar Android (una sola vez)

```powershell
npm run android:init
npm run icons
```

### 3. Probar en una tablet conectada por USB

Activar **Opciones de desarrollador → Depuración USB** en la tablet y conectarla:

```powershell
npm run android:dev
```

### 4. Generar el APK

```powershell
npm run android:apk-debug        # APK de prueba, instalable directo
npm run android:apk              # APK de producción (hay que firmarlo, ver abajo)
```

Los APK quedan en `src-tauri\gen\android\app\build\outputs\apk\`. Para instalarlo, pasalo a la tablet y abrilo. Android va a pedir permitir "instalar apps de origen desconocido".

### APK firmado (producción)

Para un APK de producción hace falta una clave propia. Crearla una vez y **guardarla bien**: sin ella no vas a poder publicar actualizaciones.

```powershell
keytool -genkey -v -keystore quicklog.jks -keyalg RSA -keysize 2048 -validity 10000 -alias quicklog
```

Después seguí la guía oficial "Android Code Signing" en v2.tauri.app/distribute/sign/android. Indica qué agregar en `src-tauri/gen/android/app/build.gradle.kts`. Nunca subas el archivo `.jks` a GitHub (ya está en `.gitignore`).

---

## Dónde se guardan los datos

| Sistema | Carpeta |
|---|---|
| Windows | `%APPDATA%\com.quicklog.geologia\holes\` (un `.json` por pozo) |
| Android | Almacenamiento interno de la app (se borra si se desinstala) |

Al borrar un pozo desde la app, el archivo se mueve a la carpeta `papelera\`, no se elimina.

**Respaldo:** usá **Exportar Excel** al final de cada turno. Ese Excel es el respaldo y la forma de consolidar el trabajo de varios loggers: cada uno exporta, y los Excel se importan en la PC central.

---

## Personalizar

- **Nombre / versión / identificador:** en `src-tauri/tauri.conf.json`. Cambiá `identifier` (por ejemplo `com.tuempresa.quicklog`) **antes** de la primera instalación en campo; después no conviene cambiarlo.
- **Ícono:** reemplazá `app-icon.png` (cuadrado, 1024×1024) y corré `npm run icons`.
- **Códigos:** se editan desde la app (botón **Códigos**). Para cambiar los de fábrica, editá `DEF_CODES` en `src/index.html`.
- **Colores de unidades y alteraciones:** constantes `UCOL`, `ACOL`, `MCOL` en `src/index.html`.

## Próximas mejoras sugeridas

1. **Sincronización entre equipos** con un servidor central (por ejemplo Supabase o PocketBase), para no consolidar a mano.
2. **Fotos de cajas de testigo** asociadas a cada intervalo.
3. **Usuarios con contraseña** y registro de quién modificó cada intervalo.
4. **Tablas nuevas:** RQD y recuperación (geotecnia), muestras y QA/QC, densidad.

## Problemas comunes

| Síntoma | Solución |
|---|---|
| `npm install` falla en `xlsx` | Revisá la conexión; la librería se baja de cdn.sheetjs.com |
| `link.exe not found` | Falta "Desarrollo para el escritorio con C++" en Build Tools |
| `NDK not found` / `JAVA_HOME` | Revisá las variables de entorno y reabrí PowerShell |
| El Excel exportado no aparece en Android | Elegí la carpeta **Descargas** o **Documentos** en el diálogo de guardar |
