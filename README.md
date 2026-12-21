# ALMR-Liddell (`v0.8.0-beta`)

Un port nativo ARM64 para Android de *Alice: Madness Returns*, impulsado por recompilación estática de Xbox 360 mediante ReXGlue y renderizado Vulkan a través de Renut. Llevando el País de las Maravillas a Android.

> **Aviso legal:** Este repositorio no incluye ni distribuye archivos, texturas, audio ni recursos con derechos de autor. Debes aportar los archivos extraídos de tu propia copia legal del juego.

---

## Requisitos recomendados
- **Sistema operativo:** Android 10 o superior con soporte para **Vulkan 1.1+**.
- **Procesador / GPU:** Qualcomm Snapdragon con GPU **Adreno** (incluye un driver Mesa Turnip integrado; también permite importar un driver `.so` personalizado o usar el driver Vulkan del sistema).
- **Almacenamiento:** ~8 GB de espacio libre para los archivos del juego (`.iso` o carpeta `.xex` extraída) y la caché local de pipelines.

---

## Guía detallada de instalación y configuración

### Paso 1: Descargar e instalar el APK
1. Ve a la sección **Releases** de este repositorio y descarga **`ALMR-Liddell-v0.2.0-beta.apk`**.
2. Instala el APK en tu dispositivo Android (habilita *"Instalar aplicaciones desconocidas"* si el sistema lo solicita).

> **Si vienes de `v0.1.0-beta` (importante para no perder tus partidas):**
> A partir de `v0.2.0-beta`, el proyecto utiliza una firma digital permanente de lanzamiento para que futuras actualizaciones se instalen encima sin borrar datos. Como `v0.1.0-beta` usaba firma de pruebas, Android pedirá desinstalarla **esta única vez**:
> 1. Antes de desinstalar `v0.1.0-beta`, abre tu gestor de archivos (por ejemplo, *ZArchiver*) y copia las carpetas `user` (partidas guardadas) y `cache` desde `Android/data/com.alice.android/files/` hacia `Descargas`.
> 2. Desinstala `v0.1.0-beta` e instala `v0.2.0-beta`.
> 3. Abre el nuevo lanzador una vez, ciérralo y mueve tus carpetas `user` y `cache` de vuelta dentro de `Android/data/com.alice.android/files/`.

---

### Paso 2: Cargar los archivos del juego (3 métodos disponibles)
Gracias al nuevo selector de archivos y carpetas externas, ya no es obligatorio acceder a la carpeta restringida `Android/data/`. Elige el método que prefieras:

#### Método A: Cargar carpeta extraída (`.xex`) desde `Descargas` o tarjeta SD *(Recomendado)*
1. Copia la carpeta extraída de tu copia legal de Xbox 360 (la que contiene el archivo **`Default.xex`** junto con las carpetas `AliceGame`, `Binaries` y `Engine`) a cualquier ubicación accesible de tu teléfono, como **`Descargas/Alice_XEX`** o tu tarjeta SD.
2. Abre **ALMR-Liddell**. En el panel derecho, baja hasta la sección **ARCHIVO DEL JUEGO (.ISO O CARPETA)** y toca **`Carpeta del juego (.xex)`**.
3. Si aparece el aviso **«Permiso para leer carpetas externas»**, toca **`Activar permiso`**, habilita el interruptor para *ALMR-Liddell* en los ajustes de Android y regresa al lanzador. *(Este permiso es necesario para que el motor nativo en C++ pueda leer `Default.xex` fuera de `Android/data/`)*.
4. En el selector de carpetas de Android, navega hasta **`Descargas/Alice_XEX`** (entra hasta ver la carpeta que contiene directamente `Default.xex`) y pulsa **`Usar esta carpeta`**.
5. Verifica en la tarjeta izquierda que el indicador cambie a **`✓ Carpeta: Alice_XEX`** en color verde.

#### Método B: Cargar directamente desde imagen de disco (`.iso`)
1. Guarda tu imagen **`.iso`** del juego en `Descargas` o en la memoria interna/SD.
2. Abre **ALMR-Liddell**, ve a **ARCHIVO DEL JUEGO (.ISO O CARPETA)** y toca **`Imagen del juego (.iso)`**.
3. Selecciona tu archivo `.iso` en el explorador del sistema.
4. Verifica que la tarjeta izquierda muestre **`✓ ISO: [nombre_del_archivo].iso`** en color verde.

