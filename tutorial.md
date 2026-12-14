# LTspice en Linux con Wine

Lo que armamos el 2026-12-09 para el paso 1 del PID analógico (el P inversor), puesto en orden.
Probado en Ubuntu 22.04 con Wine 11.0 y LTspice 26.2.1. El ejemplo del paso 6 se volvió a correr
el 2026-12-13 y dio los mismos resultados.

---

## 0. Por qué Wine y no otra cosa

LTspice solo existe para Windows y macOS. Había tres caminos:

| Opción | A favor | En contra |
|---|---|---|
| **Wine** (la elegida) | LTspice corre como otro programa de Linux, al lado de Obsidian. Claude puede correrlo en modo batch para verificar las guías. | Algún detalle gráfico menor. Instalar Wine requiere `sudo` una vez. |
| Máquina virtual con Windows | LTspice corre en Windows de verdad. | Le quita entre 4 y 6 GB a los 13 GiB de RAM que necesitan Gazebo y ROS 2. Además pide una ISO, unos 40 GB de disco y una carpeta compartida. |
| Pasar el segundo cerebro a Windows | LTspice ya está instalado allá. | Todo (Claude Code, skills, graphify, scripts, ngspice, ROS) vive en Linux, y Windows no lee ext4. |

**Qué es Wine:** no es un emulador ni una máquina virtual. Es una capa que **traduce** las
llamadas que un `.exe` le hace a Windows ("abre este archivo", "dibuja esta ventana") a sus
equivalentes en Linux. El programa corre directo en tu CPU. Por eso es liviano.

La decisión quedó en Notion → Registro de Decisiones → «LTspice en Linux con Wine».

---

## 1. Instalar Wine desde WineHQ

El Wine de Ubuntu 22.04 (6.0.3) es viejo. Conviene el de WineHQ, el repositorio oficial del proyecto.

```bash
sudo dpkg --add-architecture i386        # permite instalar paquetes de 32 bits (Wine los necesita)
sudo mkdir -pm755 /etc/apt/keyrings      # carpeta para la llave que firma los paquetes de WineHQ
sudo wget -O /etc/apt/keyrings/winehq-archive.key https://dl.winehq.org/wine-builds/winehq.key
sudo wget -NP /etc/apt/sources.list.d/ https://dl.winehq.org/wine-builds/ubuntu/dists/jammy/winehq-jammy.sources
sudo apt update                          # relee la lista de paquetes, ya con el repositorio de WineHQ
sudo apt install --install-recommends winehq-stable
```

Qué hace cada pieza:
- **La llave** (`winehq.key`) sirve para que apt compruebe que los paquetes los firmó WineHQ y nadie los cambió en el camino.
- **El `.sources`** le dice a apt dónde está el repositorio. `jammy` es el nombre en clave de Ubuntu 22.04.
- **`apt update`** descarga la lista de paquetes de cada repositorio. Hasta que corre sin errores, apt no sabe que `winehq-stable` existe.

**Comprueba:**
```bash
wine --version      # esperado: wine-11.0 (o cualquier número mayor que 6.0.3)
```

### Las trampas en las que caímos
1. **`sudo` con el prefijo `!` de Claude Code no funciona.** `sudo` pide contraseña, y `!` no te puede mostrar esa pregunta. Corre los comandos con `sudo` en tu terminal normal.
2. **Un `grep` puede esconder el error que buscas.** `sudo apt update 2>&1 | grep winehq` no mostró nada. El error real (`sudo: a password is required`) no contenía «winehq», así que el filtro lo tiró. Si un comando filtrado no muestra nada, córrelo una vez sin filtro.
3. **Los errores de otros repositorios no importan.** En `apt update` salieron un `NO_PUBKEY` de Google Chrome y unos avisos de Docker. No afectan a Wine. Lo que importa son las líneas `Get:` o `Hit:` de `dl.winehq.org`.

---

## 2. Bajar e instalar LTspice

El instalador oficial de Analog Devices:

```bash
mkdir -p ~/Descargas/ltspice-instalador
curl -L -o ~/Descargas/ltspice-instalador/LTspice64.msi https://ltspice.analog.com/software/LTspice64.msi
file ~/Descargas/ltspice-instalador/LTspice64.msi    # debe decir "MSI Installer ... Author: Analog Devices Inc."
```

Instálalo (abre ventanas, así que va en tu terminal):

```bash
wine msiexec /i ~/Descargas/ltspice-instalador/LTspice64.msi
```

- `msiexec` es el instalador de paquetes `.msi` de Windows. Wine trae su propia versión.
- `/i` significa «instalar este paquete».

**Qué pasa la primera vez:**
1. Wine crea `~/.wine`, el **prefijo**: un «disco C:» falso con su propio `drive_c/`. Tarda unos segundos.
2. Puede preguntar si instalar **Wine Mono** (.NET libre). LTspice no lo necesita, así que aceptar o cancelar da igual.
3. Se abre el instalador de LTspice. Aceptas la licencia y dejas la carpeta por defecto.

---

## 3. Dónde quedó cada cosa

| Qué | Ruta |
|---|---|
| Ejecutable | `~/.wine/drive_c/Program Files/ADI/LTspice/LTspice.exe` |
| Biblioteca (modelos `sub/`, símbolos `sym/`) | `~/.wine/drive_c/users/lcmj2803/AppData/Local/LTspice/lib/` |
| Modelo del opamp genérico | `.../lib/sub/opamp.sub` |
| Lanzador del menú de aplicaciones | `~/.local/share/applications/wine/Programs/LTspice/LTspice.desktop` |
| Ícono del escritorio | `~/Desktop/LTspice.desktop` |

**Comprueba:**
```bash
ls -la "$HOME/.wine/drive_c/Program Files/ADI/LTspice/LTspice.exe"
```

---

## 4. Abrirlo con interfaz

Desde el menú de aplicaciones o el ícono del escritorio. Si no aparece, desde una terminal:

```bash
wine "$HOME/.wine/drive_c/Program Files/ADI/LTspice/LTspice.exe"
```

Wine imprime en la terminal muchas líneas `fixme:...`. Son avisos de funciones que Wine no
implementa del todo. Si el programa funciona, ignóralas.

---

## 5. Dibujar un esquemático (el P inversor)

### Teclas en tu laptop
- **F2 (componente) se pulsa como `Fn`+`F2`.** Sin `Fn`, la laptop manda F2 como tecla multimedia (brillo o volumen) y LTspice no la recibe. Lo mismo pasa con F3 y las demás F.
- Si una tecla no responde: primero haz clic en la cuadrícula para darle el foco a la ventana. Siempre queda el menú (*Edit → Component*) o el ícono de la compuerta AND en la barra.
- Tu respaldo de atajos (`KeyboardShortcutsBackup_20261209_192528.txt`, en esta carpeta) asigna letras:

| Acción | Tecla | Acción | Tecla |
|---|---|---|---|
| Componente | `P` | Cable | `W` |
| Tierra | `G` | Resistor | `R` |
| Fuente de voltaje | `V` | Capacitor | `C` |
| Directiva SPICE | `.` | Etiqueta de nodo | `N` |
| Correr simulación | `Alt+R` | Configurar análisis | `A` |
| Rotar / espejo | `Ctrl+R` / `Ctrl+E` | Ajustar a la ventana | `Espacio` |
| Ver log de errores | `Ctrl+L` | Borrar | `Backspace` |

### Pasos
1. **File → New Schematic.**
2. **Opamp:** abre el diálogo de componentes, entra a `[OpAmps]` y elige **`opamp`** («Ideal single-pole operational amplifier»).
   *Comprueba:* el símbolo muestra las entradas − y +. En el tuyo, la − queda arriba.
