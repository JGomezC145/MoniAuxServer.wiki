# Configuración de Teclas (`keymap.cfg`)

Este archivo permite mapear comandos seriales como `Btn1`, `EncoderR`, etc., a teclas reales del sistema.

## Ubicación

Se crea automáticamente en el mismo directorio del ejecutable si no existe.

## Ejemplo básico

```ini
Btn1=KEY_F13
Btn2=KEY_F14
BtnA=KEY_MEDIA_NEXT
EncoderR=KEY_VOLUMEUP
EncoderSW=KEY_MUTE
```

# Valores por defecto

A continuación, se muestra el código por defecto que se crea para `keymap.cfg`.

> [!TIP]
> Para ver que comando envía cada botón véase la documentación del dispositivo MoniAux.

Por defecto se genera:

```ini
# Botones físicos
Btn1=KEY_F13
Btn2=KEY_F14
Btn3=KEY_F15
#Btn4=define here
#Btn5=define here
#Btn6=define here
#Btn7=define here
#Btn8=define here
Btn9=KEY_MEDIA_PREV
BtnA=KEY_MEDIA_PLAYPAUSE
BtnB=KEY_MEDIA_NEXT
#BtnC=define here

# Encoder
EncoderR=KEY_VOLUMEUP
EncoderL=KEY_VOLUMEDOWN
EncoderSW=KEY_MUTE
```

Y puede usar cualquiera para su gusto solo basta con colocar el código correcto.

Puedes usar cualquier código de tecla soportado por Linux.
Consulta la tabla completa:
[Tabla de teclas compatibles](https://github.com/JGomezC145/MoniAuxServer/blob/main/KeyTableLookUp.md)