#### Método C: Carpeta interna clásica (`game_root`)
Si no seleccionas ninguna carpeta externa ni `.iso`, el lanzador buscará automáticamente los archivos dentro de `Android/data/com.alice.android/files/game_root/` y mostrará **`✓ Carpeta game_root lista`** cuando detecte contenido.

---

### Paso 3: Ajustar gráficos e iniciar el juego
1. En el panel derecho, elige tu **Idioma del juego** (*Español*, *Inglés*, etc.).
2. Toca **Perfil rápido** para seleccionar la configuración adecuada para tu dispositivo:
   - **`Adreno 710 · 30 FPS`:** Optimizado para gama media y máxima fluidez.
   - **`Equilibrado · 75%`:** Balance entre nitidez (960×540), iluminación y rendimiento.
   - **`Original Xbox 360`:** Calidad visual fiel a la consola original (1280×720 con VSync).
   - **`Gama Alta · 8 Elite` *(Nuevo)*:** Calidad máxima a resolución nativa 1280×720 con sombras dinámicas, bloom, profundidad de campo, motion blur, desenfoque radial, niebla volumétrica, calcomanías y distancias/LOD al máximo (se activa automáticamente si detecta GPUs insignia como Adreno 740/750/825/830, Immortalis-G720/G925 o Xclipse 940/950).
   - **`Personalizado`:** Permite activar o desactivar cada efecto individualmente.
3. Pulsa el botón verde **`JUGAR`**.

---

## Qué incluye `v0.2.0-beta`
- **29,701 shaders precompilados:** Renderizado completo de escenarios, personajes, enemigos e iluminación desde el primer momento (evita enemigos invisibles, iluminación rota o texturas negras).
- **Selector nativo de carpetas `.xex` e imágenes `.iso`:** Permite cargar el juego directamente desde `Descargas` o tarjeta SD sin lidiar con los bloqueos de permisos de `Android/data/` en Android 11–16.
- **Driver Vulkan Mesa Turnip integrado:** Activado por defecto para GPUs Adreno, con opción en el lanzador para cambiar a un driver `.so` personalizado o al driver Vulkan del sistema.
- **Nuevo perfil gráfico «Gama Alta · 8 Elite» y ajustes avanzados:** Permite modificar resolución interna (de `640x360` hasta `1280x720`), filtrado anisotrópico, luces dinámicas, partículas, sombras, efectos de postprocesado y limpiar la caché de pipelines en cualquier momento.
- **Protección y autorrecuperación de Vulkan:** Si un driver Turnip personalizado falla durante el arranque, el lanzador detecta el cierre y cambia automáticamente al driver Vulkan del sistema en el siguiente inicio, limpiando además la caché de pipelines incompatible al cambiar de driver.
- **Pantalla siempre encendida (`FLAG_KEEP_SCREEN_ON`):** Evita que Android atenúe o bloquee la pantalla durante cinemáticas largas o al jugar con mando Bluetooth, previniendo congelamientos por pérdida de superficie Vulkan.
- **Firma permanente de Release:** Garantiza que todas las futuras versiones puedan instalarse como actualización directa sin perder partidas guardadas.
- **Soporte completo de controles y audio:** Juega con **controles táctiles personalizables en pantalla** o conecta un **mando Bluetooth / USB** desde el primer instante, junto con reproducción completa de audio.
- ## Controles Táctiles / Touch Controls (v0.3.0-beta)

El port incluye una interfaz táctil diseñada para *Alice: Madness Returns* con iconos temáticos, cámara táctil por deslizamiento y modo de edición completo:

