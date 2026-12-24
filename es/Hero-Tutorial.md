# Tutorial de héroes: Java y Bedrock

**Idioma:** [English](../Hero-Tutorial.md) · [Türkçe](../tr/Hero-Tutorial.md) · **Español** · [Português (BR)](../pt-br/Hero-Tutorial.md) · [Deutsch](../de/Hero-Tutorial.md) · [Русский](../ru/Hero-Tutorial.md) · [简体中文](../zh-cn/Hero-Tutorial.md)

[Volver al inicio](../README.md) (el resto de la wiki está en inglés)

Esta página te lleva desde una instalación nueva hasta jugar con tu propio héroe. La parte 1 es Minecraft **Java Edition** (Fabric, NeoForge o Forge; Minecraft 26.3, 26.4, 1.21.1 o 1.20.1), donde creas héroes dentro del juego solo con el ratón. La parte 2 es Minecraft **Bedrock Edition**, donde juegas con héroes mediante el add-on.

En el juego, los menús del Studio están en inglés; esta guía usa los mismos nombres en **negrita**.

| | Java Edition (mod 2.1.1) | Bedrock Edition (add-on 1.1.1) |
|---|---|---|
| Crear un héroe nuevo en el juego | Sí: MVHC Studio (F8) | No: crea un heropack de Bedrock como archivos (parte 2, paso 6) |
| Jugar con héroes | Sí | Sí: los seis héroes de ejemplo |
| Poderes, HUD, árbol de habilidades | Sí | Sí |

> **El add-on de Bedrock sigue siendo una versión temprana.** Espera errores y detalles sin pulir, y por favor informa de cada problema en la página de CurseForge.

---

## Parte 1: Java Edition

### 1. Instalación

1. Instala **Minecraft 26.3 o 26.4** (Fabric Loader 0.20.1+ con Fabric API, o NeoForge; Java 25), **1.21.1** (Fabric con Fabric API, NeoForge o Forge; Java 21) o **1.20.1** (Fabric con Fabric API, o Forge; Java 17).
2. Pon el jar de Multiverse Heroes Core (y Fabric API en Fabric) en `.minecraft/mods/`.
3. Inicia el juego y abre un **mundo de un jugador**.

El mod no trae héroes: los creas tú. El resto de esta parte explica cómo.

### 2. Abre el modo simple

Pulsa **F8**. El Studio se abre en **Mi héroe** (My Hero, modo simple): seis tarjetas que se marcan como **Listo** (Ready) cuando están listas. La vista 3D de la derecha muestra el héroe mientras lo cambias. Aquí no hace falta escribir JSON ni tocar nodos. Desde la 2.1.1 el modo simple está en español; entre paréntesis va el nombre en inglés de las versiones anteriores.

![Modo simple: seis tarjetas y vista previa 3D](../images/tutorial/java_simple_mode.jpg)

### 3. Tarjeta 1: Nombre y color (Name & Color)

Escribe el nombre del héroe y elige su color principal.

### 4. Tarjeta 2: Apariencia (Appearance)

Elige uno de tres aspectos:

- **Tu propia skin:** el héroe usa tu skin de Minecraft.
- **Importar un PNG:** un archivo de skin de 64×64.
- **Pintarla:** abre el editor de píxeles. **Mirror** pinta los dos lados a la vez, **Guide** muestra qué parte de la textura es cada parte del cuerpo, y las dos capas (base y superior) sirven para añadir una chaqueta o una máscara.

![Editor de píxeles con espejo, guía, capas y vista 3D](../images/tutorial/java_pixel_editor.jpg)

### 5. Tarjeta 3: Traje y objetos (Suit & Items)

Añade piezas del traje: casco, pechera, pantalones y botas. **Ponerse el traje es lo que convierte al jugador en tu héroe**, así que añade al menos una pieza. Cada pieza tiene su propio icono, que también puedes pintar.

### 6. Tarjeta 4: Poderes (Powers)

