# Uso y Ejecución

Una vez compilado, `MoniAuxServer` puede ejecutarse para interactuar con el dispositivo MoniAux por puerto serial y simular teclas en tu sistema Linux.


## Ejecución básica

El binario generado se llama `MoniAuxServer`. Para ejecutarlo:

```bash
sudo ./MoniAuxServer
```

> [!CAUTION]
> Se necesita ejecutar como **root** para acceder a `/dev/uinput`

## Opciones de línea de comandos

Opción | Descripción
-- | --
-p <puerto> | Especifica el puerto serial manualmente


### Ejemplo

```bash
sudo ./MoniAuxServer -p /dev/ttyACM0
```

Si no se especifica el puerto, usará `/dev/ttyACM1` por defecto (definido en `serial.h`).

---

## Interfaz gráfica

La ventana principal contiene:

- **Etiqueta de estado** – muestra comandos recibidos o mensajes importantes.
- **Botón "Recargar mapeo"** – recarga el archivo `keymap.cfg`. Si no existe, lo crea con valores por defecto.
- **Botón "Cerrar"** – cierra la app y libera recursos seriales y de teclado virtual.

Nota importante: debido a ciertos procedimientos de serial. puede que al presionar un botón la aplicación se congele por un tiempo.
---

## Ejemplo de flujo completo

1. El dispositivo MoniAux envía `Btn1\n` por serial.
2. La app recibe el comando, busca en `keymap.cfg`.
3. Si encuentra `Btn1=KEY_F13`, simula la tecla `F13` usando `uinput`.
4. La etiqueta de la GUI se actualiza mostrando `Btn1`.

---

## Permisos necesarios

La app requiere acceso a `/dev/uinput`:

- Ejecutar como `sudo`
- O bien crear una regla udev para evitar usar root:

```bash
echo 'KERNEL=="uinput", MODE="0666"' | sudo tee /etc/udev/rules.d/99-uinput.rules
sudo udevadm control --reload-rules
```

## Archivos generados

- `keymap.cfg` – se genera en el mismo directorio que el ejecutable. Si se ejecuta como root, será propiedad de root.

> [!TIP]
> Puede usar `sudo chown $USER:$USER keymap.cfg` para editarlo fácilmente luego.