| Control | Acción en el juego | Entrada Xbox |
| :--- | :--- | :--- |
| **Joystick izquierdo** | Mover a Alice | `LS` |
| **Deslizar en pantalla libre** | Rotar cámara (4 niveles de sensibilidad) | `RS` |
| **Tetera** | Disparar arma a distancia | `RT` |
| **Cerradura con ojo** | Fijar / enfocar objetivo | `LT` |
| **Frasco "Bébeme"** | Encogerse / Sentido de encogimiento | `LB` |
| **Rosa carmesí** | Activar modo Histeria | `L3` |
| **Espada Vorpal** | Ataque rápido | `X` |
| **Caballito de madera** | Ataque pesado | `Y` |
| **Mariposa** | Esquivar | `RB` |
| **Conejo-bomba** | Soltar bomba de relojería | `B` |
| **Paraguas** | Saltar / Flotar | `A` |
| **Molinillo de pimienta** | Cambiar arma a distancia | `D-Pad Right` |

### Personalización y cambio a controles Xbox
Toca el icono de **Engranaje (Ajustes)** en la esquina superior derecha para abrir la barra de edición:
- **Mover y redimensionar:** Arrastra cualquier botón y usa dos dedos (pellizco) o `Tamaño -` / `Tamaño +`.
- **Sensibilidad de cámara (`Cám: Normal`):** Alterna entre **Baja**, **Normal**, **Alta** y **Máx**.
- **Estilo de interfaz (`HUD: Alice / Xbox`):** Cambia al instante entre el HUD temático de Alice y el mando clásico de Xbox 360 (con sticks `LS`/`RS` y cruceta). Cada modo guarda su propia distribución.

**Beta v0.4.0 para Android**
**(`arm64-v8a`) enfocada en compatibilidad de drivers, limpieza de rutas al actualizar y decodificación de texturas.**

### Novedades y cambios
- **Drivers Vulkan personalizados (`.so` / `.zip`):** Sin driver Turnip integrado; puedes usar el driver del sistema o cargar un driver compatible en formato `.so` o `.zip`.
- **Decodificación `BC1`–`BC5` en CPU:** Mejor compatibilidad visual en equipos con GPUs Mali/Exynos o controladores con soporte limitado.
- **Actualización limpia (`alice.toml` y `game_root`):** Limpia configuración residual al actualizar para evitar rutas viejas y sale de forma limpia si la ISO falla al abrirse.
- **Ajustes en el lanzador y carga de archivos:** Se corrigieron problemas de persistencia de ruta y se añadió soporte para cargar `Default.xex` directamente desde la carpeta `Downloads` además de mejorar el manejo de permisos y selección de archivos.
- **v0.4.1-beta**
- Nuevo: en "Reportar un fallo" ahora hay una opción "Abrir Telegram" para enviar errores al grupo de Telegram.
- El informe sigue generando un .zip con modelo, Android, SoC, GPU, driver y los 3 logs más recientes.

# ALMR-Liddell v0.5.0-beta
- Corregido el cierre al iniciar en dispositivos Snapdragon/Adreno sin bufferDeviceAddress (Adreno 610, 650, 725).
- Los drivers Vulkan personalizados (Turnip) ahora sí se cargan en Adreno.
- Lowering de shaderInt64: Adreno 610 ahora muestra imagen con el driver del sistema, sin necesitar Turnip.
- La resolución de render de renut sigue los perfiles bajos (480p) para mejor rendimiento en GPUs débiles.
- El preset bajo desactiva luces dinámicas/compuestas.
- Botón Salir dentro del juego, contador de FPS en tiempo real + temperatura de batería, opciones en el editor de controles.
- El ZIP de reporte de fallos ahora incluye plume_stderr.log para mejores reportes.

## Compatibilidad
- Snapdragon/Adreno: corre en la mayoría de dispositivos probados (610, 650, 710, 725). Prueba primero el driver del sistema; Turnip/driver personalizado también funciona.
- Mali/Exynos: usa solo el driver del sistema. Mali-G57 puede perder la GPU tras ~25 s; Mali-G615 es inestable. Trabajo en progreso.
- - Mali: algunos dispositivos Mali ya lo corren con diversos drivers (sistema o personalizados como PanVK), pero aún puede presentar problemas de rendimiento, pantalla negra o inestabilidad según el modelo y driver.

## Problemas conocidos
- Las texturas pueden parpadear en blanco en Adreno 610/725.
- Falta audio de voces en cinemáticas.
- El rendimiento varía según dispositivo/perfil; usa el preset bajo en GPUs débiles.