Elige las tarjetas de poder ya hechas que quieras. Para crear uno nuevo, abre **Power Recipe** y elige cuatro tarjetas:

1. **Comes from (origen):** mano, objeto en la mano, suelo u ojos.
2. **Shape (forma):** rayo, anillo a tu alrededor, proyectil, cono o explosión delante.
3. **Motion (movimiento):** instantáneo, viaja, teledirigido u órbita.
4. **Effect (efecto):** daño, empuje, aturdir, fuego o curarte.

Haz clic en una tarjeta para cambiarla (clic derecho vuelve atrás). Luego ajusta color, daño, tiempo de recarga y alcance, y pulsa **Apply recipe**.

![Power Recipe: cuatro tarjetas forman un poder jugable](../images/tutorial/java_power_recipe.jpg)

### 7. Tarjeta 5: Pestaña creativa (Creative Tab)

Elige en qué pestaña creativa aparecen tu traje y tus objetos. Arrastra los objetos al orden que quieras. Puedes añadir más pestañas y darle a cada una un nombre y un icono.

![Editor de pestañas creativas](../images/tutorial/java_creative_tabs.jpg)

### 8. Tarjeta 6: Probar (Try It)

La última tarjeta comprueba que todo está listo. Pulsa **Guardar y ponérselo** (Save & Wear Suit): el pack se guarda en `.minecraft/mvhc/<tu pack>/`, se carga en el mundo al instante y te pone el traje. **Solo guardar** (Save Only) guarda sin ponértelo.

### 9. Juega con tu héroe

El panel del héroe aparece arriba a la izquierda con la vida, la energía, tus tarjetas de poder y sus teclas, y las barras propias del héroe.

![Panel HUD del héroe](../images/tutorial/java_hud.jpg)

| Tecla | Acción |
|---|---|
| **R F C X V** | Poderes 1 a 5 |
| **B** | Lista de poderes: qué poder va en cada tecla |
| **[** | Cambiar de conjunto de poderes |
| **]** | Árbol de habilidades |
| **\\** | Selección de héroe |
| **F7** | Diseñador de HUD |
| **F8** | MVHC Studio |
| **F9** | Modo foto |

