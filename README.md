# Create: Data Centers 2.30 (NeoForge 1.21.1, Create 6.0+)

## Dependencias

| Mod | Versión | | Para qué |
|---|---|---|---|
| [NeoForge](https://neoforged.net) | 21.1.268 o más | **Obligatorio** | Cargador de mods (Minecraft 1.21.1) |
| [Create](https://modrinth.com/mod/create) | 6.0.0 o más (probado con 6.0.10) | **Obligatorio** | Todo el mod se apoya en Create |
| [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) | 2.6.28 (NeoForge 1.21.1) | Opcional | Canales de voz de Diddycord |
| [MCEF](https://modrinth.com/mod/mcef) | 2.1.6 (NeoForge 1.21.1) | Opcional | Navegador Chromium, YouTube, páginas HTML y Pantalla web |
| [Sound Physics Remastered](https://modrinth.com/mod/sound-physics-remastered) | 1.5.5 (NeoForge 1.21.1) | Opcional | Las paredes amortiguan el ruido de los data centers |
| [WATERMeDIA](https://modrinth.com/mod/watermedia) | 2.0.x | Opcional | Imágenes, GIFs y videos en páginas y chats |

Sin los opcionales el mod funciona igual: esas funciones muestran un aviso o un recuadro en su lugar.
Para compilar no hace falta bajarlos: Gradle descarga Create, NeoForge y las APIs (ver `build.gradle`).


## Cómo se juega
1. **Mesa de ensamblaje**: poné una *Computadora* y colocale **placa madre, CPU, RAM, almacenamiento y fuente** (GPU opcional). La CPU tiene que entrar en el **socket** de la placa (S1/S2/S3), la RAM ser de su generación (DDR1-4) y la fuente cubrir el consumo. Hay CPUs de **alta frecuencia** (pocos hilos) y de **muchos hilos** (más lentas), y piezas tier 4 que necesitan **refrigeración por agua**.
2. **Rack de servidores** (2 bloques): 8 bahías. Cada servidor se ve en 3D con su LED de estado y de actividad, y atrás tiene **su propio puerto de red** (izquierda) y **de energía** (derecha). En la GUI hay dos **ranuras extra**: una **PDU** (agrega una entrada de energía arriba atrás que alimenta todas las bahías) y un **Switch** (agrega un uplink arriba atrás que conecta todas las bahías a la red).
3. **Energía**: conector de energía (alta tensión) → **Transformador** (aislador de arriba, o FE de otro mod) → 4 salidas → **PDU** (entrada arriba) → 8 tomas → *Cable de alimentación* → puerto de energía de cada servidor.
4. **Red**: servidor → **Switch** (16 puertos) → **Controlador** (4 puertos atrás). El **Router** (4 puertos) conectado a la red le da internet al data center (lo necesitan la minería, las PCs y los sitios web). Si varios servidores comparten un cable, se reparten su ancho de banda (cobre 1000, fibra 16000, fibra troncal 256000 datos/t; energía: cobre 8192, alta tensión 65536, cable de alimentación 1024 FE/t).
5. **Cables** (igual que los de Create: Power Grid): clic derecho en un puerto y después en otro: el cable queda **colgado**. Para tenderlo **pegado** a pisos, paredes, techos o bandejas: clic en un puerto, después clic en puntos de las superficies (cada clic traza un tramo corto; la vista previa se ve **verde** si llega y **roja** si no) y terminá en un puerto. **Ctrl izquierdo** (configurable) hace un tramo recto. Las **bandejas portacables** (perforadas, se cuelgan del techo) sostienen el cable. Para **pintarlo**: tinte en la otra mano al tenderlo, o clic derecho con un tinte sobre el cable; balde de agua lo limpia. Agachado + clic al aire cancela y devuelve el cable.
6. **Pinzas**: clic sobre un cable tendido lo corta; en un puerto corta sus cables (agachado: todo el equipo); en un empalme quita un carril.
7. **Calor**: las *unidades de refrigeración* con agua enfrían el aire si tienen un conector de red cableado al switch o controlador.
8. **Refrigeración por agua**: las piezas que la necesitan piden agua en su rack; si no hay, se frenan y después fallan. **Mangueras** de 2x2 (azul = agua fría, roja = agua caliente) que se tienden como los cables, desde los puertos del **techo del rack** hasta el frente de un **CDU** (unidad de distribución de refrigerante, hasta 8 racks por CDU). Como en la vida real, el CDU separa dos circuitos: por atrás y los costados se conectan **caños y bombas de Create** con el agua del edificio, y sale agua caliente hacia una **torre de enfriamiento** (hasta 4 bloques apilados, pasiva, mejor en climas fríos, peor en desiertos y el Nether, necesita cielo abierto, evapora un 5 %) o un **intercambiador de hielo** (derrite nieve o hielo; mucho menos eficiente). Los caños de Create también se pueden conectar directo atrás o a los costados de la mitad superior del rack. El calor que saca el agua no calienta la sala.
9. **Investigación** (app *Investigación* de la PC): tus data centers ganan puntos procesando o minando, y los *Datos de investigación* (ensamblaje secuenciado de Create) suman más. Desbloqueá hardware, bandejas, fibra, alta tensión y refrigeración líquida: sin investigar no se pueden fabricar, instalar ni usar.

Cada bloque e ítem tiene su escena de **Ponder** (mantené W sobre él).

Con la mano vacía, clic en un puerto muestra su número y tipo. Con las gafas de Create ves el estado de cada equipo (agachado en el rack: cada servidor).

## Economía
- **PC de escritorio**: cableá su puerto de red (atrás de la pantalla) a un router, directo o por switches. Clic derecho abre el escritorio con sus apps.
- **Monitor**: tus data centers (el controlador es de quien lo pone) y el modo de cada uno: **Procesar** (hace fragmentos de datos y sube el procesamiento mundial) o **Minar** (gana DataCoins según el hashrate, sobre todo GPUs; necesita router).
- **Minería**: hashrate total, ganancia por minuto y por día, energía y eficiencia, gráfico del último día del juego y botones para pasar todos los data centers a minería o a procesamiento. **Pools**: creá uno (comisión 0-10 %) o unite a otro; cada miembro minando al mismo tiempo suma 3 % de bonus (hasta 15 %) y cada uno cobra por su propio hashrate.
- **Messenger**: chat general del servidor, grupos (se entra con la invitación `chat:CÓDIGO`) y chats privados. Las direcciones web, los sitios `nombre.dc` y las invitaciones se pueden clickear; también se pueden poner como links en los botones de las páginas web. El navegador tiene un botón **Compartir** que manda la dirección al messenger.
- **Diddycord**: comunidades con canales de texto y de voz e invitaciones. Con **Simple Voice Chat** instalado, los que están en un canal de voz se escuchan estén donde estén (cada canal es un grupo de voz oculto); sin él, el canal solo muestra quién está.
- **Web** (necesita **MCEF**): navegador Chromium real dentro de la PC. La primera vez MCEF descarga Chromium.
- **Pantalla web** (bloque, necesita MCEF): pantallas pegadas que miran al mismo lado se unen en una grande (hasta 16x16). Clic derecho en el frente hace clic en la página (todos lo ven); agachado + clic derecho cambia la dirección, atrás, adelante y recargar.
- **Logística** (Create 6): la **Puerta de enlace logística** se sintoniza con un Stock Link sintonizado (clic derecho) y se cablea a un router; desde la app ves el stock de esa red y pedís paquetes a cualquier dirección. El **Módem de paquetes** (con internet) funciona como un Frogport: un **Empaquetador** pegado le da los paquetes que arma (con la dirección de su cartel) y desarma en su inventario los que llegan; un **cofre, barril o bóveda** pegado recibe directo el contenido. También acepta embudos, tolvas y rampas. Los paquetes van al módem cuya dirección coincide (clic derecho; `*` sirve de comodín). En la app, elegir un módem muestra lo que tienen los inventarios pegados y se puede pedir desde ahí: el módem arma el paquete y lo manda. **WEB Gauges** (pestaña de la app): un tablero 2D de Factory Gauges. Elegís un ítem de la tira de abajo y lo ponés en la grilla; arrastrás desde la perilla derecha de un panel a otro para marcarlo como ingrediente (la flecha lleva la cantidad por tanda; clic +1, clic derecho -1). Un panel con flechas pide una tanda de ingredientes a la dirección de su fábrica cuando la red tiene menos que el objetivo; uno sin flechas muestra el stock o reabastece otra red. Lo pedido cuenta como "en camino" para no pedir dos veces. El botón **Red/Todos** de la tira cambia entre los ítems de la red y todos los ítems del juego;
- **Procesamiento** (app): los servicios usan procesamiento de tus data centers: puerta de enlace 20, módem 10, WEB Gauge 15 (5 si solo muestra), sitio web 40 datos/t. Lo que no alcanza se **pausa** (en ese orden de prioridad: sitios, puertas, módems, gauges). Lo usado y lo alquilado a otros sale de la producción de tus data centers (hacen menos fragmentos y minan menos). Se puede **alquilar** procesamiento: reservás X datos/t de tus data centers (lo reservado deja de producir) y lo repartís en varias **ofertas** con nombre, unidades y precio por unidad por día, que podés editar, cerrar o borrar; en *Contratos* podés rechazar inquilinos. La pestaña *Ofertas* lista las de todos los jugadores para alquilar; se cobra solo cada día y el contrato termina si no paga o tus data centers se detienen. Las cartas de las páginas web pueden mostrar ofertas de hosting o de procesamiento.
- **Llave de red**: clic derecho en un router, switch, controlador, PC (o cualquier equipo con puertos) para ponerle contraseña. Sin ella, otros jugadores no pueden conectar ni cortar sus cables ni usar la PC (la PC muestra una pantalla de bloqueo). Cambiar la contraseña deja afuera a todos de nuevo.
- **Pantalla del PC**: los demás ven en el monitor del bloque una imagen de muy baja resolución de lo que hace quien la usa (cada 3 s).
- **Páginas web**: botón *Contactar al dueño* (abre un chat privado; también sirven los links `dm:jugador`), *Carta de hosting* (oferta de un jugador con botón para contratarlo), **subir imágenes de tu PC** (botón en la imagen del editor; se guardan en el mundo con un límite por jugador) y videos de **YouTube** (con MCEF). App **Editor HTML**: sitios en HTML propio, vistos con Chromium después de que el visitante acepte cargar contenido externo; pesan en procesamiento según tamaño, scripts y medios.
- **Autocompletado**: los campos de jugador (billetera, messenger, Diddycord, cartas de hosting) sugieren nombres; Tab completa.
- **Finanzas**: préstamos entre jugadores (monto, interés total, días; se cobran solos al vencer y, si no alcanza, cada día hasta saldarlos) y bonos (unidades a un precio que al vencer pagan precio + interés; si el emisor no puede, todos cobran la misma parte). Impuestos del sistema a transferencias (2 %) y ventas del mercado (5 %) que salen de circulación; la billetera muestra el dinero en circulación, la inflación, los impuestos y un gráfico de las últimas 48 horas del juego.
- **Tuberías de agua (azul) y de agua caliente (roja)**: iguales a la tubería de Create, pero cada una deja pasar solo su agua y nunca se unen entre sí. Receta: 8 tuberías de Create + tinte azul o rojo (o 1 + 1).
- **Administración**: pestañas Tienda, Finanzas, Minería, Pesos de datos (procesamiento de cada servicio, incluido YouTube), Valor de datos (datos por shard, multiplicador, ancho de banda de minería, calor, desgaste), Servicios y Mundo (alertas, daño del agua caliente). También con `/datacenters market set`.
- **Amenazas**: los racks juntan polvo al trabajar (más calor y desgaste; se limpian con un pincel, un *Filtro de aire* a 4 bloques lo frena). Los servidores gastados pueden perder datos guardados del controlador (una *Unidad de respaldo* pegada al controlador lo evita). Ataques DDoS: un libro en cofres de ciudades antiguas, fortalezas, mansiones, minas y mazmorras lleva al sitio oculto `netstorm.dc`, donde se descarga la app NetStorm; el atacante paga con su procesamiento y la víctima pierde ese procesamiento (sus servicios se pausan). Cada *Firewall* cargado absorbe parte y muestra quién ataca. Todo se ajusta en Administración → Amenazas.
- **IAs rebeldes y antivirus**: a veces una IA rebelde entra sola a la red de un jugador (o al hacer clic en una publicidad) y se come una parte creciente de su procesamiento. El antivirus *Aegis* se descarga de `aegis.dc` (listado en el navegador), cuesta DataCoins por día, frena la mayoría de las infecciones y elimina las que haya.
- **Spam de IA rebelde**: una cuenta infectada manda spam con una imagen al azar a los canales de texto de sus comunidades de Diddycord. Las imágenes son links que cargan los administradores en Administración → Amenazas. Diddycord y Messenger muestran las imágenes de los links (.png, .jpg, .gif, .webp).
- **Publicidad**: en el editor de sitios se activa la publicidad; el sistema le paga al dueño por cada visitante por día. Los anuncios se pueden clickear y son, obviamente, virus. Podés elegir dónde van: el elemento **Espacio publicitario** del editor visual (o `<div data-dc-ad style="width:300px;height:250px"></div>` en un sitio HTML) se rellena con una imagen de `config/create_datacenters/ads` o de las que comparte el host, y reemplaza al cartel de arriba.
- **Energía FE**: el conector de energía funciona con cualquier bloque FE (Forge Energy) de otros mods. En modo AUTO, las baterías y acumuladores (por ejemplo los de Create Crafts & Additions) se cargan con lo que sobra y se descargan cuando falta. **Cable de Xtreme Voltage**: 524.288 FE/t, hasta 48 bloques; se investiga después de Alta tensión.
- **Calor**: todo genera la mitad de calor por defecto (Administración → Valor de datos → Multiplicador de calor).
- **Teclado en páginas HTML**: las páginas y juegos HTML detectan el teclado con sus nombres de tecla reales (`e.key`, `e.code`, `e.keyCode`); al abrir una página HTML ya recibe las teclas.
- **Casinos HTML**: una página HTML puede tomar apuestas con la billetera del juego. El dueño escribe las reglas en un bloque `<script type="application/dc-casino">` (resultados con pesos y cuánto paga cada apuesta) y la página llama a `dcCasino.bet("juego", "apuesta", monto)`, que devuelve `{outcome, payout, balance}` para animar el resultado; `dcCasino.balance()` devuelve el saldo. El jugador da permiso una vez por página en un cartel del juego (después apuesta sin más preguntas hasta salir de la página), el servidor sortea con las reglas guardadas del sitio (nadie puede cambiarlas desde su PC) y la plata va y viene sola entre el jugador y el dueño. La casa no acepta apuestas que no podría pagar. Ejemplo completo: `docs/casino_ejemplo.html`.
- **Subdominios e indexación**: el dueño de `casino.dc` puede crear subdominios como `plinko.casino.dc` (hasta 30 por sitio, no cuentan como sitios aparte). Los subdominios nacen **no indexados**: no aparecen en la lista del navegador, pero se llega por su dirección o por links. El botón **Indexado: SÍ/NO** (abajo a la derecha, en tu propio sitio) los muestra u oculta. Borrar un sitio borra sus subdominios. En páginas HTML, un `<a href="plinko.casino.dc">` abre ese sitio en el navegador de la PC, y `window.dcSite` dice en qué dominio está la página.
- **Casino NEON** (`docs/casino/`): lobby + Plinko, Ruleta europea, Dados, Limbo y Tragamonedas, con el mismo estilo y navegación. Subí `lobby.html` como sitio principal (por ejemplo `neon.dc`) y cada juego como subdominio con su nombre: `plinko.neon.dc`, `ruleta.neon.dc`, `dados.neon.dc`, `limbo.neon.dc`, `slots.neon.dc`. Funciona con cualquier nombre de casino. `dcCasino.bet("juego", {apuesta: monto, ...})` juega varias apuestas en un mismo sorteo (como las fichas de una ruleta).
- **Cableado múltiple**: con cualquier cable, Shift + clic derecho en un dispositivo y después Shift + clic derecho en otros: une de a pares todos los puertos libres compatibles. El primero queda elegido mientras tenga puertos libres; Shift + clic en el aire o en él mismo lo suelta.
- **Copiar racks**: en creativo, Ctrl + clic medio sobre un rack da uno con todo lo de adentro (sin enlaces de red, dueño ni contraseña).
- **Avisos**: los íconos de Messenger y Diddycord muestran los mensajes sin leer; los data centers avisan en el chat *Alertas* del Messenger si se recalientan, pierden internet o la red, o se rompe un servidor.
- **Billetera**: saldo en DataCoins (DC), transferencias e historial.
- **Tienda**: comprá cualquier ítem con precio y vendé al sistema por la mitad. Los precios salen de las recetas; los ítems caros se desbloquean cuanto más procesa el mundo.
- **Mercado**: publicá ítems a tu precio; el sistema los guarda hasta que alguien compra o los retirás.
- **Editor web (visual)**: lienzo libre. Agregás elementos desde la barra izquierda (texto, caja, línea, ítem, imagen, video, botón, tarjeta de producto), los arrastrás, cambiás el tamaño desde las esquinas y los estilos desde el panel derecho. Plantillas (tienda, blog, presentación), deshacer/rehacer y atajos (Ctrl+Z/Y/C/V/D/S, flechas, Supr). Hasta 3 sitios `nombre.dc` por jugador, en línea mientras tengas un data center con internet; el dueño siempre ve su vista previa.
- **Imágenes y videos de internet**: necesitan el mod opcional **WATERMeDIA 2.x** (incluido en el perfil). Se pueden apagar desde el Navegador o en `config/create_datacenters-client.toml` (cargarlos muestra tu IP a esos sitios).
- **Tipo de sitio** (en el editor): *Equilibrado*, *Velocidad* (juegos, sitios dinámicos: quieren CPUs de alta frecuencia) o *Hilos* (bases de datos, streaming: quieren muchos hilos). Si las CPUs de quien lo hospeda no le sirven, la página carga más lento y el hosting se cobra menos.
- **Hosting**: publicá una oferta (precio por día de Minecraft y cuántos sitios aceptás) o contratá a otro jugador para que tus sitios estén en línea con su data center. Se paga solo cada día; si el dueño no puede pagar o el data center del anfitrión está caído al cobrar, el contrato termina y ambos reciben aviso.
- **Administración** (solo OP): regula la tienda del sistema (multiplicador de precios, proporción de venta, recargo de crafteo, activar/desactivar compras y ventas, límite diario de venta, desbloqueo, límites por jugador y de hosting) y fija el precio o bloquea ítems. Se guarda al instante en `economy.json`.
- **Fallas**: los servidores se desgastan (más con calor) y pueden fallar; el **Kit de reparación** (clic derecho en el rack) arregla el que falló o le hace mantenimiento al más gastado.
- **Config**: `config/create_datacenters/economy.json` (precios base, overrides, bloqueados, recompensas). Los precios calculados quedan en `prices_computed.json`.
- Comandos: `/datacenters balance`, `/datacenters give <jugador> <monto>` (OP), y para OP: `/datacenters market settings`, `market set <ajuste> <valor>`, `market price <ítem> <monto|reset>`, `market block|unblock <ítem>`.

## Empresas (2.0: modo un jugador)

Seis empresas simuladas (Nubeterra, PixelCorp, DataNorte, Quantix, Ferrobyte, Vortex Labs) hacen de "resto del mundo", así un mundo de un jugador también tiene clientes y rivales. Todo se ajusta en Administración → *Empresas*.
- **App Contratos**: ofertas nuevas cada 20 min (entregar data shards o ítems, mantener procesamiento, tener un sitio online). Hasta 3 activos; cumplirlos paga y sube la reputación con esa empresa (pagan más y piden más), perderlos o abandonarlos la baja.
- **Primeros pasos**: una guía de 9 objetivos (primer data center, internet, procesamiento, sitio, contrato, mercado, alquiler, atacar una empresa) que paga cada uno al cumplirlo.
- **Clientes**: compran publicaciones del mercado que no sean mucho más caras que la tienda, alquilan ofertas de procesamiento baratas, visitan los sitios listados (cuentan como visitas y la publicidad paga), apuestan en casinos con las reglas del dueño y compran bonos con buen interés.
- **Rivales**: cada jugador tiene una empresa rival que lo ataca con DDoS o IAs rebeldes (solo si tiene un data center). Cada empresa tiene 3 servidores: atacala con **NetStorm** poniendo su nombre como objetivo (o con *Atacar* desde Contratos). Si caen los 3 queda caída un rato y sus atacantes se reparten una recompensa según el daño.
- **Eventos mundiales**: ola de calor (torres enfrían 40% menos), ola de frío, boom de la minería, euforia o crisis del mercado (precios ±), fiebre de contratos. Los operadores pueden iniciarlos o terminarlos.
- **Inflación**: todo lo que pagan o gastan las empresas va por la inflación, y cada empresa cuenta como un poseedor más con su propio dinero, así un jugador solo no dispara los precios. El dinero que reciben sale de circulación.
- **Administración**: pestañas *Empresas* (todos los ajustes, tirar/reparar empresas, eventos, probar un ataque rival), *Apps* (prender o apagar apps del escritorio para todos; las apagadas el servidor las rechaza) y *Configuraciones* (por defecto, un jugador, multijugador). Cada pestaña tiene *Volver a los valores por defecto*.
- **Ocultar apps**: en Personalizar, cada jugador puede ocultar apps de su escritorio.

## 2.30: imágenes más grandes

- El límite de las imágenes subidas a páginas web y de las **publicidades compartidas por el host** ahora se cambia en la app de administración, en *Servicios*:
  - *Tamaño de las imágenes subidas (píxeles)*: 512 de fábrica, hasta 4096.
  - *Peso de cada imagen subida (KB)*: 400 de fábrica, hasta 8192.
- Cada imagen también tiene que entrar en el *Espacio para imágenes (KB)* del jugador (1024 de fábrica).
- Si una imagen pesa de más, el aviso dice cuánto pesa y cuál es el límite.

## 2.29: la estación de mantenimiento limpia el polvo

- La **Estación de mantenimiento** también **limpia los racks** de su data center: empieza por el más sucio y sigue hasta que ninguno llega a 25 % de polvo.
- No gasta kits, y limpia y repara a la vez. Tarda lo mismo que una reparación: un rack cada 5 segundos.
- Las estaciones que ya tenés lo hacen solas. En la app de administración se puede apagar (*Las estaciones limpian el polvo*).

## 2.28: el ruido interactúa con el mundo

- Con [Sound Physics Remastered](https://modrinth.com/mod/sound-physics-remastered) (opcional), el ruido de los data centers pasa por las paredes **amortiguado**, hace **eco** en los cuartos y **entra por las puertas y aberturas**. Se recalcula todo el tiempo: al construir una pared o abrir un hueco cambia enseguida.
- Sin ese mod suena igual que antes: las paredes no lo frenan.

## 2.27: el ruido de los data centers

- Los data centers que trabajan hacen **ruido**: un zumbido grave y constante, grabado de uno real. Las paredes no lo frenan.
- Cuantos más servidores y torres de enfriamiento funcionan, más fuerte es y de más lejos se escucha: un rack se oye a unas decenas de bloques; un data center grande, a más de 100.
- Si se apagan los servidores, el ruido se va apagando.
- Volumen: el de *Bloques* de Minecraft, o `dataCenterNoise` (0 a 100, 0 lo apaga) en `create_datacenters-client.toml`.

## 2.26b: los schematics copian los servidores

- Los racks se copian **con sus servidores adentro**, cada uno en su bahía, con las mismas piezas y con sus cables. También sirve con schematics guardados antes.
- El cañón pide por cada servidor una **caja de computadora vacía y sus piezas** sueltas. No desarma computadoras ya armadas.
- Los servidores salen nuevos: sin desgaste ni fallas, y sin energía cargada.
- Arreglo: si un bloque necesitaba varios cables iguales, el cañón podía cobrar uno solo. Ahora los pide todos.

## 2.26: importar los Factory Gauges del mundo

- En la app **Logística**, pestaña **WEB Gauges**, el botón **Importar del mundo** copia al tablero los Factory Gauges puestos en las redes de tus puertas de enlace: ítem, objetivo, dirección, flechas con sus cantidades, patrón de crafteo y la misma disposición que en la pared.
- **No se pide nada dos veces**: la copia no pide mientras su gauge siga en el mundo. Si lo rompés, sigue la copia. Si lo movés, la copia lo reconoce.
- Volver a importar actualiza las copias sin duplicarlas ni moverlas de lugar.
- Los gauges puestos en un **Empaquetador** necesitan un **Módem de paquetes** tuyo pegado al Empaquetador o a su inventario.
- Si a una receta le falta un ingrediente (su red no tiene puerta de enlace tuya), la copia queda en pausa.
- Solo se encuentran los gauges en chunks cargados.
- Arreglo: los WEB Gauges que reabastecen un módem seguían contando como "en camino" lo que ya había llegado y dejaban de pedir.

## 2.25b: cables y mangueras en los schematics

- **Los racks ya no pierden sus cables ni sus mangueras** al copiarlos con un schematic. Los schematics guardados con versiones anteriores también se arreglan solos al construirlos.
- **Espejar** un schematic (y girarlo) deja cada cable en su lugar; antes, al espejar, los cables apuntaban a cualquier lado.
- Los **conectores** y los cables de piso ahora se copian con sus cables, y la **vista previa** muestra los cables donde van a quedar.
- El rack se copia con su PDU y su switch (el cañón los pide), y ya no muestra servidores que no están.
- Las pantallas web copian su página, y el módem su dirección.
- También se mueven bien los cables con bloques de estructura. Los cables tendidos se guardan con más precisión lejos del centro del mundo.

## 2.25: recompensas de los logros

- **Los logros pagan menos**: un cuarto de los DataCoins y la mitad de los puntos de investigación que antes.
- **Administración → Empresas** tiene tres ajustes: *Logros: premios* (apagado, se consiguen igual pero no pagan nada), *Logros: DataCoins* y *Logros: investigación* (0 = nada, 1 = lo que pagaban antes).

## 2.24: fibra troncal

- **Cable de fibra troncal** (verde): 256.000 datos por tick, 16 veces la fibra, y hasta 48 bloques. Es para unir switches entre sí y con el controlador cuando hay muchos racks: un solo cable de fibra (16.000) no llega a llevar 3 racks de servidores extremos.
- Se investiga en Infraestructura → **Fibra troncal** (60 puntos; pide Redes de fibra y Hardware pro). Receta para 4: 4 cables de fibra, 2 diamantes, 2 fragmentos de amatista y 1 chip procesador.

## 2.23: subir archivos HTML

- **Editor HTML → Subir archivo**: elegís un `.html` de tu computadora y se carga en el editor, en un sitio nuevo o reemplazando el código del que tenés abierto. No se publica hasta que tocás Guardar. Máximo 6 MB.

## 2.22: las páginas HTML se pueden mudar y borrar

En el **Editor HTML**, al lado de la dirección del sitio abierto:

- **✎ cambia la dirección** sin perder nada: contenido, visitas, publicidad, hosting, subdominios y lo que tus visitantes compraron o guardaron en la página. Los links y marcadores a la dirección vieja dejan de andar. Los sitios hechos con el editor visual también se mudan desde acá.
- **✖ borra el sitio** y sus subdominios (pide un segundo clic).

## 2.21b: los racks dicen qué les falta

- Si las piezas de un servidor no están investigadas, el rack y el controlador ahora dicen **"piezas sin investigar"** en vez de "ningún servidor llega a un controlador", y con las gafas se ve qué hay que investigar. Lo mismo con los servidores rotos.
- **Administración → Mundo → Investigación obligatoria**: apagada, todas las piezas y máquinas se usan sin investigarlas (útil en creativo). Las mejoras de la investigación hay que ganarlas igual.

## 2.21: separadores en el menú creativo

- La pestaña del mod en el menú creativo está dividida en **secciones con título**: PCs, Componentes, Racks y servidores, Red, Energía, Enfriamiento, Datos e investigación, Logística y medidores, Casino y Empresas. Cada separador tiene su ícono, su color y lucecitas que parpadean, como el frente de un servidor.
- Lo que sumen los addons va al final, en *Addons*. El buscador y JEI siguen igual.

## 2.20: botones que ejecutan comandos

- **Ejecutar un comando**: acción nueva para los botones de las páginas web. Solo funciona si el **dueño de la página es operador** (o si es su mundo y tiene trucos). Si no lo es, no pasa nada ni se cobra.
- **Editor web**: elemento *Acción del host* → el bloque de comandos. Van uno por línea; `{player}` es el visitante y `@s` a quién le pasa (la visita, el host o cada jugador). También tiene precio, espera y usos por jugador.
- **HTML**: `"dia": {"do": "command", "command": "/time set day"}` y `dcHost.run("dia")`. Para varios comandos, separalos con `\n`.
- Puede usar los mismos comandos que un bloque de comandos: `/give`, `/tp`, `/effect`, `/function`... No `/op`, `/ban` ni `/stop`. Al guardar avisa si un comando está mal escrito, y si todos fallan no se cobra.
- Cada uso queda anotado en el registro del server. Se apaga en Administración → Servicios → *Comandos en páginas*.

## 2.19: la historia de las empresas

- Cada empresa tiene su lema, su origen y un **libro** en un atril en la recepción de sus data centers. Cuentan de dónde salieron y por qué se llevan bien o mal entre ellas. Te los podés llevar.
- En Contratos → Empresas, pasá el mouse sobre un logo para ver el resumen. Tocar un logo en el mundo muestra de quién es y su lema.
- Los data centers que ya estaban generados no tienen el libro.

## 2.18b: arreglo menor

- El Editor HTML ya no trae una página de juego lista. Las tiendas, cajas, guardado e intercambios para páginas propias siguen igual.

## 2.18: animaciones, detalles y cables mucho más livianos
**Rendimiento** (medido con spark, sala de 40 racks, 320 servidores y 360 cables, sin mods de rendimiento): de **63 a 388 FPS**.
- Los cables se recalculaban enteros en cada cuadro. Ahora son parte de los chunks, como cualquier bloque, y solo se rehacen cuando cambian. Anda con Sodium.
- Los racks ya no mandan todos sus datos a los jugadores en el mismo tick.

**Animaciones y detalles**
- Por los cables de red de un data center que trabaja viajan luces hacia el controlador (se apagan con `cableLights` en `create_datacenters-client.toml`).
- Switches y routers tienen luces en cada puerto conectado, que titilan cuando pasan datos; el router late y parpadean sus antenas.
- Se mueven la pantalla del controlador, el CDU, el disco de backup, el gateway, el módem, las agujas de los medidores, el intercambiador de hielo y la lente del holograma.
- Los ventiladores arrancan y frenan de a poco.
- Humo en los servidores rotos y en racks y controladores muy calientes, chispas en los transformadores con carga, copos en el intercambiador de hielo, vapor en el agua caliente y polvo que entra al filtro de aire.
- La PC abre las ventanas con un fundido y los íconos crecen al pasar el mouse.
- Los cables que tocaban el piso ya no se ven negros.

## 2.17b: las paredes de las empresas ya no son una mina

- Los data centers enemigos no usan más bloques de netherita, hierro ni cobre: ahora son ladrillos, pizarra profunda, concreto y terracota, con los colores de cada empresa. Desde el nivel 8 las columnas son de obsidiana. Lo valioso sigue en los cofres y en los servidores.
- Los que ya estaban generados en el mundo quedan como estaban.

## 2.17: tiendas en páginas HTML, balance y fragmentos que se compactan

- Lo que se compra en una página se paga en **DataCoins del juego** y lo cobra el dueño de la página. El juego siempre pide confirmación antes de cobrar.
- **Intercambios entre jugadores** en las páginas: lo ofrecido queda guardado hasta que el otro acepte; si dice que no o pasan 3 días, vuelve.
- **Los precios siguen la inflación** (`"inflation": true`).
- **Hacé tu propia página**: el bloque `<script type="application/dc-shop">` declara lo que se vende y el servidor hace las cuentas. El botón *Agregar tienda* del Editor HTML pone un ejemplo.
  ```html
  <script type="application/dc-shop">
  {"inflation": true,
   "items": {"gema": {"name": "Gema"}, "pack": {"name": "100 gemas", "price": 10, "gives": {"gema": 100}},
             "gato": {"name": "Gato", "cost": {"gema": 50}, "max": 3}},
   "boxes": {"caja": {"name": "Caja", "price": 5, "repeat": {"gema": 5},
             "drops": {"gema": {"weight": 90, "count": 10}, "gato": {"weight": 10, "rarity": "raro"}}}},
   "trade": {"items": ["gato"], "cost": {"gema": 5}}}
  </script>
  ```
  - `dcShop.info()`, `buy(id, n)`, `open(caja, n)`, `use(id, n)`, `claim(vip)`
  - `dcSave.save(datos)`, `load(jugador)`, `players()`, `like(jugador)`
  - `dcTrade.offer(jugador, {doy: 1}, {quiero: 1})`, `accept(id)`, `cancel(id)`
  - Todos devuelven promesas. También sirven `sale`, `vip`, `pity` y `cooldown`.
- **Fragmentos que se compactan solos**: en inventarios, cofres, barriles, bóvedas, data centers y en el piso, cada 9 fragmentos de datos pasan a un núcleo y cada 9 datos de investigación a un **Archivo de investigación** (nuevo, vale por 9). Cada inventario deja 64 fragmentos sueltos. Los contratos de fragmentos aceptan núcleos. Se ajusta en Administración → Mundo.
- **Balance**: la investigación crece menos que el procesamiento (el doble de datos da un 50 % más de puntos) y los nodos avanzados cuestan más; lo ya investigado se conserva. Los contratos escalan con tu data center, los logros pagan según su dificultad y *Primero en el ranking* pide una empresa de 50.000 DC.
- **Arreglo**: los mobs se ven detrás de los hologramas y de la luz de las sirenas.
- Administración → Servicios permite apagar las tiendas de las páginas.

## 2.16: puestos enemigos, reputación y aliados

- **Las empresas crecen y se nota**: de nivel 0 a 10 cambian el tamaño de sus puestos (5 tamaños), lo que aguantan sus servidores y defensas, su capital, sus ataques y el botín.
- **Tiempo de gracia**: con cada jugador las empresas arrancan al 20% de su poder y llegan al 100% después de 4 horas jugadas; en la primera hora no te ataca ningún rival. Se ajusta en Administración.
- **Puestos nuevos**: patio con cerca y portón, torres de humo, radar que gira, sirena, holograma del logo y un techo distinto por empresa (nube, monstruo de píxeles, invernadero, torre espiral, chimeneas, vórtice). Desde nivel 4 pueden tener una bóveda subterránea. El **núcleo corporativo** queda protegido hasta que rompas todos los servidores: romperlo es un golpe grande a la empresa y deja el puesto tomado.
- **Guardias**: ya no son vindicadores, son guardias humanos con el uniforme de la empresa, que se reponen de a poco. Si te conocen (20 de reputación o más) te dejan pasar mientras no rompas nada ni los ataques.
- **Reputación** de -100 a 100 con cada empresa, en 6 escalones: enemigo, hostil, neutral, conocido, socio y de confianza. Cada empresa tiene una amiga y una enemiga que también reaccionan a lo que hacés. De a poco se olvida. Además hay una **fama** general que no se pierde y mejora los contratos.
- **Rivales**: te toca la que peor te ve, y ataca más seguido cuanto más te odia. Podés comprarle una **tregua** o mejorar la relación con **regalos**.
- **Aliados**: desde 80 de reputación podés aliarte con una empresa. Paga 20% más, te manda plata cada hora y frena parte de los ataques. Romper la alianza cuesta 40 de reputación.
- **App Contratos**: *Empresas* rediseñada con barras animadas y botones de regalo, tregua y alianza, y pestaña *Reputación* con la fama y el historial.
- Las luces de los servidores corporativos y el fuego del firewall ahora se mueven.
- Comandos (OP): `/datacenters company <empresa> level <0-10>` y `/datacenters company <empresa> reputation <jugador> <valor>`.
- Los puestos nuevos aparecen en chunks nuevos o con `/datacenters outpost`. Los viejos conservan su edificio, con los guardias nuevos.

## 2.15: páginas que hacen cosas en el mundo

- **Acción del host**: botones de una página web que hacen algo en el juego. Solo funcionan si el **dueño de la página es el host** (quien abrió el mundo; en un server dedicado, un operador). Si no lo es, no pasa nada ni se cobra.
- **Qué pueden hacer**: hacer aparecer mobs, dar ítems, efectos o experiencia, curar, tirar un rayo (no quema nada), mostrar un mensaje, cambiar la hora o el clima y sacar los mobs que hizo aparecer el sitio. Le pasa a quien toca el botón, al host o a todos.
- **Límites de cada botón**: precio en DC (lo cobra el dueño; la primera vez se pide confirmación), espera entre usos, usos por jugador, máximo de mobs vivos a la vez, radio y segundos hasta que se van. Un mob domesticado se queda.
- **Editor web**: elemento *Acción del host* (el huevo de zombi), con las pestañas *Qué hace* y *Límites*. En la búsqueda también sirve un id completo, por ejemplo `minecraft:diamond_sword[damage=5]`.
- **HTML**: el botón *Agregar funciones de host* pone un ejemplo. Las acciones van en un bloque y se usan con `dcHost.run("nombre")`:

```html
<script type="application/dc-host">
{"actions": {
  "zombies": {"do": "mob", "id": "minecraft:zombie", "count": 3, "limit": 10, "life": 300, "price": 5, "cooldown": 30},
  "regalo":  {"do": "item", "id": "minecraft:diamond", "uses": 1},
  "rapido":  {"do": "effect", "id": "minecraft:speed", "count": 30, "level": 2, "to": "all"}
}}
</script>
<button onclick="dcHost.run('zombies')">Zombies</button>
```

  - `do`: `mob`, `item`, `effect` (`count` en segundos), `xp` (niveles), `heal`, `lightning`, `message` (`text`, con `{player}`), `time` (`id`: `day`, `noon`, `night`, `midnight`), `weather` (`clear`, `rain`, `thunder`), `clear`. `to`: `visitor`, `host`, `all`. Para mobs, además, `limit`, `life` y `radius`.
  - `dcHost.run(nombre, {quiet: true})` no muestra el aviso del juego; devuelve una promesa con `{ok, done, balance}` o falla con `{error}` (`cooldown`, `limit`, `uses`, `no_money`, `not_host`...). `dcHost.status()` dice cuántos mobs hay vivos, la espera y los usos que quedan. `dcHost.available` dice si el dueño es el host.
- **Administración → Servicios**: apagar estas funciones, máximo de mobs de páginas vivos en total (50) y de ítems por uso (640).

## 2.14: reparación automática
- **Estación de mantenimiento** (bloque nuevo): arregla sola los servidores del data center. Va **pegada al controlador**, o en cualquier parte de la red con un *Conector de red* encima.
- Cada arreglo gasta un **Kit de reparación** y tarda 5 segundos (ajustable en Administración > Valor de datos). Se carga a mano o con embudos, conductos y brazos de Create. Primero arregla los que fallaron y después los más gastados.
- **Clic derecho con la mano vacía** elige desde qué desgaste hace mantenimiento: 25 %, 50 % (por defecto), 70 % o solo los que fallaron. Agachado, saca los kits. Un comparador lee cuántos kits quedan.
- Las gafas y la app *Monitor* muestran los kits, y te llega un mensaje cuando se acaban. Mientras haya kits no te avisa por cada servidor roto.
- **Arreglo**: la app *Monitor* mostraba la lista de data centers vacía.

## 2.13: apariencia nueva y estilos para la PC
- **Bloques con el estilo de Create**: carcasas de latón (control y red), cobre (agua y frío) y andesita (logística), y hierro oscuro para racks y energía. Todos son **simétricos**.
- **Torres de enfriamiento en 3D**: pileta con agua abajo, columnas y aletas, y arriba una chimenea con un ventilador que gira y suelta vapor mientras enfría. Las torres de mundos viejos se acomodan solas.
- La **pantalla de la computadora** en el mundo ocupa todo el monitor.
- **Estilos para la PC** (app *Personalizar*): Moderno, Oscuro, Frutiger Aero, 98, XP y Vaporwave. Cambian el escritorio, las ventanas, los botones, los campos de texto y las páginas web. Cada jugador elige el suyo.
- En las páginas, los colores que puso el autor se respetan: el estilo cambia el fondo que quedó en blanco, los botones y las tarjetas. Las páginas HTML reciben el nombre del estilo en `window.dcStyle` y en `<html data-dc-style="aero">` (`modern`, `dark`, `aero`, `classic`, `luna`, `vapor`).
- Con un estilo elegido, la Navidad sólo suma nieve y luces.
- Las apps de otros mods siguen el estilo solas; una con colores propios devuelve `true` en `ownColors()`.

## 2.12: medidores para alquilar
- **Tres medidores**: de **estrés** (SU), de **líquidos** (mB) y de **energía** (FE). Van en el medio de la línea: entra por atrás y sale por el frente (donde apunta la flecha). Con las gafas de Create o clic derecho con la mano vacía se ve cuánto pasa.
  - El de estrés suma los SU de todo lo que gira después de él; se factura en SU usados durante un día entero de Minecraft.
  - El de líquidos pasa solo a un tanque o máquina pegados al frente; un caño de Create después del medidor necesita su propia bomba.
- **Protección**: solo lo rompe quien lo puso. Aguanta explosiones, pistones y máquinas de Create (en creativo tampoco lo rompe otro jugador).
- **Avisos al dueño** (en pantalla y en *Alertas* del Messenger, aunque esté desconectado): se queda sin suministro o se sobrecarga la red, alguien intenta romperlo, alguien conecta algo antes del medidor, o hay ejes, caños o cables que lo saltean. Los cables de otros mods se reconocen por su nombre: alguno puede no detectarse.
- **App Medidores**: lectura actual, total y los últimos 7 días; precio por uso (cada 1000 SU por día, 1000 mB o 1M FE), cargo fijo por día y máximo de uso; cortar el suministro, echar al inquilino, pagar o darse de baja.
- **Máximo de uso** (2.12b: también sin inquilino; 0 = sin límite): en líquidos y energía deja pasar hasta ese máximo por tick. La rotación no se puede dejar pasar a medias: si lo que está después pide más SU que el máximo, corta 30 segundos y vuelve a probar.
- **Alquiler**: un medidor *En alquiler* solo deja pasar mientras lo alquila alguien. Se cobra cada día de Minecraft; si al inquilino no le alcanza, se corta y se avisa a los dos. Las condiciones no cambian mientras está alquilado. Para darse de baja se paga lo usado.
- **Páginas web**: el editor tiene la carta **Medidor en alquiler**, con el precio al día y un botón para alquilarlo ahí mismo. También sirven los links `meter:número` (botón *Copiar link* de la app) en botones, páginas de texto y HTML (`<a href="meter:3">`). Siempre se muestran las condiciones antes de confirmar.
- Arreglado: las cartas de hosting y de procesamiento no abrían su app desde el navegador.

## 2.11: Navidad

- **Del 24 al 31 de diciembre** (según la fecha de cada computadora) la PC y las páginas web se ponen navideñas solas, y el 1 de enero vuelven a como estaban.
  - En el escritorio: noche nevada con árbol, regalos y muñeco de nieve, luces y nieve que cae. Si elegiste una foto de fondo, la foto queda y se le suman las luces y la nieve. Ventanas y botones pasan a rojo y verde.
  - En los dos navegadores: una tira de luces arriba y nieve sobre la página, sin tapar los clics. Las páginas de texto cambian además de colores.
- Se puede apagar en Personalizar (el botón sólo aparece en esos días).

## 2.10: eventos para otros mods

- `PcDebtEvent` y `PcPurchaseEvent`: avisan de deudas sin pagar y de compras en la tienda (ver [docs/API.md](docs/API.md)).

## 2.9: watch list en Administración

- En Administración > *Mods* > *Palabras vigiladas*, los operadores agregan, cambian y quitan cualquier palabra de la watch list, o vuelven a la lista original. Las palabras quitadas no vuelven solas.
- Los otros mods también pueden agregar listas de textos a esa pestaña, con `PcList` (ver [docs/API.md](docs/API.md)).
- Raids 1.1: los de Mercado Libre van de amarillo.

## 2.8: raids (addon aparte, con TACZ)

El addon **Create: Data Centers - Raids** es otro `.jar` (`dc_raids`). La versión 1.1 necesita este mod 2.9+ y [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) 1.1.8+ (probado con 1.2.0-hotfix2). Va en el servidor y en todos los clientes.

**Cómo te raidean**

- **Watch list**: buscar una palabra vigilada en un navegador de la PC suma 10% a tu nivel, y ese nivel es la probabilidad de que venga una raid en ese momento. La lista se ve en la app *Watch list*, crece sola con el tiempo y los jugadores pueden agregar palabras. El nivel baja de a poco. La búsqueda se compara en tu computadora: al servidor solo le llega la palabra vigilada.
- **Links trampa**: en la pestaña *Contratos* contratás un bando y elegís una dirección `.dc`; al primero que la abra en la PC lo raidean en el acto. Un contrato por jugador, un solo uso, con recontratación automática opcional.
- **Empresa rival**: si tenés un data center andando y estás cerca de tu PC, tu rival a veces manda mercenarios.

**La raid** llega a tu PC, en oleadas y con barra de jefe. Solo lastiman a los jugadores: no rompen bloques ni máquinas. Si te matan, se llevan los data shards que tengas encima y se van. Si ganás, los DataCoins se reparten según el daño de cada uno.

| Bando | Dificultad | Recompensa |
|---|---|---|
| Reddit | 12 de vida, armas de hasta 9 mm, mala puntería, 2 oleadas | Fedora de redditor |
| Cartel | 30 de vida, cualquier arma, 3 oleadas | Chaleco antibalas: más armadura que el diamante y frena el 30% de balas y proyectiles, pero se gasta rápido |
| SWAT | Armadura como la de cuero, mejores armas, 3 oleadas | Un arma y McDonald's |
| Mercado Libre | 30 de vida, armadura como la de hierro, médicos que curan, 4 oleadas | Tarjeta de Mercado Pago |
| Empresa rival | Crece con el nivel de la empresa | Data shards |

Todo se ajusta en Administración > *Mods* (daño, cantidad, precios, recompensas, frecuencia, activar o no). Comandos (OP): `/dcraids start <bando> [jugador]`, `/dcraids stop`, `/dcraids level <jugador> <porcentaje>`. No hay raids en pacífico ni en el Nether. Las skins se pueden cambiar con un resource pack (`assets/dc_raids/textures/entity`).

Para otros mods: dos eventos nuevos, `PcBrowseEvent` y `PcSearchEvent` (ver [docs/API.md](docs/API.md)).

## 2.7: marcadores

- **Marcadores** en los dos navegadores de la PC (el de sitios `.dc` y el de internet): la estrella **☆** o **Ctrl+D** guarda o quita la página que estás viendo; el botón **≡** abre la lista para entrar, cambiar el nombre o borrar.
- Se guardan en tu computadora (`config/create_datacenters/bookmarks.json`, hasta 100 por lista): los de internet son los mismos en todos lados y los de sitios `.dc` son propios de cada mundo o servidor.

## 2.6: ajustes de otros mods

- **API**: otros mods pueden agregar sus ajustes (números y sí/no) a la app de Administración, en la pestaña **Mods**, que aparece cuando hay alguno. Cada mod tiene su botón de valores por defecto. También se cambian con `/datacenters market set mod:ajuste valor`. Guía: [docs/API.md](docs/API.md#5-ajustes).

## 2.5: apps de otros mods

- **API**: otros mods pueden agregar apps al escritorio de la PC, con su parte de servidor, cobros y pagos en DC e insignias. Guía con un ejemplo completo: [docs/API.md](docs/API.md).
- Las apps agregadas se apagan en Administración → Apps y se personalizan u ocultan como las demás.
- **Escritorio con más apps de las que entran**: la rueda del mouse lo desplaza; la lista de Personalizar también.
- **Parches**: la billetera muestra bien los movimientos de bienvenida, logros, contratos, recompensas, publicidad y antivirus; en pantallas chicas ya no se superponen Personalizar ni el gráfico de la billetera.

## 2.3: schematics, inicio suave y comodidades

- **Schematics de Create**: el schematicannon copia los **cables** de cada equipo (movidos y girados con la construcción; el giro se toma de hacia dónde mira el bloque) y el **modo** de los data centers, y **pide el cable** necesario (una vez por cable). Nunca copia dueño ni contraseña: lo reclama quien lo usa primero. Mientras el cañón construye, los cables esperan hasta 10 minutos a que llegue la otra punta. El contenido de los racks no se copia (el cañón coloca bloques, no computadoras).
- **Inicio suave**: la primera vez que entrás recibís un **libro guía** (7 páginas con lo básico; `/datacenters guide` da otro), **250 DC** y **5 puntos de investigación** (justo para el primer nodo). Cada vez que entrás, el chat te recuerda el **siguiente primer paso**. Todo se ajusta en Administración → Mundo.
- **Insignias verdes** en el escritorio: nodos que ya podés investigar y contratos que ya podés entregar.
- **Ubicar** en el Monitor: un rayo de luz sobre el data center o el rack (y a cuántos bloques está).
- Los bloques bloqueados por investigación dicen en el tooltip qué nodo necesitan.

## 2.2: optimizaciones y parches

- **Servidor**: el costo de procesamiento de los sitios HTML se mide una vez por cambio de contenido (antes se volvía a leer cada página entera cada segundo); las empresas se identifican sin recalcular un hash en cada consulta (se hacía muchas veces por segundo, también en la inflación); los bonos de investigación se leen cada 5 segundos por data center en vez de varias veces por tick; el ranking para los logros se calcula una vez por minuto; los casinos se analizan solo cuando cambia la página; el mercado de procesamiento ya no se marca para guardar cada segundo; los escaneos de red de los data centers se reparten entre ticks.
- **Cliente**: los chats (Messenger, Diddycord, Alertas) arman sus líneas cuando llegan mensajes, no en cada cuadro.
- **Parches**: el mercado vuelve a mostrar primero las publicaciones más nuevas; NetStorm sugiere los nombres de las empresas; los tests de procesamiento ya no se pisan entre sí.

## Descargas

El `.jar` está en [Releases](../../releases). Copialo en la carpeta `mods` junto con Create. Para las raids agregá también `dc_raids` y TACZ.

Ejemplos de casinos HTML: [docs/plinko.html](docs/plinko.html), [docs/casino_ejemplo.html](docs/casino_ejemplo.html) y el casino NEON completo en [docs/casino](docs/casino) (`lobby.html` en el dominio principal y cada juego en su subdominio).

## 2.1: investigación, logros y puestos

- **Árbol de investigación** de 41 nodos en 6 ramas (Hardware, Infraestructura, Refrigeración, Operaciones, Economía, Seguridad), dibujado como grafo con líneas de requisitos (arrastrá para moverte). Además de desbloquear piezas, los nodos con esquina dorada dan **bonos permanentes**: más procesamiento, más datos por shard, menos calor y desgaste, minería, puntos de investigación, firewalls, antivirus, menos ataques del rival, más daño y recompensa contra empresas, contratos que pagan más o más contratos a la vez, menos impuesto del mercado, tienda más barata, más pago de publicidad y más sitios. El botón *Bonos* muestra los tuyos; la barra muestra cuánto del árbol investigaste.
- **App Logros**: 24 logros que pagan DC y puntos de investigación una vez, y un **ranking** de valor de compañía con jugadores y empresas.
- **Puestos de empresas** en el mundo (raros: más o menos 1 cada 800 chunks, ajustable en Administración): edificios con *servidores corporativos* (y guardias). Romper uno (pico de diamante) daña a esa empresa como un DDoS, cuenta para la recompensa y suelta data shards y datos de investigación.
- **Cada empresa tiene su estética** para reconocerla de lejos: colores de paredes, franja, ventanas y techo, y un techo propio (Nubeterra blanco y celeste, PixelCorp violeta, DataNorte verde, Quantix negro y cian, Ferrobyte cobre y naranja, Vortex Labs rojo y negro). Los puestos **escalan con el nivel de la empresa** al generarse, en 5 tamaños (ver 2.16).
- **Logos**: cada empresa tiene su logo (Nubeterra una nube, PixelCorp una P de píxeles, DataNorte una flecha al norte, Quantix una Q, Ferrobyte un engranaje, Vortex Labs un espiral). Está en las cuatro paredes de sus puestos (arriba de la puerta) y en las apps de Contratos, Logros y Administración. Los bloques de logo se pueden juntar y poner como decoración.
- `/datacenters outpost [empresa]` (OP) construye un puesto donde estás (sirve en mundos planos).
- **Las empresas crecen**: cada hora sin caer suben de nivel (más defensa y ataques más fuertes, hasta nivel 10); al caer bajan 3.
- **Monitor**: botón *Racks* en cada data center con temperatura, desgaste, polvo y fallas de cada rack.
- **Avisos en pantalla**: las alertas aparecen también como notificación (se apagan en `create_datacenters-client.toml`, `alertToasts`).
- **Búsqueda**: el mercado busca por ítem, nombre o vendedor y ordena por nuevas, precio o precio por unidad; el directorio de sitios tiene buscador.
- **Estabilidad**: cada sistema del servidor corre aislado: un error se anota en el log en vez de cerrar el mundo.

**Cambio desde 1.0**: los racks ya no aceptan FE ni cables en conectores; hay que enchufar cada servidor a una PDU y a un switch o al controlador.

