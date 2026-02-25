# De página web a app móvil
### Guía paso a paso — Lista de Tareas con Ionic

---

## Paso 0 — Descarga el proyecto en tu ordenador

> **¿Qué es GitHub?** Es una web donde los programadores guardan su código para poder compartirlo. El proyecto de la app ya está subido ahí. Solo tienes que "descargarlo" con un comando, y eso se llama **clonar**.

Sigue estos pasos exactamente en orden:

### 0.1 — Instala Git

Git es la herramienta que permite descargar el proyecto desde GitHub.

1. Entra en **[git-scm.com/download/win](https://git-scm.com/download/win)**
2. Se descarga el instalador automáticamente
3. Ejecútalo y deja **todo en los valores por defecto** (pulsa "Next" en todo)
4. Al terminar, cierra y vuelve a abrir VS Code

### 0.2 — Descarga el proyecto

1. Crea una carpeta en tu ordenador donde quieras guardar el proyecto (por ejemplo en `Documentos`)
2. En VS Code, abre esa carpeta: menú **File → Open Folder...**
3. Abre el terminal de VS Code: menú **Terminal → New Terminal**
4. Escribe exactamente este comando y pulsa Enter:

```bash
git clone https://github.com/goncazasa/app-lista-tareas-ionic.git
```

5. Verás cómo se descarga todo el proyecto. Al terminar aparece algo como:
   ```
   Cloning into 'app-lista-tareas-ionic'...
   done.
   ```

### 0.3 — Entra en la carpeta del proyecto

Escribe este comando y pulsa Enter:

```bash
cd app-lista-tareas-ionic
```

### 0.4 — Instala las herramientas del proyecto

```bash
npm install
```

Esto descarga las herramientas que necesita el proyecto (puede tardar 1-2 minutos). Al terminar ya puedes seguir con el resto de la guía.

> **¿Qué acabas de hacer?** Has descargado una copia exacta del proyecto en tu ordenador. A partir de aquí puedes modificarlo como quieras: los cambios solo afectan a tu copia.

---

## Antes de empezar: ¿qué necesitas tener instalado?

| Herramienta | Para qué sirve | Dónde descargarlo |
|---|---|---|
| VS Code | Editor de código | code.visualstudio.com |
| Extensión Live Server | Servir la app localmente | Buscarlo dentro de VS Code |
| Chrome o Edge | Probar la app | Ya lo tienes |
| Node.js | Motor para herramientas JS | nodejs.org → botón LTS |

Para instalar Live Server: abre VS Code → haz clic en el icono de extensiones (cuadrados de la izquierda) → busca "Live Server" → Instalar.

---

## Estructura de archivos del proyecto

```
lista-tareas/
├── www/                      ← carpeta con los archivos web (aquí trabajas tú)
│   ├── index.html            ← la app completa (HTML + CSS + JS)
│   ├── manifest.json         ← configuración de la PWA
│   ├── service-worker.js     ← permite funcionar sin internet
│   ├── icon-192.png          ← icono pequeño (lo creas tú)
│   └── icon-512.png          ← icono grande (lo creas tú)
├── capacitor.config.json     ← configuración de Capacitor
├── package.json              ← lista de herramientas instaladas
└── android/                  ← generado por Capacitor (no tocar)
```

> **Regla sencilla:** todo lo que editas tú va dentro de `www/`. El resto de archivos en la raíz son configuración de Capacitor y no los tocas.

---

# CAMINO 1 — PWA (Progressive Web App)

**Qué es:** tu app web que se puede instalar en el móvil como si fuera una app real. No pasa por ninguna tienda de aplicaciones.

**Lo que necesitas:** solo VS Code con Live Server. Nada más.

---

## Paso 1 — Probar la app en el ordenador

1. Abre la carpeta `lista-tareas` en VS Code
2. Haz clic derecho sobre `www/index.html`
3. Elige **"Open with Live Server"**
4. El navegador se abre en `http://127.0.0.1:5500/lista-tareas/`
5. Deberías ver la app funcionando

> Si no aparece la opción "Open with Live Server", instala la extensión primero (ver arriba).

---

## Paso 2 — Probar en el móvil (misma red Wi-Fi)

1. Asegúrate de que el móvil y el ordenador estén en la misma red Wi-Fi
2. En Windows, abre el terminal (tecla Windows + R → escribe `cmd` → Enter)
3. Escribe este comando y pulsa Enter:
   ```
   ipconfig
   ```
4. Busca la línea que dice **"Dirección IPv4"** — será algo como `192.168.1.XX`
5. En Chrome de tu móvil, entra en:
   ```
   http://192.168.1.XX:5500/lista-tareas/
   ```
   (reemplaza XX con los números que has encontrado)
6. La app debería abrirse en el móvil

---

## Paso 3 — Instalarla en el móvil

**En Android (Chrome):**
1. Cuando entres en la app, Chrome muestra un banner abajo: "Añadir a pantalla de inicio"
2. Pulsa ese banner y confirma
3. Si no aparece el banner: pulsa los tres puntos (arriba a la derecha) → "Añadir a pantalla de inicio"
4. La app aparece en tu pantalla como cualquier app instalada

**En iPhone (Safari):**
1. Abre la URL en Safari (no en Chrome)
2. Pulsa el botón de compartir (cuadrado con flecha hacia arriba)
3. Elige "Añadir a pantalla de inicio"
4. Escribe un nombre y pulsa "Añadir"

---

## Paso 4 — Añadir el icono (opcional pero recomendado)

Sin icono la app se instala igualmente, pero con un icono genérico. Para poner tu propio icono:

1. Crea una imagen cuadrada (puedes usar Paint, Canva o cualquier editor)
2. Guarda una versión de 192×192 píxeles como `icon-192.png` en la carpeta `lista-tareas/`
3. Guarda otra versión de 512×512 píxeles como `icon-512.png` en la misma carpeta
4. Listo — la próxima vez que alguien instale la app verá tu icono

---

## Qué hace cada archivo de la PWA

**manifest.json** — es el "documento de identidad" de la app. Le dice al móvil el nombre, el icono, el color y cómo mostrarla.

**service-worker.js** — es un guardián que vive en segundo plano. Guarda una copia de la app para que funcione aunque no haya internet. Solo se activa cuando la app se sirve desde un servidor (por eso necesitamos Live Server).

---

# CAMINO 2 — APK para Android con Capacitor

**Qué es:** Capacitor toma tu código HTML/CSS/JS y lo mete dentro de una app Android real. Genera un archivo `.apk` que puedes instalar en cualquier móvil Android o subir a Google Play.

**Lo que necesitas instalar:**
- Node.js (ya instalado si has seguido el paso inicial)
- Android Studio

---

## Paso 1 — Instalar Android Studio

1. Entra en `developer.android.com/studio`
2. Descarga Android Studio (ocupa aproximadamente 1 GB)
3. Ejecuta el instalador y deja todo en los valores por defecto
4. Al terminar, abre Android Studio una vez para que descargue el SDK de Android (puede tardar varios minutos)
5. Cierra Android Studio cuando termine

---

## Paso 2 — Configurar la variable ANDROID_HOME (solo una vez)

Capacitor necesita saber dónde está instalado Android Studio.

1. En Windows, busca "Variables de entorno" en el menú Inicio
2. Haz clic en "Editar las variables de entorno del sistema"
3. Haz clic en "Variables de entorno..."
4. En "Variables del sistema", haz clic en "Nueva..."
5. Nombre de la variable: `ANDROID_HOME`
6. Valor: `C:\Users\TU_USUARIO\AppData\Local\Android\Sdk`
   (reemplaza TU_USUARIO con tu nombre de usuario de Windows — **no** apuntes a Android Studio)
7. Acepta en todo

> **Nota:** `C:\Program Files\Android\Android Studio` es el programa. `C:\Users\TU_USUARIO\AppData\Local\Android\Sdk` son las herramientas. `ANDROID_HOME` siempre apunta a las herramientas (Sdk).

---

## Paso 3 — Añadir la plataforma Android (solo una vez)

Abre el terminal de VS Code dentro de la carpeta `lista-tareas/` y ejecuta:

```bash
npx cap add android
```

Esto crea una carpeta `android/` con todo el proyecto Android dentro.
No modifiques esa carpeta a mano.

---

## Paso 4 — Cada vez que cambias tu código

Cuando modificas `www/index.html` u otros archivos dentro de `www/`, ejecuta:

```bash
npx cap copy
```

Esto sincroniza tu código web con el proyecto Android.

---

## Paso 5 — Generar el APK

```bash
npx cap open android
```

Android Studio se abre con tu proyecto. Espera a que termine de indexar (barra de progreso abajo). Luego:

**Para probar en un emulador (móvil virtual):**
1. Arriba a la derecha, haz clic en el menú de dispositivos
2. Elige un emulador (o crea uno con "Device Manager")
3. Pulsa el botón ▶ verde
4. La app se instala y se abre en el emulador

**Para generar el archivo .apk:**
1. Menú **Build** → **Build Bundle(s)/APK(s)** → **Build APK(s)**
2. Espera a que termine (puede tardar varios minutos)
3. Aparece un aviso abajo: "APK(s) generated" con un enlace "locate"
4. Haz clic en "locate" — se abre la carpeta con el archivo `app-debug.apk`

---

## Paso 6 — Instalar el APK en un móvil real

**Opción A — Por cable USB:**
1. Conecta el móvil con el cable USB
2. En el móvil, activa "Depuración USB" (Ajustes → Acerca del teléfono → pulsa 7 veces el número de compilación → vuelve a Ajustes → Opciones de desarrollador → Depuración USB)
3. En Android Studio, selecciona tu móvil en el menú de dispositivos
4. Pulsa ▶ — se instala directamente en el móvil

**Opción B — Compartiendo el archivo .apk:**
1. Envía el archivo `app-debug.apk` al móvil (por WhatsApp, Google Drive, cable, etc.)
2. En el móvil, abre el archivo
3. Si aparece un aviso de seguridad, habilita "Instalar desde fuentes desconocidas" y confirma
4. La app se instala

---

## Flujo de trabajo resumido

```
Modificas www/index.html
        │
        ▼
   npx cap copy          ← sincronizas los cambios
        │
        ▼
 npx cap open android    ← abres Android Studio
        │
        ▼
Build → Build APK(s)     ← generas el .apk
        │
        ▼
  app-debug.apk          ← instalas en el móvil
```

---

## Diferencias entre los dos caminos

| | PWA (Camino 1) | APK Android (Camino 2) |
|---|---|---|
| ¿Qué necesito instalar? | Solo Live Server | Android Studio (~1 GB) |
| ¿Aparece en Google Play? | No | Sí (con cuenta de desarrollador) |
| ¿Funciona en iPhone? | Sí | No (necesitarías Mac + Xcode) |
| ¿Accede a la cámara/GPS? | Limitado | Completo |
| ¿Funciona sin internet? | Sí (con service worker) | Sí |
| Tiempo para empezar | 5 minutos | 30-60 minutos (instalación) |

---

## Errores frecuentes y soluciones

**"No puedo acceder desde el móvil"**
→ Verifica que el móvil y el ordenador estén en la misma red Wi-Fi. Comprueba que la IP sea correcta.

**"No aparece la opción de instalar en Android"**
→ Solo aparece si la app se sirve con Live Server (no abriendo el archivo directamente). Comprueba que la URL empiece con `http://` y no con `file://`.

**"npx cap add android falla"**
→ Verifica que Node.js esté instalado: abre el terminal y escribe `node --version`. Debe mostrar un número de versión.

**"Android Studio no encuentra el proyecto"**
→ Asegúrate de haber ejecutado `npx cap add android` antes de `npx cap open android`.

**"El APK se instala pero la app no carga"**
→ Ejecuta `npx cap copy` antes de generar el APK para asegurarte de que el código está actualizado.

**"webDir is not a valid value" o error al hacer cap copy**
→ Asegúrate de que `capacitor.config.json` tenga `"webDir": "www"` y de que la carpeta `www/` exista con `index.html` dentro.