Puedes cambiar todas las teclas en Opciones → Controles. Los héroes sin traje también se eligen en la **selección de héroe** (`\`).

![Selección de héroe](../images/tutorial/java_hero_select.jpg)

### 10. Para ir más lejos

- **Hero Wizard** (F8 → **Wizard**): empieza con uno de seis arquetipos (energía voladora, velocidad, tanque, luchador, elementalista, tecnología) y obtén un héroe jugable en pocos clics.

  ![Hero Wizard](../images/tutorial/java_wizard.jpg)

- **Modo experto** (botón **Experto**, Expert): cada poder es un grafo de nodos. Conecta *Key pressed* → *Punch* → *Particles* → *Play sound* y ya tienes un movimiento. Consulta [MVHC Studio](../MVHC-Studio.md) y [Node Reference](../Node-Reference.md).

  ![Editor de nodos](../images/tutorial/java_node_editor.jpg)

- **A mano:** un heropack es una carpeta de archivos JSON. [Your First Hero](../Your-First-Hero.md) crea el mismo héroe con un editor de texto.
- **Compártelo:** tu pack es una carpeta normal en `.minecraft/mvhc/`. Comprímela o exporta un `.mvhcpack` sellado (ver [Sharing and Pack Protection](../Sharing-and-Protection.md)).
- **¿Algo falla?** Ejecuta `/mvhc issues`: te dice el archivo y el motivo. Después de editar archivos a mano usa F8 → **Reload** (o **Ctrl+R**, o `/mvhc reload`).

---

## Parte 2: Bedrock Edition

### 1. Instala el add-on

1. Descarga **MultiverseHeroesCore-Bedrock-1.1.1.mcaddon** desde la pestaña **Files** de CurseForge. Necesitas Minecraft Bedrock **1.26.60 o posterior**.
2. Abre el archivo. Minecraft se inicia e importa el paquete de comportamiento y el de recursos.
3. Crea un mundo (o edita uno), abre **Paquetes de comportamiento** y activa **Multiverse Heroes Core**. El paquete de recursos viene con él.
4. Activa los trucos si quieres usar `/give` o los comandos de operador. El modo creativo es la forma más fácil de conseguir los trajes.

Al entrar, una pantalla **Controls** explica los controles (más en el paso 4).

### 2. Consigue un traje

El add-on de Bedrock trae seis héroes: **Aegis Drone, Astral Weaver, Solar Sentinel, Storm Monk, Titan Vanguard** y **Volt Strider**. En el inventario creativo, busca el nombre del héroe para encontrar las piezas de su traje.

![Búsqueda en el inventario creativo: el traje de Storm Monk](../images/tutorial/bedrock_inventory.jpg)

### 3. Conviértete en el héroe

Ponte las piezas del traje que necesita el héroe, o deja que lo haga el menú:

1. Ejecuta **`/mvhc:menu`**. La pantalla **Hero Equipment** muestra todos los héroes.
2. Haz clic en un héroe. A la derecha ves sus estadísticas y qué piezas tienes (por ejemplo *Equipped: 0 / 4 required*).
3. Pulsa **Wear from inventory**. Cuando llevas todas las piezas, el héroe aparece como **Current hero**.

![Hero Equipment: elige un héroe](../images/tutorial/bedrock_menu.jpg)

![Las cuatro piezas puestas: Storm Monk es el héroe actual](../images/tutorial/bedrock_menu_worn.jpg)

### 4. Controles

Los add-ons no pueden añadir teclas nuevas, así que los poderes usan los controles normales:

| Control | Acción |
|---|---|
| Golpear con la mano vacía (sin dar a nada) | Usar el poder seleccionado |
| Agacharse + golpear | Seleccionar el siguiente poder |
| Agacharse dos veces | Usar el poder seleccionado (mantén la segunda vez para poderes sostenidos) |
| Saltar en el aire | Poder de salto del héroe |
| `/mvhc:act p1` … `/mvhc:act p9` | Usar el poder 1 a 9 |
| `/mvhc:act next` | Seleccionar el siguiente poder |
| `/mvhc:menu` | Menú del héroe |
| `/mvhc:skills` | Árbol de habilidades |

Consejo: asigna `/mvhc:act p1` … `p5` a las teclas de macro en los ajustes de teclado del juego y tendrás teclas de poder como en Java.

![La pantalla Controls en el juego](../images/tutorial/bedrock_controls.jpg)

### 5. Juega

El panel del héroe muestra tu vida, las tarjetas de poder (la seleccionada se resalta) y las barras del héroe, como **Chi** en Storm Monk.

![Storm Monk usando Palm Strike, con el panel del héroe](../images/tutorial/bedrock_hud_power.jpg)

Más comandos: `/mvhc:skills` (árbol de habilidades), `/mvhc:photo` (modo foto), `/mvhc:accessibility reduce_motion on` (efectos de pantalla más suaves). La lista completa está en [Commands and Settings](../Commands-and-Settings.md).

### 6. Tus propios héroes en Bedrock

Desde el add-on 1.0.4 puedes crear y cargar tus propios heropacks en Bedrock, sin Java. Un heropack de Bedrock es su propio add-on (un paquete de comportamiento y un paquete de recursos) y usa el mismo JSON de héroe que Java. Empieza con la plantilla y sigue [Bedrock Heropacks](../Bedrock-Heropacks.md). Lo que funciona en Bedrock y lo que aún es distinto de Java está en [Bedrock Parity](../Bedrock-Parity.md).

### Informar de errores

El add-on de Bedrock sigue siendo una versión temprana. Si algo falla, infórmalo en la página de CurseForge con tu versión de Bedrock, el héroe y el poder que usabas y qué pasó. Una captura de pantalla ayuda mucho.
