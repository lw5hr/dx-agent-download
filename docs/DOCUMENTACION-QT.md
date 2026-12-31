# DX Agent: la ventana de escritorio (beta, #259)

Esta ventana no viene en el paquete normal de DX Agent. En Windows se instala con
`dx-agent-<versión>-win64-setup.exe`, dejando marcada la parte **Ventana de escritorio (beta)**: el
acceso **DX Agent** del menú Inicio abre la ventana, y **Panel web de DX Agent** abre el panel en el
navegador. Sin instalador, viaja en el paquete **`-qt`** de cada release,
`dx-agent-<versión>-win64-qt.zip`, que es el mismo programa más la ventana y PySide6. Una copia con la
ventana se actualiza siempre con el paquete `-qt`, y una sin ella con el normal; volver a abrir el
instalador le pone o le saca la ventana. El manual del programa y del panel web es
[DOCUMENTACION.md](DOCUMENTACION.md).

El panel web sigue siendo la interfaz completa. Al lado hay una ventana de escritorio en Qt que lo
muestra sin navegador: es un cliente más del agente, como el teléfono, y lee `/api/v1`.

- **El paquete `-qt` ya trae PySide6.** Para correrla desde el código hace falta instalarlo:
  `python -m pip install pyside6` (unos 78 MB de bajada). El resto del programa sigue funcionando sin
  él; nada lo importa salvo esta ventana.
- **No hace falta prender la API ni crear un token.** Si PySide6 está instalado, DX Agent le hace a la
  ventana un token propio al arrancar (se llama `DX Agent window`) y lo guarda cifrado en
  `data/desktop.secret`; la API de otros programas sigue apagada y ese token solo entra desde esta PC.
  Si instalaste PySide6 con DX Agent abierto, reinicialo una vez.
