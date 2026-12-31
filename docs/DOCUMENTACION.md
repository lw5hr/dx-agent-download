# DX Agent: guía de uso

*Creado por Diego – LW5HR, con **Javi – LU5FF** (QA Product Advocate). Gracias a Franco – LU2PWY, Juan Pablo – LU9HVR, Gustavo – LU7HW y Daniel – LU1HLH por probar las primeras versiones. Licencia MIT. Gracias a Pancho – LU4DCW, Javi – LU5FF, Enrique – CP6UA y Murf – N7UVH por su aporte. DX Agent es gratis y no tenemos intención de ganar dinero con él: un aporte nos ayuda a seguir adelante. Apoyá DX Agent: [Ko-fi](https://ko-fi.com/lw5hr) · [PayPal](https://paypal.me/diegodimunzio1) · también con cripto, [Cafecito](https://cafecito.app/lw5hr) · con tarjeta o transferencia, [Wise](https://wise.com/pay/me/diegod2572).
English version: [DOCUMENTATION.md](DOCUMENTATION.md).*

DX Agent vigila el DX cluster y la Reverse Beacon Network (RBN), compara cada
estación reportada con tu log ADIF y avisa cuando sale al aire una que todavía
necesitás. Funciona en tu PC, con un panel en el navegador, y solo requiere Python
3.11 o posterior: no hay nada más que instalar.

Responde tres preguntas en tiempo real:

- **¿Me falta esta estación en el log?** Un país nuevo (ATNO), una banda nueva, un
  modo nuevo o un indicativo de tu lista de seguimiento.
- **¿Es una DXpedición activa y realmente la necesito?** Sigue las listas de
  DXpediciones de NG3K, 425 DX News, Club Log y DXQSL e indica si trabajarla suma algo nuevo, te da una
  confirmación que falta o no suma nada.
- **¿Voy a obtener la confirmación?** Muestra si la estación sube sus QSOs a LoTW y
  puede descargar tus propias confirmaciones de LoTW.

Contenido:

1. [Inicio rápido](#1-inicio-rápido)
2. [Panel web](#2-panel-web)
3. [Página de configuración](#3-página-de-configuración)
4. [Comandos](#4-comandos)
5. [Cómo leer las alertas](#5-cómo-leer-las-alertas)
6. [El archivo de configuración](#6-el-archivo-de-configuración)
7. [Integración con LoTW](#7-integración-con-lotw)
8. [Cómo funciona](#8-cómo-funciona)
9. [Archivos del proyecto y datos descargados](#9-archivos-del-proyecto-y-datos-descargados)
10. [Limitaciones conocidas y solución de problemas](#10-limitaciones-conocidas-y-solución-de-problemas)

---

## 1. Inicio rápido

**Lo más fácil, en Windows:** bajar `dx-agent-<versión>-win64-setup.exe` y abrirlo. Instala DX
Agent para tu usuario en `%LOCALAPPDATA%\Programs\DX Agent`, sin pedir permisos de administrador,
y lo deja en el menú Inicio (y en el escritorio, si lo marcás). Ofrece además una parte opcional,
la ventana de escritorio (beta), que tiene su propio manual:
[DOCUMENTACION-QT.md](DOCUMENTACION-QT.md). Tu log y tu configuración no quedan en esa carpeta
sino en `%APPDATA%\DX Agent`, así que desinstalarlo desde Configuración > Aplicaciones borra el
programa y no los toca. Volver a abrir el instalador actualiza la copia instalada, o le saca o le
pone la ventana.

El instalador todavía no tiene firma de código, y la primera vez Windows muestra «Windows
protegió tu PC». Para seguir: **Más información** > **Ejecutar de todas formas**.

**Sin instalar nada:** descomprimir `dx-agent-<versión>-win64.zip` en cualquier carpeta y
hacer doble clic en **start-dx-agent.bat**. Ese zip ya trae Python.

DX Agent corre sin ventana y el panel se abre en el navegador. Arriba a la derecha del
panel, **Detener** lo cierra. Si se vuelve a hacer doble clic mientras corre, solo se abre el
panel. Si se abre una versión nueva con la anterior todavía en marcha, primero se cierra la
anterior (como con su botón Detener) y después arranca la nueva.

DX Agent le pide a Windows que no lo pase a «modo de eficiencia». Con DX Agent esperando
spots en segundo plano, ese modo lo hacía 3 o 4 veces más lento: la vista Log con un log
grande tardaba segundos en ordenar o borrar un QSO.

Si no puede arrancar, un cartel de Windows dice por qué. Lo que va mostrando queda en
`data/dx-agent.log`, en tu carpeta de DX Agent, y **start-dx-agent-console.bat** lo corre en
una ventana para verlo. Un error que corta algo queda en ese archivo también cuando DX Agent corre en
una ventana, con el detalle para mandarlo si hace falta.

El zip con el código, `dx-agent-<versión>-source.zip`, es otra cosa: requiere
[Python 3.11+](https://www.python.org/downloads/) instalado con «Add python.exe to PATH». Si
no está, start-dx-agent.bat lo avisa y ofrece instalarlo con winget.

Windows marca lo que baja de internet y avisa la primera vez que se ejecuta un programa así.
**Antes de descomprimir**, clic derecho en el `.zip` > **Propiedades** > tildar
**Desbloquear**, o `Unblock-File .\dx-agent-<versión>-win64.zip` en PowerShell. Descomprimido
de un zip desbloqueado, no avisa nunca, ni ahora ni en los arranques siguientes.

Una vez instalado, DX Agent se actualiza solo: esas descargas no pasan por el navegador, así
que no hay nada que desbloquear. La copia del instalador también, y Configuración > Aplicaciones
pasa a mostrar la versión nueva.

Windows dibuja todos los `.bat` con el icono de cmd. **create-shortcut.bat** (un doble clic
una vez) crea `DX Agent.lnk` al lado: el mismo lanzador, con el logo de DX Agent (`logo.ico`,
en esa misma carpeta). De ahí en más se usa el `.lnk`; si se mueve la carpeta hay que volver a
correrlo, porque el acceso directo guarda rutas absolutas.

Si se prefiere a mano: clic derecho en `start-dx-agent.bat` > **Crear acceso directo**, y en
sus **Propiedades** > **Cambiar icono** > **Examinar** se elige `logo.ico`, que está en la
misma carpeta.

**En Linux:** descomprimir `dx-agent-<versión>-linux-x86_64.tar.gz`, que también trae Python,
y usar su propio lanzador. Necesita glibc 2.17 o superior, o sea cualquier distribución de 64
bits normal:

```sh
tar -xzf dx-agent-<versión>-linux-x86_64.tar.gz
cd dx-agent
./start-dx-agent.sh
```

Ahí funciona todo salvo los programas de Windows; ver
[Limitaciones conocidas](#limitaciones-conocidas). Para usar tu propio Python 3.11+ en vez
del paquete, usar el zip con el código y `python3 -m dxagent run`.

**En una Mac:** descomprimir `dx-agent-<versión>-macos.tar.gz` con doble clic en Finder. Trae
Python para las Mac con Apple Silicon y para las Intel. Después, doble clic en
**start-dx-agent.command**, en la carpeta `dx-agent`: se abre la Terminal un momento y el
panel aparece en el navegador.

El paquete no está firmado por Apple, así que la primera vez macOS no lo deja abrir. Abrir
**Configuración del Sistema > Privacidad y seguridad**, hacer clic en **Abrir igualmente**
junto al aviso sobre start-dx-agent.command y confirmar. En macOS 14 o anterior también sirve
clic derecho sobre el archivo > **Abrir**. Desde ahí alcanza con un doble clic, o desde la
Terminal:

```sh
cd ~/Downloads/dx-agent
xattr -dr com.apple.quarantine .
./start-dx-agent.command
```

En la Mac también funciona todo salvo los programas de Windows
([Limitaciones conocidas](#limitaciones-conocidas)).

**Tu configuración y tus datos** se guardan fuera de la carpeta del programa, en una carpeta
tuya que usan todas las versiones. Son `config.toml` y la carpeta `data`, donde están el
historial de alertas, la contraseña de LoTW guardada y el log si empezaste de cero:

| Sistema | Carpeta |
|---|---|
| Windows | `%APPDATA%\DX Agent` |
| Mac | `~/Library/Application Support/DX Agent` |
| Linux | `~/.config/dx-agent` (o `$XDG_CONFIG_HOME/dx-agent`) |

**Configuración** muestra la ruta exacta de `config.toml`.

Hasta la 0.4.x se guardaban en la carpeta del programa. La primera vez que se abre una
versión más nueva, DX Agent copia la configuración y los datos desde ahí o desde la versión
anterior que esté al lado, por ejemplo `dx-agent-0.4.3-windows\dx-agent`, y lo avisa en el
panel. La versión vieja queda como estaba. Si no encuentra ninguna, el primer inicio crea
`config.toml` a partir de `config.example.toml`; después hay que configurar indicativo y log
en **Configuración**.

Para usar otro `config.toml`, indicar su ruta: `python -m dxagent -c ruta/config.toml run`
(sus datos van en `data`, al lado), o apuntar la variable de entorno `DXAGENT_HOME` a otra
carpeta. Para dos indicativos en países distintos, ver **Dos estaciones en países distintos**:
el segundo arranca con `--profile NOMBRE`.

Para actualizar alcanza con descomprimir la versión nueva donde se quiera y abrirla; la
carpeta vieja se puede borrar. Un paquete instalado también se actualiza solo: cuando el
release trae el paquete de este sistema y su `SHA256SUMS`, DX Agent lo baja, lo verifica y la
pastilla del encabezado ofrece **Instalar**. Ese botón reemplaza sus propios archivos, nunca
`data/` ni `config.toml`, y arranca de nuevo (ver **Actualizaciones**, más abajo).

Desde una terminal:

1. Abrir una terminal. En VS Code: **Terminal → New Terminal**.
2. Ir a la carpeta del proyecto:

   ```powershell
   cd C:\path\to\dx-agent
   ```

3. Iniciarlo:

   ```powershell
   python -m dxagent run
   ```

   El navegador abre el panel en **http://localhost:8073**.
4. La primera vez, hacer clic en **Configuración** (arriba a la derecha) y revisar el
   indicativo, la ruta del log ADIF y, si se quiere, la contraseña de LoTW. Luego
   **Guardar y aplicar**. (Si el panel aparece en inglés, el botón **EN** del
   encabezado lo pasa a español.)
5. Para detenerlo, presionar **Ctrl+C** en la terminal (muestra `73!`).

Usa el `config.toml` de tu carpeta de DX Agent (ver arriba), desde donde sea que se ejecute.
Para usar otro, indicar su ruta (sus datos van en `data`, al lado):

```powershell
python -m dxagent -c C:\path\to\config.toml run
```

En Linux son los mismos comandos con `python3` y `/path/to/dx-agent`.

Un arranque normal se ve así en la terminal, seguido de una línea por cada estación
necesitada:

```text
[log] 23817 QSOs, 271 DXCC entities (248 confirmed) from N0CALL_20261013_175723_backup.adi (1.6s)
[lotw] no LoTW password set - using confirmations from the ADIF log only
[dxped] NG3K 69, 425 DX News 71, Club Log 3 -> 106 DXpeditions
[dxped] 36 active now
[agent] alerting on: atno, dxpedition, new_band, new_mode, watchlist | bands: 160m ... 6m | modes: CW PHONE DIGI
[ui] dashboard at http://localhost:8073
[rbn-cw] connected to telnet.reversebeacon.net:7000
[rbn-ft8] connected to telnet.reversebeacon.net:7001
[cluster] connected to w3lpl.net:7373
[cluster] logged in as N0CALL
```

Cada 10 minutos imprime una línea de estado con la cantidad de spots procesados y de
alertas generadas.

**Notificaciones:** las alertas también aparecen como notificaciones de Windows
(Windows 10/11), y en el Centro de notificaciones de la Mac, sin instalar nada adicional. En
Windows, al hacer clic en una se abre el panel en esa estación (su grilla, con su fila a la vista). En
Linux necesitan `plyer` (`pip install plyer`); sin él, las alertas igual se ven en el panel.

**En el celular:** con un bot de Telegram tuyo, las mismas alertas llegan al teléfono aunque estés
lejos del equipo. Se configura en el panel y se explica en
[Alertas en el celular](#alertas-en-el-celular).

**En el panel**, las mismas alertas (y toda apertura en VHF, un ducto en 2 m y una DXpedición que
sale al aire) también aparecen arriba a la derecha, una debajo de la otra, la más nueva arriba: cada
una queda dos minutos (no mientras tenés el mouse encima), hasta que hacés clic o la cerrás con su ✕;
con dos o más, **Cerrar todos**. El clic te lleva: a la fila de la alerta en la lista (parpadea), con
el panel de su estación abierto; al mapa, la de un ducto. La de una estación que trabajás o sacás de
la lista se va.

---

## 2. Panel web

`run` inicia el panel y lo abre en el navegador en **http://localhost:8073**. La
terminal sigue funcionando igual que antes; el panel es otra vista del mismo agente y
se cierra al detener `run`.

```powershell
python -m dxagent run               # terminal + panel, abre el navegador
python -m dxagent run --no-browser  # panel activo, sin abrir una pestaña
python -m dxagent run --no-ui       # solo terminal
```

### Qué hay en la pantalla

| Zona | Qué muestra |
|---|---|
| **Encabezado** | Tu indicativo, una pastilla por fuente de spots, la de DXpediciones, la de propagación, los totales del log y los botones |
| **Filtros** | Tipo de alerta, banda, modo, continente y búsqueda |
| **Tabla de alertas** | Una fila por alerta, la más nueva arriba, con hora, estación, banda, modo y qué te falta |
| **Tira del bandmap** | La banda de la radio por frecuencia, alrededor del VFO (con una radio configurada) |
| **Pestaña Estación** | La grilla de ese país y dónde trabajaste ese indicativo |
| **Pestaña Ventanas** | A qué hora se escucha cerca tuyo cada país que te falta |
| **Pestaña DXpediciones** | Las activas y las que empiezan en los próximos 30 días |

#### Encabezado

Arriba de todo están tu indicativo, una pastilla por fuente de spots, la pastilla de
DXpediciones, la de propagación, los totales del log, los botones y el reloj UTC.

**La versión y las descargas.** Al lado del nombre va la versión. Mientras DX Agent baja
alguno de los archivos que mantiene al día (la lista de países, el Super Check Partial, el
número de manchas solares, las ionosondas, los pronósticos, las listas del Maratón, las
cumbres y los parques), aparece ahí una pastilla chica con su nombre y un punto que late:
**CTY**, **SCP**, **eSSN**, **Iono** y demás. Al pasar el mouse, la ayuda dice de qué se
trata. Las bajadas que se resuelven en un parpadeo no llegan a verse.

**Fuentes de spots.** Cada pastilla dice cuántos spots trae esa fuente y se pinta según el
estado: verde conectada, ámbar conectando, rojo caída. Al pasar el mouse muestra el servidor
y la hora del último spot. Un clic deja en la lista y en el mapa solo las estaciones que
escuchó esa fuente (ver [Filtros](#filtros)).

**DXpediciones.** La pastilla cuenta cuántas están dentro de sus fechas y cuántas de esas se
spotearon en los últimos 15 minutos, por ejemplo «48 · 6 en el aire». El punto queda verde
mientras alguna lo está, y un clic abre la pestaña DXpediciones.

**Propagación.** Muestra SFI, SN, A y K, el estado del campo en su punto y el nivel de la
tormenta cuando la hay: **G2** en rojo mientras dura, más suave cuando es solo el pronóstico
de hoy, **R1** por un apagón de radio. Cuando NOAA SWPC no tiene nada fresco, quedan guiones
grises. Su ayuda dice la antigüedad de cada valor, qué significan el A y el K y qué es cada
escala G, R y S.

**Botones.** Al pasar el mouse por encima dicen qué hace cada uno:

- **Acerca de** ⓘ: qué es DX Agent, quién lo hizo, los colaboradores, cómo apoyarlo, y la
  ayuda (el sitio web, el manual de usuario y la página de issues).
- **Configuración** ⚙: abre la página de Configuración. Ahí, un ícono de lista vuelve a las
  alertas.
- **EN/ES/PT/FR/IT**: idioma.
- **Tema**: medio círculo para Auto, sol para Claro, luna para Oscuro, una paleta para otro
  tema. Un clic abre el menú de temas.
- **Sonido**: un parlante, tachado si está apagado.
- **Pantalla completa**: cuatro esquinas. También la tecla **F**, y se sale con F o Esc.
- **Detener** (rojo): cierra DX Agent.

`#about` abre la ventana Acerca de.

**Ventana angosta.** Hasta 1800 px de ancho, las pastillas van debajo de tu indicativo y los
botones a todo el ancho. El chevron que las sigue las pliega a sus puntos de estado, en una
sola pastilla resaltada al lado del indicativo; un clic la vuelve a abrir. El navegador
recuerda si está plegada.

**Temas.** El botón **Tema** abre un menú con una muestra de los colores de cada uno: **Auto**
(sigue el modo claro u oscuro de Windows), **Claro**, **Oscuro**, **Alto contraste** (blanco
sobre negro) y **Alto contraste claro** (negro sobre blanco), **Solarized oscuro** y **claro**,
**Nord**, **Dracula**, **Sepia** (tonos de papel cálido), **Flexoki papel** y **Flexoki tinta**
(tinta sobre papel cálido, de [Flexoki](https://stephango.com/flexoki)) y **Noche** (azul marino
con un solo acento cian, el aire de instrumento de los programas de SDR). Un clic lo cambia y el
menú queda abierto para probar otro; un clic afuera o Esc lo cierra. Los temas cambian el fondo,
los paneles, el texto, el acento y el mar y la tierra del mapa. Los colores de bandas y modos
siguen siendo los del tema claro u oscuro, elegidos para que se distingan también con
daltonismo. Dracula trae además sus propios colores de alertas, estados y grilla (de la
[especificación de Dracula](https://draculatheme.com/spec)), con los grises aclarados donde los
de la especificación no llegarían a un contraste legible, y el par Flexoki trae sus acentos: los
valores 600 sobre el papel y los 400 sobre el negro. El navegador recuerda la elección, y un
enlace puede forzar uno: `http://localhost:8073/?theme=light` (o `dark`, `hc`, `hcl`,
`sol-dark`, `sol-light`, `nord`, `dracula`, `sepia`, `flexoki-paper`, `flexoki-ink`, `noche`).

**Aspecto.** Arriba de los temas, el mismo menú elige el aspecto del panel: **Clásico**, el de
siempre y el que viene por defecto, o **Transceptor**, que trae sus propios colores para cada uno
de los doce temas, esquinas rectas y tres tipografías que vienen con el programa, así que no hace
falta internet para verlas: IBM Plex Mono para el texto, Barlow Condensed para las etiquetas y
Share Tech Mono para las lecturas grandes. Las tres tienen licencia SIL OFL, y la primera y la
última viajan con otro nombre porque la licencia reserva el original para la versión sin recortar.
Los filtros, las alertas y las acciones son los mismos con los dos aspectos. El navegador recuerda
la elección, y un enlace también puede forzarla: `?look=rig` o `?look=classic`.

En Transceptor, la cabecera se reordena en un **panel frontal** de tres columnas: a la izquierda
DX AGENT con su versión, la estación (con varios indicativos es el selector de siempre) y los
totales del log; en el centro la radio, con sus VFO, TX y SPLIT, la banda y el modo, la frecuencia
grande (la rueda del mouse sobre cada dígito sigue moviéndola) y el S-meter de 24 barras cuando la
radio lo informa; a la derecha los botones de siempre, cada uno con su color, el reloj UTC y SFI, SN, A y K en una grilla,
con el mismo cartel al pasar el puntero. Debajo hay una **franja**: a la izquierda la última alerta
que avisa (EN AIRE, el indicativo, qué es y dónde), que reemplaza al cartel que flotaba. Toma las
alertas que suenan (prioridad 1 y 2: ATNO, banda nueva, DXpediciones), o más si en Configuración las
ventanitas tienen un nivel más alto. Como pasan rápido, el botón con la flecha y un número abre las
últimas 20, la más nueva arriba, con la hora, el indicativo, qué es, el país y la frecuencia; un clic
en una te lleva a su fila. El indicativo lleva a su fila, Sintonizar sintoniza donde hay radio y la × silencia la franja 5 minutos:
las que entren mientras tanto quedan en la flecha, y Mostrar ahora corta el silencio. A la derecha están
las fuentes, cada una con su LED y su cuenta. Es la misma información que antes, en otro lugar.

El último botón del panel frontal, una flecha, corre a la izquierda toda la parte de arriba (el panel
frontal, la franja y los controles de la lista), que queda solo sobre la lista, y el panel de estación sube
hasta el borde de arriba de la ventana. Con otro clic, la parte de arriba vuelve a todo el ancho. El
navegador recuerda cómo lo dejaste. En una ventana angosta, donde el panel de estación va debajo de la
lista, la parte de arriba sigue a todo el ancho.

**Cada vista con lo suyo.** Lista, Mapa y Log recuerdan por separado cómo los dejaste: el panel de
estación, los filtros, la consola de QSO, las pastillas de Clásico y, en Transceptor, la parte de
arriba. Si en el mapa plegás todo, la lista queda como estaba. La primera vez, cada vista arranca
como tenías todo hasta ahora.

Los controles de la lista van compactos, cada grupo con su nombre a la izquierda. En la primera línea
están **Banda** y **Modo**: cada tecla muestra su nombre y su cuenta de spots, con una barra fina en el
borde de abajo que se llena con la actividad, en el color de la banda o del modo. En la segunda está
**Lo que te falta**: cada tipo de alerta es su código de tres letras (ATN, DXF, BND, MOD, GRD, PFX...)
con su cuenta, y el nombre entero aparece al pasar el cursor. Elegir uno filtra como siempre, y mientras
haya alguno elegido los demás se apagan.

Debajo de los controles, separadas por una línea, van las pestañas Lista, Mapa y Log, cada una con su ícono
en un color propio que también subraya la abierta, **Más filtros**, la búsqueda, Limpiar filtros, la
cuenta de filas y Limpiar lista, justo arriba de la tabla. Más filtros abre un menú con **Alerta** (50-144
MHz y Su hora), **Continente** (también con cuenta y barra), **Ver** (cerca tuyo, ocultar confirmadas,
solo LoTW), **Actividad** y el ⚙, que se cierra con un clic afuera o con Esc. El botón dice cuántos de
esos filtros están puestos, así no se pierden con el menú cerrado. Los filtros, las cuentas y las
alertas son los mismos. En la tabla, el código de cada alerta abre la columna de lo
que te falta, el país va al lado del indicativo, la banda es un cuadradito de su color con su número, el
modo va como texto, los kHz van en el color de acento y VOACAP suma un medidor de diez segmentos, en
verde desde el 60 % y en el acento por debajo (todos apagados cuando VOACAP no tiene cifra). La fila
elegida tiene el fondo de selección y un borde a la izquierda. Las columnas, el orden y el menú de
columnas (clic derecho en un encabezado) andan igual; ocultar Alerta o País en ese menú oculta el código
o el país de la fila.

El panel de estación, a la derecha, va sobre el color de panel. Sus pestañas son etiquetas con un borde
de acento la abierta. Arriba va el indicativo grande con la estrella para seguirlo, y debajo el país, el
DXCC, el continente y las zonas CQ e ITU; el puesto en el Most Wanted y lo que tenés del país (por ejemplo
Trabajado y confirmado) son etiquetas cuadradas con borde. Los dos rumbos van en dos celdas, el paso corto
sobre el fondo de la página y el mejor según VOACAP resaltado. En la matriz banda por modo las celdas
miden 18 px: confirmada rellena en verde, trabajada con borde de acento y vacía en gris. El anillo de las
estaciones al aire ahora es un contorno de 2 px, con el color del chance de VOACAP. Los botones son los
de siempre. En una ventana angosta el panel baja debajo de la lista, la página se desplaza y la lista
conserva su alto.

La consola de abajo, el dock, va sobre el color de panel con tres columnas que se acomodan solas según el
ancho (en una ventana angosta quedan una debajo de la otra), separadas por una línea. Arriba va una barra
con la pestaña **Cargar un QSO**, con el borde de acento si está abierta, y **Sintonizar** a la
derecha, en el color de acento. La primera columna es el formulario del QSO. Con los detalles plegados, arriba
va una línea con la estación, la fecha y la hora UTC con las que se va a guardar el QSO (desplegados, lo dicen
sus campos). Cada campo lleva su nombre
arriba, en la tipografía de etiquetas, y es una caja cuadrada de 36 px con borde fino sobre el fondo de la
página. El indicativo es más alto (40 px), en negrita y con el borde de acento, y **Guardar QSO** es el
botón principal. La segunda columna está siempre a la vista, sin pestaña para abrirla. Arriba va el historial
con el indicativo del formulario: cuántos QSO tenés con esa estación, cuántos confirmados y, a la derecha,
**Ver en el Log**, que abre la vista Log con todos. Debajo van los últimos QSO: tres, salvo que elijas otra
cantidad (cada aspecto guarda la suya). En los dos, LoTW, QSL y eQSL son etiquetas: con borde verde si está confirmado, punteado si no y
discontinuo en el acento si solo se envió. La tercera es la del CW: la velocidad con **−** y **+** en una sola caja, y las teclas F1 a F7 con
**Esc / Parar** en dos filas de cuatro, con las teclas de 32 px y un borde inferior de 3 px (un mensaje
largo se corta, como en Clásico). Es el
mismo formulario, el mismo historial y las mismas teclas de antes: cambia cómo se ven y dónde están.

#### Filtros

Los filtros van en tres filas separadas por una línea: arriba el tipo de alerta, con
**Lista** / **Mapa** y **Limpiar lista**; en el medio, banda, modo y los demás filtros; abajo,
continente y la búsqueda.

El cuadro de búsqueda toma un indicativo o un país, escrito en castellano o en inglés, con
tildes o sin ellas: **Estados Unidos**, **Japon** o **United States**. También toma un grid
(**FN**, **FN42** o **FN42aa**) y deja las estaciones cuyo spot trae un cuadrado dentro de ese: las
decodificaciones de FT8 y FT4, PSKReporter o un grid en el comentario del cluster. **Continente** deja las
estaciones de los continentes elegidos (AF, AN, AS, EU, NA, OC, SA), para quedarte con hacia
donde apunta tu antena. Tu propio indicativo spoteado se ve siempre.

Solo aparecen los tipos de alerta, las bandas y los modos de tus alertas en Configuración. El
⚙ junto a Limpiar filtros, o Configuración → Filtros sobre la lista, elige cuáles de
**Bandas**, **Modos**, **Buscar**, **Continente**, **Solo cerca tuyo**, **Ocultar confirmados**,
**Solo LoTW** y **Actividad** se ven; uno oculto queda apagado y lo que tenía elegido se
destilda, así no filtra sin que lo veas. El ⚙ al final de los tipos de alerta, o Configuración →
Tipos de alerta sobre la lista, hace lo mismo con ellos: un tipo oculto ahí sigue alertando, solo
se va su filtro.

Los modos van en dos niveles. El grupo manda: **CW**, **FONÍA** o **DIGI** es lo que alerta, lo
que cuenta como modo nuevo y lo que dice la fila. Debajo del grupo, si **Modos digitales en los
filtros** está marcado en Configuración, hay un botón para cada uno de los tres modos que se
desglosan: **FT8** y **FT4** (los dos que escuchan los skimmers de la RBN, cada uno con su
frecuencia) y **RTTY** (la RBN lo informa y los concursos lo usan). Así te quedás solo con RTTY sin
tocar nada más. El botón del grupo los abarca a todos, y un spot sin modo informado aparece ahí y
no en el de un modo suelto, porque la franja digital del plan de bandas no dice cuál es.

Los demás modos digitales (**JT65**, **JT9**, **Q65**, **MSK144**, **JS8**, **PSK31**, **PSK63**,
**FST4**, **WSPR**, **OLIVIA**, **SSTV**...) no llevan botón: se ven en su fila, tal como los
informa el spot, y cuentan como digital. Un modo que DX Agent no reconoce también cuenta como
digital, solo que la fila dice `?` porque lo sacó de la frecuencia y no del spot.

Todo eso vale para la lista. Las alertas tienen su propio filtro por modo, en Configuración → Alertas
→ **Modos** (#158): debajo de los tres botones de grupo hay una fila de botones por categoría,
**Fonía** (SSB, AM, FM), **Digitales** (FT8, FT4, RTTY, PSK, JS8, JT65, JT9, MSK144, OLIVIA, HELL,
SSTV, PACKET, Q65, VARA) y **Voz digital** (D-STAR, C4FM, DMR, FreeDV), y un campo **Otros** para
cualquier modo que no esté, separados por comas. La fila de una categoría se apaga mientras su
grupo esté apagado, y la de voz digital depende de fonía: D-STAR, C4FM, DMR y FreeDV cuentan como
fonía, igual que en el DXCC. Si elegís modos sueltos dentro de un grupo, ese grupo alerta solo por
esos; un grupo sin ninguno elegido alerta por todos sus modos. Con FT8 y FT4 elegidos, un spot de
RTTY no alerta, y CW y fonía siguen igual. Un spot que no dice su modo (no trae ninguno, o trae
solo el del plan de bandas) va por su grupo y pasa; FT8 en su frecuencia de dial sí cuenta como
modo conocido, y FT4 no, porque sus frecuencias caen entre las de RTTY. USB y LSB valen como SSB, PSK31 y PSK63 como PSK, JT65A como JT65 y FELDHELL
como HELL. FM y AM no se leen del comentario, porque "fm" suele ser "from": con solo FM elegido
alerta la fonía que no dice su modo, y no la que dice SSB. Lo elegido en un grupo apagado se guarda
igual, para cuando lo vuelvas a prender. Lo que cuenta como modo nuevo sigue siendo el grupo.

Debajo de esas filas está la casilla **Cada modo cuenta por separado** (`alerts.each_mode`, #225),
apagada de fábrica. Si la activás, MODO NUEVO y BANDA+MODO se cuentan por modo y no por grupo: un
país que trabajaste en FT8 en 15 m no cubre RTTY en 15 m, así que un spot de RTTY de ese país en
15 m avisa MODO NUEVO si nunca lo trabajaste en RTTY, o BANDA+MODO si lo trabajaste en RTTY en otra
banda. Pasa lo mismo con una DXpedición o un indicativo de tu lista de seguimiento (con el alcance
en banda y modo), con lo que dice Qué te falta y con el tiempo de espera. El modo de cada QSO sale
del SUBMODE del log si lo tiene (FT4, no MFSK) y se nombra como en las filas de arriba. Un spot que
no dice su modo va por su grupo, igual que en el filtro. Los diplomas (DXCC, WAZ, WAS) siguen
contando por grupo, como piden sus reglas, y también las estadísticas, el Marathon y Ventanas.

Con la casilla prendida, la grilla de la pestaña Estación se desglosa igual (#243). Debajo de
**FONÍA** aparece una fila **SSB** y debajo de **DIGI**, una por **FT8**, **FT4** y **RTTY**, más
una por cualquier otro modo que ese país tenga trabajado (PSK, JS8, MSK144...). Un país que en
15 m solo trabajaste en FT8 muestra FT8 trabajado y RTTY vacío en 15 m, que es lo mismo que dice
la alerta. La fila del grupo queda arriba con el casillero del DXCC (para la ARRL, FT8 y RTTY son
un solo Digital), y cada fila de modo va sangrada debajo, con los QSOs de ese modo y nada más,
también en la tarjeta de la celda. Con la casilla apagada la grilla es la de siempre: CW, fonía y
digital.

Cada opción dice cuántas estaciones mostraría con los demás filtros como están. Con 20 m
elegido, los modos dicen cuántas hay en 20 m; una estación en varias bandas cuenta como una.
Sin ningún botón seleccionado se muestra todo.

Una alerta cuenta para cada uno de sus motivos, así que una DXpedición en tu lista de
seguimiento aparece tanto en **DXPED FALTA** como en **SIGUIENDO**. Con varios tipos elegidos
se ve cualquiera de ellos, salvo **SIGUIENDO**: junto con otro tipo, quedan solo tus
indicativos en seguimiento que además son de ese tipo. Por ejemplo, **SIGUIENDO** +
**BANDA+MODO** deja los que seguís en una banda y modo que te faltan, con sus filas SPOT según
lo que suman.

**Las filas SPOT** son los spots de tus indicativos en seguimiento que no dieron alerta.
**SIGUIENDO** los muestra aunque no sumen, en gris, para que veas cuándo están en el aire.

Van una por estación, banda y modo, con el spot más reciente y **×N** la cantidad (un CQ lo
escuchan varios skimmers de la RBN a la vez); pasando el mouse se ve quién la escuchó. Los
anteriores a una alerta de esa estación, banda y modo quedan representados por la alerta.

Una fila SPOT que todavía te suma algo, porque no dio alerta propia ya que la misma alerta no se
repite durante el tiempo de espera, va con el color de lo que suma en vez de gris.
Dos filtros de una casilla:

- **Ocultar confirmados** saca las estaciones cuya entidad ya tenés confirmada en esa banda y
  modo, sea una alerta de indicativo nuevo o una fila SPOT. Quedan solo las que suman a tu log.
- **Solo LoTW** deja las estaciones que subieron a LoTW en los últimos 12 meses y todas las
  DXpediciones, anuncien LoTW o no: las primeras probablemente confirmen, y una DXpedición puede
  confirmar más adelante o al menos deja el QSO para OQRS.

**Una fuente a la vez.** Un clic en la pastilla de una fuente del encabezado (Cluster, RBN CW,
RBN FT8, PSKReporter, WSJT-X) deja las filas que spoteó esa fuente y las estaciones que
escuchó en esa banda en los últimos 15 minutos, la haya spoteado quien sea primero. Las filas
de la lista son alertas, lo que te suma al log: muchas menos que los spots que cuenta la
pastilla. La pastilla queda resaltada y los filtros plegados lo dicen; otro clic o **Limpiar
filtros** vuelve a mostrar todas las fuentes. En WSJT-X, las que decodificó tu propio WSJT-X o
JTDX, las que se escuchan donde estás.

**Una sola estación.** La **✕** al lado de su indicativo, que aparece con el mouse sobre la
fila, o clic derecho en la fila → **Quitar de la lista**, saca esa estación en esa banda de la
lista y del panadaptador de la radio, en todos los paneles abiertos. Su tiempo sin repetir
sigue, así que vuelve a avisar cuando termine.

**No avisar más por este indicativo.** Clic derecho en la fila → **No avisar más por este
indicativo** agrega esa estación a **Ignorar** (Configuración → Alertas) sin abrir la
configuración. Sus filas de todas las bandas salen de la lista y del panadaptador, y no vuelve a
alertar por ninguna fuente: cluster, RBN o WSJT-X. Con otro clic derecho, **Volver a avisar por
este indicativo** la saca de Ignorar. Sirve para sacarte de encima las estaciones que no
confirman sin renunciar a las DXpediciones, que el filtro **Solo LoTW** deja pasar igual.

El **ancla** al lado de la ✕, **Fijar en la lista**, hace lo contrario: deja esa estación, en
esa banda y modo, en la lista aunque haga mucho que no se spotea, resaltada y con su ancla a la
vista. Cada fila tiene la suya: si la estación está en 20 m en CW y en FT8, fijás una y la otra
queda como estaba. Va arriba de todo con cualquier orden, salvo ordenada por frecuencia: ahí se
queda en su banda, en su lugar por frecuencia, y la línea de la banda no se repite. No la saca
**Quitar de la lista después de**, ni que la lista esté llena, ni **Limpiar lista**, ni reiniciar
DX Agent. Queda fijada hasta que la saques con su ✕, la trabajes en esa banda después de fijarla
(lo dice tu log; guarda la banda, así que se sueltan las anclas de esa estación en esa banda) o
hagas clic otra vez en su ancla. Un QSO de antes no cuenta: una DXpedición que ya tenés en esa
banda y te falta en otro modo queda fijada aunque registres otros QSOs. En todos los paneles
abiertos y en el panadaptador.

**Limpiar lista** pide confirmación y vacía la lista de alertas en todos los paneles abiertos
y también al recargar. Reinicia el tiempo sin repetir, así que lo que siga en el aire vuelve a
avisar en su próximo spot. El historial de alertas (`data/dxagent.db`) y los últimos spots de
la pestaña Estación se conservan.

**Plegar.** La flecha al lado de **Lista** / **Mapa** pliega los filtros en una línea que dice
lo elegido, por ejemplo «FILTROS 20m · CW», resaltada mientras haya un filtro puesto. La
búsqueda, Limpiar filtros, el contador y Limpiar lista quedan. El navegador recuerda los
filtros y si están plegados.

#### Tabla de alertas

Una fila por alerta, la más nueva arriba y coloreada según el tipo. Trae la hora UTC, el tipo,
el indicativo, los kHz, la banda, el modo, el país, qué te falta, si la estación sube a LoTW,
la chance de un QSO a esta hora según VOACAP (ver **La predicción: VOACAP**), si se escucha
cerca tuyo y quién la escuchó.

**Orden.** Al hacer clic en el encabezado de una columna se ordena por ella: kHz, banda, modo
agrupado en CW, fonía y digital, país. **Alerta** y **Qué te falta** ponen primero lo más
buscado; **LoTW**, las subidas más recientes. Otro clic ordena al revés, y un tercero vuelve a
lo más nuevo arriba. La flecha muestra el orden. Las filas sin dato en esa columna van al
final, los empates quedan con la más nueva primero, las alertas nuevas entran en su lugar y
el orden se recuerda en el navegador.

**Por frecuencia, una línea por banda.** Ordenada por **kHz**, la lista abre cada banda con una
línea propia, del color de la banda y con su nombre: las estaciones quedan juntas y no hace falta
leer la columna para ver dónde termina una banda y empieza la siguiente. Las fijadas se quedan en
su banda, en su lugar por frecuencia (en los otros órdenes van arriba de todo). Los otros órdenes
no llevan líneas.

**Columnas.** Si en tu pantalla no entran todas, un clic derecho en cualquier encabezado abre
la lista de columnas con una casilla para cada una: destildá las que no leés y la tabla se
angosta en el momento. El menú queda abierto mientras tildás, y **Mostrar todas** las vuelve
a poner. El indicativo se ve siempre, y lo que elegís queda guardado en el navegador. Con el
teclado, la tecla de menú (o Mayús+F10) sobre un encabezado abre la misma lista.

**Qué cambia en una fila.** Las filas nuevas destellan. Un spot más nuevo de la misma
estación, banda y modo actualiza la fila aunque no avise, porque la misma alerta no se repite:
cambia la hora, la frecuencia, el modo y quién la escuchó (**×N**). Así la fila muestra dónde
está la estación ahora, y el botón Sintonizar va ahí. La fila no se mueve: la lista pone arriba
lo que entró último, por la hora de la alerta y no por la del último spot. Así las alertas nuevas
no quedan debajo de las estaciones que el RBN vuelve a spotear a cada rato. La ventana de
escritorio y la API usan el mismo orden.

**Antigüedad.** Las filas se atenúan a los 10 minutos del último spot de la estación, y más a
los 30. Al pasar el mouse se ve la antigüedad y la hora de la alerta. Con **Quitar de la lista
después de** en Configuración, salen de la lista pasados esos minutos.

#### Pestaña Estación

Al hacer clic en una alerta, o al escribir un indicativo en el cuadro, aparece la grilla banda
× modo de ese país: **C** verde es confirmado, **W** ámbar trabajado y gris no trabajado. Un
anillo marca las bandas y modos donde la spotearon en los últimos 15 minutos, con un
punto sobre la banda, y parpadea el más reciente. El color del anillo es la chance de VOACAP a
esta hora en esa banda y modo: verde desde 50 %, amarillo desde 10 % y gris por debajo (ver
**La predicción: VOACAP**). Con **Cada modo cuenta por separado** prendida en Configuración,
debajo de las filas de fonía y digital va una por modo, sangrada: SSB, FT8, FT4 y RTTY, y las que
hagan falta para los otros modos que ese país tenga trabajados. La fila del grupo sigue siendo la
del DXCC.

Debajo está dónde trabajaste ese indicativo exacto, una fila por modo como lo registraste
(FT8, FT4, SSB…), en las mismas columnas: ✓ verde confirmado, ✓ ámbar trabajado y **NEW** para
una banda y modo que todavía son nuevos para el país. Si nunca lo trabajaste, la tabla aparece
igual, con una fila para CW, fonía y digital y solo los NEW, y el título dice que no está en tu
log.

Si tu log tiene QSOs con ese indicativo cargados con el DXCC de otro país, debajo de la tabla un
aviso dice cuántos son y para qué país cuentan. Esos QSOs no suman para el país del indicativo: por
eso la tabla puede mostrar ✓ y la grilla del país seguir vacía, y una alerta llamarlo modo nuevo.
Si es un error, corregí el DXCC en tu logger. Siguen el estado de LoTW, los datos de
la DXpedición, quién lo escucha más cerca tuyo, un botón **Consultar PSKReporter** (o, en
vivo, los receptores que la reportan a medida que llegan), los botones **Ver solo** este
indicativo, **Ventanas** y **Spotear**, sus últimos spots y los enlaces a QRZ.com, HamQTH
y DXWatch. La estrella **☆** al lado del indicativo lo suma a la lista de seguimiento.

**El panel plegado.** La flecha a la derecha de las pestañas lo pliega a una columna con sus
íconos: una radio, el globo, una montaña y un trofeo. Ahí se siguen viendo las DXpediciones en
el aire y el puntaje del Marathon, y un clic en un ícono abre esa pestaña. En una pantalla
angosta queda solo la fila de pestañas, debajo de la lista. Con el panel plegado, al pasar el
mouse por una fila de la lista aparece la tarjeta de esa estación: su país, el estado y la
grilla banda × modo. El navegador recuerda si está plegado.

**¿Qué estación fue?** Al pasar el mouse sobre una celda **C** o **W** de la grilla, una
tarjeta lista los QSOs que la hicieron: indicativo, fecha, modo y un **✓** si está confirmado,
del más nuevo al más viejo, hasta ocho (después, «+N más»). Es la forma más rápida de saber si
el QSO de 20 m con Santo Tomé fue la expedición actual u otra estación de hace años. En una celda
de una fila por modo, la tarjeta lista solo los QSOs de ese modo. La celda
sigue mostrando eso y, si la estación está en el aire, su último spot.

**En el aire.** La grilla también muestra dónde está transmitiendo la estación ahora:

- **Un anillo** en cada banda y modo donde la spotearon (cluster o RBN) en los últimos 15
  minutos, con un punto ● sobre esa banda. El anillo va separado del cuadro, así se ve igual
  sobre una **C** confirmada, una **W** trabajada o un cuadro vacío; sobre uno vacío, la
  estación está en el aire en una banda que te falta.
- **El color del anillo** es la chance de esta hora en esa banda y modo según VOACAP, la misma
  cifra de la columna de la lista: verde desde 50 %, amarillo desde 10 % y gris por debajo (ver
  **La predicción: VOACAP**). El anillo va separado del cuadro, y su verde y su amarillo son más
  vivos que los del relleno, así no se confunde con el verde de una **C** ni el ámbar de una **W**.
  Sin número de VOACAP, como en 6 m, el anillo queda punteado.
- **Parpadeo** solo en el cuadro del spot más reciente, donde está ahora. Los otros quedan con
  el anillo fijo, y el parpadeo pasa al cuadro cuando llega un spot en otra banda.
- **En varias bandas a la vez**, como una DXpedición con varias estaciones (S9R, por ejemplo):
  cada banda spoteada en los últimos 15 minutos tiene su anillo, y parpadea la más reciente.
- **Al pasar el mouse** por cualquier cuadro: la chance de VOACAP de esta hora en esa banda y
  modo, y las próximas 24 horas en una tira de cuadraditos, uno por hora: más intenso cuanto
  mejor la chance, rayado el que conviene por el paso largo y marcada la hora actual. Con un
  spot, además, cuándo la spotearon, en qué frecuencia y modo, y quién.
- **Un clic** en un cuadro con anillo, con una radio configurada (ver Sintonizar la radio),
  sintoniza el spot más reciente de esa banda y modo, y el botón Sintonizar queda en ese spot.
- Un spot que no dice su modo marca la banda entera. Sin spots durante 15 minutos, el anillo y
  el punto se apagan. Con las animaciones de Windows apagadas, el más reciente tiene un anillo
  más grueso en vez de parpadear.

#### Pestaña Ventanas

Cuándo se escucha cerca tuyo cada país que todavía te falta, con una fila por país: su puesto
en el Most Wanted y sus 24 horas como una línea de barras. Ordená por **A–Z**, **Most Wanted**
o **Esta hora**. Al hacer clic se abre cada banda y modo hora por hora, con quién lo escuchó y
a qué distancia, y las horas vacías completadas con VOACAP. **Faltan** / **Todos** (ver
Ventanas).

#### Pestaña DXpediciones

Muestra las DXpediciones activas y las que empiezan en los próximos 30 días, más abajo las anunciadas sin fecha. Cada una lleva
una etiqueta: **ATNO**, **No confirmado** o cuántas bandas tenés, por ejemplo «1 de 10
bandas»: turquesa si son menos de la mitad, violeta si son la mitad o más pero no todas, y
gris solo cuando tenés el país en todas tus bandas.

**Orden.** Arriba, **Orden** elige entre las que están en el aire (spoteadas en los últimos 15
minutos, la más reciente primero), el puesto en el **Most Wanted** de Club Log (el país más
buscado primero) o la fecha de inicio. **Solo las que faltan** oculta las que ya tenés en la
mayoría de las bandas.

**Línea de tiempo.** Arriba, **Lista** / **Línea de tiempo** cambia las tarjetas por un
calendario con una fila por DXpedición, desde hace una semana hasta
dentro de 30 días (en días UTC, con los fines de semana sombreados y el día de hoy marcado).
Cada barra tiene el color de tu estado, como la etiqueta de la tarjeta; la que está en el aire
lleva borde verde, y un clic abre su grilla. Una barra que sigue antes o después del rango
termina recta en el borde, y un extremo que se desvanece es una fecha que nadie anunció: el
inicio de las que 425 DX News da solo con «till 31/10», o el final de las que conocemos solo
por Club Log, que dice hasta cuándo subieron QSOs pero no cuándo terminan. **Solo las que
faltan** vale también acá, y el navegador recuerda la vista. Con la pantalla ancha, **« 60 días**
ensancha el panel hacia la izquierda, sobre la lista o el mapa, y muestra los próximos 60 días;
vuelve a su ancho con **30 días »**, al cambiar de pestaña o de vista o al plegar el panel. Mientras
está ancho, la consola de QSO se pliega, y se vuelve a abrir al volver al ancho de siempre.

Arriba de las barras, una leyenda dice qué es cada color, el desvanecido y el borde verde. Un
clic en un estado (ATNO, No confirmado, Pocas bandas, Casi todas o Todas tus bandas) oculta
esas barras y otro las vuelve a mostrar; las que están en el aire se ven siempre, y el
navegador recuerda cuáles ocultaste.

La línea de tiempo tiene su propio **Orden**, que arranca por **Inicio**: **En el aire**, **Most
Wanted**, **Estado** (primero las ATNO, después las no confirmadas y después las que tenés en
menos bandas), **Inicio** y **Fin** (primero las que terminan antes y al final las que no tienen
fecha de fin). Lo que el criterio no separa va por fecha de inicio.

Cada tarjeta muestra sus fuentes y el puesto en el Most Wanted de Club Log, y las spoteadas en
los últimos 15 minutos van en verde como **EN EL AIRE**. Al hacer clic se abre su grilla, y la
**☆** la agrega a tu lista de seguimiento.

Cuando la estación está transmitiendo en vivo en Club Log, la tarjeta suma una línea **EN VIVO**
con la hora del último QSO que subió y hace cuánto fue, y un clic abre su livestream. Es la señal
más directa de que están en el aire y con el log al día: si el último QSO es de hace dos minutos,
lo que trabajaste aparece en su log en minutos.

#### Colores

**Colores de banda.** Cada banda de HF y 6 m tiene el suyo, y se usa en la etiqueta de banda
de la tabla, en los filtros de banda, en la grilla de la estación y en la configuración: 160
ámbar, 80 violeta, 60 rojo, 40 azul, 30 oliva, 20 rosa, 17 verde, 15 turquesa, 12 marrón, 10
púrpura y 6 naranja (4 m, 2 m y 70 cm comparten el gris).

El orden se verificó con un simulador de daltonismo para que las bandas vecinas se distingan,
y la etiqueta siempre dice el nombre de la banda: el color nunca es la única pista.

**Colores de modo.** La etiqueta de modo de la tabla, y la de los spots de una estación, toma
el color de su grupo: CW azul, fonía (SSB, AM, FM) ámbar y digitales (FT8, FT4, RTTY…) rosa.
Lo mismo los filtros de modo. Un modo que DX Agent adivinó tiene borde punteado; uno
desconocido, gris.

**Fox/Hound y SuperFox.** En FT8, la etiqueta puede agregar `F/H?` o `SuperFox?`. Al pasar el
mouse se aclara si lo informó un spotter, si WSJT-X decodificó un mensaje compuesto compatible
con Fox/Hound (también lo puede enviar MSHV), o si varias decodificaciones con los mismos datos
de señal sugieren SuperFox. Son indicios: no confirman la configuración de la estación y pueden
coincidir señales distintas. Se mantienen 15 minutos desde el último indicio, para el mismo
indicativo y banda y hasta 1,5 kHz de diferencia; un spot que solo los hereda no renueva ese plazo.
La frecuencia sola no identifica estos modos. Para usar las decodificaciones propias, WSJT-X o
JTDX tiene que enviar sus mensajes UDP a DX Agent (ver «Lo que decodifica tu WSJT-X»).

### Sintonizar la radio

Con una radio configurada (Configuración → **Radio (botón Sintonizar)**), al hacer clic en la
frecuencia de una alerta DX Agent le pide a tu programa de log o de control de la radio que se
mueva a esa frecuencia, y la estación se abre a la derecha, igual que al hacer clic en la fila.

En la consola aparece un botón **Sintonizar** después de las radios. Sintoniza la fila en la que
hiciste clic en la lista, que queda resaltada más fuerte que las otras filas del mismo
indicativo; si no hay ninguna, va al último spot de esa estación. Un solo botón va al lado de
las radios si entra; un botón por slice o por radio va en una línea propia debajo, y la consola
crece en alto mientras la lista o el mapa le dejan el lugar. Con el logbook de DX Agent apagado
no hay consola, y el botón está en la pestaña Estación. Un mensaje arriba a la derecha dice si
funcionó.

**Protección durante la transmisión.** DX Agent comprueba que la radio esté en recepción (PTT
desactivado) antes de cambiar frecuencia, banda o VFO. Si informa TX, o si no puede verificar el
estado, bloquea el cambio. En TCI también puede guardar el último pedido hasta confirmar RX. Una
configuración vieja `tci_tx_guard = "off"` se trata como `block`: ya no desactiva la protección.
Por flrig, sintonizar está apagado salvo con `rig.flrig_tx_guard = "ptt"` (ver abajo); leer la
radio funciona igual.

**Esto no es un enclavamiento absoluto.** Leer el PTT y ejecutar el comando son operaciones
separadas: la transmisión puede empezar entre las dos, y el estado informado puede llegar tarde
o ser incorrecto. DX Agent tampoco puede impedir cambios desde la propia radio u otra
aplicación, incluidos los clics en el panadaptador de AetherSDR. Verificá en condiciones seguras
que el PTT de tu instalación se informe bien. Si tiene que ser imposible cambiar la frecuencia
en TX, hace falta un enclavamiento físico o un bloqueo atómico en el equipo.

| Destino | Cómo se comunica DX Agent | Puerto por defecto | ¿También el modo? |
|---------|---------------------------|--------------------|-------------------|
| Log4OM 2 | Frecuencia y modo por OmniRig; UDP `SetCallsign` para Log4OM | 2241 | sí, por OmniRig |
| N1MM Logger+ | UDP `radio_setfrequency` (kHz); sintoniza solo mientras un `RadioInfo` (cada 10 s) diga que el programa recibe | 13064 | no |
| DXLog.net | El mismo mensaje y `RadioInfo` de N1MM (Options → Broadcast, formato N1MM) | 13064 | no |
| OmniRig | COM de Windows, mediante PowerShell; radio 1 o 2 | — | sí |
| Hamlib rigctld | TCP `V VFOA` + `F <Hz>` / `M <modo> -1`; split con `S 1 VFOB`, `I <Hz>` y `V VFOA`, y al terminar `S 0 VFOA`. Lee VFO, PTT y S-meter; pide PTT sin caché | 4532 | sí |
| flrig | XML-RPC: `rig.set_frequency`, `set_mode`, `set_AB` y `set_split`; lee con `get_vfo`, `get_vfoA`, `get_vfoB`, `get_AB`, `get_mode` y `get_split`. Sintoniza solo con `rig.flrig_tx_guard = "ptt"` | 12345 | sí |
| DXLab Commander | TCP: `CmdSetFreq` / `CmdSetFreqMode` para sintonizar y `CmdGetFreq`, `CmdSendMode`, `CmdSendSplit`, `CmdSendTx` (y `CmdGetTXFreq` en split) para leer frecuencia, modo, split y PTT; el PTT se pregunta antes de cada Sintonizar | 52002 | sí |
| TCI (AetherSDR, ExpertSDR, Thetis) | WebSocket `vfo` / `modulation`, por una conexión que DX Agent mantiene abierta; también pone las alertas en el panadaptador | 50001 | sí |

Hamlib puede leer frecuencia, modo, PTT, split y S-meter, y DX Agent puede arrancar `rigctld`.
OmniRig necesita Windows y el archivo de la radio; flrig, su servidor XML-RPC en su puerto de
control (sin `rigctld`); TCI, un servidor compatible. DXLab Commander lee la radio por el mismo
TCP con el que la sintoniza, así que el panel muestra frecuencia, modo, split y PTT mientras
Commander corra.

**N1MM Logger+ y DXLog.net (`RadioInfo`).** Los dos emiten un `RadioInfo` con la radio que
tienen, su frecuencia, su modo e `IsTransmitting`. DX Agent los sintoniza por UDP y no manda nada
si un `RadioInfo` fresco (30 s) no dice que el programa está en recepción. Sin nada fresco,
porque el programa está cerrado o no emite al puerto de DX Agent, el estado es desconocido y la
sintonización se rechaza. Apuntá su broadcast al puerto UDP de DX Agent (Configuración → Logbook
→ puerto UDP, 12065 por defecto; en N1MM, Config → Broadcast Data).

Hay un aviso de ellos mismos: `IsTransmitting` es True solo cuando la transmisión la inició el
programa. Si la llave la apretás afuera, con foot switch o paddle, sigue diciendo False. Va la
frecuencia; el modo es el de la radio, y se pone en el programa.

**flrig (`rig.flrig_tx_guard`).** flrig lee la frecuencia, el modo, el split y los dos VFO desde
el principio. Sintonizar por flrig viene apagado (`"block"`): flrig no puede decir si está
configurado para leer el PTT de la radio, y sin entrada de PTT puede informar RX mientras la
radio transmite.

Ponelo en `"ptt"` (Configuración → Radio, aparece cuando una radio usa flrig) si flrig tiene
puesta su entrada de PTT, sea por CAT o por el puerto serie, lo mismo que necesita WSJT-X.
Entonces cada comando sale solo después de que flrig diga que la radio recibe, una sintonización
en TX se rechaza, el VFO A/B del panel se puede cambiar cuando flrig lo hace (se comprueba con
`rig.get_AB`: un Icom acepta `set_AB` y se queda donde está, y DX Agent lo dice), y el PTT que
muestra el panel es el de flrig. Con `"block"` dice **PTT?**, desconocido.

Sin eso, sintonizá por Hamlib u OmniRig y dejá que flrig lea la radio: los dos no pueden tener el
puerto serie a la vez.

**DXLab Commander.** Commander atiende por TCP los mismos mensajes `<command:..>` con los que
WSJT-X lo maneja, y contesta las consultas, así que DX Agent lee la radio sin nada más:
`CmdGetFreq`, `CmdSendMode`, `CmdSendSplit` y `CmdSendTx` cada segundo, más `CmdGetTXFreq` en
split. El panel muestra frecuencia, modo, split y PTT, como con flrig.

Sintonizar manda `CmdSetFreq` o `CmdSetFreqMode`, con el modo también si está marcado **También
cambiar el modo**, y antes pregunta el PTT con `CmdSendTx`: si Commander dice que transmite, o no
contesta, no sale nada. Es la misma guardia que usa WSJT-X, y el aviso vale igual que para N1MM:
cubre la transmisión que inició el programa, no la que arrancás con el PTT de la radio.

Commander no informa el PTT de todas las radios: con esas, `CmdSendTx` no tiene respuesta. La
radio se lee igual, con el PTT como desconocido, pero Sintonizar no sale. Si la tuya es una de
esas, en Configuración → Radio está **Sintonizar cuando Commander no informa el PTT**
(`rig.dxlab_tx_guard`): con `"block"`, la opción de fábrica, no sintoniza; con `"tune"` sintoniza
sin saber si la radio transmite. Si Commander dice que transmite, no sintoniza con ninguna de las
dos.

En Commander tiene que estar andando **Config → General → Net Serv → TCP Network Service**, con
Base Port 52000 de fábrica: escucha en el Base Port más 2, o sea 52002, que es el puerto por
defecto de DX Agent. Ojo con los puertos que Windows reserva para Hyper-V y WSL (`netsh int ipv4
show excludedportrange protocol=tcp`): si 52002 cae en un rango reservado, Commander avisa que el
puerto está ocupado aunque no haya nadie escuchando. Con Base Port 45000 escucha en 45002, y en DX
Agent se pone ese puerto.

El split lo arma un spot que dice dónde escucha o el botón SPLIT: primero va la frecuencia donde
escucha, con el modo (`CmdSetFreqMode`), y después `CmdQSXSplit`, que le pone a la TX ese mismo
modo. El próximo Sintonizar sin split lo termina (`CmdSplit off`). La caja lo muestra como a
Hamlib: la frecuencia con la rueda en cada cifra, las listas de banda y modo, y en split una línea
más para el VFO B con la frecuencia de transmisión, que también se mueve con la rueda. La rueda
mueve un solo VFO: `CmdSetFreq` el de recepción y `CmdQSXSplit` el de transmisión. Fuera de split no hay línea del B
porque Commander no dice nada del otro VFO: entrega una sola frecuencia, y con Hamlib sí se lee y se
puede cambiar con un clic. Tampoco hay S-meter, porque Commander no lo comparte por este canal.

Si querés que DX Agent lo arranque, activá **Arrancar DXLab Commander con DX Agent** en Configuración
→ Radio (`rig.commander`): lo abre al empezar si no está corriendo y lo cierra al salir, y no toca uno
que abriste vos. El programa se cambia ahí mismo (`rig.commander_path`); vacío es
`C:\DXLab\Commander\CI-V Commander.exe`.

El servicio UDP de Commander (`RadioInfo`) no hace falta para esto y no sirve como fuente de la radio: no informa el
PTT y publica frecuencias imposibles mientras transmite.

**Split según la radio (Hamlib y flrig).** El botón SPLIT, la rueda sobre las cifras y el split
de un spot andan con cualquier radio que el programa ponga en split. Lo que DX Agent puede leer
de la frecuencia de TX depende de la radio: fijate cuál es la tuya con `rigctl -m <modelo>
--dump-caps`, en las líneas `Has targetable VFO` y `Can get Split Freq`.

- **Con VFOs direccionables** (`Has targetable VFO: Y`, por ejemplo una TS-590): Hamlib lee la
  frecuencia del VFO de TX sin cambiar de VFO, así que el desplazamiento que dice el botón SPLIT
  sigue a la perilla de la radio, y escribir el B no la mueve del A.
- **Sin VFOs direccionables** (`Has targetable VFO: N`, como la IC-9100 y otros Icom que no
  tienen el comando CI-V para el VFO no seleccionado): ningún programa puede leer o escribir el
  B sin pasar la radio al B. Por eso:
  - la frecuencia de TX es la que puso DX Agent (el botón SPLIT, la rueda o el split de un spot).
    Si movés el B con la perilla de la radio, DX Agent no se entera y el desplazamiento no
    cambia: movelo desde DX Agent;
  - escribir el B (la rueda sobre sus cifras, o un spot con split) pasa la radio un instante al B
    y la vuelve al A: por Hamlib lo hace el propio `I`, por flrig DX Agent con `set_AB`. Se ve un
    salto corto en el display cada vez que soltás la rueda;
  - por Hamlib, DX Agent nunca le pide la frecuencia de split (`get_split_freq`) a una radio así:
    leída a cada rato, la radio saltaba de A a B todo el tiempo;
  - por flrig, `set_vfoB` escribe el VFO en el que está la radio (el A), así que DX Agent no lo
    usa. Si la radio no acepta `set_AB` y no pasa al B, el B no se escribe y DX Agent lo avisa,
    en vez de pisar la frecuencia de escucha;
  - por Hamlib, después de transmitir, una radio así puede contestar con la frecuencia de TX: si
    la lectura es igual a la de transmisión, DX Agent conserva la última de escucha.
- **Por TCI** (una Flex por AetherSDR, SunSDR, Thetis) no hay estas limitaciones: el programa
  dice las dos frecuencias y la rueda mueve cada una sin pasar por la otra. Eso vale para el
  split que pone DX Agent; uno que armes vos en el programa se muestra pero no se mueve con la
  rueda.

**Modo elegido.** CW para spots de CW; USB o LSB para fonía (LSB por debajo de 10 MHz, salvo
60 m); RTTY para RTTY; para FT8/FT4, USB con OmniRig, como WSJT-X usa la radio, o el modo de
datos con Hamlib y TCI. Desmarcar **También cambiar el modo** cambia solo la frecuencia.

**Si la radio ya está en un modo que sirve, se mantiene** (OmniRig, y Log4OM a través de
OmniRig): para un spot de FT8/FT4, una radio en USB o en su modo de datos solo cambia de
frecuencia; para CW, una en CW o CW-R. Así una radio que necesita su modo de datos para FT8 (un
IC-9100 en USB-D) lo conserva de un spot de FT8 al siguiente: se pone en USB-D una vez. Los
spots de fonía siempre ponen USB o LSB, para que nunca quede un modo de datos con el micrófono
silenciado.

**CW en radios Icom (OmniRig).** Los archivos de OmniRig para Icom llaman «CW upper» al CW-R de
la radio y «CW lower» a su CW normal, así que en un Icom DX Agent pide «CW lower» (probado:
IC-9100 en CW, no en CW-R). En otras marcas el CW normal es «CW upper».

**Log4OM y el modo.** El control remoto de Log4OM acepta `SetMode`, pero solo cambia el modo en
la pantalla de Log4OM, no el de la radio (probado: Log4OM 2.42 con un IC-9100). Log4OM maneja la
radio por OmniRig, así que DX Agent siempre pone la frecuencia por OmniRig y, si está habilitado,
también el modo, en la radio que está en línea (primero prueba la de **Radio de OmniRig**).
Log4OM sigue a la radio como siempre, y el indicativo se le sigue mandando. Sin OmniRig, o sin
ninguna radio en línea, Sintonizar queda bloqueado: no se usa el comando UDP de frecuencia como
alternativa.

**Log4OM.** Activá Settings → Software integration → Connections → **Remote control** (puerto
2241). DX Agent manda el indicativo del spot (`SetCallsign`), así la ventana de QSO de Log4OM
queda lista para loguearlo; si escribiste un indicativo ahí a mano, Log4OM no lo pisa, es su
regla.

**Solo desde el panel.** Igual que guardar la configuración, Sintonizar solo funciona desde la
propia página del panel, así que otros sitios web no pueden mover tu radio.

**Probado.** Las comprobaciones actuales de PTT son con programas simulados y la radio dummy de
Hamlib. La excepción es DXLab Commander, probado con una IC-9100 real: lectura de frecuencia, modo
y PTT, la guardia bloqueando en TX y Sintonizar moviendo la radio.

**FlexRadio con AetherSDR (TCI).** AetherSDR, el cliente de FlexRadio, tiene un servidor TCI,
como ExpertSDR para SunSDR y Thetis. En AetherSDR activá Settings → **Autostart TCI with
AetherSDR**, o **Enable** en su applet TCI (puerto 50001). En DX Agent, Configuración → Radio →
Sintonizar con **TCI**. DX Agent mantiene entonces una conexión abierta, y el encabezado muestra
un indicador **TCI**: verde mientras está conectado, con la cantidad de spots en el panadaptador.

- **Sintonizar** mueve al spot el slice que transmite o, hasta que DX Agent sabe cuál es (se lo
  pregunta a AetherSDR cada 2 s), el que tiene el foco, y pone el modo: CW, USB/LSB, RTTY, DIGU
  para FT8/FT4. Un slice en CW-R lo mantiene para un spot de CW. Un spot de FT8 siempre pone
  DIGU, porque una Flex manda el audio DAX en DIGU, aunque esté en USB.
- **No mientras transmitís** (**Mientras transmitís (TCI)**): AetherSDR le avisa a DX Agent
  cuándo la radio sale al aire y cuándo deja de transmitir, así un Sintonizar en ese momento no
  mueve la radio ni le cambia el indicativo a WSJT-X; pasa con un clic en un spot en pleno QSO o
  con un spot de FT8 clickeado mientras WSJT-X transmite. **No sintonizar, y avisar** (por
  defecto) dice «Transmitiendo: no se sintonizó». **Sintonizar cuando termina la transmisión**
  guarda el último pedido, vuelve a comprobar RX y lo descarta después de un minuto. Si el PTT
  es desconocido o está desactualizado, Sintonizar queda bloqueado. DX Agent nunca pone la radio
  a transmitir.
- **Split** (**Split cuando el spot lo dice**, activado por defecto): cuando los spots de la
  estación de los últimos 15 minutos en esa frecuencia dicen dónde escucha (**UP 5**, **UP5K**,
  **5 UP**, **UP 1-3**: el medio; **DN 2**, **QSX 14.205**, **QSX 205**: los kHz después de los
  MHz), Sintonizar pone la radio en split: escucha en la frecuencia del spot y transmite donde
  la estación, y DX Agent dice «split: transmitís en 14026.0 kHz».

  Con AetherSDR abre un segundo slice que transmite ahí (split por TCI). Por OmniRig y Hamlib
  rigctld pone el split propio de la radio, con la frecuencia de la estación en el VFO B y
  escuchando en el VFO A; por rigctld la deja en el VFO A antes de escribir la frecuencia,
  porque una radio como la IC-9100 no tiene VFOs direccionables (`Has targetable VFO: N`) y
  escribiría en el B la del DX en vez de la de escucha.

  En split, la frecuencia que se muestra y con la que trabaja el botón SPLIT sigue siendo
  siempre la de escucha, también después de transmitir: esa radio se queda en el VFO de TX y
  contesta con esa frecuencia, así que si la lectura es igual a la de transmisión se conserva la
  última de escucha. **UP** o **SPLIT** solos suben lo que diga la opción para el modo (1 kHz en
  CW y RTTY, 5 en fonía), al lado de la opción. El botón SPLIT de la consola sube lo mismo.

  El próximo Sintonizar a una estación sin split lo termina. Por TCI mueve el slice que recibe y
  AetherSDR cierra el que había abierto; por OmniRig y Hamlib apaga el split de la radio, lo
  haya puesto quien sea, DX Agent antes de reiniciarse, WSJT-X o vos, porque el split de la
  estación anterior no le sirve a la nueva. A Log4OM no se le pide split; por N1MM y DXLog va
  solo la frecuencia; DXLab Commander lo pone con `CmdQSXSplit`, y flrig con `rig.flrig_tx_guard =
  "ptt"`. No en FT8 ni FT4, porque el Fox/Hound de una DXpedición no es un split de la radio, ni
  un split fuera de la banda o a más de 50 kHz.

  En AetherSDR, el slice que transmite tiene su propio modo, así que después de un Sintonizar con
  split DX Agent le pone el del slice que escucha. Si no, un spot de CW con UP después del botón
  SPLIT en SSB escucharía en CW y transmitiría en LSB. AetherSDR maneja un split por vez: un
  Sintonizar con split en otro slice termina el primero y abre el slice de TX del nuevo. Cada split
  necesita un slice libre (una FLEX-6400 tiene 2, una 6600 tiene 4); con todos abiertos, AetherSDR
  no puede abrirlo y avisa que el split quedó apagado. Si ya transmite otro slice, AetherSDR lo usa
  como slice de TX del split en vez de abrir uno, y al terminar el split no devuelve la TX.
- **WSJT-X también por TCI.** Un spot de FT8 o FT4 que se manda a WSJT-X mueve el slice de
  WSJT-X, el que está en el dial que dice el Status de WSJT-X, no el de TX ni el que tiene el
  foco, así WSJT-X cambia de banda con él. AetherSDR les avisa a todos los programas la
  frecuencia de cada slice, pero WSJT-X solo lee la de su slice. Hace falta que los mensajes UDP
  de WSJT-X lleguen a DX Agent; sin ellos, o con WSJT-X en el slice de TX, es como arriba.
- **Con dos o más slices abiertos**, el botón Sintonizar pasa a ser un botón por slice, con su
  letra y dónde está ahora (**A** 7074.0 DIGU · **B** 14010.0 CW). En la pestaña Estación van
  debajo de «Sintonizar 14025.0 kHz CW en el slice»; en la consola, eso lo dice el tooltip de cada
  botón.
- El slice que transmite está marcado **TX**, y se destaca el que sintonizan las frecuencias de la
  lista y la grilla: el de TX o, si no, el que tiene el foco; cerrado el slice con el foco, el
  primero abierto, hasta que AetherSDR se lo da a otro. En el split de DX Agent se destaca el que
  escucha, y el botón del slice de TX queda deshabilitado, porque se mueve con el split.
- Elegir un slice acá lo sintoniza, pero no le da el foco ni la TX en AetherSDR, porque AetherSDR
  no deja que otro programa los cambie. Para trabajar en otro slice, pasale la TX en AetherSDR y
  DX Agent lo sigue.
- Con el libro de guardia activo, los botones son de la estación que está en el formulario de la
  consola. Si el formulario se vacía (**Limpiar**, Escape, un QSO guardado), desaparecen, así un
  botón de slice no vuelve a sintonizar un spot viejo ni su split.
- Un slice aparece con la letra que informa AetherSDR desde que tuvo el foco alguna vez. Hasta
  ahí, con la que le corresponde por su número (receptor 0 **A**, 1 **B**, 2 **C**).
- Los botones siguen a AetherSDR: un slice que se abre, se cierra, toma el foco o pasa a transmitir
  se ve en unos segundos.
- **Las alertas van al panadaptador** (**Mostrar las alertas en el panadaptador de la radio**,
  activado por defecto): cada estación de la lista en su color (ATNO rojo, banda nueva naranja,
  modo nuevo celeste…), con su título y su país. Se mueve cuando un spot más nuevo la pone en
  otra frecuencia. Se saca cuando ya no la spotean, después de **Quitar de la lista después de**
  o 15 minutos, cuando se vacía la lista, o cuando tu log dice que ya no la necesitás: una
  estación que después trabajás, con WORKED en la lista, sale del panadaptador, o queda en gris
  con **Dejar en el panadaptador, en gris, las estaciones que después trabajás**. Los spots de
  tu propio indicativo no se muestran.

  Van las alertas de todas las bandas; su número está en la pastilla TCI, y un clic en ella deja
  en la lista las que están en el panadaptador. Primero se ven las de las bandas donde están los
  slices de la radio; al pasar a otra banda, se ven las de esa banda. Los spots del cluster y la
  RBN del propio AetherSDR quedan como están: DX Agent solo agrega y saca los suyos. Al cerrar
  DX Agent también los saca; si terminó sin hacerlo porque se colgó o lo cerró Windows, dejó
  anotados cuáles eran (`data/tci-spots.json`) y el próximo inicio los saca primero.
- **Un clic en uno de esos spots** sintoniza la radio ahí, lo hace AetherSDR, y abre la estación
  en la pestaña Estación de DX Agent.
- Si AetherSDR se cierra o se reinicia, DX Agent se vuelve a conectar solo y vuelve a poner los
  spots. Si AetherSDR está en otra computadora, poné su dirección en **Dirección**.
- **El AGC en Controles.** Desde la v26.12.4, AetherSDR toma por TCI solo Off, Med y Fast: el
  Slow de la radio no se puede poner desde otro programa, y DX Agent lo dice en vez de mandarlo.
  Con un AetherSDR anterior, que todavía lo toma, Slow anda como siempre. DX Agent se da cuenta de
  cuál es por cómo AetherSDR le informa el AGC al conectarse.

**WSJT-X.** En Configuración → Radio marcá **Mandar también el indicativo a WSJT-X**, y en
WSJT-X marcá Settings → Reporting → **Accept UDP requests**. DX Agent también tiene que recibir
un Status UDP reciente, de menos de 10 segundos, de cada instancia de WSJT-X, con
identificadores distintos, y confirmar RX en todas las radios configuradas; si no, bloquea
Configure. Configurá el UDP Server de WSJT-X y `logbook.udp_port`/`udp_group` de DX Agent como se
explica en «Lo que decodifica tu WSJT-X».

Después, Sintonizar en un spot de FT8/FT4 pone la radio en la frecuencia de dial de FT8/FT4
(14074, no la 14075.6 del spot) y completa en WSJT-X el **DX Call** y el **DX Grid**, si la RBN
lo informó. Elige FT8 o FT4, mueve la frecuencia de Rx al audio de la estación (1600 Hz para
14075.6) y genera los mensajes estándar: vos hacés clic en **Enable Tx**. Se necesita un control
de radio compatible y verificable. DX Agent encuentra WSJT-X para enviarle los datos y no ocupa
su puerto UDP 2237, así que Log4OM, JTAlert o GridTracker siguen funcionando.

**Hamlib.** DX Agent habla con `rigctld` de Hamlib, que tiene que estar corriendo. Se arranca con
el modelo de tu radio, su puerto COM y su velocidad, por ejemplo para un IC-9100 en COM7:

```
& "C:\Program Files\hamlib-w64-4.7.2\bin\rigctld.exe" -m 3068 -r COM7 -s 19200 -C cache_timeout=0
```

Eso es PowerShell: `&` antes de la ruta entre comillas; en `cmd`, sin él. `rigctl -l` lista los
modelos. Una segunda radio lleva su propio `rigctld`, con `-t 4533`, y ese puerto en DX Agent. Un
puerto COM lo abre un programa por vez, así que esa radio no puede estar también en OmniRig. DX
Agent la sintoniza por ahí y la lee para la consola de abajo de la lista, con su S-meter.

Usá la última versión estable de Hamlib, que se baja de <https://github.com/Hamlib/Hamlib/releases>.
Con la 4.5.4, la TS-590 no tomaba el ancho del filtro y tardaba segundos en contestar algunas
lecturas; con la 4.7.2 el filtro anda y contesta en centésimas de segundo. Cada versión se instala
en una carpeta con su número, así que después de actualizar corregí la ruta de `rigctld.exe` en el
PATH o en **Programa rigctld**, en la configuración de la radio: si no, DX Agent no lo encuentra.

La radio y su backend tienen que informar el PTT físico de verdad, y `dump_caps` tiene que
indicar `Can get PTT: Y`. Antes de cada cambio DX Agent comprueba que `\get_cache` sea cero;
bloquea las versiones antiguas de rigctld que no lo admiten, las cachés activadas y los backends
proxy FLRig y NET rigctl de Hamlib. Que el equipo anuncie la capacidad no prueba que el PTT esté
conectado y configurado bien.

**DX Agent puede arrancar rigctld solo.** Marcá **Iniciar rigctld con DX Agent** en la
configuración de esa radio y poné en **Argumentos de rigctld** lo que escribirías después de
`rigctld` (`-m 3068 -r COM7 -s 19200`), más su **programa** si no está en el PATH. Así no hay
consola que abrir: DX Agent lo arranca cuando arranca, le agrega `-t` con el puerto de la radio y
`-C cache_timeout=0` salvo que pongas un `cache_timeout` vos (el PTT leído de la radio, que
Sintonizar comprueba antes), manda su salida al log de DX Agent y lo cierra cuando se cierra.
Hamlib 4.7 pisa ese `cache_timeout=0` al abrir la radio y deja la caché en 1000 ms, así que DX
Agent la pone en cero con `\set_cache 0` al conectarse a su rigctld, y lo anota una vez en el log.
Solo el suyo: a un `rigctld` que arrancaste vos no lo toca nunca.

**Un rigctld por radio, siempre.** DX Agent guarda una nota del que arrancó
(`data/rigctld-<n>.json`, el id de su proceso y con qué se lo arrancó), así que:

- **Se cierra con DX Agent**: primero se le pide que se cierre, así suelta la radio, y después se
  lo termina, ya sea que lo pares desde el panel, que cierres el programa o que termine por un
  error.
- **No se arranca dos veces**: si a DX Agent lo mataron (Administrador de tareas, un corte de
  luz), el `rigctld` que había arrancado puede quedar vivo. El próximo arranque lo encuentra por
  esa nota, lo **usa** en vez de arrancar otro y lo cierra cuando se cierra.
- **Un huérfano que no responde** (su radio estaba ocupada cuando arrancó) se cierra antes de
  arrancar uno nuevo, para que el puerto COM no quede tomado.
- Algo que ya responde en ese puerto y del que no hay nota de DX Agent es **de otro**: tu propio
  `rigctld`, el de la otra radio o el de otro DX Agent (dos copias en una misma carpeta), se usa
  y se deja quieto.

Si se corta, lo vuelve a arrancar, cada vez un poco más tarde. Si el programa no está, lo dice y
espera (Configuración → Radio para corregir la ruta). Cada una de las dos radios puede tener el
suyo, en su propio puerto.

**Dos radios.** Configuración → Radio tiene una **Radio 2** debajo de la **Radio 1**, cada una
con su programa, su dirección y su nombre; vacío es como la llama OmniRig o el programa TCI:
IC-7300, AetherSDR. **Las dos radios** tiene lo común: WSJT-X, el split y las opciones del
panadaptador y de «mientras transmitís», que solo se ven con una radio por TCI. Por ejemplo, una
Flex por AetherSDR (TCI) y un IC-7300 por OmniRig, o la Radio 1 y la Radio 2 de OmniRig. Solo una
de las dos puede ir por TCI, y dos por OmniRig tienen que ser su Radio 1 y su Radio 2.

- **La radio activa** es la última que sintonizaste o con la que transmitiste; un clic en la
  otra, en las radios de la consola (en su nombre o en su frecuencia), la hace la activa. El formulario del QSO la sigue, y las
  frecuencias de la lista de alertas la sintonizan.
- **Sintonizar**, después de las radios en la consola, tiene un botón para cada radio, y para
  cada slice de la que va por AetherSDR, con dónde está ahora; la activa se destaca, y el tooltip
  de cada botón dice qué sintoniza.
- **La franja de radios de la consola**, arriba de ella, muestra las dos una al lado de la otra,
  cada una con su nombre antes de sus VFOs o slices y una línea entre ellas; el nombre de la
  activa va en el color de acento.
- **N1MM o DXLog.net (SO2R):** Sintonizar queda bloqueado porque no se puede verificar el PTT.

### El bandmap: la banda alrededor del VFO

Con una radio configurada, a la derecha de la lista aparece una tira angosta con la banda de esa
radio: las estaciones spoteadas puestas por frecuencia y el VFO en el medio. Es el bandmap, como el
de DXLog. Sin ninguna radio no se muestra; apenas configurás una en Configuración → Radio, aparece
sin recargar la página. Tampoco se muestra en una ventana de menos de 1000 px de ancho, para no
sacarle lugar a la lista. Si la radio está configurada pero no se lee (el programa cerrado, la radio
apagada), la tira queda en la última banda elegida y sin VFO; vuelve a seguirlo cuando la radio
responde.

**La tira.** Muestra las estaciones con spot en la banda de la radio en los últimos 30 minutos, una
por indicativo en su última frecuencia. Cada una lleva el color de su alerta en la lista, o gris si
no alertó, y se va apagando a medida que envejece. Los kHz van en la escala de la izquierda; si dos
etiquetas no entran una al lado de la otra, se separan con una línea hasta su frecuencia. El
selector de banda del encabezado muestra la banda de la radio, y si elegís otra la radio va ahí, a
donde estuvo la última vez en esa banda, como con el selector del panel frontal. Mientras la radio
transmite, o si no se puede saber, no se mueve: aparece el aviso y el selector vuelve a su banda.

**Zoom y desplazamiento.** La rueda del mouse hace zoom, de 4 a 128 px por kHz. Arrastrando sobre
la tira se recorre la banda; la tira deja de seguir al VFO por 15 segundos y después vuelve sola.
El botón ◎ la trae de vuelta al VFO en el momento.

**La vista Bandmap.** Con una radio configurada, en Clásico y en Transceptor, al lado de Lista, Mapa y Log está
**Bandmap**: la tira ocupa todo el lugar de la lista (con dos radios, una al lado de la otra), siempre
abierta. Con ese ancho, cada estación es una fila con lo que sabe la lista: el modo, el país, qué te
falta (su código en el color de la alerta y en palabras), VOACAP, hace cuánto la spotearon y el
comentario del spot. La tira se divide en dos carriles con la misma escala: CW y SSB a la izquierda y
los modos digitales a la derecha, cada uno con su eje, así un tramo de FT8 lleno no aleja de su
frecuencia a una estación de CW. Lo que no entra se cae por la derecha: con dos radios, cada carril llega
al país, recortado si hace falta. Una estación sin alerta muestra el modo, hace cuánto y el comentario. Un grupo cerrado, como
«FT8 · 17», pone sus estaciones en la misma fila, cada una en el color de su alerta, y «+n» si no
entran todas. Al volver a la lista, cada tira queda plegada o abierta como la dejaste. Como cualquier vista,
recuerda sus propios pliegues: si ahí plegás los filtros y la consola, la banda gana alto y la lista no
cambia. En una ventana angosta no hay tira, y tampoco esta vista.

**El riel.** El botón » del encabezado la pliega a un riel de 30 px con la banda entera: una marca
donde hay estaciones, más larga cuantas más hay y con el color de su alerta, y el VFO. Un clic en el
riel la abre en esa frecuencia. El navegador se acuerda de si quedó plegada.

**CW, SSB y DIGI.** Los tres botones de abajo del encabezado juntan las estaciones de ese modo en
una etiqueta por tramo, por ejemplo «FT8 · 37», que se abre con un clic. De entrada solo vienen
agrupadas las digitales. Un spot digital sin modo, como el F/H de una DXpedición spoteado a mano,
entra en el grupo que tiene cerca en vez de armar uno suelto. Cada navegador se acuerda de la
elección.

**El embudo.** Deja solo las estaciones que muestra la lista, con todos sus filtros menos el de
banda, porque la tira ya muestra la de la radio. Sirve para ver alrededor del VFO lo mismo que se ve
en la lista.

**Un clic sintoniza.** Un clic en una estación la selecciona como una fila de la lista y sintoniza
la radio. La estación seleccionada queda marcada con una banda del color de acento. Un clic en la
escala de la izquierda lleva la radio a esa frecuencia, a la marca más cercana: si clicás un número,
va a ese número, y entre números, a la marca de la escala (0,5 kHz con el zoom de entrada, 0,1 kHz
con más zoom). Al pasar por la escala, el cartelito muestra adónde va a ir. El modo queda como
está. Cualquier Tune del panel mueve la tira en el acto, sin esperar a que se vuelva a leer la
radio.

**Dos radios (SO2R).** Con dos radios configuradas hay dos tiras, una al lado de la otra: la de la
Radio 1 y después la de la Radio 2. Cada una muestra la banda y el VFO de su radio, con su propio
zoom, su riel y sus botones, y el navegador guarda cada juego por separado. El título de cada tira
es el nombre de su radio, y el de la activa va en el color de acento. Un clic en una estación
sintoniza la radio de esa tira.

### Seguir una estación

En la pestaña Estación, que se abre con un clic en una alerta o en una DXpedición de la pestaña
DXpediciones:

**En el teléfono**, el enlace de cada alerta de Telegram abre `http://<tu PC>:8073/m?call=3Y0K`, una
página chica con lo justo: el indicativo y su país con lo que suma, dónde se está escuchando en los
últimos minutos, la grilla de tu log con ese país y con ese indicativo, el estado de LoTW y, para las
bandas en las que se lo está escuchando ahora, la chance de esta hora según VOACAP (verde desde 50%,
ámbar desde 10%, gris por debajo). Necesita **Red local** prendido (ver Seguridad).

- **Al cambiar de estación** el panel vuelve arriba, al nombre y el país de la nueva, y de ahí no
  se mueve, aunque VOACAP llegue unos segundos después. Si la estación es la misma que ya estaba
  abierta (Filtrar, la estrella, un QSO guardado, otro idioma), el panel se queda donde lo dejaste.
- **Ver solo VP8PJ** deja en la lista y en el mapa solo ese indicativo. La lista muestra también
  sus spots que no generaron alerta (filas grises **SPOT**, por ejemplo en una banda que ya
  tenés), así una DXpedición en el aire nunca aparece con la lista vacía. Arriba de la lista
  aparece el chip **Solo VP8PJ ✕**; hacé clic en él, en **Ver todos** o en **Limpiar filtros**
  para volver a ver todos. El filtro no se guarda: al recargar la página se ve todo.
- **Ventanas** abre la pestaña Ventanas en el país de esta estación, con sus 24 horas por banda
  y modo y quién lo escuchó cerca tuyo. Va aunque ya tengas el país: lo que se escucha cerca
  tuyo no depende de lo que te falte. Si nadie de ese país se escuchó cerca tuyo todavía, lo
  dice y queda **Volver a la lista**. Sale solo con Ventanas activo (ver Ventanas).
- **La estrella ☆** al lado del indicativo, arriba de la pestaña, lo suma a tu lista de
  seguimiento o lo saca, y queda **★** mientras está ahí. Se guarda en `config.toml` y vale al
  instante, sin reiniciar. Si el indicativo entra por un comodín como `VP8*`, el tooltip dice
  «En seguimiento (VP8*)» y la estrella no lo saca: los comodines se editan en Configuración.
  La pestaña DXpediciones tiene la misma estrella en cada tarjeta. Las alertas de ese indicativo
  que ya están en la lista pasan a WATCHLIST en el momento, sin esperar otro spot, si todavía te
  falta en esa banda y modo; al sacar la estrella pierden la marca, y la que estaba solo por el
  seguimiento sale de la lista.
- **Spotear** publica un spot de la estación en el DX cluster al que está conectado DX Agent
  (Configuración → Fuentes de spots), con tu indicativo: `DX 14025.0 3Y0K up 2`. Abre un
  formulario chico con la frecuencia de su último spot, que podés cambiar, y un comentario de
  hasta 30 caracteres simples y sin acentos, que es lo que guardan DXSpider y AR-Cluster.

  Después de confirmar sale el spot: **publicado** cuando el cluster te lo devuelve, como hace
  la mayoría; **enviado** cuando no, como con W3LPL, y lo podés ver en DXSummit; y un error con
  lo que respondió el cluster si lo rechaza en 5 segundos, porque algunos nodos solo aceptan
  spots de usuarios registrados. Lo ven todas las estaciones conectadas a ese cluster y pasa a
  los demás. Spotearse a uno mismo está mal visto, y DX Agent vuelve a preguntar si lo intentás.
  Como máximo un spot cada 30 segundos. Con el cluster apagado o caído el botón queda gris; la
  RBN solo recibe.
- **Últimos spots** lista los spots de ese indicativo de los últimos 60 minutos, del cluster y de
  la RBN, incluso los que no generaron alerta, por ejemplo en una banda que ya tenés. Se guardan
  para DXpediciones, indicativos en seguimiento e indicativos que dieron alerta, desde que
  arrancó el agente. Con el control de radio activo, hacé clic en una frecuencia para
  sintonizarla.
- **Los íconos a la derecha** de la pestaña, uno por sección: rumbo, bandas y modos, grid y
  camino, VOACAP, últimos spots, quién lo escucha, y el Marathon, el parque, la cumbre o la isla
  y la DXpedición cuando la estación los tiene. Un clic oculta esa sección y otro la vuelve a
  mostrar, para todas las estaciones. El ícono de una oculta se ve tenue; el navegador recuerda
  cuáles.

### Activaciones: POTA, SOTA, IOTA...

El menú **Actividad**, después de los botones de modo, muestra solo activaciones: **POTA, SOTA,
IOTA, WWFF, BOTA, COTA (castillos WCA), LOTA (faros), TOTA, ROTA, JOTA, YOTA** y **EME**. Al lado
de cada una, cuántas estaciones hay en la última hora. La primera opción, *cualquier activación*,
es *ninguna*: sin filtro de Actividad, se ve todo.

- La lista muestra sus alertas y también sus spots que no generaron alerta (filas grises
  **SPOT**: un parque en un país que ya tenés también aparece), de la última hora.
- Cada fila dice la activación debajo de *Qué necesitás*, con su referencia: `POTA US-5584`,
  `IOTA EU-038`, `WWFF KFF-6494`…
- **Alerta por referencia nueva.** En **Configuración → Alertas → Activaciones** se eligen los
  programas: POTA, SOTA, WWFF, IOTA y COTA. De fábrica no hay ninguno elegido. Con un programa
  elegido, la activación de un parque, una cumbre, una isla o un castillo que todavía no trabajaste
  en esa banda es una alerta **ACTIVIDAD**, aunque ya tengas el país. Cuando trabajás la referencia
  en esa banda, la fila pasa a TRABAJADO.
  - Un parque de POTA cuenta si POTA muestra a la estación activándolo, o si está en la lista de
    parques de POTA y en el país de la estación. Cualquier «XX-1234» de un comentario tiene forma
    de parque, y uno con el prefijo viejo («K-1234», hoy US-1234) figuraría siempre como nuevo.
    Sin la lista de parques bajada, alcanza con que el spot diga POTA.
  - Tiene prioridad 5, como INDICATIVO NUEVO: un fin de semana de POTA trae cientos de
    activadores, y con la lista llena se van antes que un ATNO.
  - Respeta **Avisar solo si se escucha cerca tuyo**, como las demás alertas.
  - Para recibirlas en Telegram, elegí **Actividad** en sus tipos y poné el nivel en 5. El mensaje
    dice la referencia: el spot de la RBN muchas veces dice solo «CQ».
- Con **Solo cerca tuyo** activado, las filas grises **SPOT** de las activaciones se filtran por
  quién las escucha: quedan las que se escuchan cerca tuyo. Lo mismo vale para las de la lista de
  seguimiento y las de **Solo** *indicativo*.
- **La pestaña Referencias** aparece cuando hay una Actividad elegida en el menú, y abre en ese
  programa. Lista todas las cumbres, parques, islas y castillos que trabajaste (POTA, SOTA,
  WWFF, IOTA, WCA), programa por programa: cuántas trabajadas, confirmadas y confirmadas por
  QSL. Cada una va con su nombre y lugar (listas de POTA y SOTA), las bandas en que la
  trabajaste, **C** confirmada o **W** trabajada, y tu último QSO con ella.

  Tiene buscador, y se puede ver todas, confirmadas, por QSL (QSL en papel) o sin confirmar. Al
  hacer clic en una fila ves tus QSOs con ella (**✓** confirmado en LoTW, **✓ QSL** por
  tarjeta), y en POTA o SOTA también su tarjeta.

  Sale de tu log, con los QSOs que dicen la referencia (POTA_REF, SOTA_REF, WWFF_REF, IOTA,
  SIG_INFO, las referencias de Log4OM), y de tus QSOs con activadores que DX Agent vio en el
  aire. *Confirmada* quiere decir que un QSO con ella está confirmado en LoTW o por QSL; el
  crédito oficial de cada programa está en su sitio (pota.app, sotadata, wwff.co,
  iota-world.org).

  **IOTA** acredita una isla por QSL en papel, o por LoTW cuando la confirmación de LoTW dice la
  isla, porque la estación la puso en su ubicación de LoTW, o el país es un solo grupo de islas.
  Así que no toda isla confirmada acá cuenta ahí: subí tu log en iota-world.org para ver cuáles
  reconoce. **Por QSL** muestra las que tienen QSL en papel (`QSL_RCVD` en tu log; en un log
  bajado de LoTW es la confirmación de LoTW, así que no cuenta como tarjeta). La lista de parques
  de POTA (`data/pota-parks.csv`, unos 10 MB) se baja de nuevo cuando tiene un mes.
- **Tus parques y cumbres en el mapa.** El menú **Referencias**, al lado de DXCC / WAZ, muestra
  los parques POTA y las cumbres SOTA que trabajaste, en verde las confirmadas y en ámbar las
  trabajadas. Un clic en uno lo muestra en la pestaña Estación, con su tarjeta de pota.app o SOTA
  y tus QSOs con él; un clic en un QSO abre esa estación. En el mapa se ve la ruta, el rumbo y la
  distancia desde tu QTH.
- **El parque o la cumbre en la pestaña Estación (POTA, SOTA).** Al hacer clic en la fila, una
  tarjeta muestra lo que dicen pota.app o SOTA: su nombre, tipo y dónde queda (grid locator), si
  **vos** la trabajaste y en qué bandas (o «Nueva para vos»), cuántas activaciones y QSOs tiene,
  quién la activó primero, sus últimas activaciones (indicativo, fecha, QSOs por modo) y enlaces
  a su página en pota.app o SOTA y al sitio del parque. Se consulta a api.pota.app y
  api2.sota.org.uk, que son públicas y sin login, al abrirla, y se guarda 30 minutos. Una
  referencia WWFF, IOTA o COTA tiene una tarjeta más chica, con lo que dice el spot: su nombre, y
  si la tenés en esa banda.
- **POTA y WWFF.** DX Agent lee además sus propias listas de quién está activando ahora (pota.app
  y wwff.co, cada 2 minutos). Cualquier spot de esas estaciones lleva su parque, incluso un spot
  de RBN de FT8, porque la RBN descarta el «POTA» de «CQ POTA»; y los activadores spoteados solo
  en esos sitios también aparecen, con «(POTA)» en *Escuchado por*. La lista de SOTA de quién
  está en el aire pide registrarse en SOTA y una aprobación, así que SOTA se reconoce solo por el
  comentario.
- **Cumbres SOTA.** DX Agent guarda la lista de cumbres de SOTA (storage.sota.org.uk, se baja de
  nuevo cuando tiene un mes). Una referencia de cumbre cuenta solo si es una cumbre válida, salvo
  que quien la spoteó haya escrito «SOTA» antes, porque puede ser una cumbre más nueva que
  nuestra copia. Pasando el mouse sobre la activación se ve el nombre de la cumbre, su altura y
  sus puntos; los parques de POTA y WWFF muestran ahí su nombre también.
- **En el mapa.** Las activaciones van en su cumbre (una montaña de cima dentada) o su parque (un
  pino), según la lista de SOTA y las de POTA y WWFF, y con el color de cómo estás con esa
  referencia, igual que las capas DXCC y Referencias: rojo no trabajada, ámbar trabajada, verde
  confirmada (pasando el mouse se ve cuál). Se dibujan así solo con una Actividad elegida; con
  «ninguna», una estación en un parque o una cumbre es un punto como los demás, igual en su
  lugar.
- **Cumbres y parques nuevos.** Con una Actividad elegida, una cumbre, parque, isla (IOTA) o
  castillo que no trabajaste **en esa banda** se marca *nueva*, aunque tengas el país confirmado.
  Un spot que no generó alerta aparece como **REF NUEVA** («referencia no trabajada en 20m»), la
  referencia dice *nueva*, el mapa la pinta como BANDA NUEVA y *Ocultar confirmados* no la
  esconde. Sin Actividad elegida no cambia nada.

  Lo que trabajaste sale de dos lugares:

  - tu log, cuando el QSO dice la referencia: `SOTA_REF`, `POTA_REF` (un two-fer cuenta para
    cada parque), `WWFF_REF`, `IOTA`, `SIG` + `SIG_INFO`, y las referencias de premios de Log4OM.
    Una referencia POTA de antes de los prefijos de 2024 se lee como es ahora, según el país del
    QSO: el VE- de Canadá es CA- (VE-1596 es CA-1596) y el K- de EE. UU. es US-, con los mismos
    números. Una vieja que hoy es un parque de otro país, porque VE- es de Venezuela, y sin una
    referencia nueva conocida, queda como dice el log, sin lugar en el mapa, y no cuenta para
    ningún parque;
  - lo que DX Agent vio en el aire: recuerda dónde estuvo cada activador y cuándo, en los últimos
    32 días, en `data/dxagent.db`. Un QSO de tu log con esa estación a menos de 45 minutos de uno
    de sus spots cuenta para la cumbre o el parque en el que estaba, aunque tu programa de log no
    la haya anotado, con `/P` o sin. Esos QSOs se guardan para siempre en el mismo archivo. Solo
    conoce las activaciones que DX Agent vio: se completa de ahora en adelante.
- Los clusters no tienen un campo para esto: DX Agent lee el comentario del spot. Reconoce el
  nombre del programa (`POTA`, `WWFF`, `WCA`, `ILLW`, `JOTA`, `EME`…) y las referencias por su
  formato (`US-5584`, `KFF-6494`, `EU-038`, `LA/VF-010`, `DL-01121`). Un spot en el que quien lo
  publicó no escribió ninguna de las dos cosas no se reconoce como activación. Las estaciones con
  YOTA en el indicativo (GB23YOTA) cuentan como YOTA.
- Como los demás filtros, se guarda; **Limpiar filtros** lo apaga.

### CQ DX Marathon

El [CQ DX Marathon](https://dxmarathon.com) da un punto por cada país y uno por cada zona CQ que
trabajás, en el año (del 1 de enero al 31 de diciembre) o en el **Sprint**, diez días de octubre
(2026: del 17 al 26 de octubre). Activalo en Configuración → **CQ DX Marathon**, elegí el anual o
el Sprint (y sus fechas) y los modos que cuenta tu participación. Entonces:

- Una pestaña **Marathon** al lado de DXpediciones muestra el período, tu puntaje (países +
  zonas), las 40 zonas CQ (en verde, las trabajadas) y los países: **Trabajados**, con el QSO que
  cuenta (el primero del período: indicativo, fecha, banda, modo; un clic abre la estación), o
  **Faltan**, los que te quedan. El buscador encuentra un país por nombre o prefijo. El número de
  la pestaña es tu puntaje.
- **Filtro por categoría.** Arriba de la pestaña, dos filas de filtros puntúan por overlay,
  como las reglas 2027: **Modo** (Todos los modos, CW, Fonía, Digital y Classic, que es una
  categoría de solo CW y SSB, como dice su globo) y **Banda** (las
  once, de 160 a 6 m; una banda sin QSO en el período sale atenuada, pero se puede elegir). Cada
  filtro dice su total («CW 142»). Los países, las zonas, los puntos y las listas de trabajados y
  faltantes siguen al filtro, y el panel recuerda el que elegiste. El filtro es de vista: no
  cambia los modos que cuentan en Configuración ni las alertas. La clase del envío (Unlimited,
  Limited, Formula 100W…) depende de potencia y antenas, no del log, así que no se filtra.
- **Puesto en el leaderboard.** Debajo de los filtros, en grande, tu puesto en el
  [leaderboard público](https://entry.dxmarathon.com/leaderboard): «264.º de 929 en Unlimited»,
  con el día en que lo cargaste y el puntaje declarado, desglosado en países y zonas solo cuando
  no coincide con los puntos de tu log que se ven abajo. Si tu log ya suma más, dice qué puesto
  tendrías con eso y que vuelvas a cargar el ADIF en entry.dxmarathon.com. Con un filtro distinto
  del modo de tu envío, muestra el puesto que tendrías con los puntos de tu log en esa categoría,
  marcado con ≈ («≈18.º de 30 en Solo CW (Unlimited)»), y abajo el de tu envío. Es una
  estimación: el leaderboard publica un solo puntaje por envío, así que la comparación es con los
  que se anotaron en esa categoría dentro de tu clase (con Todos los modos, con toda la clase). Si
  nadie más se anotó en ella, o todavía no tenés QSO que cuenten, lo dice. Si no figurás, da el
  puesto que tendrías con tus puntos en Unlimited; si no hay red, que se reintenta en una hora; y
  si el año todavía no tiene envíos, lo dice. DX Agent baja la lista pública como mucho una vez
  por hora, en segundo plano y solo mientras mirás la pestaña, con un User-Agent genérico y sin
  mandar nada tuyo.
- Una estación que te suma un país o una zona avisa como **MARATHON** (violeta), aunque sea de un
  país que tenés confirmado para el DXCC, y la columna «Qué te falta» dice qué suma: «Marathon:
  país nuevo (Sicily), zona 15». Cada tipo se puede apagar en Configuración. No se repiten por
  país (o zona), banda y modo: con una estación de Sicilia alcanza. El filtro **MARATHON** y la
  pestaña aparecen solo mientras seguís el Marathon.
- La pestaña Estación dice, para cualquier indicativo, su país y su zona del Marathon, y si los
  trabajaste en el período y cuándo.
- Todo sigue a tu log: un QSO que logueás (archivo, base de Log4OM, UDP) cuenta enseguida.

Qué cuenta, según las reglas:

- **Países.** La lista CQ DX Countries, las entidades DXCC más seis países WAE: Sicilia (IT9),
  Italia africana (IG9/IH9), Shetland (GM/s), Turquía europea (TA1), Isla del Oso (JW/b) y el
  Centro Internacional de Viena (4U1VIC). El país de un QSO es el `REGION` de ADIF si tu programa
  de log lo escribió; si no, el campo `DXCC`, convertido en país WAE cuando el indicativo es de
  uno, según el archivo de países de AD1C.
- **Zonas.** El `CQZ` del QSO o, si no está, la zona del indicativo en el archivo de AD1C, que
  sabe que W0 es zona 4 y VE7 zona 3. Una estación de EE. UU., Canadá o Rusia puede estar en otra
  zona que la de su indicativo: para un spot, la zona que se muestra es la del indicativo.
- **Las listas del DX Marathon.** DX Agent baja una vez por día las listas que publica el
  Marathon (dxmarathon.com/resources/data-formats): indicativos válidos con sus notas, Zona 2,
  Antártida, Shetland, spots erróneos y operaciones inválidas. Para los spots y la pestaña
  Estación, la lista manda sobre el archivo de AD1C en las fechas que indica (VY0ZOO en zona 2,
  un KC4 en la Antártida). Para un QSO del log, el `CQZ` y el `DXCC` que guardó tu programa van
  primero, como en la herramienta de envío del Marathon, y la lista completa lo que falta. Un
  QSO con una operación inválida en esa fecha no cuenta.

  En la lista de alertas, un spot que la lista da por erróneo ese día lleva una ✗ roja; si la
  lista dice cuál era el indicativo correcto, el tooltip lo muestra.

  Un indicativo que la lista da por válido ese día lleva una ✓ verde: él mismo, no un prefijo, como
  un residente, una DXpedición en sus fechas, una estación en la Antártida, la Zona 2 o Shetland.
  En la pestaña Estación el recuadro se titula «Verificado por el DX Marathon»; si la lista también
  lo da por erróneo, gana la ✗.

  La pestaña Estación muestra las notas del indicativo, con las vigentes primero. Las notas por
  prefijo (`GB*`, `TC1*`…) se muestran, pero no cambian la ubicación de la estación.
- **Indicativos.** El principal, o los que marques en la tarjeta (hasta 2, ver Varios
  indicativos).
- **Bandas y modos.** De 160 a 6 m; sin satélites, repetidoras ni enlaces por internet; sin /MM
  ni /AM. Modos: todos, o solo CW, fonía o digital, o **Classic**, en el año y en el Sprint: CW y
  SSB, sin AM ni FM.
- **Indicativos del Reino Unido.** Uno sin letra de región (G0ABC, M3QRS) cuenta como Inglaterra,
  esté donde esté, como pide el reglamento, aunque cty.csv o tu logger digan Gales o Escocia. Uno
  con prefijo de región sigue contando para esa región: GD5ABC para la Isla de Man, MW3QRS o
  GW/G0ABC para Gales.
- El Marathon anual es el año UTC en curso; hasta el 5 de enero, el plazo para mandar el log,
  sigue siendo el del año anterior. DX Agent no envía tu participación. En la pestaña Marathon,
  **Bajar ADIF para el envío** arma un archivo ADIF con todos los QSO del período, de los
  indicativos que cuentan y con todos los campos de cada uno (la herramienta de envío se queda
  con los que valen), y lo guarda para que lo subas en
  [entry.dxmarathon.com](https://entry.dxmarathon.com). Un QSO que no trae el `DXCC`, la zona CQ
  o la región de un país WAE (Sicilia, Italia africana, Shetland, Turquía europea, Isla del Oso,
  4U1VIC) sale con esos campos puestos según las reglas del Marathon, así la herramienta de envío
  no los adivina por el prefijo.

### Mapa mundial

Hacé clic en **Mapa** (al lado de **Lista**, a la izquierda de los filtros) para ver las
mismas alertas en un mapa del mundo. Los filtros valen para las dos vistas.

- **Los puntos** son alertas, con el color de su tipo. La posición de la estación sale del
  grid locator que informa la RBN en los spots de FT8/FT4; si no, es el centro del país
  (marcado "aprox." en el detalle). Pasá el mouse para ver los datos y hace cuánto la
  spotearon, y hacé clic para seleccionarla. Como en la lista, un punto se atenúa a los 10
  minutos del último spot de la estación en esa banda y modo, y más a los 30: un punto
  atenuado es donde estuvo, no donde está.
- **Hacé clic en un país** (en cualquier parte, o cerca de una isla chica) para verlo en la
  pestaña Estación, como cuando consultás un indicativo: su tarjeta, los rumbos a su centro,
  el estado, el cuadro del CQ DX Marathon y la grilla banda × modo.
- **Los rombos** son DXpediciones activas: rojo = ATNO, ámbar = sin confirmar, turquesa = tenés
  el país pero en menos de la mitad de tus bandas, violeta = en la mitad o más pero no en todas,
  gris = en todas tus bandas. Si tienen una alerta de
  los últimos 15 minutos, el rombo toma el color de la alerta, y un **borde verde** quiere decir
  que la spotearon en esos 15 minutos: está en el aire. La leyenda abajo a la izquierda lo
  resume; su chevron la pliega a la palabra «Leyenda», y el navegador lo recuerda.

  Si hay varias en el mismo lugar, por ejemplo cuatro en Koror, Palau, cada una va en un círculo
  chico alrededor, con su propio clic, y las que están en el aire quedan arriba.

  El menú **DXpediciones**, al lado de DXCC / WAZ / Referencias, elige cuáles se ven: las que
  están **en el aire** (de fábrica), **las que faltan** (como «solo las que faltan» de la
  pestaña), **todas** las activas, o **no**. La estación abierta en la pestaña Estación se ve
  siempre, y el navegador lo recuerda.
- **Punto azul:** tu QTH, según tu grid locator.
- **Zona sombreada:** donde es de noche ahora (su borde es la línea gris); se actualiza cada minuto.
  Se apaga con la casilla **Noche (línea gris)** del menú de capas, y el navegador lo recuerda.
- **Estación seleccionada.** Ves la ruta de círculo máximo punteada desde tu QTH, el **rumbo
  de antena** (y el paso largo) y la distancia, más un puntito por cada receptor que la escuchó
  en los últimos 15 minutos, en verde si es cerca tuyo. Los puntitos siguen los filtros de
  **banda** y **modo**: con uno elegido se ven solo los receptores que la escucharon así, y si
  nadie la escuchó ahí no queda ninguno.

  Su lugar va con un **halo** y un punto en el centro, para encontrarla entre cientos de puntos,
  también cuando no dio ninguna alerta, porque la elegiste en WSJT-X, en el panadaptador, en la
  búsqueda o en la pestaña DXpediciones. Si al elegirla estaba fuera de la vista, el mapa se
  centra en ella; si ya estaba a la vista, no se mueve.
- **Zoom** con la rueda del mouse o los botones **+ / −**, **arrastrar** para moverse y
  **⟲** para ver el mundo entero. De cerca, el mapa baja a unos 2° de longitud en pantalla,
  una provincia por vez. Al hacer zoom aparecen los indicativos de todas las estaciones;
  donde se pisarían, se muestran los más importantes (pasá el mouse por un punto para ver su indicativo).
- La pestaña Estación también muestra los dos **rumbos**, grandes, cada uno con una brújula
  que apunta hacia ahí y su distancia: el paso corto en azul y el paso largo (dando la vuelta
  al mundo por el otro lado) en naranja, en cualquiera de las dos vistas, y debajo de cada uno
  la chance de VOACAP por ese camino.
- Las fronteras son las **DXCC**, no solo las de los países: también están separadas la Rusia
  europea y la asiática, Inglaterra, Escocia y Gales o el Monte Athos. Pasá el mouse por el
  mapa para ver qué entidad es. Cada entidad muestra su prefijo cuando entra en pantalla
  (hacé zoom para ver los de las chicas).
- Las costas y las fronteras de los países salen de Natural Earth 1:50m (dominio público); las
  entidades DXCC y las fronteras que los países no tienen, del mapa DXCC de GridTracker
  (licencia BSD). Se descargan la primera vez que abrís el mapa y se guardan en
  `data/world-countries-50m.json` y `data/dxcc-shapes.json`.
- El botón de **capas**, debajo de los del zoom, abre las capas del mapa: **Admin-1**, los límites
  admin-1 de Natural Earth 1:10m (dominio público): provincias, estados, regiones; **Husos
  horarios**; **Noche (línea gris)**, prendida de entrada; y las líneas de **zonas CQ** o **zonas
  ITU**, una u otra. El navegador recuerda cada una.
- **Admin-1** arranca apagada y se ve desde 6× (60° de ancho): con el mundo entero sería una trama
  de líneas finísimas. La primera vez que la prendés se bajan 21 MB, que quedan en
  `data/admin1-lines-10m.geojson`, y las líneas listas para dibujar en `data/world-admin1.json`.
  Son los límites entre unidades: donde el de una unidad es toda costa, como en una isla, no se
  dibuja, porque esa costa ya está. La fuente tampoco trae Sudán del Sur ni Palestina. En la vista
  azimutal solo se dibujan las fronteras de los países.
- **Husos horarios** dibuja las líneas de los husos y, en cada región que tiene lugar, la hora local
  de ahora con su desfase abajo (UTC−3, UTC+5:30). Donde es de noche, de 22 a 6, la hora sale en
  gris. Es la hora estándar, sin horario de verano; donde la hora de verano quedó fija todo el año,
  como en Alberta, es esa. En tierra, los husos son los de OpenStreetMap (timezone-boundary-builder,
  © colaboradores de OpenStreetMap, licencia ODbL) con la hora de la base de husos (tz database); en
  el mar siguen las formas de Natural Earth 1:10m (dominio público): cerca de la costa el mar toma
  el huso de la tierra más cercana, y mar adentro queda en su franja náutica de 15°. Toda China va en
  +8, su hora legal, también Xinjiang. Como en un mapa de husos, al norte de los 60° cada huso sigue
  derecho hasta el polo y la Antártida va en franjas de 15°. La capa viene con el programa: no se
  baja nada. Las horas van solo sobre tierra, una por región y otra en cada tierra grande que
  comparte la región por el mar (Australia Occidental, en el +8 de China), y la de una región que no
  tiene lugar a ese zoom no se dibuja. También se ve en la vista azimutal y en el globo.
  Debajo, **Con colores** (prendida salvo que la apagues) pinta el mapa como uno de husos impreso:
  el mismo color es la misma hora. Son cuatro colores que se repiten cada 4 horas (verde, ocre,
  salmón y azul), más fuertes en tierra y más suaves en el mar, con las líneas de los husos en marrón.
  Los que no van en hora entera (+3:30, +5:30) llevan el color intermedio entre sus dos horas, y si
  dos de ellos se tocan, como la India y Nepal, van en colores distintos. En los temas oscuros los
  tonos son los mismos, más oscuros. Las islas chicas que Natural Earth rodea con un pedazo de mar
  propio (Laccadivas, Chagos, Andamán) ya no dibujan ese óvalo en el mar; su hora sigue en la
  etiqueta. Las del otro lado de la línea de fecha (Kiribati, Samoa) conservan su recuadro, como
  en cualquier mapa de husos.
- El botón de **imprimir**, debajo de los del zoom, guarda el mapa en PDF tal como está en
  pantalla: la misma proyección, el zoom y el encuadre, las capas, la estación elegida con su
  camino y la leyenda, sin los controles ni el tooltip. La página mide lo que el mapa en ese
  momento y se abre con el "Guardar como PDF" del navegador; Ctrl+P desde la vista Mapa hace lo
  mismo. El archivo se propone como `dx-agent-mapa-AAAAMMDD-HHMMZ.pdf` (UTC).
- Un link directo al mapa: `http://localhost:8073/?view=map`.

#### Tu DXCC en el mapa

El menú **DXCC**, arriba a la izquierda del mapa, pinta cada entidad según cómo vas en un
diploma: **verde** = confirmada, **ámbar** = trabajada pero sin confirmar, **rojo** = no
trabajada. Al lado dice cuántas tenés confirmadas y trabajadas, sobre las entidades actuales.
Pasá el mouse por una entidad para ver su estado. Elegí el diploma en el primer menú y, para
Mixto, Fonía, CW o Digital, una banda en el segundo:

- **Mixto**, **Fonía**, **CW**, **Digital** con *todas las bandas*: esos diplomas;
- **Mixto** y una banda: el diploma de esa banda (de 160 a 6 m siempre; 2 m, 70 cm y más
  arriba cuando las trabajaste);
- **Fonía**, **CW** o **Digital** y una banda, por ejemplo **CW** y **40 m**: tus slots en esa
  banda y modo. No es un diploma de la ARRL, pero así se persiguen los slots;
- **Satélite**;
- **Sigue a los filtros de arriba de la lista:** con *todas las bandas* (o **Mixto**) acá y una
  sola banda (o un solo modo) elegidos en los filtros, por ejemplo 12 m y DIGI, la capa pinta esa
  banda y ese modo, igual que los puntos; los menús dicen entonces "12 m (filtro)", "Digital
  (filtro)". Una banda o un modo elegidos acá tienen prioridad. La capa WAZ sigue la banda de la
  misma forma;
- **Challenge (160–6 m)**: cuantas más bandas confirmadas, más verde (de 0 a 10); el total
  cuenta banda-entidad, como el DXCC Challenge.

Sigue las reglas del DXCC de la ARRL (arrl.org/dxcc-rules):

- Confirmada quiere decir **LoTW o QSL en papel** recibida (QSL_RCVD); eQSL no cuenta. Una
  tarjeta recibida no está acreditada hasta que la revisa la ARRL o un card checker, así que
  tus totales en la ARRL pueden ser menores.
- Los QSOs por satélite (PROP_MODE SAT) cuentan solo para Satélite; los de repetidoras e
  internet (RPT, INTERNET, ECH, IRL), los de 60 m y las estaciones en barcos o aviones (/MM,
  /AM) no cuentan; los QSOs anteriores al 15/11/1945 no cuentan, y el CW anterior a 1975
  cuenta solo para Mixto.
- Solo cuenta la lista DXCC actual: las entidades eliminadas quedan afuera, acá y en los totales
  de trabajados y confirmados del encabezado (el DXCC de un QSO viejo, como lo informa LoTW, puede
  ser una: 85 Antillas Neerlandesas, 151 Malyj Vysotskij).
- No revisa desde dónde operaste ni con qué indicativo: cuenta todo QSO de tu log.

Las entidades chicas (islas, microestados, enclaves como el Vaticano o Guantánamo) llevan además
un halo de su color, para verlas sin hacer zoom.

#### Tu WAZ en el mapa

Elegí **WAZ** en el primer menú (en lugar de DXCC) para pintar las 40 **zonas CQ** según
cómo vas en el Worked All Zones de CQ: el mismo verde / ámbar / rojo, cada zona con su número
y sus bordes. Pasá el mouse por una zona para ver su nombre y su estado. Elegí el diploma:

- **Mixto, SSB, CW, RTTY, AM**; **SSTV** (QSOs desde 1973); **Digital** (desde 2000, sin
  RTTY, que tiene su propio diploma);
- un modo y una banda, por ejemplo **CW** y **40 m** (80-10 m desde 1973; 30, 17 y 12 m desde
  1991), o **Mixto** y una banda (160 m desde 1975, 30 zonas para pedirlo; 6 m, 25 zonas);
  de 2 m para arriba cuentan solo los QSOs por EME;
- **Satélite** (desde 1989, 25 zonas) y **EME** (desde 1973, 25 zonas);
- **5BWAZ**: las 40 zonas en cada una de 80, 40, 20, 15 y 10 m, cualquier modo, QSOs desde
  1979: cuantas más bandas confirmadas, más verde; el total cuenta banda-zona (200; el
  diploma básico es con 150).

Sigue las reglas de CQ (n4baa.com/9_Rules.pdf, agosto 2026):

- Confirmada quiere decir **LoTW, QSL en papel o eQSL** (WAZ acepta eQSL; DXCC no).
- La zona es la que tu programa de log guardó con el QSO (CQZ en el ADIF) o, si falta, la de
  la entidad según cty.csv. En países con varias zonas (EE. UU., Canadá, Rusia, Brasil, China,
  Australia...) revisá que tu programa la complete.
- Barcos y aviones (/MM, /AM), repetidoras e internet nunca cuentan; los QSOs anteriores al
  14/11/1945 tampoco.
- No se controla que hayas operado desde una sola entidad DXCC, ni las categorías
  Tradicional / Remota.

#### Tus zonas ITU en el mapa (WITUZ)

Elegí **WITUZ** en el primer menú para pintar las **zonas ITU** según cómo vas en el Worked ITU
Zones de la RSGB: el mismo verde / ámbar / rojo, cada zona con su número y sus bordes. Elegí el
diploma:

- **WITUZ (80-10 m)**: 70 de las 75 zonas (de la 1 a la 75), cualquier modo, en 80, 40, 20, 15 y
  10 m.
- **5BWITUZ (80-10 m)**: zona por banda en esas cinco bandas. Cuantas más bandas confirmadas, más
  verde, y el total cuenta banda-zona (de 375). Supreme pide 350; Class 1, 300 con al menos 50 por
  banda; Class 2, 200 con al menos 30 por banda.
- **WARC (30, 17 y 12 m)**: Supreme 210, Class 1 195 y Class 2 120 con al menos 30 por banda.
- **Top Band (160 m)**: 60, 40 y 20 zonas.
- **Mixto, Fonía, CW o Digital**, con todas las bandas o una: no son diplomas de la RSGB, sirven
  para seguir lo que te falta en una banda o un modo.

En los diplomas por banda, el resumen dice qué clase te alcanza y cuántas banda-zona te faltan
para la siguiente, y al pasar el mouse muestra las confirmadas de cada banda.

Sigue las reglas de la RSGB (rsgb.org, HF awards):

- Confirmada quiere decir **LoTW o QSL en papel**. El WITUZ no acepta eQSL. Acepta Club Log,
  pero DX Agent no baja sus confirmaciones: lo confirmado solo por Club Log se ve como trabajado.
- Las zonas 78 (CE0 Salas y Gómez) y 90 (JD1 Minami Torishima) son de mar. En los diplomas por
  banda cada una reemplaza una zona que te falte, hasta 75 por banda; en el WITUZ no cuentan.
  Las demás zonas de mar (de la 76 a la 89, salvo la 78) quedan sin pintar.
- Barcos y aviones (/MM, /AM), repetidoras e internet nunca cuentan; los QSOs por satélite no
  entran en ningún diploma; los anteriores al 15/11/1945 tampoco.
- La zona es la que tu programa de log guardó con el QSO (ITUZ en el ADIF; la de LoTW es la que
  declaró la otra estación). Si falta y el país tiene varias zonas ITU (Argentina al norte y al sur
  de 40°S, EE. UU., Canadá, Rusia, Brasil, China, Australia...), sale del locator del QSO; si
  tampoco hay locator, de cty.csv, que da una sola zona por prefijo. Los QSOs que cargás en DX
  Agent ya guardan el ITUZ calculado así.

El menú **Zonas** (ninguna, CQ o ITU) muestra los bordes y números de unas u otras en cualquier
vista. Las zonas ITU vienen del mapa de GridTracker y se bajan una vez a `data/itu-zones.json`.

#### El mapa azimutal (tu QTH en el centro)

El primer menú de la barra del mapa elige cómo muestra el mundo: **Rectangular** (el de siempre),
**Globo** (más abajo) o **Azimutal**: azimutal equidistante, centrado en tu grid locator (Configuración → Grid locator, o el
MY_GRIDSQUARE de tu log; sin uno la opción aparece desactivada). El camino corto a cualquier
estación es una línea recta desde el centro: su **rumbo** es el ángulo, con el norte arriba, y su
**distancia** el radio, con círculos cada 2.500 km (rotulados cada 5.000) y los rumbos cada 30°
alrededor del borde. El borde es tu antípoda: las tierras cercanas a él se estiran a lo largo del
borde, como en cualquier mapa azimutal.

Tiene todo lo del mapa rectangular: las vistas DXCC, WAZ, WITUZ y Grillas con sus menús, las zonas CQ e ITU, la
capa Referencias, los prefijos de los países, la noche (línea gris), tu QTH, las alertas y las
DXpediciones (con los filtros de arriba de la lista), las estaciones en el aire en su grid y la
estación elegida, con su camino recto, rumbo y distancia.

Bajo el mouse, una línea punteada desde tu QTH dice el rumbo y la distancia a ese punto («47° ·
9.850 km»), y en la vista Grillas aparece la ficha del grid como en el mapa rectangular.

Un clic en un país lo abre en la pestaña Estación. La rueda, **+ / −** y arrastrar hacen zoom y
mueven, y **⟲** vuelve a mostrar el mundo entero. El
navegador recuerda la elección.

Se dibuja con d3-geo (https://d3js.org, licencia ISC), que viene dentro de DX Agent
(`dxagent/static/vendor/`, con su licencia): no se baja nada para esto.

#### El globo

**Globo**, en el mismo menú, muestra la Tierra como una esfera centrada en tu QTH: se ve solo el
hemisferio que tenés de frente, y lo que queda del lado de atrás no se dibuja. Necesita tu grid
locator, igual que el azimutal, y tiene sus mismas capas y menús: DXCC, WAZ, WITUZ y Grillas, las
zonas, Referencias, APRS, los prefijos, la noche (con la línea gris cruzando la esfera), las alertas,
las DXpediciones y la estación elegida, con su camino (un círculo máximo), rumbo y distancia.

**Arrastrá** para girarlo. La rueda y **+ / −** acercan y alejan alrededor de su centro, y **⟲** lo
vuelve a centrar en tu QTH. En lugar de los círculos de distancia lleva una grilla cada 30°; bajo el
mouse, la línea punteada desde tu QTH sigue diciendo el rumbo y la distancia a ese punto.

Mientras lo girás se redibujan solo la tierra (con menos detalle), las fronteras, la noche y las
marcas. El relleno de DXCC y de las zonas, los casilleros, los prefijos, APRS y las referencias
desaparecen un momento y vuelven al soltar. El navegador recuerda la elección.

#### Tus grids en el mapa (como GridTracker)

Elegí **Grillas** en el primer menú (en lugar de DXCC o WAZ) para ver la grilla Maidenhead:
los 324 fields (FN, GF...) con sus líneas y nombres, y con zoom los grids (FN31) con los suyos.
Los grids que trabajaste se pintan: verde confirmado, ámbar trabajado. Elegí qué cuenta:

- **Mixto, Fonía, CW, Digital**, y una banda: **6 m** para el FFMA, una banda para el VUCC
  (todas las bandas por defecto); una banda o un modo elegidos en los filtros de arriba de la
  lista se usan mientras los menús digan "todas las bandas" o Mixto, como en el DXCC;
- **Satélite**: los QSOs por satélite (PROP_MODE SAT), que no cuentan para ninguna banda.

El resumen dice cuántos grids tenés confirmados y trabajados, y en cuántos fields. Pasá el
mouse por un grid para ver qué tenés ahí (cada banda y modo, ✓ confirmado) y quién está en el
aire en él.

**En el aire** (marcado por defecto) pone en su grid a las estaciones oídas con locator en los
últimos 15 minutos, con alerta o sin ella, como GridTracker: las que decodifica tu WSJT-X (su
CQ dice el locator) y los spots de FT8/FT4 de la RBN, en las bandas y modos en que alertás. Un
grid con borde **rojo** es uno que no trabajaste en la banda de esa estación; con borde verde,
uno que ya tenés. Sus indicativos se ven con zoom; con un clic se abre la pestaña Estación.

Sigue las reglas del VUCC: confirmado quiere decir **LoTW o QSL en papel** (eQSL no cuenta),
y las repetidoras e internet nunca cuentan. El grid es el GRIDSQUARE del QSO (sus primeros 4
caracteres), y cada grid de VUCC_GRIDS para una estación sobre una línea o una esquina. Las
confirmaciones de LoTW traen el locator de la otra estación, así que confirman su grid. Un QSO
que tu programa guardó sin locator no cuenta para ningún grid.

Para que te avise cuando sale un grid nuevo, marcá **Grid nuevo** en **Avisarme de** en la
configuración (desactivada por defecto): una alerta **GRID NUEVO** por una estación en un grid
que no trabajaste en esa banda, en cualquier modo. Solo pueden avisar los spots que dicen el
locator: los decodes de tu WSJT-X y los spots de FT8/FT4 de la RBN, no los del DX cluster. Una
estación que trabajaste en esa banda en las últimas 24 horas no avisa, aunque su QSO no tenga el
grid o tenga otro (el del callbook, por ejemplo). Pasado ese día vuelve a avisar, por si un rover
cambió de cuadro.

**Zonas** (el menú: ninguna, CQ o ITU) muestra los bordes y números de las zonas en cualquier
vista, con DXCC o sin nada.

#### Estaciones APRS en el mapa

Muestra la red APRS de 2 m alrededor tuyo: quién puede oír tu señal y qué se está escuchando
ahora por RF.

- **■ iGate**, **▲ digipeater** y **● estación fija**, a menos de 400 km tuyo. Un iGate se
  reconoce por su símbolo, porque lo dice en su comentario o porque pasa paquetes a internet.
- **Una línea fina** une una estación con el iGate que la oyó directo, sin digipeater de por
  medio, en los últimos 10 minutos. El color dice la distancia: gris por debajo de 150 km, que
  es lo habitual, y colores más vivos desde 150, 300 y 600 km (la leyenda los muestra). Un día
  normal se ven líneas cortas; en una apertura aparecen las largas.

Se prende en **Configuración → Propagación**, en la tarjeta de VHF, con la casilla **APRS**, y
ahí mismo se cambian el radio y los minutos de las líneas. Necesita tu indicativo y tu grid
square. Viene apagado porque deja abierta una conexión permanente a APRS-IS
(`rotate.aprs2.net`), de solo lectura: no manda nada a la red. Esa conexión pide lo que pasa hasta
1.500 km del centro de tu cuadrado de 4 caracteres, más que el radio del mapa, para que entre
también una estación lejana que oye un iGate cerca tuyo.

En la barra del mapa, el menú **APRS** oculta la capa, muestra la infraestructura o suma los
móviles (autos, caminantes, barcos), que vienen ocultos. Con el mouse sobre una estación o una
línea se ven el indicativo, lo que dice de sí misma, la distancia y hace cuánto se la oyó.

Lo que queda afuera:

- **LoRa APRS** (433 MHz): no dice nada de 2 m.
- Como líneas, **globos y aviones**, que ven lejos sin ninguna apertura, y las distancias
  imposibles en 2 m (más de 2.500 km), que salen de una posición mal cargada.

Lo que se va conociendo queda en `data/aprs.json`, así el mapa no arranca vacío después de
reiniciar.

Una limitación de APRS-IS: de cada paquete se queda con la primera copia, así que lo que oye un
iGate lejano aparece solo cuando ningún iGate más cercano lo pasó antes.

### Leer la lista desde otro programa

El panel también entrega la lista como JSON, para que otro programa la lea sin abrir el navegador:
`http://localhost:8073/api/filteredspots`. Sin parámetros devuelve lo mismo que ves en la lista:
el panel le pasa al agente sus filtros (los chips, la búsqueda, **Solo este indicativo**, una
píldora de fuente) así que lo que llega es lo que tenés en pantalla. Y si el pedido nombra un
filtro, ese manda para esa respuesta.

| Parámetro | Qué deja pasar |
|---|---|
| `bands=20m,40m` | esas bandas |
| `modes=CW,DIGI,FT8` | esos modos, por grupo (CW, PHONE, DIGI) o por modo |
| `conts=EU,NA` | esos continentes |
| `call=3Y0J` | una estación sola, escrita como sea (`PD9DX/TF` encuentra `TF/PD9DX`) |
| `q=3y` | la búsqueda de la barra: por indicativo, por país (en inglés) o por el grid que trae el spot (`q=FN42`) |
| `act=POTA` (o `any`) | las activaciones de ese programa, o cualquiera |
| `types=ATNO,NEW+BAND` | esos tipos de alerta |
| `feed=rbn-ft8` | una fuente: `cluster`, `rbn-cw`, `rbn-ft8`, `psk`, `wsjtx`, `vhf`, `tci` |
| `hide_cfm=1` | solo lo que te suma al log |
| `near=1` | solo lo que se escucha cerca tuyo |
| `lotw=1` | solo lo que confirma por LoTW |
| `since=2026-11-17T21:00:00Z` | solo lo que entró después de esa hora |
| `limit=100` | cuántas filas como mucho (500 por defecto, 1.000 el tope) |

Sin `since` cada respuesta trae la lista de ese momento. Con `since`, la hora de la última fila que
leíste, trae solo lo nuevo, así se pregunta cada tanto sin repetir. La respuesta trae `count`,
`now`, los `filters` que se aplicaron, si hubo filtros del panel (`panel`) y `spots`: las filas que
la lista mostraría, las más nuevas primero (por la hora en que entró cada alerta) y las fijadas
arriba. Cada fila es la que usa el panel,
con indicativo, frecuencia, banda, modo, país, continente, SNR, quién la escuchó, hora, qué te
falta (`need`), si se escucha cerca tuyo (`reach`) y LoTW; las de alerta traen además la latitud y
la longitud para el mapa.

```
curl "http://localhost:8073/api/filteredspots?since=2026-11-17T21:00:00Z"
```

Hace falta DX Agent corriendo, y el pedido se hace desde la misma PC o desde la red si prendiste
**Red local**, igual que la página. Si nunca abriste el panel, el agente no tiene sus filtros y
devuelve la lista entera, como la mostraría sin filtros.

Para pasárselo a quien programa del otro lado, en [INTEGRACION-LISTA.md](./INTEGRACION-LISTA.md)
está el mismo detalle junto, con un ejemplo.

La misma lista está en la API con token, en `GET /api/v1/list`: es la que conviene usar en un
programa nuevo, porque es la que no va a cambiar de forma. La ruta sin token sigue igual mientras
dure la migración, para no romper lo que ya la usa.

### La API para otros programas

La API es para un programa, no para el navegador: vive en `/api/v1`, pide un token en cada pedido y
se prende en **Configuración → Otros → API para otros programas**.

- **Servir la API**: apagada, `/api/v1` no existe y contesta 404.
- **Tokens**: uno por programa, con su nombre, para poder revocar uno sin tocar los demás. Al
  crearlo se elige qué puede hacer: `read` (leer), `write` (escribir en el log, que incluye leer) o
  `station` (mover la radio y el WinKey desde otra máquina, ver abajo). El texto se muestra una sola
  vez; después queda solo su hash. El programa lo manda así:
  `Authorization: Bearer dxa_...`. Con **Revocar** deja de valer en el acto.
- **Páginas web permitidas**: si el programa es una página que corre en otro servidor, va su origen
  acá (`http://192.168.1.10:8080`). Vacío, ninguna página puede llamarla.
- **Pedidos por segundo y por token**: un tope para leer y otro para escribir. Pasado el tope la
  respuesta es 429 y el programa puede reintentar.
- Cada pedido con token queda en `data/api.log`: hora, token, IP, ruta y resultado. Es lo primero
  que hay que mirar si un programa dice que no puede entrar.

```bash
curl -H "Authorization: Bearer dxa_..." http://localhost:8073/api/v1/list
```

La lista de rutas, con lo que pide cada una, está en `GET /api/v1`, y el contrato completo en
`GET /api/v1/openapi.json`. Ninguna de las dos pide token.

- **Todo lo que muestra el panel** está como una ruta: la lista, las alertas, los totales del
  logbook, los slots de DXCC, WAZ, WITUZ, WAS y grillas, el Marathon, el pronóstico, las referencias,
  las DXpeditions y el log, página por página.
- **En vivo**: `GET /api/v1/events` es el stream de eventos del panel (SSE). Cada evento trae su
  `id`, y con `Last-Event-ID` el programa sigue donde quedó después de una reconexión. Un navegador
  puede mandar el token en la dirección (`?token=`) porque su `EventSource` no acepta encabezados.
- **Si cambió o no**: las vistas que salen del log (DXCC, WAZ, WITUZ, WAS, grillas, Marathon y
  referencias) devuelven un `ETag`; el programa lo manda en `If-None-Match` y, cuando nada cambió,
  recibe un 304 sin cuerpo en vez de los cientos de KB.

Para quien programa del otro lado, en [INTEGRACION-API.md](./INTEGRACION-API.md) está la guía
completa: cómo se autentica, los errores, los límites, el cursor, el ETag, el stream y el catálogo de
rutas con ejemplos.

La radio y el WinKey también están en la API: `POST /api/v1/cw/send`, `cw/stop`, `cw/speed`,
`cw/esm` y `cw/test` para el WinKey, y `POST /api/v1/rig/tune`, `rig/freq` y `rig/split` para la
radio. Desde la PC donde corre DX Agent alcanza un token de scope `write`; desde otra máquina hace
falta un token de scope `station` **y** el interruptor **Mover la estación desde la red** prendido
(el token solo no abre nada, y con el interruptor apagado el pedido recibe el 403 de siempre). El PIN del panel
no se usa en la API: el token ya es un secreto largo. El PTT y el modo por separado no están: un
programa que los necesite usa Hamlib, el mismo `rigctld` o el mismo TCI.

El token viaja sin cifrar porque el servidor es HTTP. Sirve en la red local, así que no lo uses en
una red ajena (hoteles, eventos) y revocalo si se te escapa.

La sincronización entre dos copias de DX Agent usa esta misma API: `GET` y `POST
/api/v1/log/changes`, para leer y escribir los cambios del log, y `POST /api/v1/log/copies/test`
para probar la dirección y el token. Esas tres piden un token con permiso de escritura, y la copia
que contesta necesita la API y la red local prendidas. Cómo se arma, en **Dos copias de DX Agent con
el mismo log**.

### Seguridad

- El panel solo escucha en `127.0.0.1`, así que otras computadoras no pueden
  acceder.
- Solo responde a pedidos dirigidos a `localhost` (protección contra trucos de
  *DNS rebinding* desde sitios web).
- **Abrirlo desde el celular** es opcional y hay que prenderlo a mano: **Red local**, en la tarjeta
  del panel. Ahí el panel escucha en la red y acepta los nombres propios de la PC, pero **no tiene
  contraseña**: cualquiera que llegue a esa dirección puede cambiar los ajustes o borrar QSOs. Dejalo
  apagado en redes ajenas (hoteles, eventos) y, si lo prendés, que el firewall deje entrar solo a tu
  red. Al arrancar, la consola imprime las direcciones que usa el celular y qué se puede hacer con la
  estación desde la red.
- **Mover la estación desde otra PC**, si el servidor está en el shack y el operador trabaja en otra
  máquina, es otro interruptor que también hay que prender a mano: **Mover la estación desde la red**
  (`[ui] station_remote`), en la misma tarjeta, y **solo con Red local encendida**. El PIN se pone
  ahí mismo, **en la PC de la estación** (desde otra máquina el panel no deja cambiarlo ni sacarlo):
  4 a 8 dígitos, guardado cifrado como la contraseña de LoTW (con DPAPI en Windows; en Linux y macOS,
  en un archivo que solo lee tu cuenta). La primera vez que abrís el panel desde otra PC te lo pide,
  lo guarda en ese navegador y, desde ahí, dibuja Sintonizar, la caja del CW y el botón del keyer: los
  mismos botones que en la PC de la estación, con los mismos permisos. Un PIN equivocado contesta 403
  sin decir el correcto, y después de cinco intentos esa dirección espera cinco minutos. Desde la PC
  de la estación nunca se pide. El PIN viaja sin cifrar, como el token de la API: sirve en tu red, no
  en una red ajena. Con el interruptor apagado, un pedido de la estación desde otra PC recibe el 403
  de siempre, y la página no dibuja esos botones.
- **El token de la otra copia** (ver Dos copias de DX Agent con el mismo log) se guarda cifrado en
  `data/copies-peer.secret`, como la contraseña de LoTW. Sale de esta PC solo hacia una dirección que
  no deja tu red (la red local, las `100.x` de Tailscale, una VPN) o por `https://`, y no sigue una
  redirección ni usa el proxy del sistema, porque con cualquiera de los dos el token podría terminar
  en un servidor ajeno. La copia que contesta pide un token de su API con permiso de escritura, que se
  revoca en el acto desde su pestaña API. Ninguna de las dos abre nada hacia internet: la que contesta
  escucha solo en tu red y la que llama habla solo con la dirección que le configuraste.
- **No existe `[ui] host`**: dónde escucha el panel sale de `lan`, que está en Configuración o en
  `config.toml`, y una clave que no existe se ignora en silencio. Un **proxy inverso con un nombre
  propio se rechaza a propósito** (`host_allowed`): el panel contesta solo a `localhost` y a los nombres y direcciones de
  la propia máquina, y una escritura además revisa su `Origin`. Para usar el panel desde otro equipo,
  andá por **Red local**, no por un proxy.
- La configuración solo se puede guardar desde la propia página del panel. Otros
  sitios web que visites no pueden enviar un pedido que la modifique ni mostrar el
  panel dentro de su propia página.
- El texto de los spots (los comentarios del cluster los escribe cualquiera en
  internet) siempre se muestra como texto plano, nunca se ejecuta como código.

---

## 3. Página de configuración

Hacé clic en **Configuración** en el encabezado, o abrí `http://localhost:8073/#settings`. Cambiá
lo necesario y hacé clic en **Guardar y aplicar**: el agente reescribe `config.toml`, vuelve a
cargar el log y reconecta las fuentes en pocos segundos, sin reiniciar. La página espera a que el
agente conteste con la configuración nueva y se redibuja sola en el lugar: los filtros y sus
botones, el encabezado y las pestañas quedan como la configuración los dejó, sin apretar F5. La configuración está en
pestañas, un grupo a la vez, y se recuerda la que estaba abierta. La pestaña **Log** solo aparece
con el logbook de DX Agent como tu log.

| Sección | Qué se configura |
|---------|------------------|
| **Estación** | Indicativo, log, grid y tus otros indicativos |
| **Log** | Importar y subir: TQSL, Club Log y QRZ |
| **LoTW** | Usuario, contraseña y cada cuánto bajar confirmaciones |
| **Alertas** | Tipos, bandas, modos, lista de seguimiento y avisos |
| **Fuentes de spots** | Cluster y RBN |
| **Radio** | Hasta dos radios, WSJT-X y WinKey |
| **CQ DX Marathon** | Período, modos y alertas |
| **Aperturas en VHF** | Qué vigilar y con qué criterio |
| **Ventanas** | Horas por país y aviso de la hora |
| **DXpediciones, log y panel** | Fuentes, archivo del log y puerto |

#### Estación

- Tu indicativo y el grid locator. Vacío, el grid se toma de tu log.
- **Tu log**: un archivo ADIF de tu logger, **Solo LoTW** (ver LoTW como log) o **Empezar de
  cero** (ver Un log nuevo).
- La ruta del log ADIF, una por línea. `*` elige el archivo más nuevo, por ejemplo
  `…/CALL_*_backup.adi` para los backups de Log4OM.
- **El log en otra computadora.** Si DX Agent corre en un servidor y tu programa de log está en
  otra computadora de la red local, montá en el servidor la carpeta compartida donde ese programa
  escribe su ADIF (en Linux, el share de Windows o de Samba, por ejemplo en `/mnt/estacion`) y poné
  ahí la ruta o el patrón: `/mnt/estacion/N0CALL_*_backup.adi`. La otra computadora no cambia nada
  de su rutina, y DX Agent toma su backup más nuevo cada `logbook.reload_seconds`. Mientras esa
  computadora está apagada o el share sin montar, DX Agent se queda con los QSOs que ya leyó y sigue
  consultando; al volver, se pone al día solo y no repite ningún QSO. Si arranca con la computadora
  apagada, espera y se inicia solo cuando el archivo aparece.
- **Buscar…** abre la ventana de archivos de Windows para elegirlo. Si elegís un backup de Log4OM
  con fecha, se convierte en `…/CALL_*_backup.adi` para usar siempre el más nuevo.
- **Probar** muestra qué archivo encontró, su tamaño, su fecha y cuántos QSOs tiene.
- **Tus otros indicativos**, cada uno con su log (ver Varios indicativos).

#### Log

Solo con el logbook de DX Agent:

- **Importar ADIF…**
- TQSL, dónde está, y la ubicación de estación de TQSL de cada indicativo, para subir a LoTW.
- Tu email de Club Log y la contraseña de aplicación, para subir a Club Log.
- La API key de QRZ.com de cada indicativo, con **Probar**, para subir y bajar de QRZ (ver El
  logbook de DX Agent).
- **Otra copia de DX Agent**, para llevar el mismo log en dos PC (ver Dos copias de DX Agent con el
  mismo log). Arriba, **Una carpeta compartida**: la **Carpeta compartida** que las dos usan, con
  **Buscar…** y los botones de OneDrive, Google Drive y Dropbox, **Sincronizar ahora** para pedir una
  vuelta, y **Mirar la carpeta cada** N minutos. Abajo, **Directo por la red**: **La dirección de la
  otra PC**, su **Token** y **Probar**. Debajo de todo, el estado: cómo fue la última vuelta de cada
  camino, qué escribió la otra copia, cuántos cambios le faltan leer a esta, un identificador anterior
  de esta PC si quedó uno en la carpeta, y para que la otra PC llame a esta, la dirección con la que
  se la alcanza. Esa última línea, y el **Probar** del token, necesitan que esta copia tenga la API y
  la red local prendidas.

#### LoTW

Activar o desactivar la descarga de confirmaciones, el usuario de LoTW (vacío = tu indicativo), la
contraseña y cada cuánto descargar. **Probar ingreso** prueba el usuario y la contraseña con LoTW.

#### Alertas

- Qué tipos de alerta querés, y **Tu propio indicativo**: quién te escucha. Un tipo que apagás
  también sale de la lista, así que una alerta que era solo de ese tipo se va, y otra muestra su
  siguiente título, BANDA NUEVA en vez de INDICATIVO NUEVO.
- Bandas y modos.
- Cuándo una DXpedición o un indicativo de la lista de seguimiento cuenta como trabajado.
- **Lista de seguimiento** e **Ignorar**: indicativos que nunca generan alerta, con comodines
  como `VP8*`. También se agregan desde la lista, con clic derecho en la fila (ver Una sola
  estación).
- Cuánto esperar antes de repetir la misma alerta, y **Dejar solo la última fila de cada
  estación**: mismo indicativo, banda y modo, en cualquier frecuencia, así una expedición que se
  movió unos kHz, o que alguien spoteó donde escucha, sigue siendo una sola fila. Cuando vuelve a
  aparecer, sus filas anteriores salen de la lista.
- **Quitar de la lista después de** N minutos: las estaciones que no se spotean en esa banda y
  modo durante ese tiempo salen de la lista. 0 es nunca, el valor por defecto.
- El radio de «cerca tuyo» y **Avisar solo si se escucha cerca tuyo**.
- Las notificaciones de Windows y para qué alertas.
- Las alertas al celular, por Telegram (ver Alertas en el celular).

#### Alertas en el celular

DX Agent puede mandar las alertas a un bot de Telegram tuyo, así llegan al teléfono aunque estés
lejos del equipo. Es la misma alerta del panel, filtrada aparte:

- **Mandar las alertas a Telegram**: el interruptor de la tarjeta.
- **Token del bot**: el que da [@BotFather](https://t.me/botfather) al crear el bot (`/newbot`,
  dos minutos). Se guarda cifrado para tu usuario de Windows en `data/telegram.secret`, nunca en
  `config.toml`, y no se vuelve a mostrar.
- **Chat**: adónde escribe el bot. Tu id te lo dice [@userinfobot](https://t.me/userinfobot); el de
  un grupo empieza con signo menos.

Después de pegar el token queda un paso que no es obvio: **hablarle al bot**. Telegram no deja que un
bot inicie una conversación, así que si nunca le escribiste, la prueba contesta «chat not found». Se
arregla así: abrí el chat del bot (buscá en Telegram el nombre que te dio @BotFather, o usá **Abrir el
chat del bot**, que aparece al costado del error), tocá **Iniciar** o mandale cualquier mensaje, y
volvé a probar. Con un grupo es igual: agregá el bot y escribí algo ahí.
- **Qué alertas llegan al celular**: el nivel, con los mismos valores que las notificaciones de
  Windows (1 = solo ATNO), y si hace falta algo más fino, los tipos de alerta. Con **Solo las
  estaciones que se escuchan cerca tuyo** llegan solo las que entran en «cerca tuyo», con la
  distancia de **Alertas**.
- **Aperturas en VHF**: 6 m y 2 m (Es, TEP, tropo, lluvia de meteoros y salto corto de 10 m) llegan
  siempre, sin importar el nivel, igual que las notificaciones de Windows. El mensaje dice qué está
  abierto y hacia dónde, qué camino es y la estación a llamar, por ejemplo «OPEN 6m: Japan (Es)» con
  «3 stations within 200 km hear 2 there». Se generan con [Aperturas en VHF](#aperturas-en-vhf-6-m-y-2-m),
  y si eso está apagado no hay nada que mandar.
- **Como mucho un mensaje cada** N segundos: Telegram acepta más o menos un mensaje por segundo, y
  en un concurso entran decenas de alertas en ese tiempo, así que las que llegan mientras tanto
  salen juntas en un solo mensaje. Si la cola se llena, se descartan las más viejas.
- **Dirección del panel**: cada mensaje termina con un enlace a la estación. Sin dirección usa el
  panel de esta PC: `http://localhost:<puerto>` con el panel solo local, o la dirección de la red
  cuando está prendido **Red local**, que es la que el celular alcanza. Poné una dirección acá si
  llegás por una VPN o un túnel con otro nombre.
- **Mandar una prueba**: manda un mensaje en el momento, con el token y el chat que estén en el
  formulario, y muestra lo que contestó Telegram con qué revisar: un 401 es el token y un 400 el
  chat (o que el bot todavía no vio un mensaje tuyo).

El mensaje llega en negrita el titular y el indicativo, y debajo lo que sirve para decidir: la
frecuencia, banda, modo y país; qué suma (o LoTW); quién lo escuchó y a qué distancia, con los dB si
es la RBN; y un enlace a la estación en el panel. Por ejemplo:

```
NEW BAND · KK4RXE
1840.0 kHz · 160m · FT8 · United States
LoTW 2026-11-08
Nearest K1HTV (7902 km) · RBN -13 dB
Open the station
```

El enlace del final abre **la estación en el teléfono** (`/m?call=…`), una página pensada para el
celular: el indicativo y su país, dónde se está escuchando, tus slots y LoTW, y la chance de esta hora
en cada banda en la que se lo escucha, según VOACAP. Si el mismo skimmer cerca tuyo es el
que lo escuchó, su indicativo aparece una sola vez.

El envío no frena el procesamiento de spots: las alertas esperan en una cola y salen desde otro
hilo. Al volver a guardar los ajustes, la cola anterior se cierra y la nueva arranca vacía.

#### Fuentes de spots

- DX cluster: activado o no, sus servidores (`servidor:puerto`, en orden) y los comandos al
  conectar.
- **Conectarse a la vez a**: a cuántos servidores de la lista te conectás al mismo tiempo,
  empezando por los primeros; el resto queda de reserva. Con más de uno llegan los spots que
  un solo cluster no reparte (los de sus usuarios locales, o los que se pierden entre nodos), y
  si uno se cae los otros siguen. Un spot que llega por dos clusters se toma una sola vez. El
  botón **Spot** manda tu spot por el primero que esté conectado. De fábrica es 1: un servidor por vez, como
  siempre.
- **Spots recientes al conectar**, en minutos; 0 es no.
- De qué continentes tomar los spotters del cluster.
- RBN: activada o no, y las fuentes CW/RTTY y FT8/FT4.
- De qué continentes cuentan los skimmers.

#### Radio

Para la **Radio 1** y, si usás dos, la **Radio 2** (ver Dos radios):

- Qué programa la sintoniza: Desactivado, Log4OM 2, N1MM Logger+, DXLog.net, OmniRig, Hamlib
  rigctld, flrig, DXLab Commander o TCI.
- Su nombre, su dirección y su puerto (0 = por defecto), y si también cambia el modo.
- Qué radio de OmniRig, y con Hamlib si DX Agent arranca el rigctld y con qué argumentos.

Para **Las dos radios**: WSJT-X, el split, y las opciones que solo aparecen con una radio por TCI
(las alertas en el panadaptador y qué hace Sintonizar mientras la radio transmite) o por flrig (si
sintoniza por flrig), y con una por DXLab Commander, si sintoniza cuando Commander no informa el
PTT. Y **CW con WinKey**: su puerto, su velocidad y sus mensajes (ver El logbook
de DX Agent).

#### CQ DX Marathon

Seguirlo o no; el anual o el Sprint, con las fechas del Sprint; los modos que cuentan (todos, CW,
fonía, digital, o Classic: CW y SSB); y las alertas por país nuevo y por zona nueva del
Marathon.

#### Aperturas en VHF

- Vigilar las estaciones cerca tuyo que escuchan lejos, y las estaciones que te escuchan.
- Las bandas (6 m, 2 m), a qué distancia es cerca, y cuántas estaciones tienen que escucharla, y
  cuántas de ahí.
- Qué es un lugar: un país, un continente o un campo de grilla.
- A qué distancia mínima y con qué tiempo de vida, para cada banda.
- El margen antes de cerrar.
- Cuánto puede desviarse del norte-sur un camino de TEP.
- Meteor scatter, 10 m salta corto, y tropo en 2 m por el pronóstico meteorológico.
- Dejar afuera el rebote lunar.
- Un aviso de Windows cuando abre la banda (ver Aperturas en VHF).

#### Ventanas

- Contar las horas en que cada país que te falta se escucha cerca tuyo, y mostrarlas en la pestaña
  Ventanas.
- A qué distancia cuenta como cerca, y los meses que se guardan.
- Cada cuánto cuenta el mismo spot.
- Si cuenta un spotter conocido solo por su país, y si se deja afuera tu propio país.
- El aviso de la hora (en cuántos días como mínimo, cuántos países como máximo y dentro de cuántos
  días) y su notificación (ver Ventanas).

El relleno de las horas en que DX Agent no estaba abierto con el archivo diario del RBN no está en la
página: se apaga con `windows.history = false` en `config.toml`, y `windows.history_days` dice cuántos
días atrás mira.

#### DXpediciones, log y panel

Mostrar las DXpediciones que ya tenés; las fuentes de DXpediciones y cada cuánto releerlas; cada
cuánto revisar el archivo del log; el puerto del panel, si escucha en la red local para abrirlo desde el
celular, y si abre el navegador al iniciar. También
qué filtros y qué tipos de alerta se ven sobre la lista, y si los modos digitales se desglosan en
FT8, FT4 y RTTY con un botón cada uno (ver Filtros).

Cómo se comporta:

- **Revisión antes de guardar.** Un indicativo que no parece válido, una ruta de log vacía,
  ninguna banda elegida, un servidor de cluster sin `:puerto` y errores similares se listan en
  rojo, y no se guarda nada hasta corregirlos.
- **Copia de respaldo.** El archivo anterior se conserva como `config.toml.bak`.
- **La contraseña de LoTW** se guarda cifrada para tu usuario de Windows en `data/lotw.secret`,
  nunca en `config.toml`, y no se vuelve a mostrar. El cuadro indica si hay una guardada. Si se
  deja vacío, se conserva; marcando **Olvidar la contraseña guardada** se elimina.
- **El puerto del panel** y **Red local** se aplican al guardar: el panel se muda ahí en el momento
  (si cambiaste el puerto, abrí la página en el nuevo; si prendiste la red local, la dirección de
  siempre sigue andando y además responde a las de la red).
- **Comentarios.** Al guardar, `config.toml` se reescribe con sus propios comentarios breves; los
  comentarios agregados a mano no se conservan.

## 4. Comandos

Todos los comandos se ejecutan desde la carpeta del proyecto como
`python -m dxagent <comando>`. `run` es el comando por defecto.

| Comando                 | Qué hace                                                                          |
|-------------------------|-----------------------------------------------------------------------------------|
| `run`                   | Vigila el cluster y la RBN, sirve el panel y avisa de las estaciones necesitadas hasta Ctrl+C |
| `dxpeditions --days 30` | Lista las DXpediciones activas y las que empiezan en los próximos N días, con tu estado y LoTW para cada una |
| `check INDICATIVO`      | Muestra la grilla trabajado/confirmado del país de ese indicativo, por banda y modo |
| `stats`                 | Cuenta los países trabajados y confirmados por banda y por modo                   |

`--profile NOMBRE` usa otro `config.toml` y otra carpeta `data`, para una segunda estación
(ver **Dos estaciones en países distintos**). Va antes del comando, o después de `run`:
`python -m dxagent --profile w1ajt stats` o `python -m dxagent run --profile w1ajt`.

Para ejecutar las pruebas:

```powershell
python -m unittest discover -s tests -t .
```

### Ejemplo de `check`

`C` = confirmado (LoTW o QSL en papel), `W` = trabajado pero no confirmado,
`.` = no trabajado.

```text
VP2MAW: Montserrat (DXCC 96, NA, CQ 8) - no LoTW
          160m   80m   40m   30m   20m   17m   15m   12m   10m    6m
      CW     .     .     .     .     C     C     W     .     C     .
   PHONE     .     .     .     .     C     .     .     .     .     .
    DIGI     .     .     .     .     .     .     C     .     .     .
  C = confirmed (LoTW/QSL)   W = worked, not confirmed   . = not worked
  this call: not in log
```

### Columna de estado de `dxpeditions`

- `NEED: ATNO`: país nunca trabajado.
- `NEED: not confirmed`: trabajado, pero sin confirmación en ninguna banda.
- `have: 4 bnd, 2 cfm`: trabajado en 4 bandas, confirmado en 2. `(wkd 15,20)` indica
  que ya trabajaste ese indicativo de la DXpedición en esas bandas.

La columna LOTW muestra la fecha de la última subida de la estación, `LoTW announced`
(el listado de la DXpedición dice QSL vía LoTW pero todavía no subió nada) o `no LoTW`.

### Ejemplo de `stats`

```text
        worked   cfm
  160m      58    41
   80m     121    97
   40m     203   181
   ...
    CW     247   226
 PHONE     219   190
  DIGI     232   208
 total     271   248
```

---

## 5. Cómo leer las alertas

Cada alerta es una fila en el panel y una línea en la terminal: hora (UTC), título,
indicativo, frecuencia (kHz), banda, modo, país y luego detalles separados por `|`.
Con el panel en español, portugués, francés o italiano, los títulos y el detalle aparecen traducidos
(por ejemplo **BANDA NUEVA**, "banda nueva", **NOUVELLE BANDE** en francés o **NUOVA BANDA** en
italiano); la terminal y las
alertas guardadas en `data/dxagent.db` siempre usan los nombres en inglés.

```text
14:56Z DXPED NEED  VP2MAW   18095.0   17m FT8   Montserrat   NEED: 17m DIGI never worked | until 10-20 | no LoTW | rbn NG7M -14dB
14:55Z DXPED HAVE  VP2MAW   14030.0   20m CW    Montserrat   have it: 20m CW confirmed | until 10-20 | no LoTW | rbn WE9V 7dB 27wpm
14:55Z NEW BAND    SV2GNJ   18100.0   17m FT8   Greece       LoTW 2022-05-10 | rbn WZ7I -8dB
```

- **El modo** viene de la RBN o del comentario del cluster. Cuando hay que deducirlo
  del plan de bandas se muestra con `?`, por ejemplo `CW?`.
- **El último detalle:** `rbn SPOTTER SNR WPM` para los spots de skimmers, o
  `de SPOTTER: comentario` para los del cluster.
- **Los corchetes** al final listan todos los motivos cuando hay más de uno, por
  ejemplo `[new_band, new_mode]`.

### Tipos de alerta

| En el panel (ES)  | En la terminal / EN | Significado                                                        | Por defecto |
|-------------------|---------------------|--------------------------------------------------------------------|-------------|
| ATNO              | ATNO                | País nunca trabajado                                               | activada    |
| DXPED FALTA       | DXPED NEED          | DXpedición activa que te suma un país, banda, modo o combinación banda+modo nuevos | activada |
| DXPED CONFIRMAR   | DXPED CFM           | DXpedición activa de un país que trabajaste pero no confirmaste en esta banda o modo | activada |
| DXPED YA TENGO    | DXPED HAVE          | DXpedición activa que ya tenés confirmada en esta banda y modo (gris, sin notificación) | activada |
| BANDA NUEVA       | NEW BAND            | País trabajado, pero no en esta banda                              | activada    |
| MODO NUEVO        | NEW MODE            | País trabajado, pero no en este grupo de modos (CW, FONÍA, DIGI); con **Cada modo cuenta por separado**, no en este modo (FT8 no cubre RTTY) | activada    |
| SIGUIENDO         | WATCHLIST           | Un indicativo de tu lista de seguimiento, todavía no trabajado     | activada    |
| BANDA+MODO        | NEW SLOT            | País no trabajado en esta combinación de banda y modo              | desactivada |
| GRID NUEVO        | NEW GRID            | Grid no trabajado en esta banda, en cualquier modo (VUCC, FFMA). Solo los spots que dicen el locator: los decodes de tu WSJT-X y FT8/FT4 de la RBN (ver Tus grids en el mapa) | desactivada |
| PREFIJO NUEVO     | NEW PREFIX          | Un prefijo que nunca trabajaste, en ninguna banda ni modo, como los cuenta el diploma CQ WPX: las letras y números hasta el último número antes del sufijo (LU1ABC: LU1, HG19ABC: HG19), y en un portable el otro prefijo (N8BJQ/KH9: KH9, PA/N8BJQ: PA0, N8BJQ/7: N7; /P, /M, /QRP no cuentan). Lo dice Qué te falta ("prefijo N1 nunca trabajado") y la pestaña Estación ("Prefijo N1: PREFIJO NUEVO", o trabajado). Muchas menos que INDICATIVO NUEVO: cuando trabajás una estación de un prefijo, las demás de ese prefijo no avisan | desactivada |
| INDICATIVO NUEVO  | NEW CALL            | Este indicativo exacto no está en tu log (genera muchísimas alertas) | desactivada |
| ACTIVIDAD         | ACTIVITY            | Una activación de POTA, SOTA, WWFF, IOTA o COTA en una referencia que no trabajaste en esa banda (ver Activaciones) | desactivada (`alerts.activities`) |
| MARATHON          | MARATHON            | Un país o una zona CQ que todavía no trabajaste en el CQ DX Marathon (ver CQ DX Marathon) | activada, mientras sigas el Marathon |
| TE ESCUCHAN       | YOU'RE HEARD        | Spotearon tu propio indicativo (cualquiera de los tuyos, en cualquier banda y modo): el cluster, la RBN o, con PSKReporter en vivo, un receptor de PSKReporter (cada uno una vez por banda cada 5 minutos: en FT8 reporta cada CQ): quién te escucha y a qué distancia, en Qué te falta ("te escuchan a 8.912 km, en United States"); la fila va resaltada en rosa y sigue al último spot (×N skimmers). Al hacer clic se ven todos los receptores que te escucharon, del más cercano al más lejano, y en el mapa, cada uno con un arco desde tu QTH del color de la banda en que te escuchó (el de su filtro); el mouse sobre el receptor dice banda, modo, señal en dB, distancia, por dónde llegó el reporte y hace cuánto. En el mapa es una capa y no un filtro: con TE ESCUCHAN activado siguen las estaciones que dejan los demás filtros (los otros tipos elegidos, o todos si no hay ninguno) | activada (`alerts.self_spots`) |
| 50 MHz, 144 MHz   | OPEN                | 6 m o 2 m abierta (su filtro: 50-144 MHz): estaciones cerca tuyo escuchan estaciones lejanas, o estaciones lejanas te escuchan a vos (ver Aperturas en VHF); resaltada en verde | desactivada (`vhf.near`, `vhf.self`) |
| SU HORA           | ITS HOUR            | Un país que todavía te falta que se suele escuchar cerca tuyo a esta hora UTC, en esa banda y modo (ver Ventanas): lo escuchado, no una predicción. Una fila al empezar cada hora, con `windows.alert_max` países como máximo, y los siguientes nombrados en ella | activada (`windows.alert`) |

"Por defecto" se refiere a **Avisarme de** en la página de configuración
(`alert_on` en el archivo).

La lista y el mapa guardan las últimas 500 alertas. Cuando la lista se llena, se van primero las
menos importantes: las INDICATIVO NUEVO y DXPED YA TENGO más viejas, o cualquier alerta de más de
una hora. Las demás (ATNO, banda, modo o banda+modo nuevos, DXpediciones, seguimiento, Marathon)
quedan al menos una hora, así INDICATIVO NUEVO, que puede traer cien alertas por minuto, no las
saca. Si todas las de la lista son de las que importan (la RBN puede traer 50 BANDA NUEVA por minuto
en FT8 en las bandas que trabajás poco), las DXpediciones y las de seguimiento son las últimas en
irse; antes se va la del spot más viejo.

Cuando cambia tu log (trabajaste la estación), las alertas que ya están en la lista lo siguen: el
motivo que ya no vale se va (una BANDA+MODO que después trabajaste deja de serlo, y de aparecer
con ese filtro), y con él el título, el color y "Qué te falta". Una DXpedición sigue siéndolo
mientras no la trabajes en esa banda y modo (DXPED FALTA, CONFIRMAR o YA TENGO según lo que todavía
te suma, aunque su lista ya no la tenga); trabajada ahí, queda como las demás: trabajarla otra vez
no la confirma. Una alerta sin ningún motivo queda como **TRABAJADO** (en gris).

### De dónde salen las DXpediciones

Se unen cuatro fuentes públicas por indicativo (se eligen en Configuración →
**Fuentes de DXpediciones**). En una configuración nueva vienen las cuatro activadas; si la tuya
es de antes, DXQSL se activa ahí:

| Fuente | Qué aporta |
|--------|------------|
| **NG3K ADXO** | El calendario más conocido de operaciones anunciadas, con fechas, ruta de QSL y notas |
| **425 DX News** | El calendario del boletín semanal italiano: muchas operaciones que NG3K todavía no lista. Quedan afuera los indicativos especiales y de aniversario |
| **Club Log** | Las expediciones que están subiendo su log a Club Log ahora (un log actualizado en los últimos 3 días cuenta como en el aire), el link para buscar tus QSOs en el log y pedir la QSL por OQRS, y el puesto en el **Most Wanted** de DXCC |
| **DXQSL** | El calendario DX de dxqsl.com, que se actualiza cada pocas horas: suele tener operaciones cortas o recién anunciadas que las otras todavía no listan, con la ruta de QSL, las bandas, los modos y el link a su nota. También suma las operaciones que dxqsl.com anuncia sin fechas (las de las últimas tres semanas que no están en su calendario): se listan aparte como **Anunciadas sin fecha**, no cuentan como activas ni avisan hasta que algún día tengan fechas. Quedan afuera los indicativos especiales y de aniversario |

Si el mismo indicativo está en más de una fuente, la ruta de QSL y las notas salen primero de
NG3K, después de 425 DX News y por último de DXQSL, y la operación dura hasta la última fecha que dé cualquiera de
ellas: si el boletín la anuncia para octubre y después para noviembre, o la extiende, sigue
avisando hasta el final. Club Log suma su link y, como sus fechas son QSOs reales, puede
estirar las fechas. El mismo indicativo en dos viajes distintos (ahora y el año que viene, o
en otra isla: VY0ZOO en NA-007 y después en NA-174) queda como dos entradas. Cada tarjeta de la
pestaña DXpediciones muestra sus fuentes y el puesto en el Most Wanted; la pestaña Estación
tiene el link a cada fuente y al log de Club Log.

**Orden.** **En el aire** pone primero las DXpediciones spoteadas en los últimos 15 minutos, la del spot más reciente arriba, y el resto por Most Wanted; la que pasa 15 minutos sin spots vuelve a su lugar. **Most Wanted** (el que viene elegido) pone primero los países más buscados, según el puesto de Club Log, y al final los que no tienen puesto; **Fecha** ordena por la fecha de inicio anunciada. El navegador recuerda tu elección. 425 DX News a
veces da solo el fin ("till 31/10"); entonces el inicio se lee del texto del boletín
("from 20 September to…", "on 8-11 October", "between 7 and 21 October"). Si el texto
tampoco lo dice, la tarjeta muestra **hasta 10-31** y va primero, porque ya está activa.

**En el aire.** Una DXpedición spoteada (cluster o RBN) en los últimos 15 minutos se
marca con un borde verde y una línea **EN EL AIRE** con la frecuencia (clic para
sintonizar), banda, modo, hace cuánto y quién la spoteó. La pestaña DXpediciones muestra
cuántas hay en el aire (**● 4**) aunque estés mirando la pestaña Estación, el mapa marca
sus rombos, y aparece un aviso en el panel apenas una sale al aire. Pasa con todas las
DXpediciones activas, las necesites o no y estén o no en tu lista de seguimiento;
**solo las que faltan** nunca oculta una que está en el aire.

**En la pestaña Estación.** Al abrir el indicativo de una DXpedición, el recuadro
**DXpedición** muestra sus fechas, la QSL, las fuentes y lo que dice el anuncio. También
antes de que empiece: si ese indicativo tiene una anunciada más adelante, se ve la próxima,
con **empieza en 17 días** (o **empieza mañana**) al lado de las fechas. Hasta su inicio no
da alertas.

### ¿Estás en su log?

Cuando abrís una DXpedición activa en la pestaña Estación y su log está en Club Log, el recuadro de
la DXpedición busca tu indicativo en el buscador de log de Club Log. Muestra los casilleros de banda
y modo donde estás en su log (✓) y los que ya activaron y te faltan (·).

Después van dos avisos. **En tu log pero no en el de ellos** puede ser un indicativo mal copiado,
un QSO que no anotaron o un día que todavía no subieron, y se muestra la fecha de la última subida.
**En su log pero no en el tuyo** es un QSO que te falta cargar.

Solo consulta cuando abrís esa estación y guarda la respuesta 10 minutos; dice a qué hora consultó.
Si recién los trabajaste, **↻ Actualizar** vuelve a consultar Club Log en el momento, y tu QSO
aparece ahí cuando lo suben.
Muchas DXpediciones no usan Club Log: en ese
caso muestra las direcciones web de su anuncio (NG3K, 425 DX News, DXQSL), donde suele estar su
propio buscador de log u OQRS.

**En vivo.** Con cualquier estación que esté transmitiendo en vivo en Club Log, aunque no sea una
DXpedición, el recuadro aparece igual y lleva una línea **EN VIVO**: la hora de su último QSO
subido y hace cuánto fue. Con eso se lee distinto el aviso de arriba: si están subiendo ahora, un
QSO tuyo que no está en su log es para revisar; si su log no se mueve desde hace horas, puede ser
que todavía no lo hayan subido. Cuando se registra un QSO con una estación en vivo, DX Agent
escucha su stream durante 15 minutos y avisa si aparece un registro nuevo con el mismo indicativo,
banda, modo y frecuencia. También funciona con los QSOs que llegan por UDP desde WSJT-X y otros
loggers. El stream no informa la fecha ni la hora de cada QSO, así que solo se comparan los
registros que aparecen después de iniciar la escucha. Las estaciones en vivo se leen de Club Log
cada 90 segundos (Configuración → DXpediciones, `livestreams`); apagado, no se hace ningún pedido.

### ¿Necesito esta DXpedición?

La columna **Qué te falta** del panel (en la terminal, el texto después de `NEED:`)
dice exactamente qué suma trabajarla, lo más importante primero:

| En el panel (ES)                                       | En la terminal / EN                    | Significado                                |
|--------------------------------------------------------|----------------------------------------|--------------------------------------------|
| `ATNO`, `banda nueva`, `modo nuevo`                    | `ATNO`, `new band`, `new mode`         | Algo que nunca trabajaste                  |
| `17m DIGI nunca trabajado`                             | `17m DIGI never worked`                | Tenés la banda y el modo, pero no juntos   |
| `país no confirmado`, `banda no confirmada`, `modo no confirmado` | `entity not confirmed`, `band not confirmed`, `mode not confirmed` | Trabajado, pero sin LoTW ni QSL en papel (eQSL no cuenta) |
| `ya lo tenés: 20m CW confirmado`                       | `have it: 20m CW confirmed`            | Nada nuevo: trabajarla solo si se quiere   |

El título lo resume: **DXPED FALTA** cuando hay algo nuevo, **DXPED CONFIRMAR** cuando
lo que se gana es una confirmación, **DXPED YA TENGO** cuando no se gana nada.

### Colores y notificaciones

| Prioridad | Color          | Notificación | Alertas                                                       |
|-----------|----------------|--------------|---------------------------------------------------------------|
| 1         | blanco en rojo | sí           | ATNO                                                          |
| 2         | amarillo       | no           | BANDA NUEVA; DXPED FALTA/CONFIRMAR por banda o modo nuevos, o país no confirmado |
| 3         | celeste        | no           | MODO NUEVO, SIGUIENDO, GRID NUEVO, PREFIJO NUEVO; DXPED por banda+modo nuevos o banda/modo no confirmados |
| 4         | verde          | no           | BANDA+MODO; DXPED por banda+modo no confirmados               |
| 5         | gris           | no           | INDICATIVO NUEVO, ACTIVIDAD, DXPED YA TENGO                   |

La columna de notificación es la configuración por defecto
(`notify_max_priority = 1`): por defecto solo ATNO muestra notificación, en Windows y en el panel. Para que también
la muestren las de prioridad 2 o 3, se cambia en **Notificaciones de Windows** en la página de
configuración. Cada alerta también se guarda en
`data/dxagent.db` (los últimos `keep_days` días).

### Cerca tuyo: ¿la estación está llegando a tu zona?

Una señal fuerte en otro continente no sirve de mucho si no llega hasta vos. DX Agent
registra **todos** los spots de la RBN y del cluster (no solo los que generan
alerta) junto con la ubicación de quien los recibió, y en cada alerta muestra la
estación más cercana a vos que la escuchó en esa banda en los últimos 15 minutos:

| Se muestra | Significado |
|------------|-------------|
| **● 732 km · 7 dB** (verde) | Se escucha cerca tuyo: una estación dentro de tu radio "cerca" (1.500 km por defecto) la escuchó, con esa SNR |
| **8.176 km** (gris) | Solo se escucha más lejos; ese es el receptor más cercano |
| **—** | Sin reportes de la RBN ni del cluster en los últimos 15 minutos |
| **~** antes de la distancia | Aproximado: un spotter del cluster ubicado en el centro de su país |

- **Dónde están los receptores:** los skimmers de la RBN salen de la lista de skimmers
  de la propia RBN, con grid locator exacto, descargada una vez por día. Los spotters
  del cluster se ubican en el centro de su país, según `cty.csv`.
- **Tu ubicación:** el grid locator de la configuración. Si está vacío, se toma de
  `MY_GRIDSQUARE` en tu log.
- **Actualización:** la columna se refresca cada 20 segundos, porque los receptores
  cercanos suelen reportar una estación un poco después del primer spot.
- **Filtro o ajuste.** El botón **Solo cerca tuyo** solo *oculta* las alertas que no se escuchan
  cerca tuyo: siguen avisando, y vuelven a verse al desmarcarlo. Las filas grises SPOT
  (actividades, seguimiento, **Solo** *indicativo*) también quedan si se escuchan cerca tuyo.
- **Avisar solo si se escucha cerca tuyo**, en la configuración, decide qué *avisa*: una estación
  que solo se escucha lejos no avisa nunca, no entra a la lista ni hay notificación, hasta que
  alguien cerca tuyo la escucha.
- Donde hay pocos receptores cerca, como en el sur de Sudamérica, eso descarta casi todos los spots
  y la lista queda casi vacía. Entonces el panel dice, junto a cuántas se listan, cuántas no
  avisaron en la última hora: «1.240 no avisaron: solo se escuchan lejos», y un clic abre la
  configuración. Casi siempre conviene el filtro.
- **Pestaña Estación.** **Quién lo escucha** lista los receptores más cercanos a vos primero, con
  banda, SNR y antigüedad.
- Su resumen es de la banda del camino de la estación: la fila en la que hiciste clic o, si no, la
  banda en la que la spotearon por última vez. Escucharla en 20 m, también con tu propio WSJT-X, no
  dice nada de 17 m: «En 17m nadie la reportó en los últimos 15 minutos. Sí se escucha cerca tuyo en
  20m». La tabla sigue con los reportes de todas las bandas, cada uno con la suya.
- **Consultar PSKReporter (FT8/FT4)** le pregunta a PSKReporter, que tiene muchos más receptores de
  FT8 en Sudamérica que skimmers la RBN. Sus recepciones se suman a «cerca tuyo», así que el
  resumen y la columna de la tabla también se actualizan. La respuesta se guarda 5 minutos por
  indicativo.
- PSKReporter pide **como máximo una consulta cada 5 minutos** para todas las estaciones juntas, y
  bloquea las conexiones que consultan más seguido (HTTP 429). DX Agent respeta ese límite, muestra
  cuándo se puede volver a consultar y, después de un bloqueo, espera al menos 15 minutos antes de
  reintentar.
- **PSKReporter en vivo:** en Configuración → Fuentes de spots, **PSKReporter** puede
  ser **En vivo (MQTT)** en lugar de **Cuando lo pedís**. DX Agent se conecta entonces
  a mqtt.pskreporter.info, que reenvía cada reporte que llega a PSKReporter en el
  momento, sin cuenta y sin límite de consultas, y sigue:
  - tus propios indicativos, con **TE ESCUCHAN** activado: cada receptor que te
    reporta es un spot de tu indicativo (TE ESCUCHAN), con su distancia según su locator;
  - la estación abierta en la pestaña Estación, desde que la abrís y hasta 15
    minutos después de la última vez que la miraste;
  - las alertas digitales (FT8, FT4…) de la lista que se spotearon en los últimos 15
    minutos;
  - con **Avisar solo si se escucha cerca tuyo** marcado, las estaciones digitales
    que no avisaron por eso: apenas un receptor cercano la reporta en esa banda,
    avisa en el momento, con el spot que se había retenido.

  Sigue como máximo 100 estaciones, por indicativo: nunca un país entero (solo los
  receptores de EE. UU. mandan unos 300 reportes por segundo). Sus receptores cuentan
  para "cerca tuyo" solos, sin botón. **Quién lo escucha** los muestra como PSK, y la
  pestaña Estación dice desde cuándo se sigue la estación y cuántos receptores la
  reportaron. Solo llegan los reportes nuevos: apenas abrís una estación la lista está
  vacía, y los receptores aparecen a medida que sus programas los envían, normalmente
  en unos minutos. Una píldora **PSKReporter** junto a las fuentes muestra la conexión
  y los reportes recibidos. El modo en vivo necesita tu grid locator.

Cuántos receptores hay cerca tuyo depende de dónde estés: los skimmers de la RBN
abundan en América del Norte y Europa y escasean en otras zonas, mientras que
PSKReporter suele tener muchos más receptores de FT8.

### El camino: ¿tu señal llega allá?

"Cerca tuyo" dice si la estación se escucha en tu zona; el **camino** dice si tu propia señal llega
a la zona de ella, con lo medido en los últimos 15 minutos en esa banda:

- **ida, tu señal llega:** un receptor a menos de 500 km de la estación (su locator, si no el
  centro de su país) reportó alguno de tus indicativos: un skimmer de la RBN, un spotter del cluster
  o un receptor de PSKReporter (con PSKReporter en vivo, tus indicativos se siguen). Son 500 km
  fijos, o tu distancia de "cerca tuyo" si es menor: esa distancia es un radio alrededor tuyo, y
  1.800 km alrededor de Islandia ya son Inglaterra y Dinamarca, otro camino;
- **vuelta, llega hasta acá:** tu WSJT-X decodificó a la estación, o a una estación con locator a
  menos de esos 500 km de ella; si no, un receptor cerca tuyo la escuchó ("cerca tuyo"). Un
  decode del período en que el dial de WSJT-X cambió de banda no se toma: ese audio es de la banda
  anterior.

La columna **Cerca tuyo** lo muestra antes de la distancia: **⇄** (verde) en los dos sentidos, **→**
(verde) tu señal llega, **←** (ámbar) llega hasta acá pero tu señal todavía no se reportó allá, un
**·** tenue nada medido todavía; al pasar el mouse dice quién y cuándo. La pestaña Estación lo dice en palabras en la banda de la fila
en que hiciste clic (si no, la del último spot de la estación): "Camino 20 m: Tu señal llega ·
HA8RX te escuchó a 120 km de ella, hace 4 min (-15 dB, PSKReporter)", o que todavía no hay señales.
Es una medición, no una predicción: cuanto más transmitís (unos cuantos CQ en FT8), más zonas
conoce; sin nada medido no dice nada, lo que no quiere decir que la banda esté cerrada.

### La predicción: VOACAP

El camino dice lo medido; **VOACAP** dice qué esperar: la ionosfera mediana del mes para el número
de manchas solares, a esa hora, entre vos y la estación. DX Agent trae VOACAP adentro (una versión
en Python de DVOACAP de VE3NEA, licencia MIT, que da los mismos resultados que VOACAP; no hay nada
que instalar). Necesita tu grid square.

Lo calcula en los dos sentidos, tu señal allá y la de ellos acá, con tu potencia y tu ruido en las
dos puntas, pero tu antena solo en la tuya: la de la otra estación se toma como isotrópica, porque no
todos los que llamás tienen una antena grande. Tu estación se describe en **Configuración →
Propagación**: tu potencia, la forma de la antena (horizontal, la de fábrica, o vertical), su altura
sobre el suelo (la del alambre o la Yagi; en una vertical, la de su base, 0 si está apoyada en el
suelo) y la ganancia en espacio libre, la que da el catálogo: un dipolo o una vertical de cuarto de
onda unos 2, una Yagi de 3 elementos unos 8 y una de 5 elementos 10. El suelo se suma arriba, ángulo
por ángulo: en el mejor ángulo de un alambre horizontal agrega 5 o 6 dB, y cerca del horizonte se
lleva casi todo. Por último, el ruido artificial donde estás: residencial, rural o silencioso. Cada banda puede tener su antena, con su forma, su ganancia y su altura, porque no es raro
tener una vertical en 80 y 40 y un alambre o una Yagi más arriba. La predicción elige el ángulo de
salida de cada modo y cobra la señal según lo que la antena da ahí, así que la altura pesa: en cada
banda es una fracción de onda distinta, y un dipolo de 10 m en 80 m es un octavo de onda, que radia
para arriba y no llega. Con la forma isótropa, en cambio, la ganancia es la misma en todos los
ángulos. Un QSO necesita los dos sentidos, así que cuenta el peor. La chance es la confiabilidad
de VOACAP: cuántas veces en el mes la SNR llega a lo que el modo necesita, en 1 Hz: CW 24 dB y SSB
45 (como la guía de voacap.com), FT8 13 y FT4 17 (sus límites de decodificación, -21 y -17,5 dB en
2.500 Hz), RTTY 34; los otros modos digitales como FT8.

**Paso corto y paso largo.** Lo calcula por los dos caminos: el corto, el más directo, y el largo,
dando la vuelta al mundo por el otro lado, los 40.000 km menos el corto, con la antena girada 180°.
En cada banda y hora queda el que tiene mejor SNR en su peor sentido; si empatan, el corto. Al lado
del porcentaje, la lista dice **SP** (paso corto) o **LP** (paso largo, resaltado).

Cuando conviene el largo, con una chance de 10 % o más, la pestaña Estación raya esa hora, y el
tooltip dice la distancia y el rumbo para apuntar la antena: desde Sudamérica, Japón en 15 m al
atardecer, por ejemplo. En el **Rumbo** de la pestaña Estación, cada camino muestra debajo de su
rumbo su propia chance ahora, en la banda y el modo de la fila. El mejor va resaltado desde 10 % y el
otro más tenue, así que un paso largo al 5 % se lee como el menos malo de dos caminos cerrados y no
como un consejo. Si en las próximas 24 horas un camino mejora claramente (llega a 10 % y sube 10
puntos o más), al lado dice a qué hora: «34 % a las 21Z».

Por paso largo los caminos pasan casi siempre de 10.000 km, donde VOACAP usa un modelo
simplificado: esa predicción es más aproximada que la del corto. Lo medido, el camino, no distingue
los dos: un reporte no dice por dónde llegó la señal.

Ese modelo tampoco ve los pasos largos por la **línea gris**: cuando una punta está en su amanecer o
su atardecer y, desde ahí, al menos la mitad del camino va de noche, la señal llega mucho mejor de lo
que dice VOACAP. A esas horas, en las bandas que quedan debajo de la MUF del paso largo, el **Rumbo**
de la pestaña Estación no pone el paso largo más tenue y abajo avisa que lo pruebes también, y el
tooltip de la lista da el rumbo para apuntar la antena. Un ejemplo desde el centro de Argentina: Nueva Caledonia en
17 m a las 18Z, en noviembre. VOACAP daba el corto, y la estación entró por el largo.
Dónde se ve:

- La columna **VOACAP** de la lista: la chance en la banda y el modo de la fila a esta hora, verde
  desde 50%, ámbar desde 10%, gris por debajo; al pasar el mouse, la SNR en cada sentido, la MUF y
  la configuración, y el rumbo del camino (**SP** o **LP**, al lado del porcentaje). Un clic en el
  encabezado pone primero las mejores chances. Las estaciones de la lista se calculan en segundo
  plano una vez por hora (cada lugar redondeado a medio grado), así que una nueva muestra su cifra a
  los pocos segundos. VOACAP llega hasta 30 MHz: nada en 6 m y arriba. La SNR de VOACAP es en 1 Hz;
  en FT8 y FT4 el tooltip también la da como la reporta WSJT-X, en 2.500 Hz, 34 dB menos (27 dB en
  1 Hz son unos -7 dB en WSJT-X).

  **Sin número (un guion).** En 160, 80 y 60 m a 7.000 km o más, y en 40 m a 12.000 km o más,
  VOACAP no da chance: la lista, la pestaña Estación (la línea de ahora, las horas, los rumbos y
  los anillos de la grilla), Ventanas y el teléfono muestran un guion, o dejan la banda afuera, y
  el tooltip dice por qué. Del 20 al 30 de noviembre, en esas bandas y distancias, VOACAP daba por
  cerrado lo que se escuchaba el 98 al 100 % de las veces (en 40 m a 12.000 km o más, el 97 %), con
  señales de 30 a 80 dB por encima de su predicción, y la diferencia crece con la distancia. No es
  un error del motor: da lo mismo que el VOACAP original (`tools/voacapl_reference.py`), y en esas
  bandas y a esas distancias lo que predice no sirve. A menos distancia sí acierta (en 80 m a menos
  de 3.000 km, 218 de 235 horas oídas), y en 40 m entre 7.000 y 12.000 km sigue dando su cifra. El
  número queda guardado para la tabla de más abajo (VOACAP contra el aire); solo no se muestra. La
  distancia que cuenta es la del camino que VOACAP eligió para esa banda (#258).

  Al lado del porcentaje puede aparecer **● aire**, en verde: en la última media hora, receptores
  cerca tuyo escucharon esa zona en esa banda, o una estación a menos de 1.000 km de ella (un tercio
  del camino si es corto). La banda está abierta hacia allá, diga lo que diga VOACAP; el tooltip dice
  cuántos receptores. Cuentan el RBN, el cluster y PSKReporter. Que no aparezca no quiere decir que
  esté cerrada: puede que nadie de esa zona haya transmitido. Al ordenar por la columna, las filas
  con aire van primero.
- **Propagación (VOACAP)** en la pestaña Estación: las próximas 24 horas por banda (tus bandas de
  alerta), cada cuadrado más verde cuanto mejor la chance, para CW, SSB, FT8, FT4 o RTTY (al
  principio el modo de la fila); al pasar el mouse por un cuadrado, sus cifras. Arriba, la banda de
  la fila ahora. Rayadas, las horas mejores por paso largo; abajo, la distancia y el rumbo de cada
  camino. En el aspecto Transceptor va en una pestaña propia, **Propagación**, que aparece con
  VOACAP prendido. Lleva lo mismo, junto con el número de manchas que se usa y VOACAP contra el aire,
  y la pestaña Estación queda más corta. Si no elegiste ninguna estación, la pestaña te pide que
  elijas una.
- **El anillo de la grilla** de la pestaña Estación: el de cada slot spoteado en los últimos 15
  minutos toma el color de la chance en esa banda y modo (verde alta, amarilla media, gris baja);
  al pasar el mouse, el porcentaje y las próximas 24 horas de ese slot. Sin número, punteado.

#### De dónde sale el número de manchas solares

VOACAP no inventa la ionósfera: la toma de unos mapas del mes hechos para un número de manchas
solares, y ese número es lo que la mueve. Con más manchas el foF2 y la MUF suben y las bandas altas
dan mejor chance; con menos, al revés, y las bajas aguantan mejor. Por eso DX Agent no usa el del
mes sino el de hoy:

- **El efectivo de KC2G** ([prop.kc2g.com](https://prop.kc2g.com/), de Andrew Rodland, KC2G, con los
  datos de ionosondas de GIRO): el número que mejor se ajusta a lo que miden las ionosondas de todo
  el mundo, calculado cada 15 minutos y pedido una vez por hora. Con él, la predicción sigue a la
  ionósfera de hoy y no solo a la del mes: después de una tormenta geomagnética, cuando las bandas
  caen, cae también. Su nombre aparece al lado de cada predicción.
- **El de NOAA SWPC, como respaldo**: si KC2G lleva 6 horas sin dar uno, o si
  **Configuración → Propagación → Número de manchas solares** está desmarcado, se usa el del último
  mes que NOAA tiene observado (se baja una vez por día). Va un mes atrasado, pero sigue el nivel
  real. Antes se usaba la predicción suavizada del ciclo, que en noviembre de 2026 decía 83 cuando
  octubre había dado 46 y el de KC2G andaba en 48.

#### Las ionosondas: la ionósfera de hoy

Con **Configuración → Propagación → Ionosondas** prendido (es lo de fábrica), cada 15 minutos DX
Agent lee el `stations.json` de KC2G (dónde está cada ionosonda, cuándo midió y su foF2, MUF(D) y
hmF2) y lo usa **adentro** de la predicción, para **todas** las que hace: la columna VOACAP de la
lista, las 24 horas de la pestaña Estación, la pestaña Ventanas (las horas del país y la alerta de
la hora) y el F2 de 6 m. Dos cosas salen de ahí:

- **Un número de manchas solares por zona**: el que hace que los mapas de VOACAP den el foF2 y la
  MUF(D) que miden las estaciones alrededor de ese camino.
- **Una corrección del foF2** en los puntos por donde pasa el camino: el primero, cerca tuyo (el
  primer salto), y el último, cerca del DX. Cuenta más de este a oeste que de norte a sur, nunca
  cruza la anomalía ecuatorial (una estación de un lado no corrige el otro) y pesa menos la medición
  más vieja y la que el autocalibrador de la estación da por dudosa.

Una medición pesa por su hora: a la hora y media ya vale la mitad, y pasadas seis horas no se usa.
La corrección, además, **se apaga hacia adelante**: vale para el momento medido y va volviendo al
número efectivo en las horas que se predicen (a las tres horas queda la mitad). De noche las
mediciones no mueven el número (el foF2 nocturno vaga por spread F mucho más de lo que sigue al
número de manchas), y tampoco un ajuste que termina contra sus límites o muy lejos del efectivo, que
es lo que parecen un autocalibrador loco o una tormenta que los mapas no conocen.

**Sin ionosondas cerca de un camino** la predicción es la de siempre: los mapas con el número
efectivo de KC2G y, si tampoco hay, el de NOAA. Una zona sin ionosonda propia toma ese número.
Apagadas del todo (**Configuración → Propagación → Ionosondas**, o `iono_source = "off"`), nada de
esto se usa. Una estación se puede pedir por nombre (`[propagation] stations = ["TUJ2O"]`) y el
radio se puede cambiar (`iono_radius_km`, 2.000 km de fábrica).

**De dónde sale cada predicción** se dice al lado, con el crédito de cada estación y de cada
proveedor:

- *Ionosondas usadas: Tucumán y Bahía Blanca (datos de KC2G e INGV/eSWua)*: el número y la
  corrección salieron de lo que midieron esas estaciones (las dos que más pesan). Al pasar el mouse,
  cada una con su país y quién la publica.
- *VOACAP, manchas solares 92 (KC2G eSSN, prop.kc2g.com)*: no hubo estación que dijera algo mejor;
  son los mapas con ese número.
- *foF2 un 30 % bajo la mediana del mes cerca de Tucumán*: las estaciones ven la ionósfera lejos de
  lo que dicen los mapas; sirve para saber por qué se movió la predicción.
- *Sin ionosondas*: no hay nada medido en las últimas seis horas.

En 6 m hay una segunda prueba del Es: una ionosonda a menos de 500 km tuyo que mide un foEs de 8
MHz o más quiere decir que la nube que abre 6 m está encima, y se dice junto al aviso del short
skip de 10 m: el mismo fenómeno, medido de dos maneras.

#### VOACAP contra el aire: cuánto acierta

Al lado de la predicción de la estación elegida, la pestaña Estación dice lo que pasó en la última
hora: «VOACAP decía 20 m al 15 % hacia JA; la escucharon 6 receptores cerca tuyo». Cuenta los
receptores distintos **dentro de tu distancia de «cerca tuyo»** que reportaron una estación en esa
zona (RBN, cluster y PSKReporter) en la hora. Un reporte de un receptor lejano (un skimmer japonés
que escucha una estación japonesa) solo dice que la banda se usa allá, no que llegue hasta acá: no
cuenta como escuchado en tu camino.

Escuchado cerca tuyo, el camino estaba abierto: acierto si VOACAP decía abierta, y se quedó corto si
decía cerrada. Escuchado solo más lejos, pero con otra estación a menos de 1.000 km de esa zona
escuchada cerca tuyo en la misma banda y la misma hora, también estaba abierta hacia allá: esa zona
solo tenía estaciones débiles que no llegaron (un FT8 de 10 W que oye un skimmer vecino), y VOACAP
predice para una región, no para una estación. Escuchado solo más lejos, sin nada cerca de ahí que
llegara, y con 3 o más receptores cerca tuyo **que reportan todo lo que decodifican** en esa misma
banda en la hora, la banda estaba cerrada desde acá: acierto si VOACAP decía cerrada, y optimista si
decía abierta.

Esos receptores son los skimmers del RBN y los de PSKReporter cerca tuyo, que DX Agent recibe
completos por su cuadrícula (`near_receivers` en `[propagation]`, prendido de fábrica). El radio
arranca en 300 km y crece hasta tu distancia de «cerca tuyo» mientras lleguen pocos reportes; donde
hay muchos receptores, como en Europa, se achica. Los demás no sirven para cerrar una banda: un
spotter del cluster spotea lo que elige, y de los otros receptores de PSKReporter DX Agent solo ve las
estaciones que sigue. Que no hayan reportado esa zona no prueba nada. Tampoco cuentan los receptores
de otra banda: los que están todos en 40 m no dicen nada de 15 m.

Si nadie la escuchó en esa banda en la hora, no se compara nada: o VOACAP acertó o la estación no
estaba en el aire, y el aire solo no lo puede decir. En ese caso, y cuando hay menos de 3 de esos
receptores cerca tuyo en la banda, la pestaña no muestra la línea.

Debajo del cuadro de 24 horas, **VOACAP contra el aire** resume los últimos 30 días en una línea
(cuánto acertó, se quedó corto o fue optimista). La tabla por banda y por hora viene plegada: un
clic en el título la abre, y queda como la dejaste. Por banda:

- **acierta**: la daba abierta y se escuchó cerca tuyo, o la daba cerrada y no llegó.
- **corto**: la daba cerrada y se escuchó cerca tuyo. Con esta columna alta conviene probar la banda
  aunque VOACAP la dé cerrada.
- **optimista**: la daba abierta y solo se escuchó lejos, sin nada a menos de 1.000 km de ahí que
  llegara, con al menos 3 receptores cerca tuyo que reportan todo en esa banda. Con esta columna
  alta, no te fíes cuando la da abierta.
- **horas**: los casos que hay detrás. Con pocos, el porcentaje vale poco.

Debajo, **Por hora UTC**: las 24 horas del día UTC, más verde cuanto más acertó a esa hora (al pasar
el mouse por un cuadrado, sus cifras). Es la suma de **todas las zonas** de la lista, no la de la
estación elegida: lo de esa estación en la última hora es la frase de al lado de la predicción. Se
compara la predicción que muestra la app, con las ionosondas adentro. Lo mismo, con más detalle,
está en el tooltip de cada columna y en el «?» del título.

Sigue siendo una predicción: un día dado la banda puede estar mejor o peor, y el camino, cuando hay
algo medido, dice lo que pasa ahora. Dónde está la estación: el locator que dijo último, si no el
centro de su país (lo dice el tooltip).

#### Para quien quiera saber más

Nada de esto hace falta para usar la aplicación; es para quien quiera mirar debajo del capó.

- Las comparaciones se guardan en `data/propcheck.db` (una fila por hora, zona del DX y banda, 30
  días), con el número de manchas con que se predijo y su origen, si esa zona usó las ionosondas, y
  cuántos receptores cerca tuyo reportaban en esa banda, cuántos de ellos reportan todo y en total.
  Las filas sin veredicto (nadie la escuchó en esa banda, o menos de 3 de esos receptores en ella)
  quedan guardadas pero no cuentan. Las filas guardadas antes de contar solo los receptores que
  reportan todo valen cuando dicen «abierta», nunca como «cerrada».
- Cada predicción se calcula también **sin** las ionosondas y se guarda al lado (`rel_base`), así
  las dos se comparan contra el mismo aire y se puede decir si las ionosondas mejoran algo.
- Las mediciones, tal como llegan, quedan en `data/ionohistory.db` (30 días) para la calibración:
  `python -m dxagent.calibrate`, desde la carpeta donde está instalado DX Agent, lee ese historial y
  `propcheck.db` y dice qué se equivocaría cada juego de constantes (dejando una estación afuera por
  vez), cuánto dura una corrección, si la regla de la anomalía se gana su lugar y cuántas veces
  VOACAP da una banda por abierta sin serlo en cada umbral. No cambia nada: las constantes las
  decidís vos. Ni el historial ni las mediciones se muestran o se exportan: son de GIRO, de NOAA, de
  INGV y de BoM.
- Las constantes de todo esto, las que usa el código: cerca tuyo 1.500 km, 3 receptores para dar una
  banda por cerrada, 10 % de chance para darla por abierta, una hora de ventana; ionosondas a menos
  de 2.000 km del punto de control, media vida de 1,5 h, nada de más de 6 h, confianza mínima 25,
  anomalía en 25° de dip; el ajuste del número entre −20 y 200 y a no más de 50 del efectivo; la
  corrección se apaga con vida de 3 h; el aviso de foF2 a partir del 20 %; y en 6 m, una ionosonda a
  menos de 500 km con foEs de 8 MHz.

### Aperturas en VHF: 6 m y 2 m

**En pocas palabras.** En 6 y 2 m DX Agent no predice con un modelo, como VOACAP en HF:
**mira lo que pasa ahora** con los reportes en vivo de PSKReporter. Hay dos maneras de verlo:

1. **Tus vecinos escuchan lejos.** Si 3 estaciones distintas a menos de 200 km tuyo escuchan a
   estaciones de un mismo lugar (al menos 2 distintas), la banda está abierta hacia ahí.
2. **Te escuchan a vos.** Si 3 estaciones distintas de un mismo lugar reportan tu señal, tu señal
   llega hasta ahí.

Para no dar falsas alarmas, solo cuentan las distancias largas (800 km en 6 m, 300 km en 2 m) y
no cuenta el rebote lunar. Una apertura se cierra cuando pasan unos minutos sin reportes (10 en
6 m, 5 en 2 m). A cada apertura le pone una etiqueta de lo que probablemente es (Es, TEP, F2,
aurora, tropo), según la banda, la distancia, la hora y el Kp.

En 2 m, además, puede **anticipar el tropo** con el pronóstico del tiempo. Una vez por hora
calcula, en tu QTH y en 24 puntos a su alrededor, cómo cambia la refracción del aire con la
altura. Donde cae muy rápido hay un ducto, y la señal de 2 m queda atrapada en él y viaja
cientos de km. En 6 m, una señal fuerte de 10 m que salta corto indica una nube de Es densa y
avisa que 6 m puede abrir.

El detalle de cada cálculo está abajo.

La Es, la TEP y el tropo abren y cierran en minutos, y VOACAP llega hasta 30 MHz. **Ajustes →
Aperturas en VHF** vigila los reportes en vivo de PSKReporter (MQTT, mqtt.pskreporter.info, en una
conexión propia; necesita tu grid square) y pone una alerta **50 MHz** o **144 MHz** en la lista cuando la banda
abre. Dos formas, cada una se activa por separado:

- **Estaciones cerca tuyo que escuchan lejos**: cuando varias estaciones dentro de la distancia
  **Cerca tuyo** (200 km) escuchan estaciones de un mismo lugar (3 estaciones distintas cerca
  tuyo, que escuchan al menos 2 distintas de ahí: una sola estación fuerte o una baliza que
  escuchan todos no es una apertura), la banda está abierta hacia ahí. La fila es la estación de
  ahí que escuchan más estaciones cerca tuyo, así Sintonizar y la pestaña Estación funcionan como
  en cualquier alerta. Sirve donde hay estaciones activas a tu alrededor.
- **Estaciones que te escuchan**: cuando varias estaciones lejanas de un mismo lugar te reportan
  (3), tu señal llega ahí. Solo mientras transmitís (FT8, FT4, CW...); sirve donde no hay nadie
  más activo cerca.

Un lugar es un país (DXCC), un continente o un campo de grilla (GF, FN...). Solo cuentan
estaciones a esta distancia o más entre sí (6 m 800 km, 2 m 300 km: un vecino por onda de tierra
no es una apertura, y en 2 m el tropo cuenta), y un reporte cuenta durante el tiempo de vida de su
banda (6 m 10 minutos, 2 m 5). Los modos de rebote lunar (JT65, Q65, JT4, QRA64) no cuentan salvo
que lo cambies: por la Luna la banda está "abierta" hacia donde esté arriba.

Qué te falta lo dice ("Es · abierta a Japan: 3 cerca tuyo escuchan 2") y,
debajo, quién escucha a quién. Una apertura avisa una vez (con el sonido activado suena, y sale un
aviso de Windows salvo que lo desactives), y su fila la sigue: más estaciones, y "cerrada" cuando
pasa un tiempo de vida entero sin reportes. Si vuelve dentro del **Margen antes de cerrar** (10
minutos), es la misma apertura: su fila se vuelve a abrir, sin un aviso nuevo. Después de eso, la
próxima apertura hacia ahí vuelve a avisar. La fila se va apagando desde su último reporte: más
tenue a los 5 minutos y casi transparente a los 15, así se ve el rastro, y sale de la lista 45
minutos después (una de tropo, más estable, a los 60), diga lo que diga **Quitar de la lista
después de**, salvo que la hayas fijado. La píldora **VHF** del
encabezado es su conexión, y el filtro 50-144 MHz muestra sus alertas.

**Lo que probablemente es**, al principio de la fila: Es, Es multisalto, F2, TEP, aurora, tropo o
meteor scatter. Es una etiqueta, por la banda, la distancia, por dónde van los caminos y el Kp
planetario; lo que abre la banda siguen siendo las estaciones que la escuchan:

| Etiqueta | Cuándo |
| --- | --- |
| Aurora | Kp 5 o más (una tormenta geomagnética), las dos puntas en el mismo hemisferio, las dos a menos de 9° (1.000 km) del óvalo auroral hacia el ecuador, o más allá. El óvalo baja a 56,5° geomagnéticos con Kp 5 y a 48,5° con Kp 9 |
| TEP | Cruza el ecuador geomagnético, con las dos puntas a una distancia parecida de él (dentro de 15°, cada una a 5° o más), de 3.000 a 9.000 km en 6 m y de 3.000 a 6.000 en 2 m, cruzándolo a 30° o menos del norte-sur (TEP: desvío del norte-sur, en Ajustes; medido en el punto medio, contra el meridiano geomagnético: JA–VK cruza a 17°, LU–YV a 8°), y Kp 4 o menos (una tormenta apaga el TEP) |
| TEP vespertino | Un camino de TEP entre las 19:00 y la 01:00 de hora solar local en su punto medio (6 m y 2 m) |
| TEP de la tarde | Un camino de TEP entre las 14:00 y las 19:00 de hora solar local en su punto medio (solo 6 m: no llega a 144 MHz) |
| Es | 6 m, de 700 a 2.300 km (un salto) |
| Es multisalto | 6 m, más de 2.300 km |
| F2 | 6 m a más de 2.300 km, con el SSN en 100 o más (el de VOACAP: el de KC2G o el de NOAA) y el Sol arriba en el punto medio del camino |
| Tropo | 6 m a menos de 700 km; 2 m a menos de 1.300 km o a más de 2.400 |
| Es o tropo | 2 m, de 1.300 a 2.400 km: cualquiera de los dos |
| Meteor scatter | MSK144 o FSK441 (con Meteor scatter activado) |

El ecuador geomagnético es el de un dipolo centrado: sobre Sudamérica el ecuador de inclinación
está hasta unos 5° corrido, menos que el ancho del propio TEP.

El Kp es el de NOAA SWPC, el planetario estimado minuto a minuto, que se baja cada 15 minutos
junto con el índice A (de las últimas 24 horas), el flujo solar (SFI), el número de manchas
solares (SN) y las escalas de tormenta de NOAA (G geomagnética, R apagón de radio, S radiación
solar). La **pastilla de propagación** del encabezado muestra SFI, SN, A y K, y después las tres
escalas de tormenta de NOAA (**G**, **R** y **S**), que son las que se encienden cuando pasa algo: en
0 quedan en gris, con 1 o 2 pasan a ámbar y de 3 para arriba a rojo, y la pastilla se pone en rojo
(con el punto) cuando la G está en 1 o más; un R o un S se conforman con su número. Al pasar el mouse por encima se abre una **tarjeta** con los gráficos de los últimos días: el SFI
de cuatro días, el SN de diez, el A y el Kp de las últimas 24 horas, cada uno en su color y con el
nombre del mismo color.

Debajo del gráfico va el pronóstico de hoy con la chance de apagón de radio, y dos tablas. La de
las **escalas** dice qué es cada una y el nivel de cada una ahora: G, las tormentas geomagnéticas,
que encienden las auroras; R, los apagones de radio que provoca una fulguración solar de rayos X;
S, las tormentas de radiación, con el porcentaje de hoy de que llegue a S1 o más. La de los
**umbrales** trae el valor ideal y el crítico de SFI, K y A: SFI de 100 o más, ionización buena, y
abajo de 70, bandas altas pobres; K hasta 2, tranquilo, y 5 o más, tormenta; A abajo de 10,
estable, y arriba de 20, inestable.

Arriba de todo, la línea con la antigüedad de cada valor y qué significan el A y el K en palabras
se pone **verde** cuando todos los índices están en el rango bueno y ninguna escala está
encendida. La línea del Kp se dibuja en rojo cuando en esas 24 horas hubo tormenta.

Al final de la tarjeta, **Desde tu zona, últimos 30 min**: por banda, qué continentes escucharon
los receptores cerca tuyo en la última media hora, más verde cuantos más receptores. Solo aparecen
las bandas con algo escuchado, y cada cuadrado dice en su tooltip cuántos receptores fueron. Es lo
que pasa ahora en el aire, no una predicción: sirve para decidir a qué banda pasarte.

Un **clic** en la pastilla deja la tarjeta clavada, con el borde en azul, para leerla o copiar los
números sin que se vaya con el mouse. Se cierra con otro clic en la pastilla, un clic afuera o
Escape. La ayuda de la pastilla **VHF** también los muestra. Sin ellos, porque todavía no se
bajaron, ningún camino es aurora y el TEP no mira el Kp.

**En el mapa**, en las dos proyecciones, con el filtro **50-144 MHz** o la pastilla **VHF** de
arriba activados, cada apertura de la lista dibuja sus caminos, los últimos 20, en el color de lo
que probablemente es y con dónde rebotan. Sin ninguno de los dos activados taparían el mapa del DX,
así que solo se ven en VHF, como el pronóstico de tropo en 2 m.

- Por **Es**, un círculo en el medio de cada salto. Un salto es de hasta 2.300 km, así que un
  camino de 5.000 km rebota tres veces. El círculo es más grande cuantos más caminos pasan por ahí.
- Por **TEP o F2**, un punto en el medio del camino.

Esos rebotes se agrupan en nubes, no se promedian: con una nube al norte y otra al sur, el promedio
caería entre las dos, donde no hay nada. Apuntá la antena a la nube, no al país. El tropo, en
cambio, dibuja un pasillo ancho a lo largo de sus caminos.

El punto de cada apertura en el mapa va en ese mismo color, y ningún color de VHF es verde ni
ámbar: el premio pinta de verde el país confirmado y de ámbar el trabajado, y un punto verde sobre
un país verde no se veía.

Se apagan como su fila y salen del mapa con ella. La pastilla de otra fuente, el clúster o la RBN,
oculta las aperturas también en la lista: no son spots suyos.
Tres más, en **Además**, cada uno se activa por separado:

- **Meteor scatter**: los reportes en MSK144 y FSK441 nunca cuentan para una apertura (la estela
  de un meteoro dura un segundo, haga lo que haga la banda). Activado, arman aperturas propias, de
  500 a 2.200 km (lo que alcanza una estela en la base de la capa E), por 3 minutos, y dentro de
  los dos días del pico de una lluvia de meteoros (Cuadrántidas, Líridas, Eta Acuáridas,
  Ariétidas, Delta Acuáridas del Sur, Perseidas, Oriónidas, Leónidas, Gemínidas, Úrsidas) la
  píldora **VHF** muestra **☄ MS** parpadeando y su ayuda dice cuál, con el día y la hora del
  pico. El pico sale de la longitud del Sol, la de la IMO para cada lluvia, así que da bien todos
  los años sin actualizar nada.
- **10 m salta corto: 6 m puede abrir.** Estaciones cerca tuyo escuchan estaciones de 10 m a
  250–830 km, fuertes (−10 dB o más), tantas como pide una apertura. Un salto tan corto necesita
  una nube de Es densa.
- Por la ley de la secante (f = foEs · sec i, la capa E a 110 km, con la curvatura de la Tierra),
  28 MHz a 830 km necesita foEs de 8 MHz, y a 420 km, 13. 6 m abre con unos 9,2 MHz, y el salto más
  largo, 2.300 km, da unas 5,4 veces la foEs, así que desde 8 MHz está cerca.
- El aviso es uno de **50 MHz**, y su fila es la estación de 10 m escuchada: «10 m salta corto, a
  470 km: foEs 12,2 MHz, MUF de Es 66 MHz, 6 m puede abrir».
- A menos de 250 km, 10 m es onda de tierra y tropo entre vecinos; el retrodispersado de F2 a esas
  distancias llega débil, y los −10 dB lo dejan afuera.
- Cuando una ionosonda a menos de 500 km tuyo mide un foEs de 8 MHz o más, la misma fila también lo
  dice, con la nube medida por la ionosonda y no solo por las estaciones. La ayuda de la píldora VHF
  lo dice aunque todavía no haya apertura: «6 m por Es: foEs 9,1 MHz en La Plata, a 57 km, hace 5
  min (La Plata (KC2G, GIRO))».
- **Tropo en 2 m por el pronóstico meteorológico**: un ducto antes de que se escuche la banda. Una
  vez por hora, DX Agent pide a Open-Meteo el pronóstico para tu QTH y 24 puntos alrededor (8 rumbos
  a 200, 400 y 600 km), en el suelo y en cada nivel de presión de 1000 a 800 hPa: temperatura,
  humedad y altura.
- Con eso calcula la refractividad del aire, N = 77,6 / T · (P + 4810 e / T) (ITU-R P.453), y qué
  tan rápido baja con la altura, capa por capa. 157 N/km o más es un ducto: 2 m se curva hacia abajo
  más rápido que la Tierra y va cientos de km por él. De 79 a 157 es super-refracción, con caminos
  más largos que lo normal.
- Un ducto sobre vos, o en dos puntos de un mismo rumbo, se avisa una vez cuando empieza, en la
  consola, con un aviso de Windows y el sonido del panel: «2m: a tropo duct toward NE, E (−190 N/km
  at 300 m)».
- La píldora **VHF** muestra **≋ TROPO** mientras dura, y su ayuda dice hacia dónde, o cuándo se
  espera uno en las próximas 12 horas. Un ducto en un solo punto de un rumbo es posible: **≋
  TROPO?** en amarillo, y un aviso en el panel, sin sonido ni aviso de Windows.
- Uno solo en la capa pegada al suelo, de 200 m de espesor o menos, como sobre el mar a la tarde, es
  un ducto de superficie: muy fino para atrapar 2 m, y la capa menos segura del modelo, así que se
  muestra y no se avisa nunca.
- Con la píldora **VHF** activa, un clic en ella para ver solo VHF, el mapa muestra los puntos: un
  ducto fuerte, la super-refracción tenue y un ducto de superficie como un anillo. Una línea
  punteada va de tu QTH a cada ducto, con dónde está («E 400 km»).
- No ve un ducto más fino que la separación de los niveles, unos 250 m cerca del suelo, ni si sigue
  a lo largo de todo el camino. Los datos son de Open-Meteo.com, gratis para uso no comercial y con
  licencia CC BY 4.0. No necesita las estaciones cerca tuyo: anda solo.
Todos los números se pueden cambiar. Menos falsas alarmas, no ninguna: un decode falso de FT8
puede repetirse, y con pocas estaciones cerca tuyo una apertura puede pasar sin verse.

### Ventanas: cuándo se escucha un país que te falta

Saber que TI te falta en 15 m CW es fácil; saber **a qué hora y en qué banda** está de verdad, no.
**Configuración → Ventanas** lo cuenta: cada spot de una estación de un país que te falta va a un
casillero con el país, la banda, el grupo de modo, la hora UTC y el mes en que se escuchó, y la
distancia de quien la escuchó. Cuentan los del RBN, del clúster, de PSKReporter y los decodes de tu
propio WSJT-X, cuando quien escucha está dentro de **Cerca tuyo** de tu grilla (1500 km, la misma
distancia que las alertas, o la suya propia).

La misma estación, en la misma banda, por el mismo spotter cuenta una vez cada 10 minutos, porque
el RBN la repite cada pocos segundos. Las estaciones de tu propio país no cuentan, y las horas se
guardan 24 meses.

Lo que cuenta es **en cuántos días** se escuchó un país en cada hora, no cuántos spots: diez
skimmers escuchándolo a la vez, o un fin de semana de concurso lleno de spots, siguen siendo un día.
Y se lee para esta época del año (este mes y el de cada lado), porque las horas en que abre una
banda cambian con las estaciones: junio dice poco de diciembre.

Las horas en que DX Agent no estaba abierto las rellena el **archivo diario del RBN**
(`data.reversebeacon.net/rbn_history/AAAAMMDD.zip`, que sale a las 00:02 UTC del día siguiente). Unos
minutos después de arrancar, y una vez por día de ahí en más, DX Agent baja el zip de cada día que le
falta, uno por vez y con una pausa entre descargas, y lo cuenta con las mismas reglas que en vivo. Las
horas en que estaba escuchando, con el clúster o el RBN conectados, quedan anotadas, y el archivo solo
rellena las que no: ahí no se contó nada en vivo, así que el día suma una vez más. Un día que ya leyó
no se vuelve a bajar.

En una instalación nueva rellena los últimos 45 días, entre 150 y 300 MB repartidos a lo largo de un
rato (cada día tarda unos segundos). `windows.history_days` cambia cuántos días atrás mira, y con
`windows.history = false` no se baja nada.

El archivo trae CW y RTTY (y algo de PSK31), no FT8 ni FT4: el feed del puerto 7001 no se publica, y las
horas de hoy se rellenan recién mañana. Depende, además, de que haya skimmers del RBN cerca tuyo: en
Europa y Norteamérica sobran, y en Sudamérica hay muy pocos.

La pestaña **Ventanas** lista lo que todavía te falta, una fila por país, con su puesto en el Most
Wanted de Club Log y sus 24 horas como una línea de barras, todas sus bandas juntas.

**Orden** ofrece **A–Z** (por defecto), **Most Wanted** (primero el puesto más bajo, los países sin
puesto al final) y **Esta hora** (primero los más escuchados a esta hora UTC). En Most Wanted, los
empates y los países sin puesto van por orden alfabético, y el navegador recuerda tu elección. Un
guion indica que no hay puesto; si no se cargó ninguno, la lista lo avisa: revisá que Club Log esté
habilitado en Configuración → DXpediciones o esperá a que se cargue.

En verde y con un punto aparecen los países que tienen un spot en la lista visible en los últimos 15
minutos. La marca se actualiza cuando llegan spots, cambia el filtro o deja de estar vigente; las
barras siguen mostrando el historial, no la actividad actual.

Al hacer clic en un país se ve cada banda y modo en que se escuchó cerca tuyo, hora por hora: sólido
donde se escuchó, con quién lo escuchó y a qué distancia, y tenue donde no, porque esas horas son la
predicción de VOACAP, la misma de la pestaña Estación. Lo escuchado aparece en el acto; las horas
tenues se completan un segundo después, mientras VOACAP las calcula. Se llega ahí con un clic en la fila o, para el
país de la estación abierta en la pestaña Estación, con su botón **Ventanas**, aunque sea un país que
ya tenés. Si de ese país no se escuchó nada cerca tuyo todavía, lo dice. **Todos** muestra todos los
países, trabajados o no, para planificar en vez de perseguir.
Al empezar cada hora UTC, **El aviso de la hora** pone una fila en la lista, **SU HORA**, con los
países que te faltan que se suelen escuchar justo ahora (escuchados en esa hora al menos en dos días, y
dentro de 45 días), y nombra los siguientes. Es la respuesta a "qué tendría que estar escuchando a
esta hora", y no sale como notificación salvo que lo dejes activado. Son solo las bandas y modos que te
faltan: un país que ya tenés confirmado en 20 m FT8 no sale por 20 m FT8, aunque se escuche. Si DX Agent
se vuelve a abrir dentro de la hora, la fila de esa hora vuelve a la lista. Si la estación que muestra
la fila (la última que se escuchó de ese país en esa banda y modo) está en **Ignorar**, ese país no
sale.

Una DXpedición que recién empieza todavía no tiene horas contadas: VP2M escuchado cerca tuyo a las
23 UTC no sale a las 00 UTC, aunque siga en el aire. Para eso está **También por VOACAP**
(Configuración → Ventanas, apagado de fábrica): suma a la fila los países que te faltan escuchados
cerca tuyo en las últimas 2 horas, en una banda y modo que te faltan, si VOACAP da abierta esa banda
ahora con al menos el porcentaje que elijas (70 % de fábrica; para los modos digitales, el de FT8).
Es una predicción, no algo escuchado a esa hora, y la fila lo dice: "its hour by VOACAP: 100% now ·
heard near you at 23:17 UTC, 849 km". Son tantos países como máximo como los escuchados, aparte de
ellos. Necesita el número de manchas solares, el mismo de la pestaña Estación.

No hay que bajar nada extra: se arma con los spots que DX Agent ya lee, más el archivo del RBN de las
horas en que estaba cerrado. Sin log todavía cuenta todos los países; cuanto más sabe el log, mejor sabe
qué te falta.

### Indicativos mal decodificados de la RBN

A veces un skimmer de la RBN decodifica mal un indicativo: P9DX, F6A por F6ABW. Uno así lo escucha
solo ese skimmer, mientras que una estación real enseguida la escuchan varios, o aparece en el
cluster. Por eso, con **Alertas de la RBN: esperar a un 2.º skimmer** (Configuración → Alertas,
activado de fábrica, `alerts.rbn_confirm`), una estación que escuchó un solo skimmer de la RBN avisa
cuando la escucha otro skimmer, o un spotter del cluster o un receptor de PSKReporter, en esa banda
dentro de 10 minutos (normalmente uno o dos). Los spots del cluster, que publican personas, avisan
enseguida; el spot de un skimmer que pasa el cluster (spotter `K9LC-#`) es de ese skimmer, y también
espera. El indicativo de una DXpedición activa (de la lista de DXpediciones) avisa enseguida: es
muy improbable que un indicativo mal decodificado sea justo ese, y el tab DXpediciones ya dice
que está en el aire. Desmarcado, avisan enseguida y el indicativo lleva un **?** ámbar hasta que
lo escucha alguien más.

### Alertas repetidas (tiempo de espera)

La misma alerta no se repite dentro del tiempo de espera (15 minutos por defecto):

- **Alertas de país** (ATNO, NEW BAND, NEW MODE, NEW SLOT): se limitan por
  país + banda + modo. Con una estación de EE. UU. en 30 m CW alcanza; durante los
  15 minutos siguientes no llega una alerta por cada otra estación de EE. UU. en
  30 m CW.
- **Alertas de indicativo** (DXPEDITION, WATCHLIST, NEW CALL, TE ESCUCHAN, SU HORA): se
  limitan por indicativo + banda + modo, así que la DXpedición vuelve a avisar cuando pasa a otra
  banda o modo.
- En los dos casos, el modo es el grupo (CW, fonía, digital). Con **Cada modo cuenta por
  separado** es el modo del spot cuando lo dice, así que FT8 y RTTY se limitan cada uno por su lado.
- **GRID NUEVO** se limita por grid + banda: con una estación en FN31 en 6 m alcanza.
- **PREFIJO NUEVO** se limita por prefijo + banda: con una estación HG19 en 20 m alcanza.
- **MARATHON** se limita por país + banda + modo, y la zona CQ por zona + banda + modo.

Una alerta con varios motivos se calla solo si todos están dentro del tiempo de espera: una BANDA
NUEVA que además es SIGUIENDO vuelve a avisar por el indicativo aunque el país ya haya avisado.
**Limpiar lista** olvida lo avisado: lo que siga en el aire vuelve a avisar en su próximo spot.

Guardar la Configuración no reinicia el tiempo de espera, y cerrar y volver a abrir DX Agent tampoco:
lo que avisó en esos últimos minutos vuelve a la lista cuando llega su spot, pero no muestra otra
notificación ni vuelve a sonar.

### Cómo decide DX Agent si avisa

Los gráficos de esta sección están en el
[manual de usuario](https://github.com/lw5hr/dx-agent-download/blob/main/MANUAL.es.md#cómo-decide-dx-agent-si-avisa).

Hay dos etapas de filtros. Las de DX Agent deciden si un spot **es** una alerta: si no las pasa, no
hay fila, ni línea en la terminal, ni notificación. Las del panel solo deciden qué alertas se
**ven** en la lista y el mapa. Por eso la notificación de Windows no depende de los filtros del
panel, y el sonido y el aviso de arriba a la derecha sí: el panel solo suena o avisa por una
alerta que pasa sus filtros.

**Las puertas, en orden.** Cada spot del cluster, la RBN o tu WSJT-X, ya con su modo, banda y país,
pasa estas preguntas. En la primera que no pasa, no hay alerta:

1. **¿Es tu propio indicativo?** (`alerts.self_spots`): es **TE ESCUCHAN**, en toda banda y modo,
   sin las puertas siguientes salvo la última.
2. **¿Es una baliza?** Se descarta.
3. **¿La banda está en tus bandas?** (`alerts.bands`)
4. **¿El modo está en tus modos?** (`alerts.modes`, y dentro de cada grupo `alerts.only_modes`
   si elegiste modos sueltos; un spot que no dice su modo pasa por su grupo)
5. **¿Está en Ignorar?** (`alerts.ignore`, admite `*`)
6. **¿El spotter es de tus continentes?** (`cluster.spotter_continents`, `rbn.spotter_continents`,
   cada fuente los suyos)
7. **¿Qué te falta?** Contra el log del indicativo activo, trabajado y confirmado (ver Tipos de
   alerta). Una DXpedición que ya tenés confirmada solo sigue con `dxpeditions.show_have`.
8. **¿Lo marcaste en Avisarme de?** (`alerts.alert_on`), más los motivos del Marathon si está
   activo (`marathon.alert_countries`, `alert_zones`) y ACTIVIDAD si elegiste ese programa en
   Activaciones (`alerts.activities`).
9. **¿Lo oyó más de un skimmer?** (`alerts.rbn_confirm`): con uno solo, espera a otro, o a alguien
   del cluster o de PSKReporter, dentro de 10 minutos (ver Indicativos mal decodificados de la
   RBN). Desactivado, pasa con **?**.
10. **¿Se escucha cerca tuyo?** (`alerts.near_only`, `near_km`): si se escucha solo lejos, se
    retiene. En digital, con PSKReporter en vivo, avisa apenas un receptor cerca tuyo la reporta;
    si no, con el próximo spot de alguien cerca tuyo.
11. **¿Ya avisó dentro del tiempo de espera?** (`alerts.cooldown_minutes`, ver Alertas repetidas)

Lo que pasa todas es una alerta: la terminal, la notificación de Windows si su prioridad llega a
`alerts.notify_max_priority` y `alerts.desktop` está activado, `data/dxagent.db`, el panadapter con
`rig.tci_spots`, y el panel. **SU HORA** (`[windows]`) y las aperturas en VHF (`[vhf]`) no pasan por
estas puertas: cada una tiene sus propias reglas. SU HORA sí respeta Ignorar. PSKReporter no genera alertas por sí solo:
confirma lo que oyó un skimmer y dice si una estación se escucha cerca tuyo.

**Los filtros del panel** (banda, modo, tipo de alerta, búsqueda, Solo *indicativo*, continente,
actividad, Ocultar confirmados, Solo cerca tuyo, Solo LoTW y las pastillas de las fuentes) se
aplican todos a la vez, a la lista y al mapa. No borran nada: lo que ocultan aparece apenas cambia
el filtro. TE ESCUCHAN y las aperturas no se filtran por continente, confirmados, cerca tuyo ni
LoTW; TE ESCUCHAN pasa además cualquier pastilla, y las aperturas solo la de VHF. **Solo LoTW**
deja pasar también las DXpediciones, con LoTW anunciado o no. Los caminos de las
aperturas se dibujan en el mapa con el filtro **50-144 MHz** o la pastilla **VHF** activados.
`alerts.latest_only` y `alerts.expire_minutes` cambian solo la lista.

---

## 6. El archivo de configuración

Todo lo de la página de configuración se guarda en `config.toml`, en tu carpeta de DX Agent
(ver [Inicio rápido](#1-inicio-rápido); **Configuración** muestra la ruta exacta). También se puede editar a mano; después hay que reiniciar `run`.

| Sección     | Ajuste                      | Por defecto                                       | Qué hace |
|-------------|-----------------------------|---------------------------------------------------|----------|
| (inicio)    | `data_dir`                  | `data` (por defecto)                              | Dónde se guardan las descargas, el historial de alertas y la contraseña de LoTW guardada |
| station     | `callsign`                  | (tu indicativo)                                   | Se usa para conectarse al cluster y a la RBN |
| station     | `log_source`                | `adif`                                            | `adif` = un archivo de tu logger; `lotw` = todos los QSOs que subiste a LoTW (sin archivo ADIF); `new` = un log nuevo que lleva DX Agent, `data/<INDICATIVO>.adi` (para empezar de cero); `logbook` = el logbook de DX Agent, `data/log-<INDICATIVO>.db` |
| station     | `adif`                      | `C:/Users/you/AppData/Roaming/Log4OM2/backup/CALL_*_backup.adi` | Ruta o patrón del log. Con un patrón se usa el archivo más nuevo. También acepta una lista de rutas |
| station     | `grid`                      | vacío (= se toma del log)                         | Tu grid locator, para "cerca tuyo" |
| station     | `others`                    | `[]`                                              | Tus otros indicativos, cada uno con su log: `[{call = "N1CALL", adif = ["C:/…/N1CALL.SQLite"]}]` (ver Varios indicativos) |
| station     | `active`                    | vacío (= todos tus indicativos)                   | El indicativo al que siguen las alertas, el DXCC y el WAZ; lo cambia el selector de la cabecera |
| alerts      | `alert_on`                  | `atno, dxpedition, new_band, new_mode, watchlist` | Qué tipos de alerta se activan |
| alerts      | `call_scope`                | `band_mode`                                       | Para DXpediciones y lista de seguimiento: `call` = cualquier QSO cuenta, `band` = por banda, `band_mode` = por banda y modo |
| alerts      | `bands`                     | 160m–6m (sin 60m)                                 | Los spots en otras bandas se ignoran |
| alerts      | `modes`                     | `CW, PHONE, DIGI`                                 | Grupos de modos con alertas; la lista desglosa los digitales por modo |
| alerts      | `only_modes`                | `[]`                                              | Modos sueltos, por ejemplo `["FT8", "FT4"]`: un grupo con alguno elegido alerta solo por esos, uno sin ninguno por todos sus modos. Los de un grupo apagado en `modes` se guardan pero no cuentan |
| alerts      | `each_mode`                 | `false`                                           | MODO NUEVO y BANDA+MODO por modo (FT8, RTTY, SSB…) y no por grupo de DXCC: FT8 trabajado no cubre RTTY. Un spot que no dice su modo va por su grupo |
| alerts      | `activities`                | `[]`                                              | Programas cuya referencia nueva avisa: `POTA`, `SOTA`, `WWFF`, `IOTA`, `COTA`. Una referencia que no trabajaste en esa banda es una alerta ACTIVIDAD |
| alerts      | `watchlist`                 | vacío                                             | Indicativos a buscar siempre; admite comodines, por ejemplo `"VP8*"` |
| alerts      | `ignore`                    | vacío                                             | Indicativos que nunca generan alerta; admite comodines |
| alerts      | `cooldown_minutes`          | `15`                                              | Tiempo mínimo antes de repetir la misma alerta |
| alerts      | `desktop`                   | `true`                                            | Notificaciones de Windows (incluidas en Windows 10/11) |
| alerts      | `notify_max_priority`       | `1`                                               | Notificaciones para: 1 = solo ATNO; 3 = también modo nuevo y lista de seguimiento |
| alerts      | `near_km`                   | `1500`                                            | "Cerca tuyo" = la escuchó una estación a esta distancia en km o menos |
| alerts      | `near_only`                 | `false`                                           | Avisar solo si la estación se escucha cerca tuyo |
| alerts      | `rbn_confirm`               | `true`                                            | Un spot de la RBN avisa cuando la estación la escucha un 2.º skimmer, o un spot del cluster o de PSKReporter (un indicativo mal decodificado no avisa) |
| alerts      | `latest_only`               | `false`                                           | Lista del panel: dejar solo la última fila de cada estación en la misma banda y modo, en cualquier frecuencia |
| alerts      | `self_spots`                | `true`                                            | Listar los spots de tu propio indicativo (TE ESCUCHAN): quién te escucha y a qué distancia |
| alerts      | `expire_minutes`            | `0`                                               | Lista del panel: quitar las estaciones que no se spotean en esa banda y modo hace estos minutos (0 = nunca) |
| alerts      | `keep_days`                 | `7`                                               | Días de alertas que se guardan en `data/dxagent.db` (0 = ninguna). Con la RBN, unas 25.000 alertas por día, unos 15 MB |
| telegram    | `enabled`                   | `false`                                           | Mandar las alertas a un bot de Telegram (el token se guarda desde el panel, ver Alertas en el celular) |
| telegram    | `chat_id`                   | vacío                                             | Adónde escribe el bot: tu id, el de un grupo (empieza con signo menos) o `@canal` |
| telegram    | `min_priority`              | `1`                                               | Qué alertas llegan al celular: 1 = solo ATNO, 2 = también banda nueva, DXpedición y ventana, 3 = también modo nuevo, seguimiento, grid y prefijo |
| telegram    | `reasons`                   | `[]`                                              | Solo estos tipos de alerta llegan al celular (vacío = todos los que deje pasar el nivel) |
| telegram    | `near_only`                 | `false`                                           | Solo las estaciones que se escuchan cerca tuyo |
| telegram    | `vhf`                       | `true`                                            | Las aperturas en VHF (6 m y 2 m: Es, TEP, tropo, lluvia de meteoros, salto corto) llegan sin importar el nivel, como las notificaciones de Windows |
| telegram    | `min_seconds`               | `10`                                              | Tiempo mínimo entre dos mensajes; las alertas que llegan mientras tanto salen juntas en uno |
| telegram    | `dashboard_url`             | vacío                                             | La dirección del panel como la alcanza el teléfono, para el enlace del final de cada mensaje |
| ui          | `enabled`                   | `true`                                            | Iniciar el panel web con `run` |
| ui          | `port`                      | `8073`                                            | Dirección del panel: `http://localhost:8073`. Se aplica al guardar (el panel se muda ahí) |
| ui          | `lan`                       | `false`                                           | Escuchar también en la red local, para abrir el panel desde el celular (el panel no tiene contraseña: ver Seguridad). Se aplica al guardar |
| ui          | `station_remote`            | `false`                                           | Mover la estación (la radio, el WinKey, el keyer) desde otra PC de la red, con el PIN que se pone en Configuración. Solo con `lan` encendido; ver **Seguridad**. Se aplica al guardar |
| ui          | `open_browser`              | `true`                                            | Abrir el panel automáticamente al iniciar `run` |
| ui          | `check_updates`             | `true`                                            | Avisar en el panel (una pastilla junto a la versión) cuando sale un DX Agent más nuevo, y dejarlo listo: le pregunta a GitHub cada hora cuál es la última versión del repositorio de descargas, y baja y verifica su paquete. No se manda nada tuyo; se instala cuando hacés clic en **Instalar** |
| ui          | `install_updates`           | `false`                                           | Instalar una versión nueva sin preguntar, apenas está lista: DX Agent se reinicia solo, aunque estés en medio de un QSO |
| ui          | `telemetry`                 | `false`                                           | Un aviso anónimo por día de que se abrió DX Agent: la versión y el sistema (Windows, macOS o Linux), y nada más. No lleva indicativo, ni log, ni ajustes, ni un número que siga de un día al otro. Ver **Uso anónimo** |
| ui          | `filters`                   | `["bands", "modes", "search", "continent", "near", "hide_confirmed", "lotw", "activity"]` | Los filtros que se ven sobre la lista de alertas (uno oculto queda apagado, y lo que tenía elegido se destilda); también lo guarda el ⚙ del panel, junto a Limpiar filtros |
| ui          | `hidden_types`              | `[]`                                              | Tipos de alerta cuyo filtro no se ve (siguen alertando), por su nombre en inglés: `ATNO`, `NEW BAND`... `SELF`, `OPEN` (50-144 MHz); también lo guarda el ⚙ del panel, al final de los tipos de alerta |
| ui          | `digital_modes`             | `true`                                            | Un filtro para FT8, FT4 y RTTY, además de CW, fonía y digital; los demás modos digitales se ven en su fila y cuentan como digital |
| logbook     | `reload_seconds`            | `60`                                              | Cada cuánto revisar si cambió el archivo ADIF (con el log en otra computadora, cada cuánto se consulta su share) |
| logbook     | `live`                      | `true`                                            | Leer también, cada 10 segundos, los QSOs que Log4OM 2 guardó desde su último backup, de su base |
| logbook     | `udp_port`                  | `12065`                                           | QSOs que tu programa de log manda por UDP al loguearlos (N1MM, DXLog.net, Log4OM, WSJT-X; ver "Tus QSOs a medida que los logueás"); 0 = apagado |
| logbook     | `udp_group`                 | `""`                                              | Un grupo multicast al que unirse en ese puerto (el UDP Server de WSJT-X, por ejemplo `239.255.0.1`) |
| logbook     | `backup_folder`             | `""`                                              | Dónde van los backups del logbook (una carpeta de OneDrive, Google Drive o Dropbox para tenerlos en la nube); vacío = `data/backups` |
| logbook     | `backup_hours`              | `24`                                              | Un backup del logbook de cada indicativo cada tantas horas; 0 = solo antes de importar |
| logbook     | `backup_keep`               | `10`                                              | Cuántos backups de cada indicativo se guardan (los más viejos se borran) |
| logbook     | `copies_folder`             | `""`                                              | La carpeta que comparten dos copias de DX Agent para llevar el mismo log, en un servicio de nube o con Syncthing; vacía = apagado (ver Dos copias de DX Agent con el mismo log) |
| logbook     | `copies_minutes`            | `5`                                               | Cada cuántos minutos se lee y se escribe esa carpeta, de 1 a 1440. Un cambio tuyo sale al minuto de hacerlo |
| logbook     | `copies_url`                | `""`                                              | La dirección de la otra copia, para sincronizar directo por la red, por ejemplo `http://192.168.1.20:8073`; vacía = apagado |
| dxpeditions | `refresh_hours`             | `6`                                               | Cada cuánto releer las fuentes de DXpediciones |
| dxpeditions | `sources`                   | `["ng3k", "425dxn", "clublog", "dxqsl"]` | Dónde buscar DXpediciones: NG3K ADXO, 425 DX News, Club Log, DXQSL |
| dxpeditions | `show_have`                 | `true`                                            | Mostrar las líneas DXPED HAVE (gris, sin notificación) |
| dxpeditions | `livestreams`               | `true`                                            | Club Log livestreams: qué estaciones están subiendo su log ahora, y hace cuánto lo hicieron |
| dxpeditions | `livestreams_refresh_s`     | `90`                                              | Cada cuántos segundos se relee la lista de livestreams |
| lotw        | `enabled`                   | `true`                                            | Descargar tus confirmaciones de LoTW |
| lotw        | `username`                  | vacío (= tu indicativo)                           | Usuario de LoTW (vacío = tu indicativo) |
| lotw        | `password_env`              | `LOTW_PASSWORD`                                   | Nombre de una variable de entorno de la que leer la contraseña (opcional, ver LoTW) |
| lotw        | `refresh_hours`             | `12`                                              | Cada cuánto descargar confirmaciones nuevas |
| cluster     | `enabled`                   | `true`                                            | Usar el DX cluster |
| cluster     | `hosts`                     | `w3lpl.net:7373`, `dxspider.co.uk:7300`, `dx.k3lr.com:23` | Servidores de cluster, en orden. Si uno falla, no envía nada durante 5 minutos o no envía ningún spot durante 10 (una sesión que el servidor dejó de atender), se usa el siguiente. Vale también para la RBN |
| cluster     | `connections`               | `1`                                               | A cuántos de esos servidores conectarse a la vez, empezando por los primeros (de 1 a 10, nunca más que los de la lista); el resto queda de reserva. Un spot que llega por más de uno se toma una sola vez |
| cluster     | `commands`                  | vacío                                             | Comandos enviados al conectar, por ejemplo `["set/ft8"]` |
| cluster     | `history_minutes`           | `30`                                              | Al conectar, pedirle al cluster sus últimos spots (`sh/dx 100`) y quedarse con los de los últimos N minutos; `0` = no |
| cluster     | `spotter_continents`        | vacío (todos)                                     | Usar solo spots de spotters de estos continentes |
| rbn         | `enabled`                   | `true`                                            | Usar la Reverse Beacon Network |
| rbn         | `cw` / `digital`            | `true` / `true`                                   | Fuente CW+RTTY (puerto 7000) y FT8/FT4 (puerto 7001) |
| rbn         | `spotter_continents`        | `SA, NA`                                          | Avisar solo cuando un skimmer de estos continentes escucha la estación |
| rig         | `target`                    | `none`                                            | Botón Sintonizar: `none`, `log4om`, `n1mm`, `dxlog`, `omnirig`, `hamlib`, `flrig`, `dxlab` o `tci` |
| rig         | `host` / `port`             | `127.0.0.1` / `0`                                 | Dónde escucha ese programa; 0 = su puerto por defecto |
| rig         | `set_mode`                  | `true`                                            | También cambiar el modo (CW, USB/LSB, datos/RTTY) |
| rig         | `omnirig_rig`               | `1`                                               | Radio 1 o 2 de OmniRig |
| rig         | `name`                      | `""`                                              | Cómo llama el tablero a la radio (vacío: como la llama OmniRig o el programa TCI) |
| rig         | `wsjtx`                     | `false`                                           | Sintonizar un spot de FT8/FT4 también pone el indicativo en WSJT-X |
| rig         | `split`, `split_cw_khz`, `split_ssb_khz` | `true`, `1`, `5`                     | Split cuando el spot dice dónde escucha la estación; kHz arriba para un "UP" solo en CW/RTTY y en fonía |
| rig         | `tci_spots`, `tci_keep_worked`, `tci_tx_guard` | `true`, `false`, `block`            | Con TCI: las alertas en el panadaptador, las que trabajás quedan en gris, y qué hace Sintonizar mientras la radio transmite (`block` o `wait`) |
| rig, rig2   | `rigctld`                   | `false`                                           | Con Hamlib: DX Agent arranca el `rigctld` él mismo, y lo cierra cuando se cierra |
| rig, rig2   | `rigctld_path` / `rigctld_args` | `""` / `""`                                   | El programa (vacío: el `rigctld` del PATH) y lo que se le pasa, por ejemplo `-m 3078 -r COM3 -s 19200`; el puerto es `port` |
| rig2        | `name`, `target`, `host`, `port`, `set_mode`, `omnirig_rig`, `rigctld`, `rigctld_path`, `rigctld_args` | como `[rig]`, `2` en `omnirig_rig` | Una segunda radio, como `[rig]` (`none`: una sola); solo una de las dos en `tci` |
| marathon    | `enabled`                   | `false`                                           | Seguir el CQ DX Marathon (una pestaña Marathon y alertas MARATHON) |
| marathon    | `event`                     | `year`                                            | `year` (del 1 de enero al 31 de diciembre) o `sprint` |
| marathon    | `sprint_start` / `sprint_end` | `2026-10-17` / `2026-10-26`                     | Primer y último día del Sprint (UTC) |
| marathon    | `category`                  | `all`                                             | Modos que cuentan: `all`, `CW`, `PHONE`, `DIGI` o `classic` (CW y SSB) |
| marathon    | `alert_countries` / `alert_zones` | `true` / `true`                             | Avisar por un país / una zona CQ todavía no trabajados en el Marathon |
| marathon    | `calls`                     | `[]` (= tu indicativo principal)                  | Tus indicativos cuyos QSOs suman, hasta 2 |
| vhf         | `near` / `self`             | `false` / `false`                                 | Aperturas en VHF: las estaciones cerca tuyo que escuchan lejos / las estaciones que te escuchan (ver Aperturas en VHF) |
| vhf         | `bands`                     | `["6m", "2m"]`                                  | Las bandas vigiladas |
| vhf         | `radius_km`                 | `200`                                             | near: a qué distancia de vos una estación está cerca |
| vhf         | `stations` / `senders`      | `3` / `2`                                         | Estaciones distintas que tienen que escucharla / (near) estaciones distintas de ahí que tienen que escuchar |
| vhf         | `group`                     | `dxcc`                                            | Qué es un lugar: `dxcc`, `continent` o `field` |
| vhf         | `min_km_6m` / `min_km_2m`   | `800` / `300`                                     | Solo cuentan estaciones a esta distancia o más entre sí (km) |
| vhf         | `ttl_6m` / `ttl_2m`         | `10` / `5`                                        | Minutos que cuenta un reporte; una apertura se cierra después de tanto tiempo sin ninguno |
| vhf         | `no_eme` / `notify`         | `true` / `true`                                   | Dejar afuera los modos de rebote lunar / un aviso de Windows cuando abre la banda |
| vhf         | `grace_min`                 | `10`                                              | Una apertura que vuelve dentro de estos minutos después de cerrarse es la misma: sin aviso nuevo |
| vhf         | `ms` / `short_skip`         | `false` / `false`                                 | Las aperturas propias del meteor scatter y los picos de las lluvias / 10 m salta corto cerca tuyo: 6 m puede abrir |
| vhf         | `tep_angle`                 | `30`                                              | Etiqueta TEP: cuánto puede desviarse del norte-sur un camino que cruza el ecuador geomagnético, en grados (90: cualquiera) |
| vhf         | `tropo_wx`                  | `false`                                           | Ductos de tropo en 2 m por el pronóstico meteorológico de Open-Meteo, alrededor tuyo, antes de que se escuche la banda |
| windows     | `enabled`                   | `true`                                            | Contar, y mostrar, las 24 horas en que se escucha cada país que te falta (la pestaña Ventanas) |
| windows     | `near_km`                   | `0`                                               | Escuchado por una estación a esta distancia de vos o menos; 0 = `alerts.near_km` |
| windows     | `approx` / `skip_home`      | `true` / `true`                                   | Contar un spotter ubicado en el centro de su país / dejar afuera las estaciones de tu país |
| windows     | `dedupe_min`                | `10`                                              | Minutos que el mismo spot (estación, banda, spotter) cuenta una sola vez |
| windows     | `keep_months`               | `24`                                              | Meses que se guardan las horas de un país (0 = para siempre) |
| windows     | `alert`                     | `true`                                            | La fila `SU HORA` al empezar cada hora UTC: los países que te faltan que se suelen escuchar ahora |
| windows     | `alert_min` / `alert_max`   | `2` / `1`                                         | Escuchado en la hora al menos en estos días / países como máximo en la fila (los siguientes se nombran) |
| windows     | `fresh_days` / `notify`     | `45` / `true`                                     | Sólo si se escuchó dentro de estos días / un aviso de Windows |
| windows     | `voacap` / `voacap_pct`     | `false` / `70`                                    | También los escuchados cerca tuyo en las últimas 2 horas, si VOACAP da la banda abierta ahora / con al menos este % |
| windows     | `history`                   | `true`                                            | Rellenar las horas en que DX Agent no estaba abierto con el archivo diario del RBN (nada al arrancar) |
| windows     | `history_days`              | `45`                                              | Cuántos días atrás rellena: 45 en una instalación nueva, un zip por vez |
| scp         | `enabled`                   | `true`                                            | Super Check Partial: sugerir indicativos en los formularios de QSO mientras escribís |
| scp         | `spotted` / `log` / `master` | `true` / `true` / `true`                         | Sugerir los spoteados hace poco / los de tu log / los del MASTER.SCP (sin este, no se baja) |
| scp         | `modes`                     | `CW, PHONE, DIGI`                                 | Los grupos de modos cuyos spots cuentan como en el aire |
| scp         | `minutes` / `freq_khz`      | `15` / `3`                                        | Un spot de hace estos minutos o menos: en el aire / «en tu frecuencia»: a estos kHz o menos |
| scp         | `max_spotted`               | `5`                                               | Spoteados como máximo entre las sugerencias (1 a 12), primero el de tu frecuencia |
| scp         | `tab` / `near`              | `true` / `true`                                   | Completar con Tab la estación de tu frecuencia / mostrar «¿Quisiste decir?» |

La contraseña de LoTW nunca se guarda en este archivo (ver más abajo). El token de la otra copia,
tampoco: va cifrado en `data/copies-peer.secret`.

### Consejos de ajuste

- **Demasiadas alertas.** En las bandas donde tu log tiene pocos países, NEW BAND
  aparece seguido. Dejar marcadas solo **ATNO**
  y **DXpedición**, o desmarcar las bandas que no se operan.
- **Solo estaciones que probablemente se escuchen.** En **Solo skimmers en**, elegir
  solo tu continente. Es una mejor señal de que hay propagación hacia vos, pero donde
  hay pocos skimmers se van a perder algunos spots.
- **Ocultar DXpediciones que ya se tienen.** Desmarcar **Mostrarlas igual**.
- **Buscar estaciones puntuales.** Agregarlas a la **Lista de seguimiento**, por ejemplo `3Y0K` o
  `VP8*`.
- **Repetir alertas antes o después.** Cambiar **No repetir durante**.

### Varios indicativos

Agregá tus otros indicativos (uno de concurso, por ejemplo) en Configuración → Estación →
**Tus otros indicativos**, cada uno con su log: un archivo ADIF (`*` toma el más nuevo), o
directamente la base de datos de Log4OM (`.SQLite`, por ejemplo
`C:/Users/vos/Log4OM/N1CALL.SQLite`: no hace falta exportar nada). Entonces:

- **Las alertas, el DXCC y el WAZ suman todos tus indicativos juntos**: un país trabajado con
  cualquiera está trabajado, un QSO confirmado con cualquiera está confirmado. El indicativo
  de la cabecera pasa a ser un selector: **Todos** (lo predeterminado) o un indicativo solo,
  para ver qué le falta a ese. El cambio se aplica enseguida y se guarda para la próxima vez.
- **El CQ DX Marathon** suma los indicativos que marques en su tarjeta, hasta 2: las reglas
  admiten dos en una participación, operados desde la misma ubicación.
- **De quién es cada QSO:** los QSOs de cada log son de su indicativo. Un QSO cuyo
  `STATION_CALLSIGN` es otro de tus indicativos va a ese (también sirve un programa de log
  con todos tus indicativos en un solo log). Los QSOs que llegan por UDP o de la base de
  Log4OM van al indicativo que dicen (WSJT-X, N1MM y Log4OM lo dicen) o, si no, a tu
  indicativo principal.
- **LoTW:** alcanza con una cuenta de LoTW con los certificados de todos tus indicativos: las
  confirmaciones se descargan con el indicativo con el que se hizo cada QSO, y cada uno toma
  las suyas. Un archivo de confirmaciones de antes de esta versión se vuelve a descargar una
  vez, en segundo plano (mientras tanto se usa el anterior).
- Tus propios spots, de cualquiera de tus indicativos, nunca avisan. El cluster y la RBN se
  conectan con tu indicativo principal; **¿Estás en su log?** le pregunta a Club Log por
  todos tus indicativos (con Todos) o por el elegido.
- **Qué log ves:** la vista Log muestra el del indicativo de la cabecera (con **Todos**, todos
  juntos, del más nuevo al más viejo). Su filtro **Log**, en el panel del costado, tiene un chip por
  indicativo para ver uno solo sin tocar la cabecera (ni las alertas, el DXCC o el WAZ); sin chip
  elegido, sigue a la cabecera. **Exportar ADIF** exporta lo que ves. La solapa **Últimos QSOs** de la
  consola muestra el log de la **Estación** del formulario, el que estás cargando.

### Dos estaciones en países distintos

**Varios indicativos** es para indicativos operados desde la misma ubicación: el grid, las
predicciones, las aperturas y el mapa son uno solo. Si uno de tus indicativos lo operás desde
otro país, cada estación necesita su propia configuración y sus propios datos. No hace falta
instalar el programa dos veces: cada estación arranca con un **perfil** distinto.

Un perfil es una carpeta con su `config.toml` y su `data/`, dentro de la carpeta de DX Agent:
`%APPDATA%\DX Agent\profiles\<nombre>` en Windows,
`~/Library/Application Support/DX Agent/profiles/<nombre>` en Mac y
`~/.config/dx-agent/profiles/<nombre>` en Linux. El perfil sin nombre, el de siempre, sigue en
la carpeta principal.

Para la segunda estación, arrancá DX Agent con `--profile` y un nombre:

```bat
start-dx-agent.bat --profile w1ajt
```

o, desde una terminal, `python -m dxagent --profile w1ajt run` (también vale
`python -m dxagent run --profile w1ajt`). La primera vez crea `config.toml` y `data/` en esa
carpeta. En Configuración ponés el indicativo, su log, su grid y su cuenta de LoTW. Si al
abrirlo aparece el indicativo de la otra estación, es porque encontró una instalación vieja al
lado de la carpeta del programa y copió su configuración: revisá que el indicativo y el log
sean los de esta estación.

Para no escribirlo cada vez, creá un acceso directo a `start-dx-agent.bat` y agregale
`--profile w1ajt` al destino, o un `.bat` chico fuera de la carpeta del programa:

```bat
@echo off
call "C:\ruta\a\dx-agent\start-dx-agent.bat" --profile w1ajt
```

No pongas ese `.bat` dentro de la carpeta del programa: la actualización reemplaza esa carpeta
y borra los archivos que no vienen en el paquete. En Mac y Linux, el mismo `--profile` va con
`./start-dx-agent.command --profile w1ajt` en Mac (desde la Terminal) o
`./start-dx-agent.sh --profile w1ajt` en Linux.

Cada estación tiene que leer solo los QSO de su indicativo. Con un solo indicativo configurado,
DX Agent no filtra por `STATION_CALLSIGN`: si los dos están en el mismo ADIF o en la misma
base de Log4OM y las dos estaciones apuntan ahí, cada una cuenta como trabajados los países del
otro. Usá un ADIF por indicativo, o una base por indicativo. Lo mismo con LoTW: cada estación
con la cuenta de su indicativo, porque una cuenta que tiene los certificados de los dos trae
también las confirmaciones del otro.

Si las dos estaciones pueden llegar a estar abiertas a la vez, dales un puerto de panel distinto
en Configuración → **DXpediciones, log y panel** (por ejemplo 8073 y 8080; 8074 es del keyer) y
separá también el puerto UDP del log, el del keyer y lo de la radio. Si no, alcanza con detener
una antes de abrir la otra.

**Actualizaciones.** La pastilla del encabezado actualiza el programa una sola vez para las dos
estaciones (las dos usan la misma carpeta del programa): reemplaza esa carpeta y no toca
`config.toml` ni `data\` de ninguna de las dos. Al terminar vuelve a arrancar la estación desde
la que hiciste clic en **Instalar**, porque el perfil viaja en `DXAGENT_PROFILE` y el script lo
hereda; la otra toma la versión nueva la próxima vez que la abrís. No actualices con las dos
estaciones abiertas: el script espera a la que hizo la instalación, no a la otra.

Si querés la carpeta del perfil en otro lado, `DXAGENT_HOME` sigue funcionando: apunta a una
carpeta base y los perfiles van en `profiles\<nombre>` adentro. Sin perfil, `DXAGENT_HOME` es
la carpeta de siempre.

### Un log nuevo (para empezar de cero)

Si todavía no tenés log, elegí Configuración → Estación → **Tu log** → **Empezar de cero (log
nuevo)**. DX Agent crea un log ADIF vacío, `data/<INDICATIVO>.adi` (un indicativo con `/` lleva
`_`), y lo usa: al principio toda estación cuenta como nueva. Nunca pisa uno que ya exista.

Los QSOs que tus programas mandan por UDP al loguearlos (WSJT-X, N1MM Logger+, DXLog.net,
Log4OM...: ver "Tus QSOs a medida que los logueás") se escriben en él, una sola vez cada uno,
así el log crece solo. Nada más escribe en él, y DX Agent nunca escribe en el archivo de tu
programa de log. Es un archivo ADIF común: cuando empieces a usar un programa de log,
importalo ahí y elegí **Archivo ADIF**.

### El logbook de DX Agent

DX Agent puede llevar tu log él mismo: Configuración → Estación → **Tu log** → **Logbook de DX
Agent** (`log_source = "logbook"`). Sus opciones quedan entonces en su propia
pestaña, Configuración → **Log**, que solo aparece con el logbook (como el tab Acciones y la vista Log). Cada uno de tus indicativos tiene su propio
logbook, `data/log-<INDICATIVO>.db` (SQLite), con todos los campos de cada QSO, incluidos los
`APP_*` y los tuyos: no se pierde nada de lo que escribió un logger. Los logbooks de cada
indicativo nunca se mezclan (cada uno va a subir como su indicativo); las alertas, el DXCC y
el WAZ los siguen sumando juntos, como con varios logs. **Tus otros indicativos** entonces no
necesitan archivo: cada uno tiene su logbook.

- **Importá** el ADIF de tu logger una vez (Configuración → Log → **Importar ADIF…**, o **Importar QSOs…** en la vista Log, que importa en el indicativo que muestra el log o, con Todos, el que elijas en su menú; eligiendo el
  indicativo si tenés más de uno): el archivo solo se lee, un QSO que ya está se saltea, y entra
  todo o nada (una transacción). Un QSO que el archivo trae dos veces, con el mismo indicativo,
  minuto, banda y modo, entra una sola vez: es el mismo QSO guardado dos veces. En otro modo, a la
  misma hora, son dos QSOs, y los dos entran. Solo entran los QSOs de ese indicativo: uno hecho como
  otro indicativo (`STATION_CALLSIGN`) queda afuera y se cuenta, con un aviso para importar el
  archivo en el logbook de ese indicativo. Un log de 50.000 QSOs tarda de 15 a 30 segundos.
  **Un ADIF exportado de Club Log** entra marcado como ya subido a Club Log: esos QSOs son los
  registros de Club Log, así que la vista Log no te los ofrece para subir de nuevo. Lo que el
  archivo diga de cada QSO se respeta.
- **QSOs que no dicen de qué indicativo son.** Con más de un indicativo, si el archivo trae QSOs
  sin `STATION_CALLSIGN`, antes de importar DX Agent los muestra agrupados por operador
  (`OPERATOR`), con cuántos son y de qué años, y te pregunta a qué logbook van los de cada uno: al
  que elegiste para el archivo (viene marcado así), a otro de tus indicativos, o no se importan. El
  operador solo no alcanza para decidirlo: puede ser un nombre, un invitado o tu indicativo puesto
  en todos los QSOs. Los que mandás a otro indicativo entran en su logbook en la misma importación,
  y cada QSO queda con su `STATION_CALLSIGN`. **Exportar ADIF** también lo escribe en los QSOs que
  no lo tienen, así el archivo dice de quién es cada uno.
- **Completar con el callbook**, en la barra de la vista Log (y en la ventana): completa `NAME`,
  `QTH`, `GRIDSQUARE`, `STATE` y `CNTY` de los QSOs que dejan la búsqueda y los filtros, con los
  callbooks configurados en Configuración → Log. Antes de empezar dice cuántos QSOs y cuántos
  indicativos va a consultar y con qué cuentas; si no hay cuentas, lo avisa y abre Configuración.
  Solo llena las casillas vacías y no pisa nada: un grid de 4 caracteres que vino del intercambio
  queda como está. Entran solo los QSOs sin nombre, QTH o grid; el estado y el condado se completan
  de paso, pero no hacen entrar a un QSO por sí solos (están vacíos en casi todos los QSOs de fuera
  de EE. UU., y se consultaría el log entero cada vez). Primero usa lo que ya dicen tus otros
  QSOs con el mismo indicativo, en cualquiera de tus logbooks, sin consultar a nadie y sin pausa:
  cada campo sale del QSO más nuevo que lo tiene. De un indicativo portátil o móvil (/P, /M, /MM,
  /AM) toma solo el nombre, porque el QTH y el grid se mueven con él. El resultado dice cuántos
  QSOs se completaron con datos de tu propio log. Hace una consulta por indicativo, con una pausa de un segundo entre consultas de
  red, en segundo plano y con un botón para frenarlo; el progreso y el resultado salen en la caja
  de trabajos, con cuántos QSOs se completaron y cuántos indicativos no conoce ningún callbook. Las
  respuestas de esa tanda se guardan aparte del caché del formulario. Si un callbook rechaza el login
  o llega a su cuota, queda afuera por el resto de la tanda y los demás siguen; el resultado dice
  cuál fue y por qué (QRZCQ, por ejemplo, solo contesta a los programas con una cuenta Premium). El
  trabajo se frena solo cuando no queda ningún callbook. Si te vas de la vista Log o recargás la
  página mientras corre, al volver la caja sigue mostrando el progreso; si terminó sin que lo
  vieras, al volver te muestra el resultado una sola vez. Como solo completa campos que no están en
  la lista que se vuelve a subir (indicativo, fecha, hora, banda, frecuencia y modo), esos QSOs no
  se marcan para subir de nuevo a LoTW, Club Log ni QRZ.com; si sincronizás con otra copia, el
  cambio viaja por el diario como cualquier edición.
- **Pasar a**, en la barra de la vista Log, lleva los QSOs tildados, o todos los que listan los
  filtros, al logbook de otro indicativo: es para arreglar un archivo que ya entró mezclado. Viene
  apagado y se prende en Configuración → Log → **La vista Log** (`[logbook] move`), con más de un
  indicativo: así no ocupa lugar si no lo usás. En los filtros, **Operador** y **Estación** buscan
  por `OPERATOR` y por `STATION_CALLSIGN` (el indicativo exacto; `-` lista los que no lo tienen).
  Cada QSO queda con ese indicativo como el de la estación, antes se hace un backup del logbook del
  que salen, y si sincronizás con otra copia, el cambio viaja como un borrado.
- **Vaciar**, al lado de cada indicativo en Configuración → Log, borra todos los QSOs de su
  logbook: sirve para empezarlo de cero después de un import equivocado. Antes pregunta, con la
  cantidad de QSOs, y hace un backup (`log-<INDICATIVO>-…-before-clear.zip`) en la carpeta de
  backups; si lo importás, vuelven. Si sincronizás con otra copia, allá también se borran. El
  indicativo queda con el logbook vacío, listo para importar el archivo correcto, y si no es el
  principal, DX Agent ofrece quitarlo también de tus indicativos.
- **Los QSOs nuevos** llegan por UDP como antes (WSJT-X, N1MM, Log4OM…), cada uno al logbook del
  indicativo que dice, y desde la **consola** debajo de la lista, el mapa y la vista Log, así los
  spots quedan a la vista mientras cargás: arriba las radios, debajo una línea con el indicativo,
  kHz, banda, modo, los reportes y **Guardar QSO**, y los mensajes del WinKey en una columna a la
  derecha.
- **La consola en la vista Log** tiene lugar de sobra, así que la radio conserva su ventana
  completa en vez de la franja: una columna a la izquierda de la consola, la frecuencia en grande,
  cada VFO o slice una línea debajo, y dos radios una al lado de la otra. El formulario va al lado,
  separado de la radio por una línea vertical; en una pantalla más angosta va debajo de ella y del
  WinKey, y ahí no hay línea porque no hay columna al lado. Plegada, la consola muestra la misma
  franja de radios que las otras vistas.

  **Cargar un QSO**, arriba a la izquierda, la pliega y deja solo las radios, en cualquier vista,
  para que la lista gane el espacio; los atajos del WinKey siguen mandando, y un clic la vuelve a
  abrir. **Mostrar detalles** abre tu indicativo, la fecha y la hora, nombre, QTH, grid,
  referencias y comentario. El navegador recuerda si dejaste abiertos la consola y los detalles, y
  editar un QSO abre los dos. En una pantalla más angosta los campos y la columna del WinKey se
  achican, y **Mostrar detalles** queda solo como su flecha.
- **El formulario se llena solo** cuando elegís una estación en la lista o en el mapa: el
  indicativo, su grid, el parque o la cumbre. Al revés, un indicativo escrito a mano llena la
  pestaña **Estación** del panel lateral como si lo hubieras elegido en la lista, sin cambiar la
  pestaña que tengas abierta ni lo que escribiste. Al lado de **Indicativo** dice su país, en rojo
  si es un ATNO, y después una ✓ verde si la lista del DX Marathon da el indicativo por válido ese
  día, o una ✗ roja si lo da por spot erróneo u operación inválida; la nota, en el tooltip.
- **Tab** va de Indicativo a RST enviado, de ahí a RST recibido y a **Guardar QSO**; Shift+Tab
  vuelve. Los demás campos siguen el orden de la página, y en el indicativo la sugerencia de Super
  Check Partial toma el Tab primero.
- **La frecuencia y el modo siguen a la radio** a medida que se mueve, leídos por OmniRig, Hamlib,
  flrig o TCI (`rig.target = "omnirig"`, `"hamlib"`, `"flrig"` o `"tci"`; por TCI, el slice que
  mueve Sintonizar, o el del split; sin eso, los del spot).

  Una estación elegida lejos de donde está la radio, a más de 3 kHz (el offset de FT8 no cuenta),
  pone la frecuencia y el modo del spot en el formulario hasta que la radio se mueve, sea con
  Sintonizar, con un clic en la frecuencia de la lista o con el dial; desde ahí siguen los de la
  radio. En split, cuando se conoce la frecuencia de TX, el QSO se guarda con la frecuencia en que
  transmitiste (`FREQ`) y la que recibiste (`FREQ_RX`). Si se desconoce, el formulario pide que la
  escribas antes de guardar.
- **La radio como AetherSDR** muestra un slice arriba de la consola: el VFO que sigue, en un
  recuadro propio, con su frecuencia en grande y su letra en su color (A cian, B magenta, C verde,
  D amarillo), **TX** en el que transmite (en rojo lleno mientras transmite), **SPLIT**, su banda
  y su modo. Al lado va el otro VFO de la radio, o los otros slices de AetherSDR, un recuadro cada
  uno; los que no entran pasan a una línea más abajo. También el VFO B de OmniRig cuando el
  archivo de la radio lo lee, y en Thetis o ExpertSDR, el A y el B de cada receptor.
- **El SPLIT es un botón.** Un clic pone la radio en split, transmitiendo en el otro VFO en el
  mismo modo, y otro clic lo termina y vuelve al VFO A. El VFO B (o el slice de TX, en una Flex por
  TCI) queda arriba de donde escuchás, lo mismo que con un spot que dice «UP» solo: 1 kHz en CW,
  RTTY y digital, y 5 kHz en fonía, o lo que digan las opciones de Configuración → Radio. Si
  subir se sale de la banda, baja. Al lado del botón dice cuánto transmite respecto de donde
  escucha: **▲2.5** arriba, **▼3.0** abajo, **±0.0** igual.
  Por Hamlib y por flrig, el VFO B toma el modo del A cada vez que DX Agent pone la radio en split
  (el botón o el split de un spot). Antes, por Hamlib el B quedaba en el último modo que tenía, y
  una IC-9100 podía escuchar en CW y transmitir en USB. En split, la línea del VFO B tiene **su
  lista de modo**, para transmitir en otro si hace falta. No tiene banda: el B va en la banda del A.
- **La rueda del mouse sobre una cifra de la frecuencia de TX** la mueve en esa cifra: sobre la de
  los kHz, de a 1 kHz; sobre la de los cientos de Hz, de a 100 Hz. Arriba suma, y siempre dentro de
  la banda. DX Agent la escribe en la radio y así sabe siempre dónde transmitís. Por flrig, para
  escribir el B la radio pasa un instante al B y vuelve al A; por TCI, con una Flex por AetherSDR,
  va solo `vfo:N,1` y AetherSDR mueve el slice que abrió para transmitir.

  **La rueda sobre una cifra de la frecuencia grande**, donde escuchás, la mueve igual, sin tocar
  el split y, en split, dentro de la banda.
- **Con AetherSDR, cada uno de los otros slices tiene sus controles** en su recuadro: la rueda sobre
  sus cifras y las listas de banda y de modo. Cambian solo ese slice, no es un Sintonizar: el
  split, el formulario y el slice que sigue DX Agent quedan como estaban. El slice de TX del split
  tiene la rueda, dentro de la banda, y el modo, pero no la banda. Debajo de la lista y del mapa,
  los recuadros comparten columnas (letra, frecuencia, banda, modo, S-meter y al final TX y SPLIT;
  la frecuencia grande sin el MHz), así que uno arriba del otro quedan alineados. En la vista Log,
  las listas de banda y modo de cada slice quedan debajo de las del recuadro grande.
- **El S-meter** se muestra por TCI y Hamlib como lo informa el programa: una barra al lado de la
  frecuencia con su lectura (S7, S9+20), verde hasta S9 y roja arriba, y una chica en cada uno de
  los otros recuadros. OmniRig no lo lee.

  Por Hamlib se lee solo el VFO actual y nunca se cambia de VFO para consultarlo. En split se lee
  además la frecuencia del otro VFO, la de transmisión, solo en una radio que la informa sin
  cambiar de VFO, como una TS-590, y así sigue a la perilla. Una IC-9100 no tiene cómo decirla sin
  pasarse al VFO B: Hamlib la cambia de VFO y la vuelve, y leída a cada rato la radio saltaba de A
  a B todo el tiempo. flrig tampoco la lee. Ahí la frecuencia de TX es la que puso DX Agent (el
  botón SPLIT, la rueda, el split de un spot), y moverla con la perilla de la radio no se ve.
  Fuera de split el otro muestra la última frecuencia observada, que puede estar desactualizada.

  Una Kenwood puede tardar varios segundos en contestar cuando Hamlib le repite una pregunta que
  no respondió. Si rigctld se demora así con la radio leyéndose, queda la última lectura hasta 15
  segundos y DX Agent se vuelve a conectar enseguida, así que la frecuencia no desaparece de la
  pantalla. Pasado ese tiempo, la radio figura sin leer. Sintonizar o cambiar de VFO por Hamlib
  espera hasta 8 segundos la respuesta.

  Se avisa si se desconoce la frecuencia de TX en split, y se muestra **PTT?** si se desconoce el
  estado de transmisión.
- **Un clic en el otro VFO** pasa la radio a ese VFO por Hamlib, OmniRig o flrig, con su guard
  prendido, cuando lo admiten, previa comprobación del PTT. En split por Hamlib o flrig, la línea
  del VFO B tiene su lista de modo en lugar del clic.
- **Las listas de banda y modo** también comprueban el PTT: una banda vuelve a su última
  frecuencia y modo (`data/radio-bands.json`), o a un valor apropiado por defecto, y un modo
  conserva la frecuencia.
- Escribir la frecuencia deja de seguir la radio hasta la próxima estación. Elegir un modo deja de
  seguir solo el modo de la radio, y la frecuencia la sigue igual. La fecha y la hora siguen al
  reloj, en azul, hasta que las escribas, así el QSO queda con la hora en que lo guardás.
  **Ahora** las vuelve a poner en hora y toma otra vez la frecuencia y el modo de la radio.
- **Un indicativo escrito a mano**: cuando dejás de escribir aparece su estación en el tab
  **Acciones** del costado, debajo de los filtros (callbook, cuadro de trabajadas, QSOs
  anteriores), y se va lo que DX Agent había llenado para la anterior (nombre, QTH, grid,
  referencias); lo que escribiste vos queda. **Esc** en el indicativo lo borra, y con él lo que DX
  Agent había llenado para esa estación.
- **Guardar QSO** lo guarda y dice qué te suma («te suma: banda
  nueva»), según tu log antes de ese QSO. Guardado, el formulario queda vacío para el próximo, con
  el cursor otra vez en el indicativo: se limpian el indicativo y los reportes, que vuelven a los
  del modo (599 o 59), y la hora vuelve al reloj; la frecuencia y el modo quedan.
- **Último QSO**, al final de la línea del formulario, dice el que acabás de guardar, y su **✎** lo
  abre en el formulario para corregirlo, estés donde estés. En la lista y en el mapa, arriba de
  **Cargar un QSO**, la solapa **Últimos QSOs** despliega los últimos QSOs del log en el que estás
  cargando (con varios indicativos, el de **Estación** en el formulario; elegir otro muestra los
  de ese), cinco por defecto, y el selector de al lado elige cuántos, hasta ocho. Cada uno va con
  su **✎**, que lo abre en el formulario, y su **✕**, que lo borra con la misma confirmación que en
  la vista Log. El navegador recuerda si la dejaste abierta y cuántos elegiste.

  Su mitad derecha, **Con**, muestra tus QSOs con la estación del formulario, los más nuevos
  primero, tantos como diga el selector. Arriba dice cuántos QSOs hay y cuántos confirmados, y las
  bandas en que la trabajaste, llenas las confirmadas. Cada QSO va con sus reportes, dónde está
  confirmado (**LoTW**, **QSL** en papel, **eQSL**: verde confirmado, punteado enviado) y su **✎**.
  **y N más** abre la vista Log con todos los QSOs de ese indicativo, sin filtros. Una estación que
  nunca trabajaste dice **Nuevo**. Con la consola angosta las dos mitades van una debajo de la
  otra.
- **Controles**, al lado de **Últimos QSOs**, despliega los controles de recepción de la radio
  activa, como el panel Controles de la ventana de escritorio: el filtro dibujado como en la radio
  (arrastrando un borde, con la rueda o con las flechas lo abrís y lo cerrás, o elegís uno de los
  anchos del modo), el volumen, el
  balance (con marca en el medio y doble clic para centrarlo) y el silencio, el AGC y su umbral, el squelch y su nivel, el RIT y el XIT con su
  desplazamiento (el **0** lo vuelve a cero), NB, NR, ANF, el bloqueo del VFO, el modo y la antena.
  Andan por TCI y por Hamlib (rigctld): lo que tu radio no permite mover por CAT queda en gris, y al
  pasar el mouse dice por qué. Por TCI cada cambio llega solo; por Hamlib, DX Agent pregunta los
  valores cada 10 segundos mientras están abiertos, porque cada pregunta ocupa la línea CAT. Lo que
  movés sale cuando soltás el control. Desde otra PC piden el PIN de la estación, como el resto de
  la radio. En Clásico el navegador recuerda si los dejaste abiertos. En el aspecto Transceptor la barra de
  arriba tiene dos pestañas, **Cargar un QSO** y **Controles**, que se alternan en el lugar de la
  consola: así los controles no le suman alto y la lista no pierde filas. El formulario se pliega
  mientras los usás y vuelve al cerrarlos; si la radio se desconecta, los controles se van y el
  formulario vuelve solo. Al recargar la página vuelve la pestaña del formulario.
- Cada QSO lleva lo que agrega un logger: DXCC, país, zonas CQ e ITU, continente (cty.csv; la
  zona ITU, del locator si el país tiene varias), tu grid y tu indicativo.
- **Super Check Partial**, en el formulario de la consola: mientras escribís el indicativo aparecen
  arriba los que coinciden, sobre las últimas filas de la lista, sin una ventana aparte. Van
  primero los que están en el aire: el spoteado en la frecuencia del formulario (a 3 kHz o menos,
  con un punto verde), después los de esa banda y después los de otras bandas, todos con un spot
  de los últimos 15 minutos del cluster, la RBN o WSJT-X.
- Después siguen los de tu log, marcados **trabajado**, también si están en el aire, y al final los
  del MASTER.SCP, marcados **SCP**, también si están en el aire. Los que están en los dos llevan
  las dos marcas.
- Cada uno lleva a la izquierda el color de lo que te suma en esa banda y ese modo, como en la
  lista; un ATNO, en rojo.
- Con el indicativo vacío muestra **En tu frecuencia:** la estación spoteada donde está la radio. Si
  en tu frecuencia hay una sola que empieza con lo que escribiste, el resto aparece en gris dentro
  del campo y **Tab** lo completa. **Alt+1** a **Alt+9** eligen las otras, y también se eligen con
  un clic. Un `?` vale por cualquier letra (`9X?KM`).
- **¿Quisiste decir?** aparece cuando hay alguien en esa banda a una letra de lo que escribiste
  (`9X5KN` con `9X5KM` spoteada). Solo pregunta por un indicativo completo escrito a mano: no por
  uno elegido de la lista o del mapa, no mientras lo que escribís sigue en otros indicativos, y no
  si lo que escribiste está spoteado en esa banda. Un indicativo que existe, en el MASTER.SCP o en
  tu log, solo lo muestra para una estación a una letra en tu frecuencia.
- Si lo que escribiste no aparece en ningún lado, lo dice: «no visto: ni en el aire, ni en tu log,
  ni en Super Check Partial». Un indicativo completo que existe, en el MASTER.SCP, en tu log o
  spoteado, como `K1TTT`, se pone verde en el campo.
- **El MASTER.SCP** (https://www.supercheckpartial.com/, el que usan los programas de concurso) se
  baja a `data/MASTER.SCP` y se baja de nuevo cuando tiene un mes, solo con el logbook de DX Agent
  (`log_source = "logbook"`). Sin él siguen las sugerencias del aire y de tu log.
- **Configuración → Log → Super Check Partial** elige qué sugiere:

  - **Spoteados**, **Trabajados** (tu log) y **Super Check Partial**. Para dejar solo el SCP,
    destildá los otros dos.
  - Los modos cuyos spots cuentan como en el aire. Sin **Digitales**, FT8 y FT4 no llenan la lista.
  - Cuántos minutos cuenta un spot como en el aire (15).
  - Qué tan cerca es «en tu frecuencia» (± 3 kHz).
  - Cuántos spoteados muestra como máximo: 5, para que la lista no se haga larga, y primero el de
    tu frecuencia.
  - Si completa con **Tab** y muestra **¿Quisiste decir?**.

  Ahí mismo dice cuántos indicativos tiene el archivo, su versión y cuándo se bajó, y **Actualizar
  ahora** lo vuelve a bajar en el momento. Desactivado, los formularios no sugieren nada y el
  archivo no se baja.
- **Esc** en el indicativo, o **Alt+W** en el formulario (el de N1MM para limpiar), borran el
  indicativo y lo que se completó para esa estación. **Ctrl+W** también, donde el navegador lo deja:
  Chrome y Edge lo usan para cerrar la pestaña y no dejan que una página lo tome. Por eso, con un
  indicativo tipeado a mano y sin guardar, el navegador pregunta antes de cerrar o recargar la
  página.
- **La vista Log**, al lado de Lista y Mapa: tu log, con la consola debajo como debajo de la lista,
  lo más nuevo primero, de a 100, con búsqueda por indicativo (con texto en el cuadro aparece una
  **×** adentro: un clic lo vacía y vuelve el log entero, sin Enter); con Todos, la de cada indicativo.
  Mientras se ve, el botón **Lista** cuenta los spots que toma la lista, en el color del más
  buscado, hasta que volvés.
- Ahí no aparecen los filtros de las alertas: los del log están en el tab **Acciones** del costado,
  uno debajo del otro bajo FILTROS. **Banda** trae las que hay en tu log. **Modo** trae CW, Fonía,
  Digitales, FT8, FT4 y RTTY. **País y fecha** acepta una parte del nombre como lo escribe el log o
  un prefijo (`LU`, `VP8`, `3Y`, `LU5`, por el DXCC del QSO según cty.csv), y un desde y un hasta.
- **Confirmaciones** tiene cuatro grupos. LoTW: confirmados, la última bajada, subidos sin confirmar
  y sin subir. Club Log: subidos, a subir de nuevo, rechazados y sin subir. QSL papel: recibida,
  enviada sin recibir y ninguna, según `QSL_RCVD` y `QSL_SENT`, salvo que su `_VIA` diga `E`,
  electrónica. **DXCC** tiene **País nuevo sin confirmar**: los QSOs trabajados y sin confirmar de
  un país donde no tenés ninguno confirmado, los que te sumarían un país si te los confirman.
  Cuenta las confirmaciones de todos tus indicativos juntos, como el DXCC.
- Son botones como los de la lista, agrupados con su nombre (BANDA, MODO, PAÍS, FECHA, LOTW, CLUB
  LOG, QSL PAPEL). Un clic elige una opción y otro clic en la misma la saca. Cada una dice cuántos
  QSOs mostraría con la búsqueda y los otros filtros como están; con 20 m elegido, los modos dicen
  cuántos en 20 m.
- Una tira de íconos a la derecha del tab lleva a cada parte: subir y bajar, QSL en papel,
  Duplicados, Banda, Modo, País y fecha, Confirmaciones y la estación, con un punto en las que
  tienen un filtro puesto.
- Cada parte se pliega con un clic en su título, y otro clic la abre: **La estación** (los QSOs
  anteriores de la estación del formulario), **Subir y bajar**, **QSL en papel**, **Filtros**,
  **Confirmaciones** y **Duplicados**. Plegada queda solo su título, con la flechita girada. La
  primera vez Duplicados arranca plegado y las otras cinco abiertas; de ahí en más el navegador
  recuerda cómo las dejaste y vuelven así al recargar. Los íconos de la tira de la derecha abren la
  parte a la que llevan si estaba plegada, la traen a la vista y dejan el foco en ella, así que
  seguís con Tab desde ahí.
- Tu log se tiene en memoria y se pone al día solo con lo que cambió, así que filtrar y ordenar no
  lo vuelven a leer entero. Los filtros se combinan con la búsqueda y el orden, el que está puesto
  se resalta, **Limpiar filtros** los saca y no se guardan al recargar.
- Un clic en el encabezado de una columna ordena todo el log por ella; otra vez, al revés, y una
  tercera vuelve a lo más nuevo primero. Los QSOs sin valor ahí van al final, y el orden se
  recuerda.
- **Cada subida o bajada** se ve en un recuadro arriba del log mientras corre: en qué paso está, una
  barra que se mueve y cuánto lleva. Después va en verde o rojo con cómo terminó. El verde se va
  solo al minuto, no mientras tenés el mouse encima sino unos segundos después de sacarlo, y el
  rojo queda hasta que lo cerrás. Las columnas LoTW y CL del log muestran lo que marcó.
- **Un clic en la fila** la abre en el lugar, sobre la fila, con los campos del formulario para
  corregirlo ahí mismo y **Borrar**, sin pasar por la consola ni cambiar de pestaña. Enter guarda;
  Escape o un clic afuera lo deja como estaba.
- Lo que el log no tiene del nombre, QTH o grid se completa desde el callbook del indicativo
  (QRZ.com, HamQTH…), marcado, y se guarda recién con **Guardar cambios**. Si cambiás el indicativo,
  lo que completó para el anterior se va y se le pide al nuevo.
- **✎** edita un QSO en el formulario de la consola, con sus detalles abiertos; **Guardar cambios**
  lo guarda y **Cancelar** lo deja como estaba. Solo cambia lo que muestra el formulario, todos los
  demás campos quedan, y lo que era queda guardado en el logbook (tabla `edited`). Cambiar el
  indicativo, la hora, la banda o el modo de un QSO ya subido lo marca para subirlo otra vez: Club
  Log y QRZ.com con `M`, y LoTW con `N`, que lo toma como un QSO nuevo y deja el viejo ahí. **✕**
  borra un QSO cuando confirmás; queda guardado aparte en el logbook (tabla `deleted`) y no se borra
  de LoTW, QRZ.com ni Club Log.
- Los dos formularios, el de la fila y el de la consola, muestran **RX kHz** (donde escuchaste) y
  **TX kHz** (donde transmitiste). En un QSO sin split son la misma frecuencia, y si corregís una,
  la otra la sigue. Con dos frecuencias distintas el QSO queda en split (`FREQ_RX`, y `BAND_RX` si es otra
  banda); con la RX vacía o igual a la TX, queda sin split.
- Los botones de subir y bajar, con **Importar QSOs…**, en el tab **Acciones** del costado (Subir y bajar), aparecen solo para lo que está configurado: **Subir a LoTW** con TQSL instalado, **Bajar de LoTW** con el usuario y la contraseña de LoTW, **Subir a Club Log** con tu email y la contraseña de aplicación de Club Log, **Subir a QRZ** y **Bajar de QRZ** con la clave de la API del logbook de QRZ.com. Si la página no puede leer su estado (el log ocupado con una importación), lo vuelve a pedir a los pocos segundos.
- **Duplicados**, también en el tab Acciones, lista los QSOs que el log tiene más de una vez: el
  mismo indicativo, minuto y banda. Viene apagada: se prende en Configuración → Log → **La vista
  Log** (`[logbook] dups`), y apagada la vista no muestra ni la parte ni su ícono. Está cerrado
  hasta que lo abrís con un clic en su título (el
  ícono y la flechita), para que no ocupe lugar en el panel. Los que además comparten el modo son el
  mismo QSO guardado dos veces (el logger lo cargó dos veces, o el archivo venía con los dos) y
  quedan marcados, con cuántas veces está cargado al lado de la estación; en otro modo, a la misma
  hora, son dos QSOs, como una DXpedición trabajada en SSB y en CW. El **✕** borra el que elijas:
  pide la misma confirmación que el ✕ de la fila y lo guarda en la tabla `deleted`. Al lado del
  conteo, **Reparar todos** hace eso mismo de una vez: en cada grupo queda uno, el más completo (o el
  que ya está subido a LoTW, Club Log o QRZ, para no mandarlo de nuevo) y los demás se borran, también
  guardados aparte; antes dice cuántos van a ser. Un concurso llama duplicado a otra cosa (la misma
  estación en la misma banda y modo durante todo el concurso), y el logbook no la usa para nada.
- **Subir a LoTW**, en el tab Acciones del costado, con cuántos QSOs todavía no están ahí
  (`LOTW_QSL_SENT` no es `Y`): DX Agent los escribe en un archivo y corre **TQSL** con él
  (`tqsl -q -d -u -a compliant -l <ubicación>`), que los firma con tu certificado y los sube;
  los que TQSL ya había subido se saltean. Cuando TQSL dice que LoTW los tiene, quedan marcados
  `LOTW_QSL_SENT = Y` con la fecha. Hace falta TQSL instalado, con tu certificado y una ubicación
  de estación (Station Location) por indicativo: Configuración → Log → **Ubicación de estación**
  (automática: la única que TQSL tiene para ese indicativo; con dos o más, elegila). La frase de
  tu certificado la guarda TQSL; DX Agent nunca la ve.
- **Bajar de LoTW:** tus confirmaciones nuevas de LoTW en ese momento (lo que LoTW recibió desde
  la última descarga), cada una marcada en su QSO (`LOTW_QSL_RCVD = Y`, `LOTW_QSLRDATE`): el QSO
  con el mismo indicativo, minuto y banda en el logbook del indicativo con que se hizo. Debajo
  de cómo terminó, **Confirmaron:** las estaciones (indicativo, banda y modo, por indicativo y
  después por banda; las primeras 40, y cuántas más), y **Verlos en el log** deja en la vista Log todos los QSOs que confirmó (el
  filtro LoTW → última bajada; cada logbook los recuerda, así que sigue después de reiniciar, y
  una bajada sin nada nuevo no lo cambia). Necesita LoTW activado, con su contraseña
  (Configuración → LoTW).
- **Subir a Club Log**, con cuántos QSOs todavía no están ahí (`CLUBLOG_QSO_UPLOAD_STATUS` no es
  `Y`): los QSOs de cada indicativo al log de ese indicativo en tu cuenta de Club Log, con tu
  email de Club Log y una **contraseña de aplicación** (Club Log → Settings → App Passwords; no
  es tu contraseña de Club Log), en Configuración → Log; la contraseña se guarda cifrada en
  `data/clublog.secret`. Un QSO va con realtime.php de Club Log, varios en un solo putlogs.php.
  Club Log le dio a DX Agent su clave de API con condiciones que DX Agent cumple:

  - solo manda cuando apretás el botón (o, si prendés la subida en vivo, de los QSOs que
    guardás), un pedido a la vez y como mucho uno por minuto; un segundo indicativo espera su
    minuto;
  - un QSO que Club Log rechaza queda marcado como rechazado (**✗** en la columna CL, con el motivo)
    y no se manda de nuevo hasta que lo edites;
  - un login que Club Log rechaza frena todas las subidas hasta que cambies el email o la
    contraseña;
  - con la clave no se consulta ni se baja nada.

  La clave nunca está en el código: los paquetes la llevan compilada. Si lo corrés desde el código,
  poné tu propia clave de aplicación en `data/clublog-app.key`. Club Log no
  tiene confirmaciones para bajar.

  **Subida en vivo** (Configuración → Log → Club Log, casilla *Subir cada QSO nuevo al guardarlo*;
  `[clublog] auto`, apagada por defecto, #257). Con la casilla prendida, cada QSO que guardás en el
  logbook, tecleado en el panel o recibido por UDP de WSJT-X, N1MM o DXLog.net, sale solo a Club
  Log y aparece en tu Live Stream, si lo activaste en Club Log. Respeta el pedido por minuto: el
  QSO más nuevo va solo con realtime.php, y los que se juntaron mientras tanto van todos juntos en
  el pedido siguiente con putlogs.php (realtime.php es para QSOs sueltos y putlogs.php para
  lotes). Si Club Log rechaza un lote, lo manda de a uno hasta marcar el QSO culpable. Sin
  conexión, los QSOs quedan pendientes (el botón los sube) y vuelve a intentar a los cinco minutos.
  Solo suben así los QSOs guardados desde que arrancó el programa: lo que ya estaba pendiente y los
  QSOs que editás se suben con el botón. Una contraseña rechazada frena la subida en vivo hasta que
  la cambies. El resultado de cada envío aparece en la línea de estado del botón.
- **Subir a QRZ** y **Bajar de QRZ**, con cuántos QSOs todavía no están en tu logbook de QRZ
  (`QRZCOM_QSO_UPLOAD_STATUS` no es `Y`).
- QRZ usa una **API key por logbook** (QRZ → Logbook → API key, con la forma `ABCD-0A0B-1C1D-2E2F`;
  los guiones se pueden omitir), no tu usuario ni tu contraseña. La ponés en Configuración → Log,
  una por indicativo, y se guarda cifrada en `data/qrzlog-<INDICATIVO>.secret`: nunca en
  `config.toml` ni en el código, y se manda solo a logbook.qrz.com.
- **Subir a QRZ** manda los QSOs que faltan de a uno, con un INSERT y un segundo entre cada uno,
  así que la primera subida de un log grande tarda. Cada uno queda con
  `QRZCOM_QSO_UPLOAD_STATUS = Y`, la fecha y el `logid` de QRZ (`APP_QRZLOG_LOGID`). Uno que QRZ
  rechaza, por ejemplo por una fecha fuera del rango del logbook, queda marcado con el motivo y no
  se manda de nuevo hasta que lo edites.
- **Bajar de QRZ** trae lo que cambió en QRZ desde la última bajada, en páginas de 250, y marca
  cada QSO (`QRZCOM_QSO_DOWNLOAD_STATUS`, la fecha y el `logid`, y `QSL_RCVD` en los que QRZ tiene
  confirmados).
- Las dos necesitan que la cuenta de ese indicativo tenga una **suscripción de QRZ activa** (XML
  Logbook Data o superior). Sin ella la API contesta que la key no está autorizada y DX Agent frena
  ese indicativo, con el botón diciendo por qué, hasta que cambies la key.
- **Probar**, en Configuración → Log, hace un solo pedido (`STATUS`, que no cambia nada) y dice si
  la key sirve.
- Las subidas y la bajada corren en segundo plano, cada una en su recuadro debajo de los botones.
  Antes de subir, DX Agent dice cuántos QSOs de cada indicativo van a ir.
- **Marcar como subidos**, en la barra de la vista Log, para un log que esos servicios ya tienen.
  Viene apagada: se prende en Configuración → Log → **La vista Log** (`[logbook] mark_uploaded`), y
  apagada la barra y las casillas de las filas no se muestran.
  La casilla de cada fila elige QSOs y la del encabezado elige los de la página; cuando la búsqueda
  y los filtros listan más que una página, **Tildar los N que filtran** los elige todos. Con algo
  tildado, **LoTW**, **Club Log** y **QRZ.com** los marcan como subidos sin mandar nada: solo cambia
  el estado de cada QSO, y lo que ese servicio había rechazado de uno se borra porque ahora lo tiene.
  Te pregunta primero, diciendo cuántos son.
- **Una estación clickeada en la vista Log** se abre en el tab Acciones, no en el tab Estación (el
  formulario queda como está, arriba de la lista): debajo de los filtros, el QSO clickeado con un botón **Editar
  este QSO**, lo que dicen tus callbooks de la estación, las bandas y modos en que la trabajaste
  y confirmaste (el cuadro del tab Estación, con su detalle en cada celda) y tus QSOs con ella.
  La estación del formulario se muestra ahí de la misma forma, sin el nombre, QTH y grid que ya
  están en el formulario: solo de qué callbook vinieron (y QSL via, LoTW y eQSL si los dice).
- **Callbooks** (Configuración → Log): el nombre, QTH y grid de una estación desde **QRZ.com**,
  **HamQTH** o **QRZCQ**, cada uno con tu propia cuenta. Los usuarios van en `config.toml`
  (`[callbook]`) y las contraseñas cifradas en `data/qrz.secret`, `data/hamqth.secret` y
  `data/qrzcq.secret`.
- Los datos completos de QRZ.com necesitan su suscripción XML Logbook Data; sin ella, algunos
  campos, y DX Agent dice «datos limitados». La API de QRZCQ necesita una cuenta Premium; la de
  HamQTH es gratis.
- Se consultan en ese orden, o con el de **Consultar primero** antes que los otros (HamQTH, por
  ejemplo, sin suscripción a QRZ.com: `first = "hamqth"` en `[callbook]`), y contesta el primero
  que conoce el indicativo. Lo que le falte a su respuesta, como el QTH o el grid de QRZ.com sin
  suscripción, lo completan los siguientes.
- Se consultan cuando elegís una estación o la clickeás en la vista Log, una vez por indicativo
  mientras DX Agent está abierto, en memoria y nunca en disco. También los consulta **Completar con
  el callbook** en la vista Log, uno por indicativo y con una pausa entre consultas. Su nombre, QTH y grid llenan los del
  formulario que estén vacíos, y el grid de 4 caracteres de un spot pasa a ser el de 6 del callbook
  cuando coinciden; el recuadro dice de qué callbook vino.
Al editar un QSO
  también: solo sus campos vacíos, resaltados y avisados, y se guardan con Guardar cambios. Una sesión se usa
  hasta que el servicio la termina, después se hace un login de nuevo; un login que un callbook
  rechaza no se vuelve a intentar hasta que cambies ese usuario o contraseña.
- **Backups:** el logbook entero como ADIF, comprimido, en
  `data/backups/log-<INDICATIVO>-<fecha>.zip`: una vez por día, antes de cada importación y antes
  de mover QSOs; se guardan los últimos 10. Restaurar uno es importarlo. En Configuración → Log →
  Backups se eligen la **carpeta** (**Buscar…**, o los botones **OneDrive**, **Google Drive**,
  **Dropbox** que aparecen si están en la PC: una carpeta "DX Agent" adentro), **cada cuántas
  horas** (0 = solo antes de importar) y **cuántos guardar** por indicativo. Para tenerlos en la
  nube, una carpeta de OneDrive, Google Drive o Dropbox: su programa sube lo que se guarda ahí
  (DX Agent no se conecta a ningún servicio). Una carpeta nueva recibe un backup en pocos
  minutos; si no se puede escribir (la unidad no está), el backup va a `data/backups`. **Hacer
  backup ahora** hace uno de cada indicativo en la carpeta guardada.
- **CW con WinKey** (Configuración → Radio → **CW con WinKey**, apagado de fábrica): un WinKeyer de
  K1EL (WK2 o WK3) en un puerto serie manipula la radio en CW.
- En la consola, en una columna a su derecha, hay un botón por mensaje: de fábrica **CQ** (`CQ DE
  {MYCALL} K`), **5NN** (`{CALL} 5NN`), **TU** y **73**, en **F1** a **F4**. `{MYCALL}` es el
  indicativo con que trabajás, el del formulario, y `{CALL}` la estación del formulario. Un mensaje
  con `{CALL}` y el formulario sin indicativo no se manda.
- El atajo de cada mensaje lo manda en la lista, el mapa o la vista Log, también mientras escribís
  en el formulario. **Parar**, o **Esc** en la consola o mientras algo está saliendo, corta
  enseguida lo que está mandando y lo que espera.
- **El botón del mensaje que está saliendo queda encendido**, en el color de acento, hasta que el
  WinKey avisa que terminó: el que apretaste, y el que se encoló detrás si apretaste otro, en esta
  pantalla o en otra.
- Debajo de los botones se ve el mensaje que está saliendo, ya con el indicativo puesto («9X5KM
  5NN»), y cada letra se pinta a medida que el WinKey la manipula, por su eco en el puerto serie. Al
  terminar queda un momento y se va. Un WinKey que no devuelve el eco muestra el mensaje entero y se
  va al tiempo que tarda a su velocidad.
- **La velocidad** se cambia ahí mismo: **−** y **+** al lado de los WPM la bajan o la suben de a 1,
  y **AvPág** y **RePág** con el cursor en el formulario, de a 2, como en N1MM. El WinKey la toma en
  el acto, también en medio de un mensaje, y queda guardada en `config.toml` (`cw.wpm`) sin
  reiniciar nada.
- Los mensajes se editan ahí: hasta 12, con nombre, texto y atajo, **F1** a **F10** o ninguno, y
  cada atajo en un solo mensaje; uno nuevo toma el primero libre. Ahí mismo van el puerto y la
  velocidad, de 5 a 60 WPM, y **Probar** abre el puerto y dice el firmware del WinKey.
- Solo se manda lo que tiene el CW: letras, números y `/ ? . , = + -`. El puerto se abre con el
  primer mensaje y queda abierto, porque abrirlo puede reiniciar un WinKey, hasta que se guarda la
  Configuración o se cierra DX Agent, que lo devuelven a su paleta.
- En `config.toml`: `[cw]` (`enabled`, `port`, `wpm`, `messages`, `esm`).
- **ESM** (*Enter Sends Message*, como en N1MM; apagado de fábrica). Se prende con el botón **ESM**
  de la columna del WinKey, al lado de los WPM, con Configuración → Radio → **CW con WinKey**, o
  escribiendo **ESMON** en el indicativo y **Enter**, y se apaga con **ESMOF** de la misma forma; el
  campo queda vacío. Queda guardado en `config.toml` (`cw.esm`), sin reiniciar nada, y lo siguen
  todos los dashboards abiertos.
- Prendido, **Enter** en el formulario hace lo que toca según dónde está el cursor. Sin indicativo
  manda **CQ**, el mensaje de **F1**. Con un indicativo manda el reporte, el de **F2**, de fábrica
  `{CALL} 5NN`, y el cursor pasa a **RST recibido** con el 599 del modo seleccionado; en un contest
  el reporte es siempre ese, y si te dan otro, se escribe encima.
- En **RST recibido**, si lo borrás, **Enter** manda **?** para que lo repitan y el cursor se queda.
  Con el reporte puesto, **Enter**, o **F3** desde cualquier lado con un indicativo cargado, guarda
  el QSO igual que **Guardar QSO**, con los mismos campos y controles, y recién entonces manda TU,
  el de **F3**. El formulario queda limpio y el cursor en el indicativo para el próximo, sin esperar
  a que termine el CW.
- Si el QSO no se puede guardar, no sale TU y el error es el de siempre. Si el reporte no salió,
  porque no hay WinKey, el cursor no se mueve. Al lado del botón dice qué va a hacer Enter en el
  campo donde estás: «↵ CQ», «↵ 5NN», «↵ ?», «↵ TU + log».
- Editando un QSO del log, Enter guarda como siempre, y con ESM apagado nada cambia. Los textos son
  los de los mensajes en **F1**, **F2** y **F3**, así que para prenderlo tiene que haber un mensaje
  en cada uno.
- **QSY desde el indicativo**, como en N1MM: una frecuencia en kHz escrita en el indicativo y **Enter**
  (`14025`, `7012.5`, `3525,2`) sintoniza ahí la radio activa, con el modo que ya tiene, y el campo
  queda vacío; no se guarda ni se manda nada, con ESM o sin él.
- **Keyer externo**, el CW / Voice Keyer compañero, un programa aparte. En Configuración → Radio →
  **Quién manda el CW** se elige entre el WinKey de DX Agent, el keyer externo y **Ninguno**. Con el
  externo, la caja del WinKey no se dibuja y sus atajos **F1** a **F10** no mandan nada: el CW lo
  manda el keyer. En el lugar de esa caja, en la consola del Log, queda el botón **Abrir el keyer**,
  que lo abre o trae su ventana al frente; **Alt+K** hace lo mismo desde cualquier vista. Con
  **Ninguno** el CW no lo manda ninguno de los dos, la consola no muestra ninguna de las dos cajas y
  la Configuración ni busca los puertos serie: esos se buscan solo con el WinKey elegido.
- Abrirlo dos veces no deja dos: el keyer ya resuelve la instancia única, y el segundo proceso le
  pide al primero que se muestre. El aviso de arriba a la derecha dice si lo abrió o si solo lo
  trajo al frente, y cuando no puede, por qué: no encuentra el programa, se cerró al arrancar, o no
  contestó. Cerrado, lo abre DX Agent en un proceso propio, que sigue abierto cuando DX Agent se
  cierra, y espera hasta 20 s a que conteste; mientras espera, el panel sigue andando.
- La estación que elegís en la lista o en el mapa le llega al keyer, si está abierto: el indicativo
  pasa a su panel del QSO, con el nombre y el QTH de tus callbooks y la grilla del spot, y el panel
  se pone en CW o en voz según el modo. Solo se mandan las estaciones de CW o SSB; una de datos no
  va. Mientras el keyer transmite no se toca nada, y el nombre o el QTH que escribiste a mano no se
  pisan. Si el keyer no tiene radio sintonizada, el QSO toma la frecuencia de la estación elegida y
  la grilla va al ADIF. Al revés también anda, si el keyer está conectado a DX Agent: la estación que
  elegís o cargás ahí aparece en el panel como si la hubieras elegido vos, con la fila marcada y el
  mapa en ella; la que DX Agent acaba de mandarle no vuelve, para que no rebote entre los dos.
- El botón no aparece desde otro equipo de la red, igual que el Tune y el CW: el keyer corre en la
  PC de la estación. El paquete de Windows ya lo trae en `keyer/`, así que no hay nada que instalar
  aparte: el botón lo abre de ahí. En `config.toml` está en `[keyer]`: `use` (`winkey`, `external`
  o `none`), `port`, que es 8074 y solo en 127.0.0.1, y `command`, la ruta del programa. De
  fábrica es `keyer/CW-Voice-Keyer.exe`, contada desde la carpeta de DX Agent, que es donde el
  paquete lo deja y así sigue andando si movés la carpeta. Vacía o con esa ruta de fábrica, DX Agent
  lo busca entre `CW-Voice-Keyer.exe`, `cw_keyer_tci.exe` y `cw_keyer_tci.py` en su carpeta y en
  `keyer/`, y un `.py` lo corre con su propio `.venv` o con el de DX Agent. Si corrés DX Agent desde
  el código fuente, que no tiene `keyer/`, también lo busca en la carpeta de `DXAGENT_KEYER_DIR` y en
  el `dist/` del keyer al lado (`../cw-voice-keyer-tci/dist`), los mismos lugares de donde lo toma el
  paquete. Una ruta tuya se usa tal cual: si no está, el aviso la nombra. El keyer ya tiene guardados la
  dirección y el token de DX Agent, así que se conecta solo.

### Dos copias de DX Agent con el mismo log

Dos PC con DX Agent pueden llevar el mismo log: la de la oficina, que opera la estación de casa a
distancia, y la notebook de casa. Lo que cargás, editás o borrás en una llega a la otra, y al revés,
sin duplicar nada. Es parte del logbook de DX Agent: con un ADIF o con LoTW como log no
hay nada que sincronizar, y la tarjeta lo dice. Se configura en Configuración → Log → **Otra copia de
DX Agent**, y hay dos caminos, que se pueden usar juntos.

#### Por la red: una copia llama a la otra

Anda cuando las dos PC se ven: en la misma red, en Tailscale o en una VPN (Radmin, Hamachi,
WireGuard). Una copia llama y la otra contesta.

La **copia que contesta**, la que queda prendida, necesita tres cosas:

- **API para otros programas** prendida, en Configuración → Otros.
- **Red local** prendida, en la tarjeta del panel (el interruptor de arriba). Así la otra PC puede
  llegar; el panel sigue sin contraseña, y por eso esto es solo para tu red (ver **Seguridad**).
- Un **token** de su pestaña API, con permiso de escritura (`write`). Su texto se ve una sola vez:
  copialo en ese momento.

En la **copia que llama**, en la misma tarjeta, van dos campos y un botón:

- **La dirección de la otra PC**, por ejemplo `http://192.168.1.20:8073`. Lo más estable es la IP
  reservada en el router, o el nombre corto de la PC si la red lo resuelve: `http://shack:8073`.
- **Token de la otra PC**: el que creaste allá. Queda cifrado en esta PC y solo viaja a la otra,
  cuando la llama.
- **Probar** dice qué PC contestó con ese nombre, su indicativo y cuántos cambios tiene tu log en su
  diario. Si contesta, ya está: la primera vuelta sale al minuto de abrir DX Agent, o enseguida con
  **Sincronizar ahora**.

Conviene que llame la que se mueve, la notebook, y que conteste la que queda prendida. Cuando la
notebook está afuera y no llega a la otra, el error lo ves en la notebook, que es donde estás; la que
contesta solo tiene que estar prendida.

**Con Tailscale** va la IP `100.x` que le da, o su nombre corto (el de MagicDNS, por ejemplo
`notebook`). El nombre completo, `notebook.tailnet-xxxx.ts.net`, no sirve: la otra PC contesta solo a
su nombre corto y a sus direcciones, y lo rechaza (es su defensa contra el DNS rebinding, ver
**Seguridad**). Las `100.x` cuentan como red propia, así que el token viaja por `http://` igual que en
la red local.

**El token viaja por `http://` solo a direcciones privadas**: las de tu red local, las `100.x` de
Tailscale y las de una VPN. Para cualquier otra dirección hace falta `https://`; si la dirección es
pública y la URL es `http://`, DX Agent no manda el token y lo dice, así que en un hotel o en un
evento no se le entrega a la red ajena.

#### Por la carpeta compartida

Anda cuando las dos PC están en redes distintas y no hay VPN: la oficina y la casa, cada una con su
internet. Las dos usan la misma carpeta de OneDrive, Google Drive o Dropbox, y no hace falta que estén
prendidas al mismo tiempo: una deja sus cambios y la otra los levanta cuando arranca.

- **Carpeta compartida**: la misma ruta en las dos PC. **Buscar…** la elige, y los botones
  **OneDrive**, **Google Drive** y **Dropbox** aparecen si esos programas están instalados: eligen una
  carpeta `DX Agent` adentro del servicio, y DX Agent la crea. No es la carpeta de los backups, aunque
  puede ser la misma: adentro arma la suya, `DX Agent sync`.
- **Mirar la carpeta cada**: los minutos entre una vuelta y la siguiente, 5 de fábrica (de 1 a 1440).
  Un cambio tuyo sale al minuto de hacerlo, sin esperar esa vuelta.

Con **Syncthing** también anda, con la misma carpeta sincronizada en las dos PC, pero Syncthing copia
de una a la otra: ahí las dos tienen que estar prendidas a la vez. Con OneDrive, Google Drive o
Dropbox la nube hace de buzón, y cada copia se pone al día sola cuando se prende.

#### Las dos cosas a la vez

Se pueden tener la carpeta y la dirección configuradas. Un cambio que llega por los dos lados se
aplica una sola vez: la segunda vez, el log ya lo tiene y no cambia nada.

#### Qué viaja

- Los QSOs nuevos, las ediciones y los borrados. Un QSO borrado en una copia se borra en la otra, y
  queda guardado aparte en el log de cada una, como cuando lo borrás a mano.
- Los campos que cambiaron, también los que marcan las subidas: `LOTW_QSL_SENT`,
  `CLUBLOG_QSO_UPLOAD_STATUS` y `QRZCOM_QSO_UPLOAD_STATUS`, con sus fechas. Lo que ya se subió en una
  copia no se ofrece de nuevo en la otra.
- Dos QSOs que son el mismo porque las dos copias importaron el mismo ADIF se reconocen y se juntan
  en uno, sin duplicar. Ver **La primera vez**.

#### Los conflictos: gana la última edición de cada campo

Si las dos editan el mismo QSO, no gana una copia entera: gana el último cambio de cada campo. Si en
la oficina le corregís el comentario y en casa le cambiás el RST recibido, el QSO queda con el
comentario de la oficina y con el RST de casa.

Mientras las dos PC tengan la hora más o menos bien, el orden es el real: queda la edición que se
hizo después. Una PC con la hora muy adelantada no se acepta (ver **Lo que hay que saber**).

#### Cuándo se sincroniza

- Al minuto de abrir DX Agent.
- Cada `copies_minutes` minutos, 5 de fábrica.
- Un minuto después de un cambio tuyo: un QSO cargado, una edición, un borrado. Diez QSOs seguidos
  salen en una sola vuelta, un minuto después del último.
- Cuando tocás **Sincronizar copias**, en Acciones de la vista Log, o **Sincronizar ahora** en la
  tarjeta de Configuración.
- Al cerrar DX Agent manda lo que falta, con un tope de diez segundos, para no quedarse esperando a
  una carpeta de la nube o a una PC que no contesta.

#### Cómo te enterás

Cada vuelta deja su caja en la vista Log: «Mandó 3 cambios y trajo 1. El log tiene 1 QSO más.»,
«Las dos copias ya estaban iguales.», o el error. Si estás en otra vista, el aviso aparece arriba a la
derecha y, al tocarlo, abre la vista Log. En la ventana de escritorio lo dice la barra de estado.

Las vueltas automáticas muestran la caja solo si trajeron algo, si aparece un error nuevo o si el
error se fue («La sincronización volvió a andar.»). Que hayan mandado algo no alcanza: después de una
vuelta que trae cambios, la siguiente los devuelve, y avisar por eso daría un aviso por minuto que no
dice nada. La vuelta que pedís con el botón se muestra siempre.

**Sincronizar copias** aparece si esta copia tiene carpeta o dirección. La que solo contesta no lo
tiene: cuando le llegan cambios, su caja dice «Llegaron N cambios.» una vez por tanda.

#### La primera vez

La primera vuelta con un log grande es la única lenta: con 50.000 QSOs tarda unos 10 segundos por la
red, ida y vuelta, y unos 8 por la carpeta, más lo que tarde el servicio de la nube en subir y bajar
los archivos. Después, una vuelta sin novedades son milisegundos.

Para armar la segunda copia sirven las dos formas, y dan lo mismo:

- **Copiando el log de la otra PC**: `data/log-<INDICATIVO>.db`, uno por indicativo, con DX Agent
  cerrado en las dos (abierto, los últimos cambios pueden no estar todavía en ese archivo). Las dos
  arrancan con el mismo log y siguen desde ahí, sin duplicar nada. Copiá solo el log, no la carpeta
  `data/` entera: las contraseñas y los tokens guardados están cifrados para la PC y el usuario de
  Windows que los guardó, y en la otra no se abren. Esos se cargan de nuevo en la PC nueva.
- **Importando el mismo ADIF en las dos** (o cada una con el log que ya tenía). En la primera vuelta
  los QSOs iguales se aparean y no se duplican: cada copia suma los que tenía solo la otra, y un campo
  que tiene una sola de las dos, como un comentario, se conserva en las dos.

#### Antes de apagar

En la PC de la oficina, si usa la carpeta: tocá **Sincronizar ahora** o dejá pasar un minuto desde el
último QSO, para que lo que cargaste salga a la carpeta, y esperá a que el cliente de la nube termine
de subir. Si cerrás DX Agent, manda lo que falta, pero a la nube lo sube el otro programa.

Si la notebook arranca mientras la nube todavía está bajando los archivos, lo nuevo llega en la
vuelta siguiente, o cuando toques **Sincronizar copias**.

#### Lo que hay que saber

- **Restaurar un backup no deshace lo que ya se sincronizó.** La otra copia tiene esos QSOs y los
  vuelve a mandar. Para sacar QSOs, borralos: los borrados viajan. Después de restaurar, esa copia
  toma un identificador nuevo y la otra la lee de cero, sin duplicar.
- **Cambiarle el nombre a una PC** no cambia nada de lo que ya está sincronizado: la carpeta la
  reconoce como la misma copia y solo anota el nombre nuevo en su subcarpeta. No se reescribe el log
  ni se le vuelve a mandar todo a la otra PC.
- **Un reloj adelantado más de 10 minutos** frena la vuelta y lo dice, con cuántos segundos adelanta:
  hay que corregir la hora de esa PC. Una hora atrasada no molesta.
- **Un QSO que las dos importaron con valores distintos** (el mismo archivo corregido, o dos
  exportaciones) queda con el valor de la copia que lo importó después. Si el comentario o el RST
  tienen que quedar como estaban en una de las dos, corregilos después de la primera sincronización.
- **Con un ADIF o con LoTW como log** no se sincroniza nada: la sincronización es del logbook de DX
  Agent. En `data/` y en la carpeta compartida quedan los archivos que dice la sección 9.

### Tus QSOs a medida que los logueás

DX Agent lee tu archivo de log (el backup ADIF) al arrancar y cada vez que cambia. Un programa
de log que le avisa cada QSO al guardarlo lo mantiene al día entre medio: una estación recién
trabajada deja de alertar enseguida, las alertas que ya están en la lista dicen lo que
necesitan ahora y se actualizan las DXpediciones, las activaciones y los slots del mapa. Los
QSOs se suman al archivo hasta que el siguiente backup los trae. Los que llegan por UDP además
se guardan en `data/dxagent.db`: si cerrás DX Agent antes de que tu programa de log escriba su
archivo, no se pierden. En el próximo arranque vuelven a contar, y cada uno se borra cuando el
log releído ya lo tiene (como máximo 2.000, durante 30 días).

Un QSO que llega sin grid (en Fox/Hound, por ejemplo, el Fox no manda su locator en el
intercambio) toma el que dijeron los spots de esa estación en esa banda, hasta dos horas antes o
después del QSO: los decodes de tu WSJT-X, los spots FT8/FT4 de RBN o PSKReporter, o su alerta.
Así no vuelve a aparecer como GRID NUEVO en la banda donde la acabás de trabajar. Con el logbook
de DX Agent ese grid se guarda en el QSO antes que el del callbook, que en una DXpedición suele ser
el de la casa del operador; el del callbook solo lo afina cuando cae en el mismo cuadro. Con otro
programa de log cuenta hasta que el backup trae el QSO, y desde ahí vale el grid que tenga tu log
(igual, durante 24 horas esa estación no avisa GRID NUEVO en esa banda).

**Log4OM 2** no necesita nada: DX Agent lee los QSOs posteriores al backup directo de la base
de Log4OM, cada 10 segundos (`logbook.live`). Con el log en otra computadora no aplica: esa base es
de Windows y se lee en la misma máquina. Por la red se toma el backup ADIF, cada
`logbook.reload_seconds` (ver Estación); para que un QSO cuente enseguida, el UDP sirve igual, con
la IP del servidor en vez de `127.0.0.1`.

**Por UDP** (`logbook.udp_port`, 12065 de fábrica, en 127.0.0.1; se cambia en Configuración →
**Puerto UDP de los QSOs logueados**, con el grupo multicast al lado): un mismo puerto recibe el XML
de contactos de N1MM, texto ADIF y los mensajes de WSJT-X. No es el puerto del panel (8073) ni el
de la radio. En el programa de log se agrega
`127.0.0.1` puerto `12065` como destino, junto a los que ya tengas:

| Programa | Dónde | Probado |
|----------|-------|---------|
| **N1MM Logger+** | Config → Configure Ports… → **Broadcast Data**: marcar **Contacts** y agregar `127.0.0.1:12065` a las direcciones | su formato documentado |
| **DXLog.net** | Options → Configure network: QSO broadcast `127.0.0.1:12065` (hasta tres, separadas por espacios); Options → Broadcast: QSO, y **Use N1MM QSO format** | su formato (el de N1MM) |
| **Log4OM 2** (sin la base) | Settings → Software integration → Connections → UDP outbound, tipo **ADIF_MESSAGE**, `127.0.0.1` puerto `12065` | formato ADIF |
| **WSJT-X / JTDX** | Para sus QSOs, en general no hace falta: tu programa de log los recibe y se los avisa a DX Agent. Sí para lo que decodifican (ver "Lo que decodifica tu WSJT-X"), o si loguean solos: Settings → Reporting → UDP Server. Un grupo multicast (`239.255.0.1`, puerto `2237`) deja que DX Agent (`udp_group = "239.255.0.1"`, `udp_port = 2237`) y un programa que se une a grupos (GridTracker, JTAlert) lo escuchen a la vez; una dirección común llega a un solo programa | sus dos mensajes de QSO registrado (Logged ADIF y QSO Logged) |
| **HRD Logbook** | Tools → Configure → QSO Forwarding → **UDP Send**: `127.0.0.1`, puerto `12065` | sin probar: HRD no dice su formato; funciona si manda ADIF o el XML de N1MM |

Sin UDP (DXKeeper, Logger32, N3FJP, otros): un programa que escribe un archivo ADIF a medida
que logueás, o lo exporta solo, se puede agregar como segundo archivo de log en la
configuración, junto al backup; el `wsjtx_log.adi` de WSJT-X es uno. UDP no confirma la
entrega: un paquete perdido solo espera al siguiente backup.

### Lo que decodifica tu WSJT-X

Si WSJT-X (o JTDX) le manda sus mensajes a DX Agent, cada estación que decodifica es un spot
más, como uno del cluster o de la RBN: avisa aunque nadie la haya spoteado, si es lo que
buscás (país nuevo, banda nueva, lista de seguimiento...). Cuenta como escuchada **a 0 km de
vos**, en el grid que dice WSJT-X: para "cerca tuyo", su filtro y **Avisar solo si se escucha
cerca tuyo**, una estación que tu radio decodifica siempre está cerca. Los decodificados
dudosos (los que WSJT-X marca con `?`), los de un archivo `.wav` y los que WSJT-X vuelve a
mandar (Replay) no cuentan. La frecuencia es la del dial más el desplazamiento de audio.

Llega por el mismo puerto que los QSOs (`logbook.udp_port`). WSJT-X manda a un solo servidor
UDP, y si ya lo usa otro programa (Log4OM, JTAlert, GridTracker):

- **un grupo multicast**: en WSJT-X, Settings → Reporting → UDP Server `239.255.0.1`, puerto
  `2237`; en DX Agent, `udp_group = "239.255.0.1"` y `udp_port = 2237`. Lo escuchan a la vez
  DX Agent y los programas que se unen a grupos (GridTracker, JTAlert);
- o **el programa que ya lo recibe lo reenvía** a `127.0.0.1:12065` (JTAlert y GridTracker
  pueden reenviar los mensajes de WSJT-X).

Una píldora **WSJT-X** junto a las fuentes muestra los decodificados recibidos, y en la lista
la fila dice quién la escuchó: tu indicativo, el SNR y el mensaje (WSJT-X).

La estación que llamás en WSJT-X (con doble clic en su decodificado, o escrita en DX Call) se
abre en la pestaña Estación, como un clic en ella en la lista: qué tenés de su país, el camino,
VOACAP... Su fila se trae a la vista y parpadea, y el mapa se va a ella si estaba fuera de la
vista, con un halo alrededor (ver Mapa mundial). Una vez cada vez que cambia DX Call, así podés
mirar otra estación mientras tanto.

---

## 7. Integración con LoTW

LoTW se usa de dos maneras.

### Quién sube a LoTW (público, sin usuario)

ARRL publica la fecha de la última subida de unos 236.000 indicativos. DX Agent
descarga esa lista una vez por día y agrega el estado de la estación a cada alerta:

| Se muestra        | Significado |
|-------------------|-------------|
| `LoTW 2026-09-22` | La estación sube a LoTW; esa es su última subida |
| `LoTW announced`  | Todavía no subió nada, pero el listado de la DXpedición dice QSL vía LoTW. Los indicativos nuevos de DXpediciones suelen subir recién después del viaje |
| `no LoTW`         | No usa LoTW ni anunció LoTW: la confirmación va a requerir QSL en papel u OQRS |

### LoTW como log (sin archivo ADIF)

Si no tenés un archivo ADIF (o tu logger no lo exporta), DX Agent puede usar LoTW como
tu log: Configuración → Estación → **Tu log** → **Solo LoTW (sin archivo ADIF)**,
después completar usuario y contraseña en la sección LoTW y hacer clic en **Guardar y
aplicar**.

- Baja todos los QSOs que subiste a LoTW, confirmados o no, a `data/lotw_log.adi`. La
  primera vez le pide a LoTW un año por vez (un solo pedido con un log grande puede
  tener a LoTW ocupado tanto tiempo que se corta la conexión), con una barra de progreso
  en el panel. Si LoTW está ocupado o no responde, reintenta solo cada 10 minutos y
  sigue desde lo último que terminó. Si un año no termina nunca de llegar, porque LoTW
  tarda demasiado o corta la conexión a mitad, lo pide en dos mitades, y cada mitad que
  vuelve a fallar se parte otra vez, hasta llegar a un solo día. Después solo pide los QSOs subidos desde la última
  descarga, cada vez que revisa LoTW (cada 12 horas por defecto).
- La descarga de confirmaciones funciona igual, en segundo plano: mientras tanto el
  agente ya empieza a vigilar los spots.
- Las confirmaciones salen de esa misma descarga más la descarga normal de
  confirmaciones.
- Tu grid locator para "cerca tuyo" se toma de los QSOs (MY_GRIDSQUARE), salvo que lo
  pongas en Configuración.
- **Límite:** solo cuenta lo que subiste a LoTW. Un QSO que anotaste pero nunca subiste
  aparece como "no trabajado".

### Tus confirmaciones (requiere tu contraseña de LoTW)

DX Agent descarga tus QSL confirmadas de LoTW cada 12 horas y las suma al índice del
log. Así "confirmado" se mantiene al día aunque Log4OM no se haya sincronizado con
LoTW. La primera descarga trae todo y puede tardar unos minutos; las siguientes solo
traen las QSL recibidas desde la última descarga.

**Para activarlo:** Configuración → LoTW → marcar **Descargar mis confirmaciones de
LoTW**, escribir la contraseña del sitio de LoTW, hacer clic en **Probar ingreso** y
luego en **Guardar y aplicar**.

Dónde queda la contraseña:

- Se cifra con la protección propia de Windows para tu cuenta de usuario (DPAPI) y se
  guarda en `data/lotw.secret`. Solo tu cuenta de Windows en esta PC puede
  descifrarla. Nunca se escribe en `config.toml`, así que ese archivo se puede
  compartir sin problema.
- Como alternativa, se puede definir una variable de entorno una vez en PowerShell y
  abrir una terminal nueva: `setx LOTW_PASSWORD "tu-contraseña-de-lotw"`. Si existen
  las dos, gana la variable de entorno, y la página de configuración lo indica.

Qué pasa sin contraseña o con una incorrecta:

- Sin contraseña, DX Agent usa las confirmaciones que ya están en tu archivo ADIF y
  al iniciar muestra `no LoTW password set`.
- Con una contraseña incorrecta, **Probar ingreso** dice
  `LoTW rechazó este usuario o contraseña`; mientras funciona muestra
  `LoTW did not return ADIF - check username / password` y usa el log ADIF de la
  misma manera.

### Qué cuenta como confirmado

Un QSO está confirmado cuando `LOTW_QSL_RCVD` o `QSL_RCVD` vale `Y` o `V` en el log, o
cuando viene de la descarga de LoTW. eQSL no cuenta, igual que en las reglas del DXCC.

---

## 8. Cómo funciona

```text
 DX cluster (telnet, w3lpl.net:7373) ─────┐
 RBN CW     (telnet.reversebeacon.net:7000)┼──> lee la línea "DX de ..."
 RBN FT8/FT4 (telnet.reversebeacon.net:7001)┘          │
                                                       v
                          banda + modo (RBN, comentario o plan de bandas)
                                                       │
                                                       v
                    filtros: balizas, indicativo propio, bandas, modos,
                             ignorados, continente del spotter
                                                       │
                                                       v
                         indicativo ──> país DXCC (cty.csv)
                                                       │
                                                       v
   log ADIF + QSL de LoTW ──> índice trabajado / confirmado ──> comparar ──> motivos
   NG3K/425/Club Log ─────> DXpediciones activas ──────────┘        │
                                                                    v
                                           filtrar por alert_on y tiempo de espera
                                                                    │
                                                                    v
                 panel web + línea en la terminal + notificación + data/dxagent.db
```

### Paso a paso

1. **Fuentes.** Tres conexiones telnet funcionan a la vez: el DX cluster, RBN CW y
   RBN FT8/FT4. Cada una responde al pedido de ingreso con tu indicativo (o lo envía
   a los 10 s si no reconoce el pedido). Si una conexión se corta, o un servidor no
   envía nada durante 5 minutos, pasa al siguiente servidor de la lista; cuando todos
   fallaron, espera cada vez más entre intentos, hasta 5 minutos.
   **Spots recientes:** apenas entra al cluster, el agente envía `sh/dx 100` (DXSpider
   y AR-Cluster responden con sus últimos ~100 spots, más o menos la última media hora)
   y procesa los de los últimos `history_minutes`, del más viejo al más nuevo, para que
   la lista no arranque vacía. Generan alertas con su hora real, nunca muestran
   notificación ni suenan, y un spot ya visto no se repite después de una reconexión.
   La RBN no responde a `sh/dx`, así que arranca vacía.
2. **Lectura.** Cada línea `DX de SPOTTER: FREC INDICATIVO comentario HORA` se
   convierte en un spot. Los sufijos de skimmer como `-#` se quitan del indicativo
   del spotter.
3. **Banda y modo.** La banda sale de la frecuencia. El modo sale de la RBN (informa
   CW, RTTY, FT8, FT4), si no del comentario del cluster (`cw`, `ssb`, `ft8`...), si
   no de lo que la RBN informó para ese indicativo a menos de 2 kHz en los últimos 30
   minutos, y si no de la frecuencia: las frecuencias de FT8/FT4 (14074, 10136...) son
   FT8/FT4, y las partes de CW y de fonía del plan de bandas son CW y SSB. Un skimmer
   que no distingue los modos manda `OTHER` (los CQ de W9SN en la parte de CW de 20 m,
   sus balizas en 10 m): eso no nombra ningún modo, así que el spot sigue el mismo
   camino que el que no lo informa. Una baliza es CW aunque su frecuencia caiga en la
   parte digital o de fonía: lo dicen el comentario (`BEACON`, `NCDXF`) o el indicativo
   terminado en `/B`. Solo un spot en una parte que usan varios modos (la digital, la
   fonía de 160 y 6 m) se muestra con `?`. Los modos se agrupan como en el DXCC:
   **CW**, **PHONE** (SSB, AM, FM y la voz digital: D-STAR, C4FM, DMR, FreeDV) y **DIGI**
   (FT8, FT4, RTTY, PSK, MFSK...). El grupo es lo que alerta, salvo que elijas modos sueltos
   (`alerts.only_modes`), y lo que cuenta para el DXCC; la lista, además, desglosa los digitales
   en FT8, FT4 y RTTY (ver Filtros). Los modos que se reconocen en el comentario son los de
   WSJT-X (FT8, FT4, JT4, JT9, JT65, Q65, MSK144, FST4, FST4W, WSPR), los de siempre en HF (RTTY,
   PSK31/63/125, JS8, JT6M, FSK441, MFSK, OLIVIA, SSTV, QRA64, FELDHELL, PACKET) y los de voz
   digital (D-STAR, C4FM, DMR, FreeDV). HELL y VARA solos no se leen, porque aparecen en
   comentarios que no hablan del modo ("what the hell", la localidad noruega). Un spot que dice
   FELDHELL cuenta como HELL en Configuración; uno de VARA no se reconoce, y va por su grupo.
4. **Filtros.** Se descartan las balizas, tu propio indicativo, las bandas y modos
   que no se quieren, los indicativos de la lista de ignorados y (si está
   configurado) los spotters fuera de los continentes elegidos.
5. **País.** El indicativo se asocia a una entidad DXCC con el `cty.csv` de AD1C:
   primero indicativos exactos, después el prefijo más largo que coincida. Los
   indicativos portables como `TF/PD9DX` o `W9HT/VP9` usan el prefijo de la
   ubicación; `/P`, `/M` y `/QRP` se ignoran; `/MM` y `/AM` no tienen país.
6. **Tu log.** El archivo ADIF se carga en conjuntos de lo que ya tenés: países,
   país+banda, país+modo, país+banda+modo e indicativos, cada uno como "trabajado" y
   como "confirmado". Para los QSOs del log se usa el campo `DXCC` del ADIF cuando
   existe. El archivo se revisa cada 60 segundos y se vuelve a leer cuando cambia
   (unos 3 segundos para 49.000 QSOs). Las confirmaciones de LoTW se suman igual.
7. **Comparación.** El spot se compara con esos conjuntos para encontrar los motivos
   (ATNO, banda nueva, modo nuevo, combinación nueva, DXpedición, lista de
   seguimiento, indicativo nuevo). Para las DXpediciones también calcula qué sumaría
   trabajarlas, incluidas las confirmaciones.
8. **Alerta.** Se descartan los motivos que no están en `alert_on`, se aplica el
   tiempo de espera y la alerta se muestra en el panel, se imprime y se guarda.

Al guardar la configuración, el agente detiene las fuentes, vuelve a cargar la
configuración, el log y LoTW, y reinicia las fuentes. El panel y las alertas que ya
están en pantalla se mantienen.

### Fuentes de datos

| Fuente | Para qué se usa | Dirección |
|--------|-----------------|-----------|
| DX cluster (W3LPL, con DXSpider UK y K3LR como alternativas) | Spots de operadores | `w3lpl.net:7373`, `dxspider.co.uk:7300`, `dx.k3lr.com:23` |
| Reverse Beacon Network | Spots de skimmers, CW/RTTY y FT8/FT4 | `telnet.reversebeacon.net:7000` y `:7001` |
| Archivos de países de AD1C | Indicativo → país DXCC | https://www.country-files.com/ |
| Super Check Partial | Indicativos sugeridos en los formularios de QSO | https://www.supercheckpartial.com/ |
| Calendario ADXO de NG3K | DXpediciones anunciadas | https://www.ng3k.com/Misc/adxo.html |
| Calendario de 425 DX News | DXpediciones anunciadas | https://www.425dxn.org/index.php?op=wcal |
| Club Log | DXpediciones subiendo su log ahora, sus logs y OQRS, Most Wanted de DXCC | https://clublog.org/expeditions.php |
| Calendario DX de DXQSL (iCal) | DXpediciones anunciadas con fechas | https://dxqsl.com/dx-calendar/ |
| Noticias DX de DXQSL (API de WordPress) | DXpediciones anunciadas sin fechas | https://dxqsl.com/wp-json/wp/v2/dx_news |
| Club Log livestreams | Qué estaciones están subiendo su log ahora y cuándo fue su último QSO | https://clublog.org/livestreams.php |
| Actividad de usuarios de LoTW (ARRL) | Quién sube a LoTW | https://lotw.arrl.org/lotw-user-activity.csv |
| Informe de LoTW (ARRL) | Tus confirmaciones | https://lotw.arrl.org/lotwuser/lotwreport.adi |
| Lista de skimmers de la RBN | Dónde está cada skimmer (grid locator) | https://www.reversebeacon.net/nodes/ |
| PSKReporter | Quién recibió una estación en FT8/FT4 (solo a pedido) | https://pskreporter.info/ |
| PSKReporter en vivo (MQTT) | Los mismos reportes en el momento, para las estaciones seguidas (PSKReporter → En vivo); y para las aperturas en VHF, los receptores a tu alrededor y tus propios indicativos en 6 m y 2 m | https://mqtt.pskreporter.info/ |
| Spots de POTA y WWFF | Quién está activando un parque ahora (cada 2 minutos) | https://api.pota.app/spot/activator, https://spots.wwff.co/static/spots.json |
| Natural Earth (world-atlas) | Costas y fronteras de los países para el mapa | https://www.naturalearthdata.com/ |
| timezone-boundary-builder (© colaboradores de OpenStreetMap, ODbL) | Los husos horarios del mapa en tierra; viene armado con el programa, no se consulta | https://github.com/evansiroky/timezone-boundary-builder |
| NOAA SWPC | El número de manchas solares del último mes observado (VOACAP); el Kp planetario, el A, el flujo solar, el número de manchas y las escalas de tormenta G/R/S (la pastilla de propagación y las aperturas en VHF) | https://services.swpc.noaa.gov/ |
| Open-Meteo | El pronóstico meteorológico para los ductos de tropo en 2 m (gratis para uso no comercial, CC BY 4.0) | https://open-meteo.com/ |
| Mapas DXCC de GridTracker | Entidades DXCC, fronteras solo DXCC y zonas CQ e ITU para el mapa | https://gitlab.com/gridtracker.org/gridtracker2 |
| Leaderboard público del CQ DX Marathon | Tu puesto y el puntaje declarado en tu clase, a pedido y como mucho una vez por hora, solo mientras mirás la pestaña o la vista; no se manda nada tuyo | https://entry.dxmarathon.com/api/leaderboard |

### Actualizaciones

Una vez por hora (`ui.check_updates`, encendido por defecto) DX Agent le pregunta al repositorio
público de descargas en GitHub cuál es la última versión, y guarda la respuesta en
`data/update.json`. Cuando hay una más nueva y el release trae el paquete de este sistema
(`dx-agent-<versión>-win64.zip`, `-linux-x86_64.tar.gz` o `-macos.tar.gz`) junto a su `SHA256SUMS` y
la firma de ese archivo (`SHA256SUMS.sig`), DX Agent la deja lista.

**Cuando hacés clic en Instalar** en la pastilla del encabezado, la instala (Configuración →
**Instalar sin preguntar**, `ui.install_updates`, apagado de fábrica: enseguida):

1. Baja el paquete a tu carpeta de DX Agent (`data/update/`) y verifica que `SHA256SUMS` esté
   firmado con la **clave de release de DX Agent** (Ed25519, su mitad pública está fija en
   `dxagent/selfupdate.py`), y después que el SHA-256 del paquete coincida con ese archivo. Un
   paquete que no coincide, o un release firmado con otra clave, se borra: nunca se usa.
2. Lo descomprime y lo prueba: el Python que trae el paquete tiene que poder importar el programa
   nuevo. La pastilla pasa a decir **0.4.33 lista** con **Instalar**; la ✕ la oculta hasta que
   recargás la página. Hasta entonces no se reinicia nada: no te corta un QSO ni un concurso.
3. Al hacer clic en **Instalar** (te pide confirmación), escribe un script chico y se cierra. El script espera a que el proceso termine, copia los
   archivos nuevos sobre la carpeta del programa (nunca toca `data/`, `config.toml` ni tu
   `DX Agent.lnk`), deja un respaldo en `data/update/before-<versión>/` y arranca DX Agent de
   nuevo. Se guarda solo el último respaldo, durante una semana; los de versiones anteriores se
   borran en el arranque siguiente. Con un panel abierto (siempre, si hiciste clic en Instalar) no abre otra pestaña del
   navegador: la que tenés se recarga sola con la versión nueva.

Al volver del reinicio, el panel muestra una ventana con **Novedades de DX Agent 0.4.38**: lo que
trae la versión, en el idioma del panel. Si el release no trae las novedades en ese idioma, van las
inglesas y al lado del título aclara que están en inglés. Se cierra con **Listo** y no vuelve a
aparecer en las recargas siguientes; mientras sea la versión instalada, el botón de **Acerca** la
abre de nuevo.

Tu configuración y tus datos viven en una carpeta aparte (ver arriba), así que solo se reemplaza
el programa. No se instala nada donde no sea seguro: un clon de git, o una copia arrancada con tu
propio Python, no tiene archivos propios que reemplazar y solo recibe el aviso en el panel. Lo
mismo pasa con un release sin `SHA256SUMS` y su firma.

Con más de una estación (ver **Dos estaciones en países distintos**), la actualización reemplaza la
carpeta del programa una sola vez y vuelve a arrancar la estación desde la que hiciste clic en
**Instalar**; la otra toma la versión nueva la próxima vez que la abrís. Hacela con una sola
estación abierta.

Si el CW / Voice Keyer que trae DX Agent está abierto, la actualización lo cierra antes de
reemplazar los archivos (al cerrarse guarda su configuración) y lo vuelve a abrir al terminar. Su
configuración y su log (`keyer/cw_keyer_config.json` y `keyer/cw_keyer_log.adi`) no se tocan. Si
los borró una actualización hecha desde una versión anterior a la 0.4.51, DX Agent los repone al
arrancar desde el respaldo de esa actualización, mientras exista (siete días).

Una versión que falló acá no se reintenta por seis horas, y `DXAGENT_NO_AUTO_UPDATE=1` en el
entorno apaga la instalación, aunque el aviso queda. Lo que hace el script queda en
`data/update/update.log`; si alguna vez deja un programa que no arranca, el respaldo que hizo está
a una carpeta de distancia.

### Uso anónimo

Apagado de fábrica (`ui.telemetry`, Configuración → **Uso anónimo**). Encendido, DX Agent manda
**un aviso por día** de que se abrió, a `lw5hr.goatcounter.com`, el mismo contador que cuenta las
visitas del sitio: la ruta lleva la versión y el sistema (`/ping/0.4.39/windows`) y nada más.

Lo que **no** sale: tu indicativo, el log, los ajustes, el país, el locator, ni un número que pueda
seguirte de un día al otro. Como en cualquier visita a una página, el servidor que cuenta ve la
dirección IP del pedido, y no la guarda junto al aviso. Un aviso por día y no uno por hora: cada
aviso es una instalación que se abrió ese día, que es lo que dice si el programa se usa y en qué
sistema. Si el pedido falla, el día no se pierde: se reintenta en el ciclo siguiente.

La primera vez que arranca una versión con esto, el panel lo pregunta una vez, arriba de la lista,
con **Sí, mandarlo** y **No, gracias**. La respuesta queda guardada y no vuelve a preguntar, ni
siquiera si dijiste que no.

El día del aviso queda en `data/telemetry.json`. Borrarlo manda otro aviso ese día; apagar
`ui.telemetry` lo corta enseguida.

**Publicar** (el lado del que mantiene el proyecto): `tools/make_package.py` escribe
`dist/SHA256SUMS` y lo firma cuando la mitad privada de la clave está en `data/release-key.txt`.
El zip de Windows lleva el keyer en `keyer/` con un archivo `VERSION` que dice qué build es, y el
armado se corta si el `.exe` del keyer es más viejo que su último cambio de código (o que una
edición sin commitear): ahí hay que correr `tools/build_exe.ps1` en el keyer y volver a armar.

Esa clave se crea una vez con `python tools/sign_release.py keygen`, que imprime la mitad pública
para pegar en `dxagent/selfupdate.py`. En una máquina que solo firma sirve `$DXAGENT_RELEASE_KEY`
con la semilla en hex.

Subí `SHA256SUMS` y `SHA256SUMS.sig` al release junto a los paquetes, y antes corré `python
tools/sign_release.py verify`: verifica exactamente como lo hará un DX Agent instalado. Esa mitad
privada es toda la confianza de las actualizaciones
automáticas: guardala, y que no entre ni al repo ni a los paquetes. Si se pierde, hay que publicar
una clave nueva en un release nuevo y que los usuarios instalen ese a mano (las copias que tienen
solo confían en la vieja).

---

## 9. Archivos del proyecto y datos descargados

El código está en `dxagent/`, un módulo por tarea. `config.toml`, `config.toml.bak` y `data/`
están en tu carpeta de DX Agent, no en la del programa ([Inicio rápido](#1-inicio-rápido)). Todo
lo descargado va a `data/` y se puede borrar en cualquier momento; se vuelve a descargar cuando
hace falta.

| Archivo                     | Función |
|-----------------------------|---------|
| `config.toml`               | Tu configuración (la escribe la página de configuración; es personal y no se comparte) |
| `config.example.toml`       | La configuración inicial para una instalación nueva |
| `start-dx-agent.bat`        | Doble clic para iniciar DX Agent en Windows, sin ventana |
| `start-dx-agent-console.bat` | Lo mismo, en una ventana que muestra todo lo que va informando |
| `unins000.exe`, `unins000.dat` | Solo en una copia del instalador: el desinstalador, el que corre Configuración > Aplicaciones. Las actualizaciones no lo tocan |
| `create-shortcut.bat`       | Windows dibuja los `.bat` con el icono de cmd: esto crea `DX Agent.lnk`, el mismo lanzador con el logo de DX Agent (`logo.ico`) |
| `logo.ico`                  | El logo de DX Agent como ícono de Windows (16 a 256 px), en la raíz para tenerlo a mano: es el que pone `create-shortcut.bat` en `DX Agent.lnk`, y el que se elige en Propiedades > Cambiar icono si el acceso directo se arma a mano |
| `start-dx-agent.sh`         | Los mismos dos lanzadores para Linux y macOS (`-console.sh` muestra lo que va informando); usan el Python del paquete si lo trae (`python/`, o en la Mac `python-arm64/` / `python-x86_64/`) |
| `start-dx-agent.command`    | macOS: doble clic en Finder para arrancarlo; saca la carpeta de cuarentena para que el Python que trae pueda correr |
| `tools/make_package.py`     | Arma los paquetes para compartir: el zip de Windows (con Python, programa compilado y el keyer en `keyer/`) y los tar.gz de Linux y macOS, y con `--source` el zip con el código, más `SHA256SUMS` con su firma (`SHA256SUMS.sig`): contra eso DX Agent verifica sus propias actualizaciones; nunca tus datos personales |
| `tools/make_icon.py`        | Dibuja `logo.ico` en cada tamaño a partir de los logos SVG (lo dibuja Edge o Chrome); solo cuando cambia el logo |
| `tools/sign_release.py`     | La clave de release: `keygen` la crea una vez (`data/release-key.txt`, nunca en git), `sign` escribe `dist/SHA256SUMS.sig` y `verify` lo controla como lo hará un DX Agent instalado |
| `tools/make-shortcut.ps1`   | Lo que corre `create-shortcut.bat`: el `DX Agent.lnk` que apunta al lanzador, con su icono |
| `config.toml.bak`           | La configuración anterior, que se guarda en cada cambio |
| `README.md`                 | Resumen breve (en inglés) |
| `DOCUMENTATION.md`          | Esta guía en inglés |
| `DOCUMENTACION.md`          | Esta guía |
| `dxagent/__main__.py`       | Línea de comandos: `run`, `dxpeditions`, `check`, `stats` |
| `dxagent/agent.py`          | Ciclo principal: inicia las fuentes, filtra spots, recarga el log, actualiza DXpediciones y LoTW, aplica la configuración guardada |
| `dxagent/config.py`         | Lee `config.toml` con valores por defecto; lo valida y lo escribe para la página de configuración |
| `dxagent/home.py`           | Dónde se guardan tu configuración y tus datos (tu carpeta de DX Agent); los copia ahí desde la carpeta de una versión anterior en el primer arranque |
| `dxagent/credentials.py`    | Guarda la contraseña de LoTW cifrada para tu usuario de Windows (en Linux y en la Mac, legible solo por vos) |
| `dxagent/telnet.py`         | Se conecta al cluster y a la RBN, ingresa y reconecta |
| `dxagent/spots.py`          | Convierte las líneas `DX de ...` en indicativo, frecuencia, banda, modo, SNR, WPM |
| `dxagent/bands.py`          | Banda según la frecuencia, grupos de modos, modo según el plan de bandas |
| `dxagent/cty.py`            | Indicativo → país DXCC, con `cty.csv` |
| `dxagent/adif.py`           | Lee archivos ADIF, incluidos nombres con acentos (UTF-8) |
| `dxagent/logbook.py`        | Arma el índice de trabajados y confirmados a partir del log y de LoTW |
| `dxagent/matcher.py`        | Decide los motivos de alerta y qué sumaría una DXpedición |
| `dxagent/dxpeditions.py`    | Lee y une las listas de DXpediciones de NG3K, 425 DX News, Club Log y DXQSL |
| `dxagent/lotw.py`           | Lista de usuarios de LoTW, prueba de ingreso y descarga de confirmaciones |
| `dxagent/alerts.py`         | Línea en la terminal, colores, notificación, tiempo de espera, historial |
| `dxagent/queries.py`        | Grilla de la estación, lista de DXpediciones y avance en el DXCC, compartidas por los comandos y el panel |
| `dxagent/reach.py`          | "Cerca tuyo": quién escuchó cada estación y a qué distancia de vos; lista de skimmers de la RBN; PSKReporter |
| `dxagent/windows.py`        | Ventanas: cuándo se escucha cerca tuyo cada país que te falta, un casillero por hora y mes, y el aviso de la hora |
| `dxagent/rbnhist.py`        | El archivo diario del RBN: las horas en que DX Agent no estaba escuchando, leídas de un zip por día y contadas como las de en vivo |
| `dxagent/pskmqtt.py`        | PSKReporter en vivo: un cliente MQTT para mqtt.pskreporter.info, y las estaciones seguidas |
| `dxagent/refinfo.py`        | La página de un parque POTA o una cumbre SOTA, para la pestaña Estación |
| `dxagent/geo.py`            | Grid locators y distancias |
| `dxagent/onlinelog.py`      | Busca tus QSOs en el log de una DXpedición en Club Log |
| `dxagent/livestreams.py`    | Los livestreams de Club Log: quién está subiendo su log ahora, y cuándo subió el último QSO |
| `dxagent/wsjtx.py`          | Manda un indicativo a WSJT-X (mensaje UDP Configure) |
| `dxagent/activities.py`    | Activaciones (POTA, SOTA, IOTA...) leídas del comentario de los spots |
| `dxagent/hunting.py`       | Cumbres, parques, islas... que trabajaste, banda por banda |
| `dxagent/livelog.py`       | Los QSOs que Log4OM guardó desde su último backup, de su base |
| `dxagent/udplog.py`        | QSOs que otros programas mandan por UDP al loguearlos (XML de N1MM / DXLog.net, ADIF, WSJT-X), y lo que decodifica WSJT-X |
| `dxagent/qsolog.py`        | El logbook de DX Agent: un archivo SQLite por indicativo, importar, backups |
| `dxagent/qsoentry.py`      | Un QSO cargado en el formulario de la consola como ADIF, la edición de uno, y lo que un logger agrega a un QSO (DXCC, zonas...) |
| `dxagent/tqsl.py`          | Subida a LoTW con TQSL: lo encuentra, sus ubicaciones de estación, firma y sube |
| `dxagent/clublog.py`       | Subida a Club Log (realtime.php, putlogs.php), como mucho un pedido por minuto |
| `dxagent/callbook.py`      | El nombre, QTH y grid de una estación desde QRZ.com, HamQTH o QRZCQ (tus cuentas) |
| `dxagent/store.py`         | `data/dxagent.db` (SQLite): los registros propios de DX Agent |
| `dxagent/worldmap.py`       | Tierra, fronteras DXCC y entidades DXCC para el mapa |
| `dxagent/marathon.py`       | CQ DX Marathon: qué QSOs cuentan, los países y zonas trabajados en el período, qué te sumaría un spot |
| `dxagent/rig.py`            | Sintonizar: se comunica con Log4OM, N1MM, DXLog.net, OmniRig, Hamlib, flrig o DXLab; lee la frecuencia y el modo de la radio por OmniRig, Hamlib o flrig |
| `dxagent/tci.py`            | TCI (AetherSDR, ExpertSDR, Thetis): sintoniza la radio y mantiene las alertas en su panadaptador |
| `dxagent/web.py`            | Servidor del panel: página, API JSON, eventos en vivo, configuración |
| `dxagent/static/index.html` | El panel y la página de configuración (HTML, CSS y JavaScript en un solo archivo) |
| `dxagent/static/logo.svg`  | El logo de DX Agent (encabezado del panel) |
| `dxagent/static/logo-small.svg` | El mismo logo recortado, con lo que se lee a 16 px: ícono de la pestaña |
| `tests/test_dxagent.py`     | 117 pruebas automáticas (`python -m unittest tests.test_dxagent`) |
| `tests/test_filters.js`     | Los filtros de la lista de alertas, en todas sus combinaciones (los corren las pruebas de arriba si Node.js está instalado) |

| Archivo de datos                              | Origen               | Se actualiza   |
|-----------------------------------------------|----------------------|----------------|
| `data/cty.csv`                                | country-files.com    | cada día (se revisa cada 6 horas, también con DX Agent abierto) |
| `data/MASTER.SCP`                             | supercheckpartial.com | cada mes, con el logbook de DX Agent |
| `data/dxped-ng3k.json`, `dxped-425dxn.json`, `dxped-clublog.json`, `dxped-dxqsl.json`, `dxped-dxqsl-news.json` | NG3K, 425 DX News, Club Log, DXQSL | cada 6 horas |
| `data/clublog-mostwanted.json`                | Most Wanted de Club Log | cada día    |
| `data/livestreams.json`                       | Club Log livestreams | cada 90 segundos |
| `data/lotw-user-activity.csv`                 | ARRL LoTW            | cada día       |
| `data/lotw_qsls.adi` + `data/lotw_state.json` | tu cuenta de LoTW    | cada 12 horas  |
| `data/log-<INDICATIVO>.db`, `data/backups/`   | el logbook de DX Agent | al loguear; un backup por día |
| `data/lotw.secret`                            | página de configuración | al guardar una contraseña |
| `data/telegram.secret`                        | página de configuración | al guardar el token del bot |
| `data/copies-peer.secret`                     | página de configuración | al guardar el token de la otra copia de DX Agent |
| `data/log-<INDICATIVO>.db.seq`                | DX Agent: el último cambio del log que otra copia ya puede tener, para notar si se restauró un backup encima | al cerrar DX Agent, cada 10 minutos y cada vez que entrega cambios |
| `data/rigctld-<n>.json`                       | DX Agent: el rigctld que corre para la radio 1 o 2 (el id de su proceso), para que un arranque lo encuentre en vez de arrancar otro | mientras corre ese rigctld |
| `data/rbn-skimmers.json`                      | lista de skimmers de la RBN | cada día |
| `data/sota-summits.csv`                       | lista de cumbres de SOTA | cada mes  |
| `data/pota-parks.csv`                          | Lista de parques de POTA (pestaña Referencias) | cada mes  |
| `data/world-countries-50m.json`               | Natural Earth (vía world-atlas) | una vez |
| `data/dxcc-shapes.json`, `data/cq-zones.json`, `data/itu-zones.json` | GridTracker | una vez |
| `data/world-map.json`                         | armado con los dos de arriba (el mapa terminado) | cuando cambian |
| `data/dxagent.db`                             | DX Agent: alertas (últimos `keep_days` días), dónde estuvo cada activador (últimos 32 días), tus QSOs con ellos, QSOs por UDP que todavía no están en tu log, las horas en que se escucha cada país que te falta (Ventanas, `windows.keep_months`), las horas en que DX Agent estuvo escuchando y los días del archivo del RBN que ya leyó | mientras corre |
| `data/cache/log-<INDICATIVO>.pickle`          | DX Agent: los índices del log de cada indicativo tal como se leyó, para no volver a leer un log grande en cada arranque. Se usa solo si son iguales los archivos del log, el archivo de países, tus indicativos, el año y la versión de DX Agent; los QSOs posteriores (la base de tu logger, UDP) se suman encima como siempre. Se puede borrar sin problema | cuando cambia el log |
| `data/update.json`                            | DX Agent: la última versión en GitHub, consultada cada hora (`ui.check_updates`), con los paquetes que trae el release | cada hora |
| `data/telemetry.json`                         | DX Agent: el día (UTC) del último aviso anónimo (`ui.telemetry`) y la respuesta del panel cuando lo preguntó, para no mandar más de uno por día ni volver a preguntar | una vez por día, con el aviso |
| `data/update/`                                | La actualización de DX Agent: el paquete bajado y descomprimido (`new/`), el respaldo que dejó el script (`before-<versión>/`) y lo que hizo (`update.log`) | en una actualización |
| `data/dx-agent.log`                           | DX Agent (sin ventana; con ventana, solo los errores que cortan algo) | mientras corre; menos de 5 MB |

La **carpeta compartida** de la sincronización no está en `data/`: DX Agent arma
`<carpeta>/DX Agent sync/<INDICATIVO>/<id>/`, una subcarpeta por copia, con los cambios comprimidos
en segmentos y un `head.json` que los nombra. Son archivos de DX Agent, y no se tocan a mano: si una
copia todavía no terminó de leerlos, borrarlos pierde esos cambios. La subcarpeta de una copia que ya
no existe se puede dejar donde está, o borrarla cuando las demás estén al día.

### data/dxagent.db

Los registros propios de DX Agent son un único archivo SQLite (Python ya trae SQLite; no hay
que instalar nada). Todo lo que se baja de afuera sigue siendo el archivo tal como vino: se
reemplaza entero y se lee entero. Las tablas:

| Tabla        | Qué                                                   | Se guarda |
|--------------|-------------------------------------------------------|-----------|
| `alerts`     | cada alerta: hora, indicativo, banda y la alerta en JSON | `alerts.keep_days` días (7) |
| `activators` | dónde estuvo cada activador (indicativo, hora, referencias) | 32 días |
| `hunted`     | tus QSOs con activadores vistos en el aire (indicativo, programa, referencia, banda, hora) | para siempre |
| `udp_qsos`   | QSOs que tus programas mandaron por UDP y tu archivo de log todavía no tiene (sus campos ADIF) | hasta que el log los tenga; como máximo 2.000, 30 días |
| `window_hour` | cuándo se escucha cada país que te falta, cerca tuyo: país, banda, modo, hora UTC y mes, en cuántos días y con cuántos spots, a qué distancia y con cuánto SNR, quién lo escuchó la última vez (Ventanas) | `windows.keep_months` meses (24) |
| `window_watch` | las horas UTC en que DX Agent estuvo escuchando, con un feed conectado: el archivo del RBN no las rellena | `windows.keep_months` meses (24) |
| `window_fill` | los días del archivo diario del RBN que ya se leyeron, para no bajarlos de nuevo | `windows.keep_months` meses (24) |

Cualquier programa de SQLite lo abre (DB Browser for SQLite, `sqlite3`), incluso con DX Agent
corriendo. Las versiones anteriores escribían `alerts.jsonl` (y `activations*.jsonl`):
el primer arranque los lee y los renombra `*.migrated`; se pueden borrar cuando quieras. El
`data` de una alerta, por ejemplo (abreviado):

```json
{"utc": "2026-10-13T14:55:04+00:00", "call": "VP2MAW", "freq_khz": 14030.0, "band": "20m",
 "mode": "CW", "mode_group": "CW", "entity": "Montserrat", "dxcc": 96, "reasons": ["dxpedition"],
 "headline": "DXPED HAVE", "need": [], "need_text": "have it: 20m CW confirmed", "lotw": "no LoTW",
 "source": "rbn", "spotter": "WE9V", "snr": 7, "wpm": 27,
 "dxpedition": {"entity": "Montserrat", "end": "2026-10-20", "qsl": "?", "info": "By DK8YY ..."}}
```

---

## 10. Limitaciones conocidas y solución de problemas

### Limitaciones conocidas

- **Funciones solo de Windows.** Todo lo demás funciona en Linux con el paquete `-linux`, y en la Mac con el `-macos` (notificaciones incluidas, en el Centro de notificaciones). Ahí
  no están: el log en vivo de Log4OM, Sintonizar por OmniRig o Log4OM, el envío del indicativo
  a WSJT-X y el cartel de Windows
  cuando no puede arrancar (ahí el motivo va a `data/dx-agent.log`). En Linux, las notificaciones
  necesitan `plyer` y el botón **Buscar…** de la configuración necesita tkinter (`python3-tk`); la
  Mac usa su propia ventana para elegir archivos. La contraseña de LoTW se cifra con DPAPI de
  Windows; en Linux y en la Mac solo se ofusca, con permisos `0600`.
- **Un QSO que acabás de guardar, con Log4OM 2:** DX Agent lo lee directo de la base de Log4OM en
  unos 10 segundos, sin esperar al siguiente backup ADIF (`logbook.live`, activado de fábrica).
  Encuentra la base en el `l4ong.status` de Log4OM, la abre solo para leer y toma solo los QSOs
  posteriores al más nuevo del backup. Las alertas que ya están en la lista pasan a decir lo que
  necesitan ahora, y también se actualizan las DXpediciones, las activaciones y los slots del mapa.
- El backup sigue siendo el log: se lee entero al arrancar y cada vez que cambia. No se lee Log4OM
  con MySQL, ni un log de Log4OM que no es el de la configuración, porque la base tiene que tener el
  QSO más nuevo del backup. Las confirmaciones que Log4OM recibe de QSOs viejos siguen esperando al
  backup, o a la descarga de LoTW de DX Agent.
- **Un log en otra computadora de la red.** Por la red se lee el backup ADIF del share montado; la
  base de Log4OM no, porque el log en vivo (`logbook.live`) es de Windows y lee la base local. Con la
  computadora apagada o el share sin montar, DX Agent se queda con lo que ya leyó (no vuelve a
  alertar todo como nuevo) y sigue consultando, y si arranca en ese momento espera y se inicia solo
  al aparecer el archivo. En Linux, montá el share con `soft`: con `hard`, un share caído puede
  dejar la consulta colgada.
- **Una estación recién trabajada sigue generando alertas, con otros programas de log.** Salvo
  que el programa le avise cada QSO a DX Agent (por UDP: N1MM Logger+, DXLog.net, WSJT-X...) o
  escriba su ADIF a medida que logueás, un QSO nuevo cuenta recién cuando está en el archivo de
  log. Ver "Tus QSOs a medida que los logueás".
- **La descarga de LoTW todavía no se probó con una cuenta real.** La lista pública
  de LoTW funciona; la descarga de confirmaciones y **Probar ingreso** siguen el formato
  de informes de ARRL, pero todavía no se probaron con una contraseña real.
- **Modo deducido de la frecuencia en los spots del cluster.** Cuando ni el
  comentario ni la RBN dicen el modo, sale de la frecuencia (pasando el mouse sobre el
  modo se ve). Una estación fuera de los segmentos habituales (SSB en la parte de CW, el
  FT8 de una DXpedición en su propia frecuencia) puede quedar mal; la parte digital se
  muestra con `?`.
- **Las fechas anunciadas son aproximadas.** Una DXpedición da alertas desde un día antes de su
  fecha de inicio. Cuando pasa su fecha de fin anunciada, DX Agent vuelve a leer sus fuentes
  (NG3K, 425 DX News, Club Log, DXQSL) en el momento, antes de sacarla de la lista: si alguna la
  extendió, sigue con la fecha nueva; si siguen diciendo que terminó, sale de la pestaña
  DXpediciones y de las alertas. Mientras las fuentes no se puedan leer, se queda (se reintenta
  cada 30 minutos), como máximo dos días después de su fin. Al empezar un nuevo día UTC se
  vuelve a calcular cuáles están activas.
- **Indicativos KG4.** El archivo de países le da todo el prefijo KG4 a Guantánamo, pero solo los
  KG4 con sufijo de dos letras (KG4AA) están ahí: KG4 + una o tres letras (KG4OJT) es un
  indicativo de Estados Unidos, y DX Agent lo toma así. Las estaciones de Guantánamo que el
  archivo nombra una por una cuentan como Guantánamo.
- **El archivo de países** (el `cty.csv` de AD1C) se baja de nuevo cuando tiene un día,
  revisándolo cada 6 horas con DX Agent abierto; se le pregunta al servidor si cambió, así que
  uno que no cambió no se baja de nuevo. Cuando cambió, los spots usan el nuevo y tu log se
  vuelve a indexar con él.
- **Arrancar no espera descargas.** DX Agent arranca con las listas que tiene guardadas, aunque
  sean viejas (el archivo de países, la actividad de usuarios de LoTW, los skimmers del RBN, las
  DXpediciones, el Most Wanted de Club Log), y enseguida baja en segundo plano las que tienen un
  día o más que su tiempo de actualización. Solo el primer arranque, sin ninguna guardada, las
  espera.
- **Indicativos portables.** Los indicativos como `TF/PD9DX` se asocian al prefijo
  más corto. En casos raros, como `3D2/R` para Rotuma, el país puede salir mal.
- **Sintonizar con Log4OM requiere OmniRig.** Frecuencia y modo van por OmniRig con protección;
  si no se puede verificar RX, se bloquea incluso cuando Log4OM controla la radio de otra forma.
- **60 m está desactivada por defecto.** Elegirla en **Bandas** para vigilarla; para
  60 m no hay deducción de modo por plan de bandas.

### Solución de problemas

| Síntoma | Solución |
|---------|----------|
| Franja amarilla "DX Agent no puede iniciar: No se encontró ningún archivo ADIF" | Abrir la configuración, corregir la ruta del log y usar **Probar** hasta que encuentre el archivo; luego guardar |
| No encuentra `config.toml` | Está en tu carpeta de DX Agent ([Inicio rápido](#1-inicio-rápido)); con `-c`, dar la ruta completa |
| La configuración no se guarda, aparece una lista en rojo junto al botón | Corregir cada punto de la lista; no se guarda nada hasta corregirlos todos |
| Un cambio de configuración empeoró las cosas | `config.toml.bak` tiene la configuración anterior: copiarlo sobre `config.toml` y reiniciar |
| "saved password could not be read" | La contraseña la guardó otro usuario de Windows u otra PC; volver a escribirla en la configuración |
| `[cluster] ... dropped ...; trying ...` | Normal: pasa solo al siguiente cluster de la lista |
| Pocas alertas del cluster | Normal: el cluster envía unos pocos spots por minuto contra varios por segundo de la RBN, y la RBN suele reportar primero la misma estación |
| Algunas alertas no muestran notificación | Revisar **Notificaciones de Windows** en la configuración; DXPED HAVE, NEW SLOT y NEW CALL no muestran notificación por defecto |
| Ninguna notificación | Marcar **Mostrar notificaciones** en la configuración y revisar que las notificaciones de Windows estén activadas (Configuración de Windows → Sistema → Notificaciones, incluida "Windows PowerShell", que es quien las muestra) |
| En la terminal aparecen códigos como `[1;93m` | Usar Windows Terminal o la terminal de VS Code |
| `ImportError: bad magic number in 'dxagent'` | Estás corriendo el zip de Windows en Linux: está compilado para su propio Python. Usar el paquete `-linux`, o el zip con el código y tu propio Python |
| `Permission denied` al correr `./start-dx-agent.sh` | `chmod +x start-dx-agent.sh start-dx-agent-console.sh` (con el paquete `-linux` no hace falta) |
| No aparecen notificaciones en Linux | `pip install plyer`; sin él las alertas igual se ven en el panel |
| Mac: "No se puede abrir start-dx-agent.command" / "Apple no pudo verificar…" | No está firmado por Apple: Configuración del Sistema > Privacidad y seguridad > **Abrir igualmente**, o `xattr -dr com.apple.quarantine .` en la carpeta dx-agent (ver Inicio rápido) |
| Windows: "Windows protegió tu PC" / "Este archivo vino de otro equipo…" | No es un problema de firma: Windows marca el `.zip` bajado y le pasa la marca a lo que se descomprime. Borrar la carpeta, desbloquear el `.zip` (**Propiedades** > **Desbloquear**), descomprimirlo de nuevo (después no hay nada más que hacer: las actualizaciones no pasan por el navegador) |
| Datos de países incorrectos o viejos | Borrar `data/cty.csv`; se descarga de nuevo en el próximo inicio |
| `[ui] could not start on port 8073` | Otro programa (u otra copia de DX Agent) usa ese puerto; cerrarlo o cambiar el puerto del panel |
| El panel muestra "Se perdió la conexión con el agente" | `run` se detuvo o falló; iniciarlo de nuevo y la página se reconecta sola |
| El panel aparece vacío después de reiniciar | Se llena con los spots del cluster de los últimos 30 minutos apenas se conecta el cluster (salvo que **Spots recientes al conectar** sea 0). Las alertas anteriores están en `data/dxagent.db` (tabla `alerts`) |
| La lista de DXpediciones parece vieja | Borrar los archivos `data/dxped-*.json` |
| Las confirmaciones de LoTW parecen incorrectas | Borrar `data/lotw_qsls.adi` y `data/lotw_state.json` para forzar una descarga completa |
| La sincronización dice "192.168.1.20:8073 no contesta (...)" | La otra PC está apagada, DX Agent no está corriendo ahí, o la dirección o el puerto no son los de esa PC. Revisar que la dirección sea la suya, que esté prendida y que su panel conteste en `http://<dirección>:<puerto>` desde el navegador de esta PC |
| "No se encuentra la dirección de ... (...)" | El nombre de la otra PC no resuelve desde esta: poner su dirección IP |
| "el token no es de esa copia (401)" | El token no es de esa copia o lo revocaron: crear uno nuevo en su pestaña API y pegarlo acá |
| "ese token no tiene el permiso que hace falta (403)" | El token se creó sin permiso de escritura: crear otro con `write` y reemplazarlo |
| "esa PC rechazó el nombre con que se la llamó (421)" | La otra PC no acepta el nombre con el que la llamás (un proxy, un nombre de otro dominio, el nombre completo de Tailscale `*.ts.net`): llamala por su dirección o por su nombre corto |
| "X es 8.8.8.8, que no es una dirección local: el token no se le manda por http://" | La dirección es pública y el token solo viaja por `http://` a tu red: usar la dirección local de la otra PC o su `100.x` de Tailscale, o `https://` |
| "la otra copia contestó con una redirección a X" | La dirección que pusiste no es la de la otra PC (un portal, un proxy): corregir la URL |
| "esa copia no tiene esta función (404): actualizá DX Agent en la otra PC" | La otra copia tiene una versión sin la sincronización: actualizarla |
| "Todavía no hay token para la otra copia." | Hay dirección pero falta el token: pegarlo en **Token de la otra PC** |
| "La carpeta ... no está disponible ahora." | La carpeta compartida no está: la unidad de red se desconectó o el servicio de la nube no la tiene montada. Revisarla y esperar la vuelta siguiente |
| "No se puede crear ..." / "No se puede escribir ..." / "No se puede leer ..." | La carpeta compartida no se puede escribir. Revisar permisos y que no sea la de solo lectura de un servicio de nube |
| "El segmento N de la carpeta de ... no llegó completo en N min." | El servicio de la nube todavía no bajó ese archivo: esperar y abrir el programa de la nube para que termine |
| "La otra copia escribe en un formato más nuevo." | La otra copia es más nueva: actualizar DX Agent acá |
| "X: ... va 660 s adelantada respecto de esta" | El reloj de la otra PC está más de 10 minutos adelantado: corregir su hora. Una hora atrasada no frena nada |
| "el diario de la otra copia no para de cambiar" o "el diario de la otra copia volvió atrás mientras se leía" | La otra copia está escribiendo mientras esta lee: se reintenta en la vuelta siguiente, no hay nada que hacer |
| "La carpeta tiene un log de X, que no es uno de tus indicativos." | En la carpeta compartida hay una subcarpeta de un indicativo que esta copia no tiene: agregarlo en **Tus otros indicativos** o sacar esa carpeta de la carpeta compartida |
| "Las dos copias tenían el mismo identificador..." | Un log copiado de una PC a la otra: esta copia toma un identificador nuevo y escribe todo otra vez. No hay nada que hacer, y una copia solo por la red no lo dice porque no le hace falta. Cambiarle el nombre a la PC no es esto |