3. **Fuente:** busca `voltage` y colócala a la izquierda. Clic derecho sobre ella → **Advanced**:
   - *Functions*: **SINE**, con DC offset `0`, Amplitude `0.1`, Freq `1k`.
   - *Small signal AC analysis*: AC Amplitude `1`.
   - *Comprueba:* junto a la fuente aparece `SINE(0 0.1 1k)` y `AC 1`.
4. **Tierras:** una bajo la fuente y otra en la entrada **+** del opamp.
5. **Cables:** une la terminal de abajo de la fuente con su tierra y la entrada + con la otra tierra. `Esc` sale del modo cable.
6. **Resistencias:** $R_{in}$ va de la fuente a la entrada −. $R_f$ va de la entrada − a la salida.
7. **Directivas** (tecla `.`): `.lib opamp.sub` y un análisis, por ejemplo `.tran 0 5m 0 1u`.
   **Sin `.lib opamp.sub`, el símbolo `opamp` no tiene modelo y la simulación falla.**

Antes de correr, predice: con $R_{in} = 10$ kΩ y $R_f = 100$ kΩ, ¿qué amplitud y qué fase tendrá `V(out)`?

---

## 6. Modo batch: correr una netlist sin abrir ventanas

Así verifica Claude cada guía antes de entregártela, y también lo puedes hacer tú.
Una **netlist** (`.cir`) es el circuito escrito como texto: una línea por componente, con los
nodos a los que se conecta.

Guarda esto como `p_inversor.cir`:

```spice
* P inversor: prueba de LTspice en modo batch
V1 in 0 SINE(0 0.1 1k) AC 1
R1 in inv {Rin}
R2 inv out {Rf}
XU1 inv 0 out opamp Aol=100K GBW=10Meg
.lib opamp.sub
.param Rin=10k
.step param Rf list 10k 100k
.tran 0 5m 0 1u
.meas tran vin_pk  FIND V(in)  AT=2.25m
.meas tran vout_pk FIND V(out) AT=2.25m
.meas tran G   PARAM vout_pk/vin_pk
.meas tran err PARAM 100*abs(G + Rf/Rin)/(Rf/Rin)
.end
```

Qué hace cada directiva:
- `.param Rin=10k`: define una variable que se usa entre llaves (`{Rin}`).
- `.step param Rf list 10k 100k`: corre la simulación dos veces, una con cada valor de $R_f$.
- `.tran 0 5m 0 1u`: análisis en el tiempo hasta 5 ms, con paso máximo de 1 µs.
- `.meas ... FIND V(out) AT=2.25m`: mide `V(out)` en t = 2,25 ms. A 1 kHz ese es un pico de la senoide (2 ¼ periodos).
- `.meas ... PARAM`: calcula con lo ya medido. Aquí, la ganancia `G` y su error en %.

Córrela:

```bash
wine "$HOME/.wine/drive_c/Program Files/ADI/LTspice/LTspice.exe" -b p_inversor.cir
```

`-b` significa *batch*: simula sin interfaz y deja los resultados en `p_inversor.log`, junto al `.cir`.

Lee el log:

```bash
tr -d '\000' < p_inversor.log | grep -a -A3 "Measurement"
```

**Por qué `tr -d '\000'`:** LTspice a veces escribe el log en **UTF-16LE**, con 2 bytes por
carácter, y en ASCII el segundo es `0x00`. `cat` lo muestra con caracteres raros, como
`呌灳捩...`, o con letras separadas. `tr -d '\000'` borra esos ceros y funciona en los dos casos.
La otra opción es `iconv -f UTF-16LE -t UTF-8 -c p_inversor.log`, pero si el log ya viene en
ASCII, `iconv` lo convierte en basura.

**Lo que debe salir** (corrido el 2026-12-09 y el 2026-12-13):

| Paso | $R_f$ | $G$ calculada | `g` en LTspice | `err` |
|---|---|---|---|---|
| 1 | 10 kΩ | −1 | −0,99998 | 0,0020 % |
| 2 | 100 kΩ | −10 | −9,99889 | 0,0111 % |

