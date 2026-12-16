# Mi Debian 100% Libre: Documentando mi configuración de software libre y no libre

### Written by Julio Alberto Bautista on December 16, 2026

Si ya tienes Debian instalado y quieres llevarlo al siguiente nivel: **eliminar todo rastro de software no libre** de tu sistema, este post te va a servir. Aquí te documento mi proceso completo, desde entender por qué Debian no es 100% libre según la FSF, hasta identificar y limpiar cada paquete problemático en mi máquina.

&nbsp;

## ¿Por qué Debian no es 100% libre según la FSF?

La Free Software Foundation no avala a Debian como distribución libre. Aunque el sistema oficial de Debian es 100% software libre, mantiene repositorios `non-free` y `contrib` en sus servidores principales, lo que facilita instalar software privativo. Además, desde Debian 12, el instalador recomienda firmware no libre sin preguntar.

Las alternativas avaladas por la FSF basadas en Debian son PureOS (de Purism) y Trisquel.

Pero no hace falta cambiar de distro. Con un poco de trabajo puedes tener tu Debian libre.

&nbsp;

## Cómo instalar una versión 100% libre de Debian

Tienes tres vías:

### Opción 1: Imágenes «Debian Libre» (lo más sencillo)

El proyecto [Debian Libre Live Images](https://libre.debian.net/) ofrece ISOs sin ningún software no libre, listas para instalar directamente. Disponibles en variantes GNOME, KDE, XFCE, standard y slim, para amd64 y arm64.

```bash
# Descargar (ejemplo GNOME amd64)
wget https://gitlab.com/api/v4/projects/74667529/packages/generic/debian-libre-live/13.3.0/debian-live-13.3.0-amd64-libre-gnome.iso
wget https://gitlab.com/api/v4/projects/74667529/packages/generic/debian-libre-live/13.3.0/debian-live-13.3.0-amd64-libre-gnome.iso.SHA256SUM
sha256sum -c debian-live-13.3.0-amd64-libre-gnome.iso.SHA256SUM

# Grabar a USB
sudo dd if=debian-live-13.3.0-amd64-libre-gnome.iso of=/dev/sdX
```

Arrancas desde USB y usas el instalador (Calamares) incluido. No necesitas hacer nada más.

### Opción 2: Instalador estándar de Debian con `firmware=never`

Si prefieres usar la ISO oficial:

1. **Usa la imagen DVD «NON-Live»** (no la Live), ya que las imágenes Live de Debian 12+ ignoran `firmware=never`.
2. Al arrancar, en el menú GRUB selecciona **"Start Installer"**, pulsa **Tab** (o `e` en modo UEFI) y añade `firmware=never` al final de la línea de arranque.
3. Tras instalar, edita `/etc/apt/sources.list` y **elimina** cualquier referencia a `non-free`, `non-free-firmware` y `contrib`.
4. Verifica que no quede nada no libre:

```bash
sudo apt-get update
sudo apt-get install apt-show-versions
sudo apt-show-versions | grep "No available version in archive"
```

Si no muestra nada, el sistema es 100% libre.

> ⚠️ **Limitación**: si tu hardware (Wi-Fi, GPU, etc.) requiere firmware no libre, esa pieza no funcionará. Consulta la base de datos [h-node](https://h-node.org/) para verificar compatibilidad con software libre antes de instalar.

### Opción 3: Distro avalada por la FSF basada en Debian

PureOS (de Purism) es la única distro basada en Debian que la FSF avala actualmente. Usa el kernel Linux-libre y no incluye firmware no libre. Se descarga desde [pureos.net](https://pureos.net/).

&nbsp;

## Entendiendo `apt-show-versions`

Antes de entrar en mi caso particular, te explico qué hacen estos comandos:

```bash
sudo apt-get update
sudo apt-get install apt-show-versions
sudo apt-show-versions | grep "No available version in archive"
```

### `sudo apt-get install apt-show-versions`

Instala la utilidad `apt-show-versions`, que cruza dos fuentes de información:

- `/var/lib/dpkg/status` → paquetes instalados en tu sistema
- `/var/lib/apt/lists/` → paquetes disponibles en los repositorios configurados en `sources.list`

Con eso genera un informe por cada paquete instalado indicando su estado:

| Estado | Significado |
|--------|-------------|
| `uptodate` | La versión instalada es la más reciente en el repo |
| `upgradeable` | Hay una versión más nueva disponible |
| `No available version in archive` | **No existe en ningún repo configurado** |
| `newer than version in archive` | La versión instalada es más nueva que la del repo |

### `sudo apt-show-versions | grep "No available version in archive"`

1. **`apt-show-versions`** imprime el estado de **todos** los paquetes instalados. Cada línea tiene el formato:

   ```
   nombre:arquitectura  versión  estado
   ```

2. **`| grep "No available version in archive"`** filtra solo las líneas donde el estado es ese, es decir, **paquetes que están instalados pero que no se encuentran en ninguno de los repositorios que tienes configurados**.

### ¿Por qué aparece un paquete en ese estado?

- Lo instalaste desde un `.deb` descargado a mano.
- Venía de un repositorio que ya **eliminaste** (en mi caso, `non-free` / `non-free-firmware` / `contrib`).
- Era de una versión anterior de Debian y ya no existe en la actual.

&nbsp;

## Mi configuración: repositorios adicionales

Al ejecutar `apt-get update` se me mostraron estos repositorios adicionales:

- **Brave** (navegador)
- **Docker** (contenedores)
- **Microsoft** (paquetes)
- **PostgreSQL/pgAdmin**
- **git-lfs**
- **Zettlr**
- **QGIS**

Todos están en `/etc/apt/sources.list.d/`. Para ver el nombre exacto en tu sistema:

```bash
ls /etc/apt/sources.list.d/
```

### ¿Son todos no libres? No.

| Paquetes | Licencia | ¿Software libre (FSF)? |
|----------|----------|------------------------|
| **Zettlr** | AGPL-3.0 | ✅ Sí, libre |
| **QGIS** | GPL-3.0 | ✅ Sí, libre |
| **PostgreSQL** | PostgreSQL License (permissiva) | ✅ Sí, libre |
| **pgAdmin4** | BSD | ✅ Sí, libre |
| **git-lfs** | MIT | ✅ Sí, libre |
| **Brave** | Chromium (BSD) + componentes propietarios | ❌ No (telemetría, componentes cerrados) |
| **Docker** | Apache 2.0 (engine) + daemon no libre | ❌ No (dockerd incluye componentes propietarios) |
| **Microsoft** | Propietario | ❌ No |

Así que de hecho **solo Brave, Docker y Microsoft** son los que realmente comprometen la libertad. Los demás los puedes mantener sin problema.

### Eliminar solo los no libres (Brave, Docker, Microsoft)

```bash
sudo rm /etc/apt/sources.list.d/brave-browser-release.*
sudo rm /etc/apt/sources.list.d/docker.*
sudo rm /etc/apt/sources.list.d/packages-microsoft-prod.*
# o el nombre exacto que veas con ls

sudo apt-get update
```

> **Nota**: eliminar el repo no desinstala el programa. Si también quieres desinstalar:
> ```bash
> sudo apt-get remove -y brave-browser docker-ce docker-ce-cli containerd.io
> ```

&nbsp;

## Mi diagnóstico: paquetes no libres encontrados

Tras limpiar los repos y ejecutar la verificación, esta fue mi lista:

```
anydesk:amd64 8.0.4 installed: No available version in archive
code:amd64 1.129.1-1784303641 installed: No available version in archive
firmware-intel-graphics:all 20250410-2 installed: No available version in archive
firmware-iwlwifi:all 20250410-2 installed: No available version in archive
firmware-realtek:all 20250410-2 installed: No available version in archive
firmware-sof-signed:all 2025.01-1 installed: No available version in archive
fresh-editor:amd64 0.1.76-1 installed: No available version in archive
intel-microcode:amd64 3.20260925.1~deb13u1 installed: No available version in archive
rstudio:amd64 2025.09.0+387 installed: No available version in archive
zoom:amd64 7.0.5.3034 installed: No available version in archive
```

**Ninguno de los 10 es software libre.**

### Clasificación

| Paquete | Tipo | ¿Libre? |
|---------|------|---------|
| `anydesk` | Escritorio remoto propietario | ❌ |
| `code` (VS Code) | Editor propietario (source-available) | ❌ |
| `fresh-editor` | Fork de VS Code, propietario | ❌ |
| `rstudio` | IDE propietario | ❌ |
| `zoom` | Videollamada propietaria | ❌ |
| `firmware-intel-graphics` | Firmware no libre (GPU Intel) | ❌ |
| `firmware-iwlwifi` | Firmware no libre (Wi-Fi Intel) | ❌ |
| `firmware-realtek` | Firmware no libre (Realtek) | ❌ |
| `firmware-sof-signed` | Firmware no libre firmado (audio Intel) | ❌ |
| `intel-microcode` | Microcódigo no libre (CPU Intel) | ❌ |

&nbsp;

## Alternativas libres

| Propietario | Alternativa libre |
|-------------|-------------------|
| AnyDesk | RustDesk |
| VS Code / Fresh | Vim, Emacs, Helix |
| RStudio | Usar R desde terminal o Jupyter |
| Zoom | BigBlueButton, Jitsi Meet |

&nbsp;

## Firmware: la decisión difícil

Los firmwares `intel-microcode`, `firmware-intel-graphics`, `firmware-iwlwifi`, `firmware-sof-signed` y `firmware-realtek` son **firmware no libre** que ya están cargados en mi hardware. Desinstalarlos conlleva 

- **`intel-microcode`**: tu CPU puede perder estabilidad (no se aplica hasta el siguiente reinicio).
- **`firmware-intel-graphics`**: tu GPU Intel puede dejar de funcionar o dar artefactos.
- **`firmware-iwlwifi`**: tu tarjeta Wi-Fi Intel **dejará de funcionar**.
- **`firmware-sof-signed`**: tu audio Intel puede dejar de funcionar.
- **`firmware-realtek`**: tu audio/rede Realtek puede dejar de funcionar.

> ⚠️ **Si desinstalas el firmware Wi-Fi por SSH o desde la misma sesión, podrías quedarte sin red.** Asegúrate de tener cable Ethernet o un adaptador USB libre como respaldo.

&nbsp;

En caso de querer desinstalar sigue los pasos:

```bash
# Software propietario
sudo apt-get remove -y anydesk code fresh-editor rstudio zoom

# Firmware no libre (¡ojo con perder funcionalidad!)
sudo apt-get remove -y firmware-intel-graphics firmware-iwlwifi \
    firmware-realtek firmware-sof-signed intel-microcode

# Limpiar dependencias huérfanas
sudo apt-get autoremove -y

# Verificar
sudo apt-show-versions | grep "No available version in archive"
```

Si la última línea no imprime nada, tu sistema está 100% libre.

&nbsp;

## Resumen

Revisar el software que tienes instalado no es un proceso complicado, mucho menos haciendo uso de los LLM tal cómo fue mi caso. La clave está en entender la diferencia entre software libre y open source, y en no confundir "código abierto" con "libre". Depende de tí decidir que software mantener o eliminar de acuerdo con tus necesidades.

&nbsp;



```
jabp@complex:~$ echo CONTINUARÁ
```
