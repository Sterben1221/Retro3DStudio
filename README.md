# Retro 3D Studio — Etapa 1

App para Android que abre modelos 3D y texturas para preparar recursos con estética de PlayStation 1 y PlayStation 2.

Esta es la **etapa 1**: una base que ya funciona de verdad.

| Función | Estado |
|---|---|
| Importar OBJ (con .mtl), GLB y glTF (con .bin) | ✅ |
| Texturas PNG, JPG, BMP, TGA (también TGA de 256 colores) | ✅ |
| Texturas incrustadas dentro de GLB | ✅ |
| Girar (1 dedo), zoom (pellizco), mover (2 dedos), reiniciar (doble toque) | ✅ |
| Vistas frontal, trasera, laterales, superior e inferior | ✅ |
| Modos sólido, wireframe y sólido + malla | ✅ |
| Filtro Nearest Neighbor (pixelado) o bilinear (suave) | ✅ |
| Cambiar la textura de todo el modelo o de un material | ✅ |
| Estadísticas: vértices, aristas, caras, triángulos | ✅ |
| Cambiar el fondo del visor | ✅ |
| Visor UV, editor de mallas, reducción de polígonos, modos PS1/PS2, exportar | ⏳ próximas etapas |

---

## 1. Conseguir el APK sin computadora (GitHub Actions)

Igual que con tu juego: GitHub compila la app por ti.

1. Crea un repositorio nuevo en GitHub, por ejemplo `retro3dstudio`.
2. Sube **todos** los archivos y carpetas de este proyecto, respetando las carpetas
   (sobre todo `.github/workflows/compilar-apk.yml`, `app/`, `gradle/`, `gradlew`).
3. Ve a la pestaña **Actions**. Aparece la tarea **Compilar APK** (tarda unos 3–5 minutos).
4. Cuando tenga la marca verde ✅, entra en ella y baja hasta **Artifacts**.
5. Descarga **Retro3DStudio-APK**. Es un .zip: dentro está `Retro3DStudio.apk`.

Si sale una ❌ roja, entra en la tarea, abre el paso que falló y copia el mensaje de error.

## 2. Instalar el APK en el teléfono

1. Abre `Retro3DStudio.apk` desde el gestor de archivos.
2. Android pedirá permiso para "instalar apps desconocidas" desde esa app: acéptalo.
3. Toca **Instalar**. Si ya tenías una versión anterior, se actualiza.

Requisitos: Android 8.0 o más nuevo y OpenGL ES 3.0 (casi cualquier teléfono de los últimos 10 años).

## 3. Compilar con Android Studio (si tienes una PC)