## Reportes de fallos
Envía el ZIP de reporte desde la app junto con tu GPU, driver (sistema/personalizado), perfil, y si ves imagen, pantalla negra, parpadeo o cierre.
Telegram: https://t.me/+yM3P7QXXfGs2NzVh

### Instalación
1. Descarga el APK desde los archivos de esta release.
2. Instálalo encima de tu versión actual para conservar datos; si Android marca conflicto de firma, desinstala la anterior primero e instala este APK.
3. Abre el lanzador, selecciona tu `.iso` o carpeta del juego (y un driver `.so`/`.zip` o el del sistema) y pulsa **JUGAR**.
---
**Beta v0.8.0 para Android**
**(`arm64-v8a`) enfocada en guardado rápido, launcher renovado, menor uso de memoria y soporte de DLC.**

### Novedades y cambios desde la v0.5.3
- **Guardado rápido:** Guarda donde estés y carga el último guardado sin salir del juego. Usa el sistema de guardado del propio juego y comparte espacio con el automático. Alice debe estar de pie en el suelo.
- **Respaldo de partidas (`.zip`):** Respalda, restaura y deshaz el último guardado rápido desde el lanzador.
- **Instalador de DLC:** Instala tu propia copia de *Weapons of Madness and Dresses Pack* (6 vestidos y 4 armas). Se equipan en `Menú principal → X Equipar`.
- **Lanzador rediseñado:** Nuevo diseño en español e inglés, escaneo de compatibilidad y secciones separadas para ajustes y drivers.
- **Controles táctiles:** Barra de sensibilidad de cámara (0–100 %), opción para volver al lanzador y menú principal más limpio. El control de movimiento tolera mejor los cortes de la pantalla táctil.
- **Texturas `BC1`–`BC5` directas en GPU:** En equipos compatibles ya no se decodifican en CPU, lo que reduce la memoria y los tirones. Los demás siguen usando la decodificación en CPU.
- **Menos tirones:** Los pipelines se compilan en segundo plano, con límites de memoria de texturas según la RAM del equipo.
- **Nuevas opciones de imagen (experimentales):** 60 FPS, resoluciones de 1080p, 1440p y 4K, y escalado nítido.
- **Correcciones del lanzador:** Se eliminó el aviso falso de «Arranque anterior interrumpido» y ahora avisa cuando los ajustes nuevos requieren reiniciar el juego.

### Incluido, pendiente de confirmar
- **Sombras dinámicas:** Cambio para eliminar los bloques blancos en las calles de Londres.
- **Carga desde ISO:** Cambio para los errores al abrirla y soporte para más tipos de imagen.
- **GPUs Mali y Xclipse (Exynos):** Cambios para evitar cuelgues y cierres.

### Importante
- Instálala **encima de la versión anterior, sin desinstalar**, para conservar la partida y los archivos del juego.
- Si el movimiento se corta mientras el teléfono carga, prueba sin el cargador.
- No incluye el juego ni el DLC. Necesitas tu propia copia.
- Si algo falla, usa **Reportar un fallo** en el lanzador e indica el modelo de tu teléfono.

## Notas de rendimiento y comportamiento conocido
- **Tirones por compilación de shaders y pipelines:** Aunque los 29,701 shaders ya vienen precompilados dentro del APK, el driver Vulkan de tu dispositivo aún debe construir las pipelines locales (`renut_pipelines.bin`) la primera vez que entras a zonas nuevas o activas ciertos efectos visuales. Es normal notar breves caídas de FPS o micro-tirones durante el recorrido inicial; desaparecerán una vez que esas zonas queden guardadas en caché.

---

## Reporte de errores y compatibilidad de dispositivos
Si encuentras algún problema o quieres compartir resultados de rendimiento en tu dispositivo, abre un **Issue** en este repositorio e incluye:
- **Modelo de dispositivo y GPU** (por ejemplo, *Snapdragon 6 Gen 1 / Adreno 710* o *Snapdragon 8 Elite / Adreno 830*).
- **Perfil rápido, origen del juego (`.iso` o carpeta `.xex`) y driver Vulkan** seleccionados en el lanzador.
- El archivo **`.log`** más reciente generado dentro de `Android/data/com.alice.android/files/user/logs/`.