- En el paquete `-qt`, doble clic en **`start-dx-agent-window.bat`** (`create-shortcut.bat` le arma
  además un acceso directo con el ícono, "DX Agent window"); desde el código,
  `python -m dxagent.qt`. Encuentra sola el puerto y el token en tu carpeta de DX Agent, y si DX Agent
  no está corriendo lo arranca primero (#359): en segundo plano y sin abrir el navegador. Mientras lo
  espera, hasta un minuto, muestra en el medio de la pantalla un aviso con la versión, qué hace DX Agent
  y quiénes colaboran, y abajo "Arrancando DX Agent…" con los segundos que van (#412). Si no
  contesta, la ventana lo dice y dice dónde está su log (`data/dx-agent.log`). El agente sigue corriendo cuando cerrás la ventana,
  como cuando lo arranca `start-dx-agent.bat`, y lo para el botón Parar del panel. Si DX Agent está
  corriendo pero arrancó sin la ventana (un paquete normal, o antes de instalar PySide6), no hay token
  para ella: la ventana pregunta si lo arranca de nuevo desde su carpeta, y si decís que sí lo para
  como Parar y lo arranca con la ventana.
  `--profile` y `--config` la apuntan a otra carpeta, `--url` y `--token` a un agente en otra
  máquina (ahí sí hace falta la API prendida y un token de Configuración → API), y `--theme` y
  `--lang` eligen el tema y el idioma.

Lo que ya tiene: la lista de alertas con sus columnas y el texto de qué te falta, la ficha de la
estación con la grilla banda × modo (con el desglose por modo de la #243), el encabezado con tu log
y el clima espacial, y la barra de estado. Los paneles se acoplan, se apilan, se flotan y se cierran,
y hay cuatro diseños por actividad (DX Hunter, DXpedición, Mapa, Escucha), que se eligen desde el
menú **Diseños**. Cada uno abre con sus paneles:

- **DX Hunter**, con el que abre la ventana: Controles, Estación, Grilla, Este indicativo, el QSO con
  el Historial y el CW, y el bandmap.
- **DXpedición**: lo mismo, pero con Club Log, Propagación y Quién la oye en lugar de Este indicativo.
- **Mapa**: el mapa en el medio, con la Estación y la Grilla.
- **Escucha**: Controles, Ventanas, Propagación, Quién la oye y el bandmap.

En todos están la Radio, En aire y fuentes y los filtros en su lugar, en la columna izquierda. Cada
diseño se acuerda de cómo lo dejaste: si movés, cerrás o flotás un panel, al volver a ese diseño lo
encontrás así, y el que estés usando queda al cerrar la ventana. El menú marca el diseño en uso. Un
diseño guardado con el nombre viejo, Concurso, abre como DX Hunter.

Arriba, el frente tiene tres partes: a la izquierda tu indicativo con los totales del log, a la
derecha el reloj, el clima espacial y los botones, y en el medio la radio. Los dos costados quedan
fijos. La **Radio** y, debajo, **En aire y fuentes** (la última alerta y las fuentes de spots) son
paneles como los demás: se mueven, se flotan (por ejemplo, a otro monitor) y se cierran desde su
barra, y vuelven desde **Ver** o con cualquier diseño. Los filtros de la lista también son un panel,
**Filtros de la lista**, en la columna izquierda y en el mismo lugar que los filtros del Log: aparecen
con la Lista y se esconden con las otras vistas. En el Mapa arrancan cerrados, porque el mapa tiene su
propio botón **Filtros** con los mismos grupos; si los abrís desde **Ver** con el mapa a la vista,
quedan abiertos ahí. La Lista y el Mapa recuerdan cada uno lo suyo: si los cerrás en una vista,
quedan cerrados en esa hasta volver a abrirlos desde **Ver**, incluso después de reiniciar la ventana.

Lo mismo pasa con el resto de los paneles: cada vista (Lista, Log, Mapa, DXpediciones y las demás)
recuerda cuáles abriste y cuáles cerraste. Si cerrás el formulario de QSO en la Lista, sigue abierto
en el Log y en el Mapa. Una vista que todavía no abriste arranca con los paneles del diseño. Cada
vista recuerda también el alto y el ancho de sus paneles: si en la Lista achicás la parte de arriba y
en el Log agrandás el formulario, cada una vuelve como la dejaste. Si los controles de la radio
necesitan más lugar del que les dejaste (por ejemplo, porque conectaste una radio), crecen hasta la
mitad de la columna. Esto se guarda con cada diseño, y **Restablecer ventanas** deja todas las vistas
como abre el diseño.

La ventana tiene el aspecto **Transceptor** del panel (#331), y no hay otro: las esquinas son rectas,
los temas son los doce del panel más *auto*, y el color es para el dato (la banda, el modo, el
aviso). Las letras también son las del panel: la de lectura para la frecuencia y el indicativo, la de
los rótulos para los nombres de los campos, las teclas y los encabezados, y una monoespaciada de
trabajo para el resto. El frente tiene la estación a la izquierda, la radio en el medio y el reloj
con el clima a la derecha, con los seis accesos del panel arriba de todo; debajo va la tira.

A la derecha del encabezado, después del reloj, están los accesos directos del panel: **Acerca de**,
**Configuración**, **Idioma**, **Tema**, **Sonido**, **Pantalla completa** (también con F11) y
**Detener**. Cada clic en el idioma pasa al siguiente (EN, ES, PT, FR, IT); se guarda y la ventana se
abre de nuevo con él, y `--lang` manda en esa corrida. Los mensajes del agente (una sintonía que no
salió, un control que la radio no tomó) se muestran en ese idioma, con las mismas traducciones que
usa el panel. El tema abre la lista de temas con el actual tildado. El sonido prende o apaga el
pitido de las alertas importantes, y suena una vez al prenderlo.
Detener pregunta antes, como en el panel. Cada acceso tiene el color que le da el panel, en el ícono
y en el borde cuando pasás el mouse.

**Acerca de** abre la misma ventana que el panel: la marca, la versión y el autor con su enlace a
QRZ.com, la descripción de DX Agent, los colaboradores con su rol, los aportantes, las formas de
apoyarlo (Ko-fi, PayPal, Cafecito con la nota de cripto y Wise), los enlaces de ayuda al sitio en tu
idioma, al manual, a los reportes y a las discusiones, y la licencia. Si hay novedades de la versión
en curso, aparece el botón **Novedades de esta versión**. Se cierra con la cruz de arriba a la derecha
o con Escape.

Con más de un indicativo tuyo, el nombre del encabezado pasa a ser un selector. El botón muestra el
indicativo que siguen las alertas, el DXCC y el WAZ (o **Todos** cuando los siguen todos) y abre la lista
con cada uno y la opción de todos juntos, con el actual tildado. Elegir otro lo cambia en el agente sin
reiniciar, también en el panel; la lista y la ficha de la estación siguen al nuevo, y el formulario del
QSO guarda con ese indicativo. Si el agente rechaza el cambio, el botón queda como estaba y la barra de
estado dice por qué. Con un solo indicativo no hay nada que elegir y se ve el nombre solo.

La hora está en el centro del encabezado, dibujada como un display de siete segmentos. Un clic en ella
(o Enter, con el foco en el reloj) la pasa de la hora local de la PC a UTC y de vuelta. Una etiqueta
chica dice cuál se ve, LOC o UTC, y la ventana recuerda la elección entre aperturas. Arranca en hora
local, y la barra de estado de abajo sigue mostrando UTC.

Debajo del frente, separada por una raya fina, va la tira. A la izquierda está la última alerta que
te avisa, con lo que es y dónde, el indicativo (un clic lleva a su fila en la lista), el botón
**Sintonizar** donde hay radio, una flecha con la cuenta de las alertas que pasaron por la tira y una
cruz que la silencia cinco minutos. La flecha abre debajo de la tira las últimas 20 alertas, de la más
nueva a la más vieja y cada una una vez: hora, indicativo, el código de tres letras en el color de su
alerta, país, kHz y modo, con **Sintonizar** donde hay radio. Un clic en una fila lleva a su fila en la
lista, como el indicativo de la tira; Escape o un clic afuera la cierran, y Escape devuelve el foco a
la flecha. Mientras está abierta, la lista se rearma como mucho una vez por segundo si entran alertas.
En silencio, la tira dice hasta qué hora UTC y ofrece **Mostrar ahora**: lo que entra en ese rato va a
la lista, **Mostrar ahora** corta el silencio, y al terminar la tira muestra la última alerta que
entró. A la tira llegan las de prioridad 1 y 2, las aperturas de VHF y las de la prioridad del nivel
de avisos cuando es mayor, sin las repetidas.

A la derecha van las fuentes, como en la tira del panel: cada una con su punto cuadrado (verde si
está en línea, ámbar si conecta, rojo si cayó, gris si está apagada), su nombre y su cuenta de spots
con separador de miles. El estado en palabras está en el tooltip. Un clic en una fuente filtra la lista
por ella y otro clic la saca, como en el panel; la elegida queda subrayada. VHF suma ☄ MS durante una
lluvia de meteoros y ≋ TROPO cuando hay conducto troposférico (≋ TROPO? si puede estar formándose).
Al final va **DXped**, con las DXpediciones activas y, una vez abierta la vista Expediciones, cuántas
están en el aire; un clic abre esa vista. Si la alerta y las fuentes no entran juntas en la línea, las
fuentes pasan a una línea propia debajo, y si tampoco entran ahí siguen en la siguiente: ninguna queda
escondida. El clima espacial
ya no va en la tira: está en su recuadro del frente, al lado del reloj, con SFI, SN, A y K en cuatro
columnas, A y K con el color de su estado y un `—` cuando el dato es viejo. Con K 5 o más el borde se
pone rojo.

La flecha del extremo derecho de la tira pliega las fuentes a un solo óvalo con un punto por cada una
(y un anillo en la elegida). Un clic en el óvalo las abre de nuevo, y la ventana recuerda cómo la
dejaste.

Un clic en el recuadro del clima, o Enter con el foco, abre su tarjeta: los valores en palabras, el
pronóstico de hoy, las escalas G, R y S con lo que significa cada una y su nivel de ahora, los
umbrales de SFI, K y A con los que se eligen los colores, y las últimas horas de cada índice en una
línea, con su último valor y su rango. La primera línea se pone verde cuando todo está en el rango
bueno y no hay ninguna escala encendida. Todo sale del estado del agente; si todavía no hay datos, la
barra de estado lo dice en vez de abrir una tarjeta vacía.

Después de una actualización, la primera vez que la ventana se abre en la versión nueva aparece
**Novedades de DX Agent**, con las notas del release en el idioma de la ventana (las inglesas cuando
no hay propias), el enlace al release completo y la tecla para cerrarlas. Sale una sola vez por
versión, y el menú **Acerca de → Novedades de esta versión** las vuelve a abrir cuando quieras. Si el
agente no puede traerlas, el cuadro lo dice en vez de quedar vacío.

En un perfil que nunca respondió, la tira muestra la pregunta del ping anónimo del panel, con **Sí,
mandarlo** y **No, gracias**. Hasta que no contestás no sale nada, y la respuesta queda guardada del
lado del agente, así que la pregunta no vuelve ni acá ni en el panel.

Un clic en una fila elige la estación: la ficha, el mapa, el log y el formulario del QSO van a ella,
con su frecuencia y su modo, y la radio no se mueve. Para sintonizar está la frecuencia de la fila,
con radio configurada: al apretarla la radio va ahí. La de la fila elegida se alcanza con Tab y se
aprieta con Enter; el botón **Sintonizar** de la ficha hace lo mismo.

Las acciones de la lista son las del panel. Con el puntero sobre una fila aparece el **ancla** de la
derecha: la fija arriba, y no sale por antigüedad ni al limpiar la lista hasta que la trabajes en esa
banda o la desfijes. El ancla responde al toque, y si el agente la rechaza vuelve a como estaba. El
clic derecho en una fila ofrece **Quitar de la lista**, **No avisar más por este indicativo** (o
**Volver a avisar**) y **Agregar a seguimiento**. La estrella de la esquina de la ficha de la
estación hace lo mismo con el seguimiento; un indicativo que ya cubre un patrón como `VP8*` muestra la
estrella llena y sin acción, porque ese patrón se cambia en Ajustes. **Limpiar lista** está en la
barra de la lista, arriba de la tabla y a la derecha de las vistas, con el conteo de estaciones al
lado; pide confirmación y deja las filas fijadas. Para el teclado, el menú **Lista** trae las mismas
acciones sobre la alerta elegida, y Limpiar lista.

Los encabezados de la lista ordenan, como en el panel: un clic ordena por esa columna, otro la invierte y
un tercero vuelve a lo más nuevo arriba. La flecha marca la columna elegida (UTC muestra ▼ mientras va lo
más nuevo arriba). Una fila que no tiene nada en esa columna queda al final en los dos sentidos, las que
empatan siguen con lo más nuevo arriba y las fijadas se quedan arriba de todo. Lo más nuevo se mide por la
hora en que entró la alerta, no por la del último spot: una estación que se vuelve a spotear actualiza
su fila sin moverla, igual que en el panel. La ventana recuerda el orden entre aperturas. Ordenada por kHz, cada banda abre con su propia línea, con el color y el nombre de
la banda, como en el panel: las estaciones de una banda quedan juntas y se ve dónde termina una sin leer la
columna. Ahí las fijadas no suben: cada una se queda en su banda, en el lugar que le toca por frecuencia.

La lista tiene además las tres últimas columnas del panel: **VOACAP** (la chance de un QSO esta hora en la
banda de la fila, para el modo de la fila; un guion cuando VOACAP no da número a esa distancia, la marca LP
cuando el paso largo es el mejor y «aire» cuando receptores cerca tuyo escucharon esa zona), **Cerca tuyo**
(la marca del camino, los kilómetros hasta el receptor más cercano que la escuchó y su SNR) y **Escuchado
por** (quién la spoteó y, con ×N, cuántos skimmers a la vez). Cada celda explica el número en su tooltip, como
en el panel, y el de la fila, que aparece donde una parte no tiene uno o en el espacio libre de una celda,
dice hace cuánto se escuchó, cuándo alertó por primera vez y lo que suma el Marathon, una apertura VHF o la
actividad; la celda **Qué te falta** le agrega esas líneas a su texto y el código de la alerta dice su
nombre. Las tres ordenan. Los datos salen de `/api/v1/reach`: la ventana lo pide para las alertas más
nuevas cuando aparece una estación que no tiene y cada 20 segundos, y solo si hay una columna que lo muestre
(o un orden por ellas). Las diez columnas entran de una: la del aviso y la del país se pliegan en otras dos,
como en el panel. El código de lo que te falta va en la caja de la columna **Qué te falta** y el país va
abajo del indicativo, en la misma celda. Un clic derecho en cualquier encabezado abre el menú de **Columnas**,
con una casilla por columna (el indicativo siempre se muestra, **Mostrar todas** las trae de vuelta) y se
recuerda entre aperturas.

Los filtros son teclas. La banda, el modo y el continente van cada uno en su tecla, con la cuenta de
estaciones que mostraría y una barra de 2 px en el borde de abajo, del color del suyo y tan larga
como su parte de la actividad del grupo (una estación sola ya se ve). Los modos son los grupos que seguís (CW, fonía,
digital) y, con los modos digitales activados en Configuración, también FT8, FT4 y RTTY por separado;
las bandas son las que alertás. La tecla elegida lleva el borde de su color sobre el tinte del acento.
En la columna izquierda, las teclas parten la línea según el ancho que le des al panel.
**Te falta** es una fila de códigos solos, como en el panel: `ATN` sobre el acento, `DXF` sobre el verde, y
los demás con el borde del color que les toca, lleno, cortado o punteado según el caso; el nombre
entero está en el globo, y cuando hay uno elegido los otros se ven tenues. Están todos los
tipos que seguís en Configuración: DXPED FALTA, CONFIRMAR y YA TENGO, banda, modo y slot nuevos,
WATCHLIST, grid, prefijo e indicativo nuevos, **TE ESCUCHAN**, MARATÓN, ACTIVIDAD, 50-144 MHz y
VENTANAS.

**Más filtros**, al lado de la búsqueda, abre un menú encima de la lista con los tipos de alerta que no
tienen código, los **continentes** (cualquiera de los elegidos),
**Ocultar confirmados** (saca las
estaciones cuya entidad ya tenés confirmada en esa banda y modo; un grid o prefijo nuevo, o un país o zona
del Marathon que te falta, se queda) y **Solo LoTW** (los que subieron en los últimos 12 meses y todas las
DXpediciones). Tu propio indicativo y las aperturas de VHF pasan siempre por estos tres. **Limpiar filtros**
los limpia, y lo que Configuración esconde o apaga (continente, ocultar confirmados, LoTW, tipos en el
engranaje, bandas y modos) también se esconde o se apaga acá.
La tecla **Más filtros** dice cuántos de los suyos están puestos y prende su LED cuando hay alguno, así
que uno elegido ahí no se olvida con el menú cerrado. El menú se cierra con otro clic en la tecla, con un
clic afuera o con Esc, y la ventana siempre arranca con el menú cerrado.
Tres filtros más los aplica el agente: **Solo cerca tuyo** (las estaciones que oyó alguien cerca, filas de
spots incluidas), **Actividad** (un menú con cualquier activación o un programa: POTA, SOTA, IOTA, WWFF...,
que suma los otros spots de esas activaciones) y **Solo este indicativo**, que se pide con el botón de la
ficha de la estación o desde el menú de la fila, y se saca con la cruz de su chip. Estos no llevan cuenta,
Configuración puede esconder los dos primeros y **Limpiar filtros** los limpia. La ventana le nombra al agente
todos sus filtros en cada pedido, así que los chips que hayas dejado en el panel del navegador no se cuelan
en esta lista. Los filtros se recuerdan entre aperturas: los tipos, las bandas, los modos, los continentes,
Ocultar confirmados, Solo LoTW, Solo cerca tuyo y la actividad. La búsqueda y Solo este indicativo no, porque
son lo que estás mirando ahora, y una lista que abre filtrada por la búsqueda de ayer parece una lista a la
que le faltan alertas. Un filtro cuyo control esconde Configuración no vuelve prendido.

Los filtros también se pliegan, como en el panel. La flecha de la izquierda, al lado de la palabra
**Filtros**, esconde los chips y deja una sola línea que dice lo elegido, por ejemplo «Filtros 40m, 20m;
CW; EU», con el tinte del acento mientras haya algún filtro puesto. La búsqueda, el chip del indicativo
y **Limpiar filtros** se quedan a la vista. La ventana recuerda si los
dejaste plegados.

El menú **Lista** tiene **Sonido: sí/no**, apagado al principio y recordado entre aperturas. Con el sonido
prendido, una alerta que entra y que la lista muestra pita, como en el panel: tres pitidos para un ATNO y
dos para las demás importantes (prioridad 2); de la 3 para abajo no pita, ni una alerta que DX Agent ya
avisó antes de arrancar de nuevo. Si entran varias juntas suena un solo pitido, el de la más fuerte, y lo
que ya estaba en la lista al abrir la ventana, o cuando cambia la búsqueda, no suena.

Cuando sale una versión nueva, el aviso aparece en la barra de estado, al pie de la ventana, y no en
el encabezado. Es el mismo del panel pero sin fondo de color: **Versión nueva**
con un enlace a su página, **Bajando la…** mientras el agente la descarga y la verifica, y **lista**
con el botón **Instalar**. Instalar pregunta primero, porque DX Agent se reinicia, y solo anda desde la
PC donde corre el agente. La cruz esconde una versión que todavía no está lista hasta que salga otra, y
en una lista dice "después" hasta que abras la ventana de nuevo. Después de instalar, la ventana sigue
con su código viejo hasta que la cierres y la abras otra vez.

El menú **Archivo** tiene dos salidas distintas. **Cerrar la ventana** (Ctrl+Q) cierra solo la ventana:
DX Agent sigue corriendo atrás, con la radio, los spots y el panel en el navegador. **Salir de DX Agent**
pregunta primero, igual que **Detener** en el panel, apaga el programa y cierra la ventana; solo anda
desde la PC donde corre el agente, y desde otra la ventana queda abierta y la barra de estado dice por
qué. Junto a la versión, la marca **beta** avisa que esta ventana todavía no tiene todo lo del panel; un
clic en ella (o **Abrir el panel en el navegador**, en Archivo) abre el panel.

La estación no es un solo panel: la **Estación** (el indicativo, el país y lo que tenés), la **Grilla**
de bandas y modos y **Este indicativo** (lo que ese indicativo ya tiene) son tres paneles, cada uno
para llevar a donde quieras. Si tu log tiene QSOs con ese indicativo cargados con el DXCC de otro
país, Este indicativo lo avisa abajo, como el panel. Este indicativo dibuja lo que ese indicativo ya
tiene en las columnas de todas las bandas de su país y marca **NEW** en las casillas donde un QSO
sería una banda y un modo nuevos para el país, como la tabla del panel. Un indicativo que nunca
trabajaste trae igual las tres filas (CW, Fonía y DIGI) con sus NEW, y la leyenda de abajo lo
explica. Si el panel queda angosto y las tres letras no entran, la casilla queda con la N en lugar
de NEW. El globo de cada casilla dice si esa banda y modo está confirmada, trabajada o es nueva para
el país, o que todavía no la trabajaste con este indicativo. La grilla se dibuja según el ancho que tenga, así que en un panel angosto
entran todas las bandas en vez de cortarse, y el globo de cada celda dice qué QSOs la hicieron. Las
celdas que la estación ocupó en los últimos quince minutos llevan un anillo: toma el color de la
chance de VOACAP en esa banda y ese modo (verde desde el 50 %, amarillo desde el 10 %), y si no hay
número queda punteado, para que no se lea como un nivel. El anillo del último spot late. Un clic en
una celda con anillo sintoniza la radio en el último spot de esa banda y modo, como en el panel, y el
globo dice cuál fue y que se puede hacer clic para sintonizarlo. Con dos o más slices abiertos en
AetherSDR (o dos radios configuradas), el clic abre un menú con las teclas por slice para elegir en
cuál sintonizarlo. Con radio configurada, la Estación tiene su botón **Sintonizar**.

La ficha tiene el indicativo en la tipografía de lectura, con la estrella del seguimiento al lado;
abajo el país, la línea del DXCC, el continente, la zona CQ y la ITU, y los badges cuadrados del rango
en el Most Wanted y del estado (**ATNO**, trabajado y confirmado, o trabajado sin confirmar), cada uno
con el borde del color que le toca. Entre los badges y la raya están los **rumbos** desde tu QTH: el
paso corto en el acento y el paso largo en su naranja, cada uno con su brújula, los grados y la
distancia. Salen del locator de la alerta, si lo tiene; si no, de la grilla que la estación dijo en el
aire; y si no hay ninguna de las dos, del centro del país, y la ficha lo aclara. Con el pronóstico de
VOACAP a la vista, el paso que da por mejor esta hora en la banda y el modo elegidos queda teñido de
su color y el otro se ve más tenue; debajo, una línea dice cuál es y qué chance tiene, y si el paso
largo va por la línea gris lo avisa aunque VOACAP no lo elija. Por debajo del 10 % no se resalta
ninguno. Sin tu grilla en Configuración no hay rumbos que mostrar. Cierra con una raya y sus botones:
**Sintonizar** a lo ancho,
como la tecla principal del panel, con **Spotear** al lado, y **Ver solo este indicativo** debajo, con
los enlaces a **QRZ.com**, **HamQTH** y **DXWatch** de ese indicativo a su derecha, que abren en el
navegador del escritorio.

Con dos o más slices abiertos en AetherSDR, **Sintonizar** pasa a ser una tecla por slice, como en el
panel: arriba la línea que dice qué se va a sintonizar y qué slice, y cada tecla con la letra del slice
y dónde está ahora. La del slice que sintonizan las frecuencias de la lista va resaltada, TX marca el
que transmite y la del slice que transmite en el split queda apagada, con su globo: se mueve con el
split. Con dos radios hay una tecla por radio, o una por slice para la radio que va por TCI. Con un
solo slice queda la tecla de siempre.

El recuadro de la DXpedición del panel web acá es un panel aparte, **Club Log**, en una pestaña junto a la
Grilla, como Propagación y Quién la oye. Lo muestra el diseño DXpedición, o **Ver → Club Log**, y se
mueve, se flota y se cierra por separado. Sin estación elegida lo dice, y lo mismo si la estación no es
una DXpedición ni está subiendo su log en vivo a Club Log. Si lo es, trae las fechas (o cuántos días
faltan para que empiece), la vía de QSL, las fuentes que la anunciaron y la nota del anuncio. Debajo dice si estás en su log de Club Log, con la
grilla banda × modo: **✓** donde ya estás y **•** donde ellos salieron y vos no, y cuántos de cada uno.
Avisa los QSOs que están en tu log y no en el de ellos (un indicativo mal copiado, un QSO que no
anotaron o que todavía no subieron) y los que están en el de ellos y no en el tuyo. Si están subiendo
el log en vivo, una línea dice cuándo se movió por última vez, con el enlace al livestream. Le
pregunta a Club Log solo con el panel a la vista, y la respuesta se guarda diez minutos; **Actualizar**
vuelve a preguntar, por ejemplo justo después de trabajarlos. Sin log en Club Log, da la búsqueda de Club Log y la web de la
estación. Abajo van los enlaces a su log y al OQRS en Club Log, con la fecha de la última subida.

**Spotear** abre una línea en la misma ficha, con la frecuencia ya puesta (la de la alerta, o la de la
radio si la alerta no trae), el comentario de hasta treinta caracteres y la tecla de publicar; antes de
mandarlo pregunta, porque el spot lo ve todo el que esté conectado al cluster. Sin cluster conectado la
tecla queda apagada y el globo dice a dónde ir a configurarlo.

El que se llama
Mapa además abre el mapa en el medio. Los colores y
los textos no se copian: se leen de `static/app.css` y de `static/i18n/`, así que los trece temas del
panel y los cinco idiomas valen también acá. El tema que elijas en **Ver → Tema** se recuerda para la
próxima vez; `--theme` en la línea de comandos manda para esa corrida.

Otros dos paneles completan la ficha, en pestañas junto a la Grilla: **Propagación** y **Quién la oye**.
Propagación es la grilla de VOACAP para las próximas 24 horas UTC: una fila por banda (las que usás, según
Configuración), una celda por hora y, en cada una, la chance de un QSO en los dos sentidos con el modo que
elijas (CW, SSB, FT8, FT4, RTTY; al principio, el de la fila elegida). La hora actual lleva borde, la banda
del camino va en negrita, las celdas rayadas son las horas que andan mejor por paso largo, y un cuadro
vacío es una banda para la que VOACAP no da número a esa distancia. El globo de cada celda trae la chance,
el SNR que se necesita y el que hay, la MUF, el rumbo y de dónde salió el número de manchas de esa fila.
Abajo dice con qué se calculó (tu potencia, antena y ruido, y el SSN) y qué ionosondas la corrigieron.
Debajo va **VOACAP contra el aire**: cuántas veces acertó en los últimos 30 días, en total y por banda y
por hora UTC, con las tablas plegadas que se abren en un clic; el pliegue se recuerda para la próxima
vez. Es un solo resumen para todas las estaciones: se pide con el panel a la vista y VOACAP prendido, y
se guarda cinco minutos. Con VOACAP apagado en Configuración → Propagación el panel lo avisa y no pide
nada, como la pestaña del panel del navegador, que se esconde. Las 24 horas se piden una vez por estación
y hora: elegir la misma otra vez en los diez minutos siguientes no vuelve a pedirlas. Se piden mientras la
ficha o este panel estén a la vista: la ficha también las usa para marcar en los rumbos el paso que
VOACAP da por mejor. **Quién la oye** dice, en la banda del camino, si la estación se escuchó cerca tuyo
(RBN, cluster, WSJT-X), en qué otras bandas sí, y lista los receptores del más cercano al más lejano. Con
**Consultar PSKReporter** pedís los receptores de FT8 y FT4 (el agente permite una consulta cada cinco
minutos); con PSKReporter en vivo no hace falta el botón: el panel dice desde cuándo se sigue la estación y
cuántos receptores van.

Los **Ajustes** se editan en la ventana (Archivo → Configuración, o Ctrl+,), con las nueve pestañas
de la página del panel: Estación, Log, LoTW, Alertas, Propagación, Marathon, Fuentes de spots, Radio
y Otros. Adentro hay lo mismo que en el navegador: la estación y tus otros indicativos con su log; el log, de dónde sale, los backups y su carpeta, TQSL con sus ubicaciones,
Club Log, las claves del logbook de QRZ, los callbooks y Super Check Partial; lo que alerta —los
tipos, las actividades, las bandas, los modos y cada modo por separado—, la lista de seguimiento y la
de ignorar, la espera, lo que se queda en la lista, «cerca tuyo» y los pop-ups, más Telegram; la
propagación con la antena y su ganancia banda por banda, VHF con APRS y las ventanas; el Marathon; el
cluster, el RBN y PSKReporter; las dos radios, el CW con WinKey con sus mensajes y sus teclas, y el
keyer externo; y las DXpeditions, la interfaz, la telemetría y la API.

En la pestaña Log está también **Otra copia de DX Agent**, igual que en el panel: la carpeta compartida
con sus minutos y **Sincronizar ahora**, la dirección de la otra PC con su token y **Probar**, y debajo
cómo fue la última vuelta de cada camino y la dirección con la que la otra PC puede llamar a esta. Cómo
se arma y qué tener en cuenta está en el manual del programa, en «Dos copias de DX Agent con el mismo
log».

Van con eso las acciones de la página: **Probar** las rutas del ADIF, el ingreso de LoTW, un mensaje
de Telegram, una clave de QRZ y el puerto del WinKey; **Actualizar ahora** Super Check Partial;
**Importar** un ADIF; **Back up now**; y crear o revocar los tokens de la API, cuyo texto se ve
una sola vez, en un campo con **Copiar**, y ya queda en el portapapeles. **Buscar…** abre el diálogo de archivos de Windows, el de
la PC donde corre el agente.

Se guardan en `config.toml` con la validación del agente y el mismo cuerpo que manda la página, y lo
que la ventana no muestra de una sección queda como está en el archivo. Esas rutas de `/api/v1`
contestan solo desde la PC donde corre el agente.

El **formulario de QSO** está en el dock **QSO**, abajo. Al hacer clic en una alerta se llenan el
indicativo, la frecuencia y el modo, y los RST siguen al modo; la fecha y la hora (UTC) van con el
reloj hasta que las escribís. Guarda en el log del agente, el que elegís en Ajustes → Log. La
respuesta dice qué sumó (una banda nueva, un modo nuevo, un ATNO). Un QSO a medio escribir no se
pierde al cambiar de tema. Si escribís un indicativo a mano, la ficha, la Grilla, Este indicativo,
el mapa y el log siguen esa estación sin pisar la frecuencia ni el modo que cargaste, también al
guardar con Enter o con Guardar. Con dos o más slices abiertos en AetherSDR, debajo de los campos
aparecen las teclas por slice de la estación elegida, sin texto: sintonizás su spot en el slice que
elegís. Con un solo slice no aparecen.

Arriba del formulario hay una línea con la estación, la fecha y la hora UTC con las que se va a
guardar el QSO: las del formulario si las tiene, y si no las del reloj. Se escribe solo cuando cambia
lo que dice, una vez por minuto con el reloj.

Al lado del formulario hay dos docks más, **Historial** y **CW**, que en el panel son columnas de la
consola. Cada uno se mueve, se flota y se cierra por separado, y se vuelve a abrir desde
**Ver**; los diseños los muestran y los esconden junto con el formulario. En el historial, arriba van tus QSO con la estación del formulario: el indicativo, cuántos fueron y cuántos
confirmados, y las bandas en que la trabajaste, llena la que está confirmada. **Ver en el Log** abre la
vista Log con ese indicativo en la búsqueda y sin filtros. Debajo va cada QSO con la fecha, la banda,
el modo, los reportes y dónde está confirmado (LoTW, QSL de papel, eQSL: confirmado, solo enviado o
nada), con el lápiz para editarlo. Si hay más que la cantidad elegida, «y n más · verlos en el Log»
lleva al Log, igual que la cabecera. Sin estación en el formulario, el historial dice que escribas o
elijas un indicativo; si nunca trabajaste esa estación, lo dice con el indicativo. Abajo están los
últimos QSOs del log: tres por defecto, de 1 a 8 con el selector, y la cantidad se guarda. Con varios
indicativos, son los del log en el que guarda el formulario.

Mientras escribís el indicativo, **Super Check Partial** muestra debajo de los campos los que
coinciden, primero los de tu frecuencia, cada uno con su frecuencia y lo que sumaría trabajarlo. El
resto del único indicativo de tu frecuencia que empieza con lo escrito va tenue en la caja y Tab lo
toma; Alt+1 a Alt+9 eligen los demás. Si escribiste a mano un indicativo entero que no aparece, dice
«¿quisiste decir?» con los que están a una letra de distancia, y si no lo vio en ningún lado, lo dice;
tus propios indicativos se nombran y nunca se ofrecen. Al elegir uno queda el indicativo y arranca el
QSO.

Con el WinKey prendido, el formulario toma las teclas de la consola del panel: AvPág y RePág en
cualquiera de las cajas cambian la velocidad, que se ve en la columna del CW al lado del formulario y
sale cuando dejás de apretar, y F1 a F10 mandan los mensajes. Esc para el WinKey, y una frecuencia
escrita en el indicativo y Enter sintonizan la radio. **ESM** se prende desde esa misma columna, que
además dice qué va a hacer Enter en la caja donde está el cursor. Con ESM, Enter sin indicativo manda CQ (F1); con
indicativo manda el reporte (F2) y te deja en RST recibido con el reporte seleccionado, y ahí Enter
loguea el QSO y después manda TU (F3); si borraste el RST recibido, manda «?» para que lo repita.
ESMON y ESMOF escritos en el indicativo lo prenden y lo apagan.

La pestaña **Ventanas** está al lado de la Estación: los países que te faltan, con su puesto en el
Most Wanted de Club Log, sus 24 horas en una línea de barras con la hora en curso marcada, y cuántas
horas se escuchó cada uno. Arriba se elige entre **Faltan** y **Todos** (los escuchados, trabajados o
no, como en el panel), y se ordenan por nombre, por ese puesto o por esta hora. La lista trae todos
los países que el agente tiene contados, no solo los primeros. Al hacer clic en uno se abre su
detalle, como en el panel: sus bandas por las 24 horas en una grilla (cuanto más marcada la celda,
más veces se escuchó cerca tuyo), y debajo la banda con su modo, las veces y su mejor hora, con
**Volver a la lista**. La ventana le pregunta al agente
al abrir la pestaña, y después una vez por minuto mientras está a la vista: del lado del agente el
cálculo es un segundo de conteo.

La radio es un panel propio, **Radio**, que abre en el medio del frente, armada como la bandera del VFO de AetherSDR. En la cabecera
van la letra del VFO con el color de su slice, el modo y la banda, y a la derecha **SPLIT** y **TX**:
SPLIT está tenue cuando está apagado y muestra cuánto transmitís más arriba o más abajo cuando está
prendido, y un clic lo prende o lo apaga; TX se pone en rojo mientras la radio transmite. Abajo va la
frecuencia, grande, en la tipografía de lectura. La rueda del mouse sobre una cifra la mueve en esa
cifra (arriba suma), y la frecuencia sale cuando la rueda se detiene, como en el cuadro del panel. Con
doble clic, o con Enter si tiene el foco, se abre un campo para escribirla en MHz (14.025), kHz
(14025) o Hz (14025000). Con el teclado, izquierda y derecha eligen la cifra, y arriba y abajo la
mueven. En split, una línea más chica muestra dónde transmitís, y también se mueve con la rueda. Si la
radio da el S-metro, va debajo, con su escala hasta S9 y +20, +40 y +60. La ventana sigue los eventos
`radio` del agente (`/api/v1/events`), así que todo esto se mueve con el dial y no espera a la próxima
consulta; si la conexión se corta, se reconecta sola.

Con AetherSDR, cada uno de los otros slices tiene su propia línea debajo del VFO: su letra en el color
del slice, la frecuencia (la rueda del mouse sobre una cifra la mueve en esa cifra, y un doble clic
deja escribirla), la banda y el modo. Todo lo de esa línea manda a `/api/v1/rig/slice` y mueve ese
slice solo, sin tocar el split ni el que sigue el formulario; la rueda sigue la misma regla que la del
VFO: se ve al toque, sale cuando la rueda se detiene 150 ms, un pedido a la vez por slice y gana el
último. El slice que transmite en el split tiene su línea con TX y no cambia de banda: si elegís otra,
la barra de estado dice por qué y la línea vuelve a lo que dice la radio. Con dos radios, los slices
son los de la radio que va por TCI.

Arriba del panel **Controles**, a la izquierda, están las teclas de banda de la radio: veinte, con la
de la banda en la que está marcada con el borde del acento, y un clic mueve la radio. Con flrig y su
protección de TX en «block», la radio se muestra pero no se mueve desde acá, igual que en el panel; si
no hay radio configurada o no contesta, el panel lo dice una sola vez y no desaparece. Al hacer clic en una alerta
la radio va al spot, como en el panel.

El **WinKey** vive en el dock **CW**, al lado del formulario, donde lo tiene el panel. Su cabecera lleva **−** y **+** con la velocidad, el botón **ESM** y, al lado, lo que va a
hacer Enter en el formulario; después sus mensajes y **Parar**, con el cuadrado y la marca **ESC** del panel (si el dock se
angosta, esos dos se esconden y la palabra queda entera). El mensaje que sale se ve debajo: lo
que el WinKey ya mandó en el color de acento y lo que falta tenue, hasta que termina (o lo que dura a
esa velocidad, si el WinKey no avisa letra por letra). La ventana sigue los eventos `cw` del agente,
así que una velocidad o un ESM cambiados desde otro panel se ven acá en el acto.

Si en Ajustes elegiste **el keyer externo** (el CW / Voice Keyer de LU5FF) para mandar el CW, el dock
**CW** muestra su caja en lugar de la del WinKey: **Abrir el keyer** lo arranca si no está corriendo o
trae su ventana al frente, y **Alt+K** hace lo mismo. La barra de estado dice si se abrió, si vino al
frente o por qué no se pudo. Cada estación que elegís en la lista, el mapa o el bandmap va al
formulario del keyer, como desde el panel: solo las de CW y SSB, una vez por estación, modo y
frecuencia, y mientras el keyer esté abierto.

Debajo de las teclas de banda, en el mismo panel, siguen los controles, armados como el RX Controls de AetherSDR. Arriba están
el modo, el paso de la rueda (**STEP**) y la antena. Después, el filtro de recepción dibujado como en
la radio, en el color del slice, con los anchos que se usan en ese modo; arrastrando un borde del
dibujo, o con la rueda sobre él, lo abrís o lo cerrás. Siguen el volumen y el balance (con marca en el medio y doble clic para centrarlo), con **Silencio**, el AGC y su umbral, el squelch,
RIT y XIT con su corrimiento, y NB, NR, ANF y el bloqueo del VFO. Los controles están siempre: lo que
la radio no deja mover por CAT queda en gris, y el tooltip lo dice. Con TCI (una Flex a través de
AetherSDR, Thetis o ExpertSDR) se mueve todo menos la antena, y lo que cambiás en el programa aparece
en el acto. Con Hamlib se mueve lo que la radio declara en su `dump_caps`: un IC-9100 mueve el
filtro, el volumen, el squelch, el AGC, NB, NR, ANF, el bloqueo y la antena, pero no RIT, XIT, el
silencio ni el balance. Después de cambiar el filtro por Hamlib, el agente vuelve a leer el ancho:
si la radio quedó en otro paso, se muestra ese, y si quedó como estaba, avisa `the radio reads … Hz`.
Pasa con un TS-590 en Hamlib 4.5.4, que acepta el pedido y no lo aplica; la 4.7 ya lo aplica.
Cada lectura por CAT tarda (de 50 a 650 ms en un IC-9100), así que el agente
lee esos controles cada 10 segundos y solo mientras el panel está abierto. Un control sale como la
frecuencia: se ve en el acto y se manda cuando queda quieto, uno por vez, y gana el último. Mientras
la radio transmite, el agente no toca nada. STEP es lo que mueve la rueda fuera de las cifras de la
frecuencia, y también Re Pág y Av Pág.

El **bandmap** es un panel propio, y hay uno por radio cuando la configuración tiene dos. Muestra la
banda de esa radio con los indicativos ordenados por frecuencia, el VFO a la vista y los últimos 30
minutos detrás. En el borde de ahora van las etiquetas, con los modos digitales agrupados en una por
modo y tramo («FT8 · 37»), el color de la alerta de la lista y gris para el spot que no generó
ninguna, cada una con su línea a la frecuencia. Hacia el otro lado queda el rastro: un punto por cada
estación que se spotea, una diagonal cuando se mueve y una mancha en la frecuencia donde se arma el
pile-up. El ancho del filtro de recepción se dibuja sobre el VFO, y cuando el comentario del spot dice
«UP 5» o «UP 5-10», un corchete marca dónde escucha la expedición. La forma del panel decide el
dibujo: si lo ponés en un costado la frecuencia corre para abajo y el rastro va al costado; si queda
abajo, la frecuencia corre a lo ancho y el rastro sube. Se puede flotar y dejar en otro monitor, y la
ventana recuerda dónde quedó. La rueda acerca y aleja, arrastrar mueve por la banda, un clic
sintoniza la radio de ese panel (con dos o más slices en su AetherSDR, abre un menú con la tecla de
cada slice para elegir en cuál) y el clic derecho abre la ficha de la estación. Con el teclado, las
flechas recorren las estaciones en el sentido en que se ve la banda, Enter sintoniza la elegida y con
Mayús van solo por las que generaron una alerta. **Solo la lista** deja las estaciones que la lista
muestra, y **◎** vuelve al VFO. Se le pregunta al agente cada dos segundos y solo mientras el panel
está a la vista, nunca por cada spot. Con dos radios, un clic en el encabezado del panel, donde están
el nombre y la frecuencia de su radio, la hace la activa: la que sigue el formulario del QSO y la que
sintonizan las frecuencias de la lista. Con una radio por TCI en AetherSDR, el menú contextual del
bandmap tiene la opción **Mostrar el espectro detrás del bandmap (beta)** para dibujar el
panadaptador detrás de los indicativos y del VFO, sobre una escala fija respecto del piso de ruido y
con la rampa de calor de AetherSDR (azul en el piso, verde y amarillo en el medio, rojo en las
señales fuertes). Se pide una vez por segundo solo mientras el panel está a la vista, y si la radio
no manda filas o está en otro modo, una línea debajo del encabezado dice por qué. Con la misma
opción, la estela se vuelve un waterfall: lo que se escuchó en cada frecuencia en la última media
hora, con la misma escala de tiempo que los puntos de los spots, así que cada punto cae sobre la
señal que lo originó. El piso de ruido no se pinta, y cada columna se queda con lo más fuerte de su
tramo, así que basta un período de FT8 para que quede marcado. La historia empieza cuando se prende
la opción, se guarda en la ventana mientras está abierta y se borra al apagarla.

La **Lista** filtra como el panel: las fichas de arriba son los tipos de alerta (ATNO, DXpedición
que falta, banda nueva, modo nuevo, banda+momento, seguimiento, su hora), después las bandas y los
grupos de modo, y el buscador. Lo que está tildado viaja al agente en el mismo pedido que hace el
panel; sin nada tildado se ve todo, y **Limpiar filtros** los saca todos. El buscador toma un
indicativo, un país o un grid, como el del panel, y espera una pausa antes de preguntar.

En **Mapa**, la casilla **Admin-1** del menú **Capas** muestra los límites de provincias, estados y
regiones al acercar desde 6×. La primera vez que se prende, el agente descarga 21 MB; la capa
queda guardada durante la sesión y la ventana recuerda si estaba prendida.

La casilla **Husos horarios**, en el mismo menú, dibuja las líneas de los husos y, donde hay lugar, la
hora local de cada uno con su desfase abajo, como en el panel: gris donde es de noche, y sin horario
de verano. En tierra son los husos de OpenStreetMap (ODbL) y en el mar, los de Natural Earth. La capa
viene con el programa, así que no se descarga nada; las horas se actualizan solas cada minuto y la
ventana recuerda si estaba prendida. Debajo, **Con colores** pinta cada huso con el tono de su hora,
igual que en el panel (el mismo color es la misma hora, más fuerte en tierra y más suave en el mar); se
puede apagar y la ventana recuerda la elección.

En el medio hay cuatro vistas, como el segmento del panel: **Lista**, **Log**, **Expediciones** y
**Mapa**. Cada pestaña lleva su ícono y su color, y la elegida se subraya con ese color, como en el
panel. El log es una sola tabla dibujada, como la línea de tiempo de Expediciones: una fila por
QSO con su hora UTC (el año solo cuando no es el actual), el indicativo, la banda, los kHz, el modo,
el RST, el país, el nombre, el grid, la confirmación y el comentario. En una ventana muy angosta se
ocultan, en este orden, el comentario, el RST, el nombre, el grid y el país. La columna **CFM** dice de un vistazo cómo está
cada QSO en LoTW, en Club Log y en QSL de papel, con los colores del panel, y la leyenda arriba de
la tabla explica qué significa cada uno; el tooltip de la fila cuenta el QSO entero. El nombre de
cada columna ordena por ella, el mismo nombre otra vez lo da vuelta, y la columna en uso dice para
qué lado va; la cabecera queda fija sobre el scroll y mide la tabla, así que nunca se corre. Arriba,
la cuenta a la izquierda y las herramientas a la derecha se parten en líneas cuando la ventana es
angosta, y el buscador no lleva ancho fijo: espera una pausa antes de preguntar. Cada página trae
25 QSOs (se puede pedir 50, 100 o 200, como en el panel) y **Más** agrega la siguiente abajo.
Mientras llega una página la anterior queda a la vista, y si no hay QSOs, si la búsqueda no
encuentra ninguno, si los filtros no dejan pasar ninguno o si el agente no contesta, la vista lo
dice en lugar de quedar en blanco. Al hacer clic en un QSO, su estación queda en la ficha, en el
formulario y marcada en la propia tabla; con el teclado, arriba y abajo recorren las filas y Enter
elige. Si usás el logbook propio de DX Agent (y no un archivo ADIF), cada fila muestra la casilla,
el lápiz para editar el QSO en el formulario de abajo (**Guardar cambios**, **Borrar** y
**Cancelar**) y la cruz para borrarlo con confirmación, y al guardar o borrar la tabla se actualiza
sola. También se actualiza sola cuando llega un QSO desde otro programa por UDP o de otra copia, sin
tener que ordenar las columnas. Con el logbook propio, arriba de la tabla están los botones de subida y bajada (**Subir a
LoTW**, **Bajar de LoTW**, **Subir a Club Log**, **Subir a QRZ** y **Bajar de QRZ**), como en el
panel: cada uno aparece solo si su servicio está configurado (TQSL y la ubicación de estación, el
email y la contraseña de Club Log, o la clave de QRZ.com del indicativo), y si no está listo queda
apagado con el motivo en el tooltip. Los de subida dicen cuántos QSOs quedan por mandar; si no hay
ninguno, avisan en una caja y no llaman al agente, y si hay, piden confirmación con el detalle por
indicativo (para LoTW, con la ubicación de TQSL). Mientras un trabajo corre, su botón queda apagado
y debajo aparece una caja con lo que está haciendo, el paso en el que va, una barra y el tiempo
transcurrido, que se actualiza cada segundo. Al terminar, la caja pasa a verde si salió bien o a
rojo si falló, con la hora y el error; la que salió bien se va sola al minuto, salvo con el puntero
encima, y la que falló queda hasta que la cerrás con la ✕. La bajada de LoTW lista los indicativos
que confirmaron, con su banda y modo, cuántos quedaron afuera y el botón **Verlos en el log**, que
deja puesto el filtro de la última bajada. Al terminar un trabajo la tabla se vuelve a pedir sola;
si terminó mientras mirabas otra vista, la barra de estado lo cuenta y el log se actualiza al
volver. Si el agente no deja arrancar el trabajo, el motivo queda en una caja roja. **Pasar a** aparece
solo con más de un indicativo y si lo prendés en Configuración → Log → **La vista Log** → Pasar a
otro indicativo (`[logbook] move`, viene apagado, como en el panel): con QSOs tildados, un botón
por indicativo los pasa a su logbook. **Duplicados**
aparece solo si lo prendés en Configuración → Log → **Duplicados** (viene apagado, como en el
panel) y abre la sección del
panel en una ventana aparte: los QSOs que el log tiene más de una vez, agrupados por indicativo,
minuto y banda, con cuántos sobran en cada grupo, el detalle de cada uno y el ✕ para borrar el que
elijas (queda guardado aparte en el logbook). **Reparar todos** pregunta primero y deja uno de cada
grupo, el más completo o el que ya está subido, como el panel. **QSL en papel** abre la sección de
tarjetas: escribís el indicativo de la tarjeta (o el que está elegido en la lista viene puesto) y
aparecen tus QSOs con él; tildás los que confirma, elegís si fue por buró o directa y el día, y
**Marcar recibida** o **Marcar enviada** los marca. Si un QSO ya tiene tarjeta de ese lado, el botón
dice **Guardar cambios** y **Desmarcar** la saca. Después de marcar, el indicativo se limpia para la
próxima tarjeta, y la tabla del log muestra la tarjeta en su columna. **Exportar ADIF** guarda los
QSOs que la vista muestra, con su búsqueda y sus filtros y con todos sus campos, del más viejo al más
nuevo, en el archivo que elijas; si no hay ninguno, lo dice sin abrir la ventana de archivos. El
archivo lo arma el agente y la ventana lo guarda donde elegís; al terminar, la barra de estado dice
cuántos QSOs fueron y dónde quedó.

**Importar QSOs…** está al lado de **Exportar ADIF** y hace lo mismo que el botón del panel: abre
la ventana de archivos y agrega los QSOs del ADIF (o del .zip de un backup) al logbook del
indicativo que muestra la vista Log; con **Todos** y más de un indicativo, antes abre un menú para
elegir en cuál. Si el archivo trae QSOs sin STATION_CALLSIGN y tenés más de un indicativo, pregunta
a qué logbook va lo de cada operador antes de importar. Mientras corre, la caja de trabajos de abajo
muestra el archivo, el indicativo y cuántos QSOs van; al terminar dice cuántos entraron, cuántos ya
estaban, los operadores que mandaste a otro logbook, los que quedaron afuera y los de otros
indicativos, o el error, y la tabla se vuelve a pedir sola para mostrar los QSOs nuevos. Es el mismo
camino que **Importar ADIF…** de Configuración → Tu logbook: ese botón sigue ahí y muestra el mismo
progreso y resultado.

**Completar con el callbook** está después de **Importar QSOs…** y hace lo mismo que el botón del
panel: toma los QSOs que muestran la búsqueda y los filtros y no tienen nombre, QTH o grilla, y
completa solo los campos vacíos (nombre, QTH, grilla y, de paso, estado y condado) con lo que
contesten las cuentas de callbook configuradas (primero, lo que ya dicen tus otros QSOs con el mismo
indicativo, sin consultar a nadie),
una consulta por indicativo y con una pausa entre consultas. Antes de empezar cuenta cuántos QSOs e
indicativos hay y te dice con qué cuentas va a consultar; si no hay ninguna, te ofrece abrir
Configuración → Log, y si no hay nada para completar lo dice ahí mismo. Mientras corre, la caja de
trabajos muestra cuántos QSOs se completaron y el paso en que va, con el botón **Frenar**; al
terminar dice cuántos quedaron completos y cuántos indicativos no conoce ningún callbook, y qué
callbook quedó afuera y por qué (un login rechazado o una cuota lo dejan afuera y los demás siguen),
o el error si no quedó ninguno, y la tabla se vuelve a pedir sola. Lo que ya estaba
escrito no se pisa. Si el trabajo se arrancó en el panel, o terminó mientras mirabas otra vista o
con la ventana cerrada, al abrir el Log la caja sigue el progreso o muestra el resultado una sola
vez, y la tabla trae los datos nuevos.

Si esta copia sincroniza con otra, arriba de la tabla hay un botón **Sincronizar copias**, al lado de
los demás: manda lo tuyo y trae lo de la otra, y mientras corre queda ocupado. Su tooltip dice cuándo
fue la última vuelta y, si hubo, el error. Cada vuelta que hay algo que contar sale en la barra de
estado, al pie de la ventana, como «Otra copia: …»; si la vista Log está a la vista y llegaron
cambios, la tabla se recarga sola. La copia que solo contesta no tiene el botón: cuando le llegan
cambios lo dice en esa misma barra. El manual del programa lo cuenta en «Dos copias de DX Agent con el
mismo log».

Los **filtros del log** están en un panel en la columna izquierda, debajo de **Controles** y
agrupados por tipo como la pestaña Log del panel: **Banda**, **Modo**, **LoTW**, **Club Log**,
**QSL en papel**, el país nuevo sin confirmar, y el país o prefijo y las fechas. Cada pastilla dice
cuántos QSO listaría, con los demás filtros como están, y un clic elige uno; otro clic en la misma
lo saca. **Limpiar filtros** los saca todos. Aparecen con la vista Log y se van con las demás: en la
lista, el mapa o las expediciones no filtran nada. Si se cierra el panel, queda cerrado hasta volver
a abrirlo desde **Ver**, incluso después de reiniciar la ventana.

La ventana se acuerda de cómo la dejaste: al cerrarla guarda el tamaño, dónde quedó cada panel
(movido, flotado, cerrado o tabificado) y el diseño en uso, y al abrirla los repone. **Ver →
Restablecer ventanas** vuelve el diseño en uso al arreglo con el que abre: la Radio entre los dos costados del frente
y En aire y fuentes debajo, Estación y Ventanas a la derecha, el formulario del QSO abajo con el
bandmap al lado, y Controles con los filtros debajo, a la izquierda (los de la lista con la Lista y el
Mapa, los del Log con el Log; Controles se queda con el alto que muestra, como mucho media columna), y la ventana al tamaño de fábrica. Los otros diseños quedan como los
dejaste, y el resto de las preferencias no se toca. Trae también los paneles que flotan en otra pantalla.

Cada panel se agarra por su barra de título: los seis puntos de la izquierda y el cursor de mano
marcan de dónde. Con el panel flotando, el botón de las dos ventanas cambia a **Volver a su lugar** y
lo devuelve a donde estaba; el doble clic en el título hace lo mismo. Los paneles de la derecha se
pueden angostar hasta 260 px.

Cada panel flota solo: se pueden apilar en pestañas adentro de la ventana, pero no se arrastra un
grupo de pestañas entero afuera. Para sacar uno del grupo, tirá de su pestaña hacia afuera de la
barra, o arrastrá su barra de título. Para volver a acoplarlo, soltalo sobre otro panel: con el
puntero en la barra de título o en las pestañas de ese panel entra como pestaña, y con el puntero en
el cuerpo queda arriba, abajo o al lado, según el borde más cercano. Un panel flotante que soltás con la barra de título fuera de la
pantalla, o que queda en un monitor que desconectaste, vuelve solo a una pantalla con la barra a la
vista, para que siempre lo puedas agarrar.

Un panel que acoplás conserva el tamaño que le diste mientras flotaba. En una columna de los costados
conserva el ancho, y también el alto si comparte la columna con otros paneles; abajo conserva el alto,
y también el ancho si comparte la fila. Si queda solo en su columna, ocupa todo el alto, porque no hay
otro panel que se quede con el resto. Cuando sacás o cerrás un panel, los demás conservan su tamaño y
el lugar que deja pasa al centro.

Si acomodás los paneles de una forma que no entra en la pantalla (por ejemplo, el bandmap y el
formulario del QSO apilados en una columna angosta), la barra de estado lo avisa con los píxeles que
faltan, y **Ver → Restablecer ventanas** los vuelve a acomodar. El bandmap tiene su propia barra de
desplazamiento cuando le falta alto.

**Expediciones**, entre el log y el mapa, son las DXpediciones del agente en una sola tabla, como la
línea de tiempo del panel: una fila por expedición, las que están en el aire y las que empiezan en el
próximo mes juntas, sobre los días desde hace una semana hasta dentro de un mes, con hoy marcado y
los días siempre a la vista al hacer scroll. La barra lleva el nombre del país y el color de lo que
tenés de él: ATNO, no confirmado, pocas de tus bandas, casi todas o todas (la cuenta es contra las
bandas en las que alertás, «5 de 12 bandas»). Una fecha que nadie anunció se desvanece. Las que se
spotearon en los últimos minutos van primero, con su frecuencia y su modo en una columna propia; al
hacer clic en una, su indicativo va a la estación y al formulario, y la radio se mueve al apretar la
frecuencia de una que está en el aire. Arriba se elige el orden (en el aire, estado, Most Wanted o inicio) y
**Solo las que faltan**, como en el panel. Mientras la vista está abierta le pregunta al agente cada
minuto, porque cuáles están en el aire cambia minuto a minuto; si no pudo preguntar, lo dice en vez
de mostrar una tabla vacía.

**Marathon** aparece en la barra mientras seguís el CQ DX Marathon (se activa en Configuración del
panel web), con tus puntos al lado del nombre, como la pestaña del panel. Arriba dice cuál es (el
anual o el Sprint), sus fechas, si está en curso y qué modos cuentan, y debajo los países, las zonas
y los puntos. Después vienen las 40 zonas CQ, con las trabajadas en verde, y los países: los
trabajados, del más reciente al más viejo y cada uno con el QSO que lo sumó, o los que faltan, con su
continente. El buscador encuentra un país por el comienzo del prefijo o por cualquier parte del
nombre. El puntero sobre una zona o un país muestra el QSO que cuenta, y un clic en un país
trabajado lleva esa estación a la ficha y al formulario. La lista se pide al abrir la vista, y de
nuevo solo cuando el agente avisa que cambiaron los puntos, el período o los modos; los puntos de la
barra salen del estado que la ventana ya consulta. Si apagás el Marathon con la vista abierta, la
vista lo avisa, y la pestaña desaparece cuando pasás a otra vista. Arriba van los filtros, en dos filas: **Modo** (Todos los modos, CW, Fonía,
Digital y Classic) y **Banda** (las once, de 160 a 6 m; las que no tienen QSO salen atenuadas, pero se
pueden elegir), cada uno con su total. Al elegir uno, la ventana le pide esa vista al agente y lo
recuerda entre arranques. Debajo, en grande, tu puesto en el leaderboard público con el día en que
cargaste el envío y, si no coincide con los puntos de tu log, el puntaje declarado; con un filtro que no es el modo de tu envío, el puesto que tendrías con los puntos de tu log
en esa categoría (marcado con ≈) y, abajo, el de tu envío. Después vienen los países, las zonas y los
puntos de la vista, y toda la vista se desplaza junta. **Bajar
ADIF para el envío**, debajo de los puntos, guarda en la PC los QSO del período como un archivo ADIF
para subir en entry.dxmarathon.com: el nombre que propone dice si es el anual o el Sprint y el año. Al
lado, si tu log ya suma más que lo declarado, el aviso de volver a cargarlo.

**Referencias** aparece en la barra cuando elegís una **Actividad** en los filtros de la lista, como
la pestaña del panel: los parques, cumbres, islas y castillos que trabajaste, separados por programa
(POTA, SOTA, IOTA, WWFF…) y con la cuenta de cada uno. Arriba están las tres cuentas de ese programa
—trabajadas, confirmadas y por QSL de papel— y las cuatro vistas del panel (todas, confirmadas, por
QSL y sin confirmar), con el buscador por referencia, nombre o lugar. Cada fila lleva el código, el
nombre y el lugar, las bandas en las que la trabajaste, el mes del último QSO y una **C** o una **W**,
como la marca del panel: confirmada (en LoTW o por QSL) o trabajada sin confirmar. El programa que
abre es el que elegiste en la Actividad, o el que más referencias tiene; se cambia con los botones de
arriba. Se pide al abrir la vista y cada cinco minutos mientras está a la vista, y el agente contesta
«no cambió» mientras no registres un QSO, así que la misma lista no viaja de nuevo.

El **mapa** es la última vista: el mundo con los colores del tema (océano, tierra, bordes y grilla
propios de cada uno) y los spots del momento como puntos del color de su tipo, más grandes los ATNO, con un borde fino
del color del panel para que no se fundan donde hay muchos juntos.
Los puntos crecen con el tamaño del mapa y, un poco, al acercarlo. Los que el agente ubica en el centro de su país se corren un poco para no taparse, y al pasar el
puntero dicen que el lugar es aproximado. Como en el panel, un spot de 10 minutos o más se ve más
tenue y uno de 30 o más, todavía más, salvo el elegido. Una estación en un parque o en una cumbre
se dibuja en ese lugar. Con un filtro de **Actividad** elegido, el parque es un pino, la cumbre una
montaña y cualquier otro lugar un cuadrado, en rojo si no trabajaste la referencia, en ámbar si la
trabajaste y en verde si la tenés confirmada; las activaciones que no dieron alerta también van, en
gris, o en ámbar si serían una referencia nueva. La estación elegida trae los receptores que la
escucharon, en verde los cercanos y en gris los lejanos, según las bandas y los modos elegidos.
La rueda acerca, arrastrar mueve, y un doble clic o **Ver el mundo entero** vuelven al
principio; de cerca aparecen los estados y las provincias. El mapa plano da la vuelta de costado: al
arrastrarlo pasa la línea de cambio de fecha y sigue, como el del panel, y arriba y abajo frena en
los polos. El nombre del punto se dibuja cuando importa (el elegido, los ATNO, las DXpediciones) y para
todos al acercarse, sin encimarse. Arriba, la barra dice cuántos spots hay; si no hay ninguno lo dice,
y si los contornos no se pudieron traer, también. El cuerpo de 3 MB se pide una sola vez y se guarda:
al cambiar de tema el mapa se pinta con lo que ya tenía. Al hacer clic en un punto pasa lo mismo que
al hacer clic en la lista: la estación va a la ficha, al formulario y a la radio. El puntero sobre un
punto dice indicativo, frecuencia, banda, modo y país, y aclara cuando el lugar es el centro del país
y no su grilla; en un parque o una cumbre suma la referencia y, con una Actividad elegida, si la
trabajaste.

Un clic en tierra, donde no hay ningún spot, elige el país de debajo y lo abre en la ficha de la
estación, con el nombre, la grilla y el rumbo y la distancia a su centro. Si el punto no cae en
ningún contorno, como una isla chica o un arrecife, elige la entidad cuyo centro está a menos de 2,2
grados. Sirve en las tres proyecciones, y un arrastre no elige nada.

Cuando la estación se elige fuera del mapa, desde la lista, el bandmap o WSJT-X, la vista va hasta
ella por el camino corto si quedó fuera; si ya se ve, no se mueve, y un clic en el mismo mapa nunca
la mueve. En la azimutal la vista sigue centrada en tu QTH, y el globo sigue mirando a donde lo dejaste.

Las capas que se dibujan sobre el mapa (las zonas, Admin-1, los husos horarios, las referencias, las DXpediciones y APRS)
están en el menú de la tecla **Capas**, que dice cuántas hay prendidas; la proyección queda en la
barra. Al final de la barra hay cuatro íconos, y el puntero encima de cada uno dice qué hace: **Ver el
mundo entero**, **Sin paneles**, **Otra ventana** y **Guardar en PDF…**.

**Sin paneles** deja el mapa en toda la ventana, sin los
paneles ni el encabezado; el mismo ícono, o **Esc**, los devuelve como estaban: los paneles cerrados
siguen cerrados, los flotantes vuelven a flotar y las fuentes quedan plegadas si lo estaban. **Otra
ventana** abre el mapa en una ventana propia, que se maximiza y se lleva a otro monitor, y guarda su
tamaño y su lugar para la próxima vez. Es el mismo mapa: pinta lo que la ventana ya tiene y no le pide
nada nuevo al agente, así que el ritmo de las capas no cambia. Mientras está aparte, la página del
mapa dice dónde está y tiene el botón para traerlo; cerrar esa ventana hace lo mismo. Si el programa
se cierra con el mapa aparte, la próxima vez abre así.

**Guardar en PDF…** guarda el mapa en un PDF del tamaño que
tiene el lienzo en ese momento, tal como se ve en pantalla (la proyección, el zoom y el encuadre,
las capas y la estación elegida con su camino), sin el puntero ni la tarjeta de la grilla. Se
dibuja con las mismas formas y letras que la ventana, así que se ve nítido al hacer zoom. Abre
la ventana de guardado con el nombre `dx-agent-mapa-AAAAMMDD-HHMMZ.pdf` (UTC), y la barra de
estado dice dónde quedó o por qué no se pudo guardar. Anda también con el mapa en su propia
ventana.

En la misma barra, después de las capas, está **Filtros**, con los filtros de la lista para
cambiarlos sin salir del mapa. La tecla dice cuántos hay prendidos, y al lado aparece cada uno como
en su tecla: el tipo con su código en el recuadro (B+M), la banda y el modo con su color, y el resto
en palabras; sin ninguno dice «ninguno, se ve todo». Al tocarla se abre un menú con las bandas, los
modos, Te falta, los demás tipos de alerta, los continentes, Ver, la Actividad y **Limpiar filtros**,
con las mismas cuentas que en la lista. Son los mismos filtros: lo que cambies acá cambia la lista, y
al revés. Anda igual con **Sin paneles** y con el mapa en otra ventana, donde la lista no se ve. La
búsqueda y el filtro de un solo indicativo se cambian en la lista, pero el resumen los nombra.
**Te escuchan** tiene su propia tecla antes de Filtros, porque en el mapa también dibuja quién te
escucha, cada arco del color de la banda en que te escuchó (con el puntero sobre un receptor, la línea de abajo
dice banda, modo, señal en dB, distancia, por dónde llegó el reporte y hace cuánto): prendela y apagala desde ahí, igual que en la lista. En el mapa es una capa y
no un filtro: con ella activada siguen las estaciones que dejan los demás filtros (los otros tipos
elegidos, o todos si no hay ninguno), mientras la lista muestra solo los spots de tu indicativo.

Sobre el mundo se ve el lado de noche y el borde entre el día y la noche, la grisalla. La posición del
sol se calcula con la misma cuenta que usa el panel, así los dos coinciden, y el mapa la rehace cada
minuto mientras está a la vista, nunca por spot. En los temas oscuros se pintan el tinte y la línea;
en los claros, solo el tinte, como en el panel.

Arriba del mapa están las capas de diploma, **DXCC**, **WAZ**, **ITU**, **WAS** y **Grillas**, y se ve
una por vez: un clic la prende, otro la apaga, y la que dejaste prendida vuelve la próxima vez que
abras la ventana. Cada entidad, zona, estado o cuadrado trabajado se pinta con los tres colores del
panel (confirmado, trabajado y sin trabajar), y al lado de los botones va la cuenta del diploma, por
ejemplo «2 confirmadas · 3 trabajadas · de 340». Debajo de los botones, dos menús eligen qué cuenta,
como la barra de diplomas del panel, y cada diploma recuerda los suyos:

- **DXCC:** Mixto, Fonía, CW, Digi, Satélite y Challenge.
- **WAZ:** sus modos, Satélite, EME y 5BWAZ, cada uno desde su propia fecha.
- **ITU:** sus modos y las clases por banda (Classic, 5BWITUZ, WARC y 160 m).
- **WAS y Grillas:** por modo.

En una vista por banda, «todas las bandas» toma la banda de la lista cuando hay una sola elegida, y en
Mixto pasa lo mismo con el modo. Los diplomas por banda (Challenge, 5BWAZ y las clases de ITU) pintan
cada forma con una escala que va del color de la tierra al de confirmado, según cuántas bandas tiene
confirmadas, y la cuenta dice la clase que alcanzaste y cuánto falta para la siguiente. El tooltip de la
cuenta tiene el detalle por banda. Si esa capa no tiene nada trabajado, o si no se pudo traer, una línea
lo dice y el mapa sigue andando. Las formas se arman en el hilo de trabajo, con los contornos que el
mapa ya tenía.

En el menú **Capas**, el selector de zonas muestra las líneas y los números de las zonas **CQ** o **ITU**
con cualquier capa, o sin ninguna. Con **WAZ** o **ITU** prendido van las zonas de ese diploma: el menú
las muestra y no se puede cambiar hasta que apagues el diploma. Las líneas vienen con los contornos del mapa, así que
prenderlas no le pide nada al agente.

La leyenda, entre la barra y el mapa, dice qué significa cada cosa dibujada: los colores del diploma (o
su escala), los puntos de las alertas, las DXpediciones, tus referencias, APRS, los receptores que te escuchan, tu QTH y la
noche. Cada parte aparece solo mientras lo que explica está en el mapa. La flechita de la izquierda la
pliega y deja solo la palabra «Leyenda», y la próxima vez abre plegada.

Con **Grillas** prendida, los cuadrados que se están escuchando en este momento se dibujan encima del
diploma: uno nuevo en su banda va de un color y el que ya está en la lista, de otro. El puntero sobre
un cuadrado lo marca con un borde y muestra la tarjeta del panel: el cuadrado y la vista elegida, su
estado, tus bandas con sus modos (con ✓ los confirmados) y las estaciones en el aire en ese cuadrado,
hasta ocho y después «+N más». La tarjeta se arma solo cuando cambia el cuadrado, se ubica junto al
puntero sin salirse del mapa, y en la vista Satélite no lista estaciones. **Te escuchan** no
tiene botón: aparece con el filtro **Te escuchan** de la lista y dibuja a los receptores que oyeron tus
llamadas desde tu QTH, uno por indicativo, el más nuevo primero y apagándose con la edad hasta el 40 %
al final de la ventana. Con más de 25 receptores no se dibujan los nombres hasta que acercás.

Al lado de las capas hay un selector de **Referencias**: ninguna, los parques (POTA), las cumbres
(SOTA) o las dos. Cada una que trabajaste va como un punto o un triángulo, verde si está confirmada y
ámbar si solo trabajada, y el puntero dice su código, su nombre y en qué quedó. Se piden al prender la
capa y cada cinco minutos, solo con el mapa a la vista, y el agente contesta «no cambió» mientras no
registres un QSO.

Después viene el selector de **DXpediciones**, como el del panel: ninguna, las que están en el aire
(la opción con la que arranca), las que te faltan o todas, y la elección queda para la próxima vez.
Cada una va como un rombo en su lugar, del color de su alerta si tuvo una en los últimos 15 minutos y,
si no, del de su estado (ATNO, sin confirmar, pocas bandas, casi todas o todas), con borde verde si
la spotearon en los últimos 15 minutos. Si hay varias en el mismo lugar se reparten en un anillo
chico, y arriba quedan las que están en el aire o te faltan. El nombre aparece cuando te falta, es
ATNO, está sin confirmar o en el aire, o al acercarte; el puntero dice el indicativo, el país y las
fechas, y un clic la elige como cualquier spot. La estación elegida tiene su rombo aunque el selector
diga otra cosa, y una alerta suya ubicada en el centro del país no se dibuja dos veces. La lista es la
misma que usa la vista DXpediciones, y se pide cada minuto solo con el mapa a la vista.

Con APRS prendido en Ajustes aparece en el menú **Capas** otro selector, **APRS** o **APRS + móviles**: las estaciones
cerca tuyo (iGates, digipeaters y fijas, y los móviles si los pedís) y los enlaces RF directos de los
últimos minutos, cada uno con el color de su distancia. Un día normal son líneas cortas y apagadas; en
una apertura aparecen las largas, más claras y más gruesas. El puntero sobre una estación dice su
indicativo, qué es y su nota, y sobre un enlace, las dos puntas, los kilómetros y las recepciones. Se
pide cada 15 segundos con el mapa a la vista, nunca por paquete.

El selector de proyección elige entre **Rectangular**, **Azimutal** y **Globo**. La azimutal es la del panel:
el mundo entero centrado en tu QTH, con el norte arriba. El rumbo a una estación es el ángulo y la
distancia es el radio, así que el camino corto es una recta desde el centro, y el borde del disco es
tu antípoda. Hay un círculo cada 2.500 km (con la distancia escrita cada 5.000) y un rayo cada 30
grados de rumbo, con N, E, S y O alrededor. Con el puntero sobre el disco, una línea de puntos sale
de tu QTH y al lado dice el rumbo y los kilómetros hasta ese punto. Necesita tu grilla, y el selector
lo dice cuando no la tiene. Las capas, la noche, las referencias, el APRS, las grillas en vivo, las
provincias y los receptores se pintan igual: cada vez que cambiás de proyección se vuelven a cortar
en el hilo de trabajo, sin pedirle nada al agente.

El globo también es el del panel: la Tierra vista desde el espacio, con tu QTH en el centro y solo la
mitad que mira hacia vos. Lo que queda del otro lado no se dibuja ni se puede elegir. Hay un meridiano y
un paralelo cada 30 grados. Si lo arrastrás, gira: mientras lo movés se dibujan los contornos
simplificados, la noche y las marcas, y al soltarlo se vuelven a cortar el mundo y todas las capas para
donde quedó mirando. Las flechas lo giran de a 10 grados, y el doble clic (o la tecla 0) lo vuelve a
poner de frente a tu QTH. Con el puntero sobre el globo, el círculo máximo desde tu QTH hasta ese punto
se dibuja como una curva, y al lado van el rumbo y los kilómetros, medidos siempre desde tu QTH aunque
el globo mire a otro lado. También necesita tu grilla.

La noche y la línea gris se pintan como en el panel: el lado oscuro con su borde, y se rearman cada
minuto. En la azimutal la noche es el círculo a 90 grados del sol, y cuando tu QTH está de día rodea
el borde del disco. En el globo se ve la parte de la noche que cae en la mitad visible. La casilla
**Noche (línea gris)** del menú **Capas** la apaga, y la ventana lo recuerda.

Sobre el mapa van los nombres, como en el panel: el prefijo de cada país, en gris apagado y solo
donde el país tiene lugar para escribirlo (al acercarte aparecen los chicos), los números de las zonas
CQ o ITU que estén dibujadas y, con WAS prendido, los códigos de los estados. Sobre los colores del
diploma DXCC los prefijos van sólidos y con un halo, porque el gris se pierde. Ningún nombre se escribe
encima de otro: el del país más grande gana y el otro espera a que te acerques. Se arman con el mundo y
con la capa, nunca por spot, y la cuenta de cuáles entran se guarda mientras el mapa no se mueva.

Al elegir una estación, el mapa dibuja el camino corto desde tu QTH a su marca: el círculo máximo en
línea de puntos de color de acento, que en la azimutal es una recta desde el centro y en el globo una curva. Arriba a la
izquierda van el indicativo, el rumbo del paso corto, el del paso largo y la distancia, como la caja
del panel al lado de la barra de diplomas. Alcanza también a una estación que no está en la lista
(escrita a mano, o vista en WSJT-X), con el lugar que le da su ficha.

Ninguna de las tres cosas se pide por spot. Con el mapa a la vista, los cuadrados se piden cada 15
segundos, los receptores cada 10 y el diploma de la capa prendida cada 5 minutos, y el agente contesta
«no cambió» mientras no registres un QSO. Con otra vista adelante no se pide nada, y si el mundo no se
abrió todavía, tampoco.
