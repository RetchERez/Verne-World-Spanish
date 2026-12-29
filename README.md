# Verne World - Traducción al español v1.2

Parche de traducción al español para **Verne World** (Super Famicom, Banpresto, 1995): todos los diálogos, la guía de anfitriones, los menús, los objetos, el combate, la pantalla de nombres, los carteles y los créditos.

*Spanish translation patch for the Super Famicom RPG Verne World. A separate patch for the same Japanese ROM as the [English translation](https://github.com/RetchERez/Verne-World-English).*

<img src="screenshots/VerneWorld_ES_v1.2.gif" width="512" alt="Verne World en español">

**Descarga:** [VerneWorld_Spanish_v1.2.zip](VerneWorld_Spanish_v1.2.zip) (un parche BPS y LEEME.txt)

Versiones anteriores: [v1.1](VerneWorld_Spanish_v1.1.zip), [v1.0](VerneWorld_Spanish_v1.0.zip)

Necesitas tu propia ROM japonesa original, Verne World (Japan). No se incluye ningún archivo del juego.

Esta es una traducción automática hecha con Claude, dirigida por Retch.

## Capturas

| | | |
|---|---|---|
| <img src="screenshots/01_title.png" width="300"><br>Pantalla de título | <img src="screenshots/02_arrival_dialogue.png" width="300"><br>Diálogo de llegada | <img src="screenshots/03_name_entry.png" width="300"><br>Pantalla de nombres |
| <img src="screenshots/04_station_banner_signs.png" width="300"><br>Estación y carteles | <img src="screenshots/05_battle.png" width="300"><br>Combate | <img src="screenshots/06_shop.png" width="300"><br>Tienda |
| <img src="screenshots/07_field_menu.png" width="300"><br>Menú | <img src="screenshots/08_host_guide.png" width="300"><br>Guía de anfitriones | |

## LEEME

```
VERNE WORLD (SUPER FAMICOM) - TRADUCCIÓN AL ESPAÑOL
Parche de traducción al español | v1.2 | 2026-12-21

Esta es una traducción automática hecha con Claude, dirigida por Retch.

Este ZIP contiene solo un parche BPS y este LEEME. No incluye la ROM, ni
una ROM parcheada, ni partidas guardadas, ni emuladores. Necesitas tu
propia copia del juego.

Es un parche independiente del parche en inglés: se aplica a la misma ROM
japonesa limpia, no encima de la versión en inglés.

SOBRE EL JUEGO
Es el año 2028. Para celebrar los 200 años del nacimiento de Julio Verne,
el parque temático Verne World organiza una preinauguración especial, y
un grupo de niños de todo el mundo está entre sus primeros visitantes.
Los anfitriones del parque son robots que interpretan a los héroes de las
novelas de Verne: Phileas Fogg, el capitán Nemo, el profesor Lidenbrock y
muchos más. Cada isla es una aventura sacada de los libros, y los robots
se saben su guion de memoria... hasta que el parque empieza a salirse del
guion. Un RPG de aventuras ligero y entrañable para todas las edades.

INICIO RÁPIDO
1. Extrae este ZIP y guarda LEEME.txt como referencia
2. Consigue tu propia ROM japonesa limpia y SIN CABECERA (ver ROM DE
   ORIGEN más abajo) y comprueba su SHA-1 o su CRC32 antes de parchear
3. Aplica VerneWorld_ES_v1.2.bps con una de las herramientas de CÓMO PARCHEAR
4. Compara la ROM parcheada con ROM PARCHEADA más abajo y a jugar

ROM DE ORIGEN (necesaria, no incluida)
  Nombre:  Verne World (Japan).sfc
  Tamaño:  2,621,440 bytes (20 Mbit, sin cabecera de copiador)
  CRC32:   832c8449
  SHA-1:   f892f9dbcb8715ad5c71e5b43df7bf2523d39e50
  SHA-256: 846816f045b8ac4daedb59adbaca5c86d091ef431919af1fce7c341f1dff46a1

ROM PARCHEADA (lo que debes obtener)
  Tamaño:  4,194,304 bytes (32 Mbit, LoROM ampliada)
  CRC32:   f27ee0b0
  SHA-1:   209de5ed63f81fa795bbd23011e43b986c7158ef
  SHA-256: c6566e10f0efca24ac5443885ef2a7fec1434e638a7529778895479dc0b3c050

ARCHIVO DEL PARCHE
  VerneWorld_ES_v1.2.bps (270,563 bytes)
  SHA-1:   abdbb736a0ec2724485fb6c5d59f2192b4fbc611
  SHA-256: 07b26ed7d5c29c6ae8c6bbc0b51a952bc42fa37912c647152559d4d57acd01c6
(No se indica el CRC32 del .bps: un archivo BPS termina con su propio
CRC32, así que el CRC32 de cualquier archivo BPS intacto es siempre
2144df1c. Usa SHA-1 o SHA-256.)
El ZIP también guarda un CRC32 estándar de cada archivo que contiene.

CÓMO PARCHEAR
El parche está en formato BPS. BPS comprueba la ROM de origen, así que una
ROM equivocada o con cabecera da un aviso en lugar de producir en silencio
un juego roto.

Floating IPS (Flips), Windows/Linux:
  1. Abre Flips y elige "Apply Patch"
  2. Selecciona VerneWorld_ES_v1.2.bps y después tu ROM japonesa limpia
  3. Guarda el resultado con otro nombre, por ejemplo
     "Verne World (ES).sfc"
  Si Flips dice que el parche no es para esta ROM, detente y no lo
  fuerces. Revisa los hashes de ROM DE ORIGEN y la sección sobre la
  cabecera más abajo.
  Línea de comandos:
    flips --apply VerneWorld_ES_v1.2.bps "Verne World (Japan).sfc" "Verne World (ES).sfc"

Parcheadores en línea:
  Los parcheadores en el navegador que aceptan BPS (por ejemplo Rom
  Patcher JS) también sirven: carga la ROM, carga el .bps, aplica el
  parche y guarda el resultado. Con los parcheadores que funcionan en el
  navegador, los archivos no salen de tu computadora.

Otras herramientas: cualquier parcheador compatible con BPS (beat,
MultiPatch, etc.) sirve. La comprobación final es siempre la misma: la ROM
parcheada debe coincidir con los hashes de ROM PARCHEADA.

SE NECESITA UNA ROM SIN CABECERA (cómo quitar una cabecera de 512 bytes)
La ROM limpia mide exactamente 2,621,440 bytes. Un archivo de
2,621,952 bytes (a menudo con extensión .smc) tiene una cabecera de
copiador de 512 bytes, y el parche no se aplicará. Para quitarla:
  - Rom Patcher JS y otros parcheadores tienen una opción para quitar la
    cabecera ("remove header")
  - O en un editor hexadecimal (por ejemplo HxD) borra los primeros 512
    bytes (posiciones 0x000-0x1FF) y guarda el archivo como .sfc
  - O en PowerShell, en la carpeta de la ROM (el archivo original se
    conserva):
    $b=[IO.File]::ReadAllBytes("$PWD\game.smc")
    [IO.File]::WriteAllBytes("$PWD\game.sfc",[byte[]]$b[512..($b.Length-1)])
Después, el tamaño debe ser 2,621,440 bytes y los hashes deben
coincidir. No parchees una ROM que ya se haya parcheado con otra cosa.

QUÉ ESTÁ TRADUCIDO
  - Todos los diálogos de la historia, incluidos carteles y anuncios
  - La guía de anfitriones de la Biblioteca (descripciones de las islas y
    perfiles de los personajes)
  - Los rótulos de lugares y tiendas
  - Menús, objetos y sus descripciones, objetos clave y equipo
  - Nombres de enemigos, habilidades, textos y mensajes de combate
  - Las placas con el nombre de quien habla
  - Los carteles dibujados en el mapa y las etiquetas de la pantalla de
    objetos
  - La pantalla de nombres con mayúsculas, minúsculas, letras con acento,
    ñ, ¿ y ¡, números y signos, y los botones ATRÁS, SIG. y FIN
  - Los créditos, las pantallas de partidas, la configuración y todos los
    demás menús

CARACTERÍSTICAS
  - Una traducción completa al español con unas 4,500 cajas de diálogo,
    193 páginas de la guía de anfitriones, 214 nombres de lugares y más de
    2,000 textos de menús, objetos, enemigos y combate, con una voz
    coherente para cada personaje
  - Fuentes con acentos, ñ, ¿ y ¡ en los diálogos, los menús, las placas
    de nombre y la pantalla de nombres
  - Los nombres que escribes también pueden llevar acentos, ñ, ¿ y ¡
  - Una fuente de ancho variable para los diálogos, con el estilo del
    original y unos 36 caracteres por línea (las cajas japonesas tenían 14)
  - El texto aparece al mismo ritmo que el japonés original y mantener
    presionado A o B acelera la caja actual (para avanzar sigues
    presionando A, así que ninguna caja se salta por accidente)
  - Mayúsculas y minúsculas en todo el juego, también en la fuente de menú
    de 8x8 con letras acentuadas y signos
  - Nombres completos de los objetos donde la pantalla tiene espacio
    (mensajes de combate y al recoger objetos) y formas cortas claras en
    las listas de ancho fijo
  - Placas de nombre con espaciado proporcional, así que la mayoría de los
    nombres se ven completos bajo el retrato, incluidos los que escribes
  - Nombres y títulos de las ediciones en español para todo lo que viene
    de las novelas de Julio Verne (ver NOTAS SOBRE LOS NOMBRES)
  - La ROM se amplía a 32 Mbit, así que no hubo que recortar ningún texto
    para que cupiera
  - Fiel al original con todo el guion revisado línea por línea frente al
    japonés y sin nada censurado ni suavizado
  - Cada caja de diálogo, página de la guía y rótulo de lugar se mostró en
    el motor real del juego y se revisó en busca de desbordes, letras
    cortadas, caracteres que faltan y japonés sin traducir

NOTAS SOBRE LOS NOMBRES
  - Los personajes de las novelas de Verne llevan los nombres de las
    ediciones en español (Phileas Fogg, Picaporte, el detective Fix,
    Aouda, el capitán Nemo, el profesor Lidenbrock, Axel, Hans y otros)
  - Los libros llevan sus títulos en español, como La vuelta al mundo en
    80 días, Viaje al centro de la Tierra, Veinte mil leguas de viaje
    submarino, De la Tierra a la Luna, El castillo de los Cárpatos, Dos
    años de vacaciones y Cinco semanas en globo
  - Donde el propio juego escribe un nombre distinto que los libros se
    conserva la forma del juego, así que la diva es Stella (La Stilla en
    Verne), el barón es Rodolphe de Hatz (de Gortz en Verne) y Gillermin
    se escribe como en los dibujos de fondo del juego
  - Los personajes propios del parque y los niños usan nombres sencillos
    (Kei, Nikolai, David, Som, Xiaolin, Emma, Chris)
  - Las tiendas cuyo nombre ya está en inglés en el original japonés lo
    conservan en inglés (por ejemplo 80 Days Market o Mother Goose Cafe)
  - El parque se llama Verne World en todo el juego, como en el original
    japonés, así que la pantalla de título conserva el logotipo original
    VERNE WORLD con el monograma V.W.
  - El fondo de la pantalla de nombres y de la guía dice ahora
    "BIENVENIDOS A VERNE WORLD" y el título de la guía, "INFORMACIÓN"
  - Los pocos textos dibujados en inglés que quedan en el arte original,
    como "MISS!" o "STAND BY -OK-", también están en inglés en la versión
    japonesa y se dejan así
  - Los nombres y las referencias del mundo real en enemigos, objetos y
    lugares se traducen tal como aparecen en el original, sin cambiarlos
    ni suavizarlos
  - El héroe y la heroína llevan el nombre que elija quien juega
  - Los tratamientos japoneses se omiten o pasan a su equivalente en
    español (señor, profesor, capitán, detective, conde)

NOTAS SOBRE EMULADORES Y HARDWARE
  - Probado en Mesen 2 (ver ALCANCE DE LAS PRUEBAS), y además en
    Snes9x 1.63 y bsnes-mercury v094 (arranque, diálogos, menús,
    nombres con ñ y acentos, combate, guardar y cargar, tienda)
  - La ROM parcheada se amplía a 32 Mbit (4 MB) LoROM con memoria de
    guardado con batería, con la cabecera y la suma de verificación
    actualizadas
  - Es un formato estándar, pero los flash carts (FXPak/SD2SNES,
    EverDrive) y el hardware real NO se han probado en esta versión, así
    que se agradecen los reportes
  - Usa un emulador actual porque los muy antiguos pueden no manejar una
    LoROM de 32 Mbit
  - Las partidas guardadas con la ROM japonesa no se han probado con el
    parche, así que se recomienda empezar una partida nueva

ALCANCE DE LAS PRUEBAS
  - El parche se aplicó a la ROM limpia con Flips y reprodujo byte a byte la
    versión probada, y el ZIP se reabrió y se comprobó
  - Auditoría del texto de la ROM parcheada: 0 errores de ida y vuelta, 0
    caracteres sin glifo, 0 líneas más anchas que la caja, 0 cajas de más de
    3 líneas
  - Cada caja de diálogo del juego (4,537), cada página de la guía de
    anfitriones (193) y cada rótulo de lugar (214) se mostró en el motor
    real del juego y se revisó automáticamente en busca de desbordes, letras
    cortadas, japonés sin traducir y problemas de diseño, con 0 defectos
  - Cada carácter del texto en español se comprobó contra la fuente de la
    ROM (á, é, í, ó, ú, ü, ñ, sus mayúsculas, ¿ y ¡) sin ningún glifo que
    falte o que no corresponda
  - La placa de nombre de cada una de las 4,537 cajas se comparó con el
    nombre esperado y todas coinciden exactamente
  - Los 214 rótulos quedan dentro de su marco sin perder ninguna letra
  - Unas 470 cajas (entre ellas todo el desenlace del juego), 30 páginas de
    la guía, todas las placas y todos los rótulos se revisaron además a ojo
  - Todo el guion se revisó línea por línea frente al japonés en cuanto al
    sentido, además de los pases de edición y estilo
  - Se visitaron los 214 mapas sin cuelgues, con rótulos, carteles y
    pantallas de campo en español
  - Se jugó desde el encendido con guardar, reiniciar y cargar, también con
    nombres propios con ñ y acentos (Íñigo, Ámbar) en diálogos, placas,
    combate y archivo
  - El desenlace, el final y los créditos completos se jugaron en español
  - Se combatió contra los 243 enemigos, con comandos, objetos, estados,
    victoria, subida de nivel, huida fallida, emboscada y derrota
  - Se recorrieron todas las ventanas de cada tipo de tienda (comprar,
    vender, cantidad y venta) y la pantalla de detalle de objetos
  - Prueba corta en Snes9x 1.63 y bsnes-mercury v094 con el mismo resultado
    que en Mesen 2

PROBLEMAS CONOCIDOS
  - Algunas listas de ancho fijo (objetos, enemigos y habilidades) solo
    muestran 8 letras, así que ahí los nombres largos aparecen en forma
    corta y el nombre completo se ve en los mensajes de combate y al recoger
    objetos
  - Algunos nombres conservan a propósito la forma propia del juego y sus
    referencias al mundo real (ver NOTAS SOBRE LOS NOMBRES)
  - Unos pocos nombres no caben en la placa y se acortan ahí (Picapor.,
    Lidenbr., Barbica., Kerbemo. y Maelstr), y algunos personajes
    secundarios muestran una forma corta de su papel
  - La lista de comandos de combate tiene muy poco espacio, así que los
    comandos usan formas cortas (por ejemplo Defen por Defender)
  - Como en el original, el cursor de combate puede quedarse sobre un
    comando en gris y basta con elegir otro comando para seguir
  - Las partidas guardadas con la ROM japonesa no se han probado con el
    parche
  - Probado en Mesen 2, Snes9x y bsnes sin probar todavía los flash carts ni
    el hardware real

SOLUCIÓN DE PROBLEMAS
  - "Patch not intended for this ROM" o error de suma de verificación
    significa que la ROM de origen es otro volcado, tiene cabecera de
    copiador o ya estaba parcheada, así que compara su tamaño y sus
    hashes con ROM DE ORIGEN
  - Si los hashes de la ROM parcheada no coinciden, vuelve a extraer el
    ZIP (comprueba el .bps con ARCHIVO DEL PARCHE) y parchea otra vez una
    ROM limpia
  - Con pantalla negra o gráficos rotos, confirma primero los hashes de la
    ROM parcheada y luego prueba con Mesen 2, el emulador principal de las
    pruebas
  - Si el juego no guarda, asegúrate de que tu emulador conserve las
    partidas con batería (.srm) para el nombre de archivo de la ROM
    parcheada
  - Al reportar un problema indica el emulador y su versión, en qué parte
    del juego ocurrió y, si puedes, una captura de pantalla

HISTORIAL DE CAMBIOS
  v1.2
  - El parque vuelve a llamarse Verne World, como en el original
    japonés (logotipo, emblema, fondos, textos y objetos)

  v1.1
  - El emblema del sombrero en la pantalla de nombres y en la guía dice
    ahora M.V., como el logotipo

  v1.0 (primera versión en español)
  - Traducción completa al español de los diálogos, la guía de
    anfitriones de la Biblioteca, los rótulos de lugares, los menús, los
    objetos y objetos clave, el equipo, los enemigos, las habilidades, los
    mensajes de combate, las placas de nombre, la pantalla de nombres, las
    pantallas de partidas y configuración y los créditos
  - Fuente de diálogo y fuente de menú de 8x8 con á, é, í, ó, ú, ü, ñ, sus
    mayúsculas, ¿ y ¡
  - Pantalla de nombres con letras acentuadas, ñ, ¿ y ¡ y botones ATRÁS,
    SIG. y FIN
  - Carteles del mapa y etiquetas de la pantalla de objetos en español
  - Placas de nombre con espaciado proporcional que también muestran
    acentos y ñ
  - Texto al ritmo del original y avance rápido manteniendo A o B
  - Retratos, colores y placas que cambian en el mismo fotograma cuando
    cambia quien habla (el original podía mostrar una cara equivocada
    durante un fotograma)
  - ROM ampliada a 32 Mbit para el texto en español
  - Parche independiente del inglés para la misma ROM japonesa limpia

CRÉDITOS
  Traducción, hacking y herramientas: RetchERezzed
  Traducción automática hecha con Claude (Anthropic), dirigida por Retch.
  Todo el texto lo tradujo, editó y revisó Claude bajo la dirección de
  Retch.
  Floating IPS (Flips) por Alcaro. Mesen 2 por Sour. El ensamblador 65816
  asar y sus colaboradores.
  Verne World es propiedad de sus titulares originales. Esta es una
  traducción no oficial hecha por fans, sin relación con ellos y sin su
  aprobación.

SOLO EL PARCHE: nunca distribuyas la ROM original ni la ROM parcheada.
Comparte solo este ZIP o el archivo del parche. Apoya el juego original.

Compilación: git 1cd738784bec, tools/build.py
```

---

Proyecto de fans no oficial. Propiedad, reutilización y garantía: [aviso legal](LEGAL.md)