La ganancia queda un poco por debajo de la ideal en magnitud porque el opamp tiene
$A = 100\,000$ y no infinito. Con $\beta = R_{in}/(R_{in}+R_f)$ el error relativo es de
aproximadamente $1/(A\beta)$. Por eso el par de $R_f$ = 100 kΩ, con $\beta$ más chico, se aleja más.

---

## 7. La trampa: el orden de pines de `opamp.sub`

```spice
.subckt opamp 1 2 3
G1 0 3 2 1 {Aol}
R3 3 0 1.
C3 3 0 {Aol/GBW/6.28318530717959}
.ends opamp
```

- `G1 0 3 2 1 {Aol}` es una fuente de corriente controlada por voltaje: $V_{out} = A\,(V_2 - V_1)$.
  Así que el **nodo 1 es la entrada −**, el **nodo 2 es la entrada +** y el **3 es la salida**.
- En una netlist el orden es **`XU1 <entrada−> <entrada+> <salida> opamp`**. Es el **contrario**
  de lo que uno escribe por costumbre (+, −).
- `R3` y `C3` forman el único polo del opamp. Ese polo hace que la ganancia caiga con la frecuencia, con GBW = 10 MHz.

**Qué pasó cuando estaba al revés** (`XU1 0 inv out opamp`): $R_f$ quedó conectada a la entrada +,
es decir, realimentación **positiva**. Cualquier perturbación crece como $e^{t/32\,\text{ns}}$, el
número desborda en unos 23 µs y `V(out)` sale `nan`. Solo lo encontramos al correrlo en LTspice.
Por eso la regla es **correr en batch antes de dar una guía por buena**.

En el esquemático no pasa: el símbolo muestra − y +. La trampa solo aparece al escribir la netlist a mano.

---

## 8. Problemas comunes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| F2 no abre nada | La laptop manda F2 como tecla multimedia, o la ventana no tiene el foco | `Fn`+`F2`, la tecla `P`, o *Edit → Component* |
| `V(out)` = `nan` o valores enormes | Realimentación a la entrada + (pines del opamp al revés) | Revisa el orden `− + salida` |
| «This sub-circuit name is not defined.» (señala `opamp`) | Falta `.lib opamp.sub` | Agrega la directiva |
| No hay nada que simular | Falta `.tran`, `.ac` u `.op` | Agrega un análisis |
| El log se ve con caracteres raros | El log está en UTF-16LE | `tr -d '\000' < archivo.log` |
| Muchas líneas `fixme:` en la terminal | Avisos normales de Wine | Ignóralas si el programa funciona |
| `sudo` no hace nada desde Claude Code | `!` no puede pedirte la contraseña | Corre el comando en tu terminal normal |

---

## 9. Comprueba que lo entendiste

Contéstalas sin mirar arriba y después compara.

1. ¿Por qué Wine no es una máquina virtual? ¿Qué hace en lugar de eso?
2. ¿Qué es `~/.wine` y por qué el ejecutable está en `drive_c/Program Files/...`?
3. Si cambias la netlist a `XU1 0 inv out opamp`, ¿qué sale en el log y por qué?
4. ¿Por qué `cat` a veces muestra el log de LTspice con caracteres chinos?
5. Con $R_f$ = 47 kΩ y $R_{in}$ = 10 kΩ, ¿qué `g` esperas? ¿Un poco más o un poco menos de 4,7 en magnitud? Compruébalo agregando `47k` a la lista del `.step`.

---

## Fuentes
- Sesión con Claude del 2026-12-09 (instalación y prueba en esta PC) y nueva prueba del ejemplo el 2026-12-13.
- `opamp.sub` y `opamp.asy` de la biblioteca de LTspice 26.2.1 (leídos directamente).
- Comandos de WineHQ: los que usamos en la instalación. La página oficial (wiki.winehq.org/Ubuntu) queda por verificar si cambian de versión.
- Atajos: `KeyboardShortcutsBackup_20261209_192528.txt` en esta carpeta.
