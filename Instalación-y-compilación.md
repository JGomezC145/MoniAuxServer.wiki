# Instalación y Compilación

Esta guía te explica cómo preparar el entorno, compilar y ejecutar `MoniAuxServer` en sistemas Linux (preferentemente Ubuntu/Debian).

## Requisitos del sistema



- Ubuntu o Debian Linux
- GTK+3 (`libgtk-3-dev`)
- Acceso a `/dev/uinput` (se necesita root o permisos adecuados)
- Compilador C (`gcc`)
- CMake (3.28.3 o superior)
- CLion (opcional, recomendado)
- Dispositivo MoniAux conectado por USB

---

## Instalar dependencias
Abre una terminal y ejecuta:

```bash
sudo apt update
sudo apt install build-essential cmake libgtk-3-dev libuinput-dev
```

Esto instalará:

* `gcc`, `make`, `libc` → compilación en C
* `libgtk-3-dev` → para la interfaz gráfica
* `libuinput-dev` → para simular teclas desde software

## Compilar el proyecto

### Opción A: Usando CMake manualmente

```bash
cmake -B build
cmake --build build
```

El binario quedará disponible en: `build/MoniAuxServer`



### Opción B: Usando CLion (recomendado)

Este proyecto fue desarrollado con:

> **CLion 2025.1.1** en Windows, utilizando WSL para compilar y depurar en Ubuntu.

> CLion en Ubuntu, al abrir el proyect CLion detecta la carpeta .idea. Es necesario configurar una herramienta de com´pilacion antes 

#### Pasos:

1. Abre CLion y elige **WSL** como toolchain.
2. Asegúrate de que `libgtk-3-dev` esté instalado en el entorno WSL.
3. CLion detectará `CMakeLists.txt` y construirá automáticamente.
4. Elige **Debug** o **Release**, compila y ejecuta.

> Puedes ver más detalles en la sección [Ejecución](Uso-y-ejecución)



## Notas adicionales

* El ícono de la aplicación está embebido directamente en el binario (no necesita archivo externo).
* El archivo `keymap.cfg` se genera automáticamente en el primer inicio si no existe.
* Si quieres compilar sin `CLion`, también puedes usar el `Makefile` alternativo (no incluido por defecto).



