# PES 6 — Cámara Portable + Público en Todas las Gradas

Instalador gráfico portable para **Pro Evolution Soccer 6 (PC)** compatible con **PES 6 Original**, **PES 6 Modificado (OptiJuegos / ASI)** y **cualquier Parche Actualizado (Kitserver / GDB)**.

## Descarga directa

- Descargá **`PES6_Camara_Portable.zip`** desde **[Releases → v1.0.0](https://github.com/cocojere32-sudo/PES6-Camara-Portable/releases/latest)**

---

## Características principales

- **Detección automática de 3 tipos de PES 6** (sin romper archivos del parche ni el selector de camisetas):
  1. **PES 6 Original Puro (Konami 1.00)**: instala Kitserver base + sistema de cámara + público en todas las gradas.
  2. **PES 6 Original Modificado (OptiJuegos / 6Fixes / ASI)**: conserva tus mods ASI y launchers D3D8/D3D9 intactos.
  3. **PES 6 con Parche Actualizado (The Den, Firebird, etc.)**: modo 100% aditivo; no toca `kload.dll`, estadios, kits, caras ni `d3d8.dll`/`d3d9.dll`.
- **Cámara dinámica inteligente**:
  - Cede automáticamente el control a la cámara nativa de PES 6 en **animaciones de entrada, alineaciones, celebraciones y entrega de medallas/copa**, retomando sola al empezar el partido.
  - Al poner **Pausa → Repetición (Replay)**, se desactiva temporalmente para dejarte usar el Replay libremente y vuelve sola al reanudar el partido.
- **Público completo en la grada inferior**:
  - Muestra el público completo durante todo el partido (incluso con zoom muy abierto) sin reemplazar `d3d8.dll`, sin franjas negras en la entrada y con el selector de camisetas limpio.
- **Parche ASLR automático** para PES 6 sin parche, para que el juego abra siempre después de reiniciar Windows.

---

## Cómo instalar

1. Descargá y descomprimí **`PES6_Camara_Portable.zip`**.
2. **Cerrá PES 6** si está abierto.
3. Hacé doble clic en **`INSTALAR_CAMARA.bat`**.
4. Hacé clic en **"Elegir..."** (o arrastrá la carpeta del juego a la ventana) y seleccioná la carpeta de tu PES 6.
5. Hacé clic en **"Instalar ahora"**.
   - Si es un PES 6 sin parche sin Kitserver vinculado, el instalador te ofrecerá abrir `kitserver\setup.exe` → elegí `pes6.exe`, tocá **Install** y cerralo.
6. Para **desinstalar**, usá el botón **"Desinstalar"** del instalador o `DESINSTALAR_CAMARA.bat`.

---

## Controles en partido

### Cámara Dynamic PES 6
| Tecla | Acción |
|---|---|
| **`F2`** | Activa Preset 1 / pausa o reanuda el modo ajuste |
| **`F3` / `F4` / `F5`** | Selecciona otros presets |
| **`Shift + F2`** | Sale del preset y vuelve a la cámara normal de PES 6 |

### Ajustes en vivo del preset (sin necesidad de Bloq Num)
| Tecla | Acción |
|---|---|
| **`4` / `5`** | Alejar / acercar distancia |
| **`8` / `2`** | Subir / bajar altura |
| **`6` / `3`** | Inclinación (*pitch*) |
| **`9`** | Reiniciar inclinación |
| **`+` / `-`** | Zoom (Dynamic) |
| **`I` / `K`** | Foco / FOV (evita que los jugadores se deformen) |
| **`.` (punto)** | Restaurar valores guardados del preset |

### Zoom rápido incorporado y otros modos
| Tecla | Acción |
|---|---|
| **`7` / `8`** | Alejar / acercar zoom en vivo |
| **`9`** | Restablecer zoom por defecto |
| **`F1`** | Modo cámara libre manual (*FreeCam*) |
| **`F9`** | Cámara en Primera Persona |