1. Instala [Android Studio](https://developer.android.com/studio).
2. **File → Open** y elige la carpeta `Retro3DStudio`.
3. Espera a que termine de descargar lo necesario (la primera vez tarda).
4. Conecta el teléfono con la depuración USB activada y pulsa ▶ **Run**.
   O bien **Build → Build APK(s)** para generar el APK en `app/build/outputs/apk/debug/`.

## 4. Cómo usar la app

- **Importar**: abre el selector de archivos. Puedes **marcar varios archivos a la vez**:
  - OBJ: el `.obj` + su `.mtl` + sus texturas.
  - glTF: el `.gltf` + su `.bin` + sus texturas.
  - GLB: solo el `.glb` (normalmente ya trae las texturas adentro).
  - Si eliges el modelo y **una imagen** que el modelo no menciona, esa imagen se le aplica.
- **Textura**: cambia la textura. Si el modelo tiene varios materiales te pregunta a cuál.
- **Modo**: Sólido → Wireframe → Sólido + malla.
- **Filtro**: Pixel (Nearest Neighbor, estilo PS1) o Suave (bilinear).
- **Vista**: frontal, trasera, laterales, superior, inferior o perspectiva.
- **Fondo**: cambia el color de fondo.
- **Materiales**: lista de materiales con su textura y resolución.

Gestos: 1 dedo gira · 2 dedos hacen zoom y mueven · doble toque reinicia la vista.

En la carpeta `ejemplos/` hay una caja (`caja.obj`, `caja.mtl`, `caja.png`) para probar.

---

## 5. Cómo está hecho el código (para principiantes)

Todo está escrito en **Java** y usa **OpenGL ES 3.0**, la parte de Android que dibuja 3D con la tarjeta gráfica.
No se usan librerías externas: todo el código 3D está en el proyecto, comentado en español.

```
app/src/main/
├── AndroidManifest.xml          Nombre, icono y requisitos de la app
├── res/                         Diseño de pantalla, colores, textos e icono
│   └── layout/activity_main.xml La pantalla: visor 3D + barra superior + botones
└── java/com/retro3d/studio/
    ├── MainActivity.java        La pantalla principal: botones, menús, cargar archivos
    ├── ModelView.java           El visor 3D y los gestos con los dedos
    ├── ModelRenderer.java       El dibujo con OpenGL: shaders, texturas, wireframe
    ├── OrbitCamera.java         La cámara que gira alrededor del modelo
    ├── AndroidFiles.java        Leer archivos elegidos por el usuario y abrir imágenes
    └── core/                    "Núcleo": no depende de Android
        ├── MeshData.java        Cómo se guarda un modelo en memoria
        ├── ObjLoader.java       Lector de OBJ y MTL
        ├── GltfLoader.java      Lector de glTF y GLB
        ├── TgaDecoder.java      Lector de imágenes TGA
        ├── MiniJson.java        Lector de JSON (lo usa glTF)
        └── FileResolver.java    Busca archivos extra (.mtl, .bin, texturas) por nombre
```

### El recorrido de un modelo, paso a paso

1. Tocas **Importar** → `MainActivity.pickModel()` abre el selector de Android.
2. Eliges archivos → `MainActivity.loadModel()` los lee **en un hilo aparte** (para que la app no se congele).
3. `ObjLoader` o `GltfLoader` convierten el archivo en un `MeshData`:
   - una lista de vértices (posición, normal y UV de cada uno),
   - una lista de triángulos,
   - una lista de aristas (para el wireframe),
   - los materiales y sus texturas.
4. `AndroidFiles.decodeImage()` convierte cada textura en un `Bitmap`.
5. `ModelRenderer.setModel()` recibe todo. En el siguiente cuadro, `onDrawFrame()` lo sube a la tarjeta gráfica.
6. Cada vez que mueves el dedo, `ModelView` cambia la `OrbitCamera` y pide redibujar.

### Ideas clave

- **Vértice**: un punto del modelo. Además de su posición guarda su **normal** (para la luz) y su **UV** (qué punto de la textura le toca).
- **Triángulo**: la tarjeta gráfica solo dibuja triángulos. Las caras de 4 lados se parten en 2 triángulos, pero el wireframe sigue mostrando el cuadrado original (como en Blender).
- **Shader**: un programa pequeñito que corre en la tarjeta gráfica. Hay dos: uno para el modelo sólido (textura × luz) y otro para las líneas del wireframe.
- **Nearest Neighbor**: al agrandar una textura, cada píxel se ve como un cuadradito en vez de difuminarse. Es la clave del look PS1.

---

## 6. Próximas etapas

2. **Visor UV y texturas**: ver el mapa UV sobre la textura, islas UV, mover/escalar/rotar islas, exportar el UV como PNG, ver texturas por separado.
3. **Editor de mallas**: seleccionar vértices/aristas/caras, moverlos, borrar, triangular, deshacer/rehacer.
4. **Reducción de polígonos** conservando forma y UV, con número de triángulos a elegir y comparación original/optimizado.
5. **Modos PS1 y PS2**: resolución baja configurable, vibración de vértices, texturas deformadas (affine), reducción de colores, iluminación y sombras simples, comparación lado a lado.
6. **Herramientas de textura y exportación**: redimensionar a 128×128/256×256, 256 colores, exportar OBJ/GLB/texturas, capturas de pantalla.

## Límites conocidos de esta etapa

- Los glTF/GLB comprimidos con Draco o Meshopt no se pueden abrir todavía (se muestra un aviso). Exporta sin compresión.
- Las animaciones y esqueletos se ignoran: se muestra el modelo en su pose base.
- Cada material muestra solo su textura de color (base color / map_Kd).
