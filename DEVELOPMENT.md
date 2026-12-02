# Notas técnicas y de mantenimiento

Este archivo es para quien **mantiene el código**. Lo que lee quien instala el plugin está en
[README.md](README.md).

## Índice

- [Cómo está hecho](#cómo-está-hecho)
- [Probarlo en local](#probarlo-en-local)
- [Decisiones de diseño](#decisiones-de-diseño)
- [Lo que no está verificado](#lo-que-no-está-verificado)
- [Publicar y actualizar](#publicar-y-actualizar)

## Cómo está hecho

Kino elige la imagen de un título en este orden, y se queda con la **primera**:

```
el título de su propio plugin  →  details  →  AniList  →  plugins "meta"
```

La capacidad `meta` de Kino va **la última** y solo rellena huecos, así que un plugin `meta` no puede
mejorar los pósters de un catálogo ajeno. Por eso este plugin **es un catálogo**: el póster de RPDB es
el `poster` de **su propio ítem**, y eso gana tanto en la ficha como en las miniaturas de Inicio,
búsqueda y "Ver más".

Piezas:

| Pieza | Detalle |
| --- | --- |
| `home()` | 11 filas de TMDB. Las cuatro temáticas primero (anime, documentales, infantil, doramas) porque el tipo de un título lo decide la primera fila en que aparece, y después tendencias, mejor valoradas, en cines, al aire y próximos estrenos. Una fila sin ítems no se devuelve. |
| `section({ tab })` | La sección propia: dos pestañas (Películas, Series) con sus filas y un destacado. Ver abajo. |
| `categories()` | Los mosaicos de Categorías: doce géneros como listas `/discover`. Ver abajo. |
| `browse(ref, cursor)` | Pagina una fila. El `ref` lleva `{ path, kind }` y solo se acepta una ruta de TMDB. |
| `search(query)` | `/search/multi`, filtrando a `movie`/`tv`, paginado por `cursor`. |
| `episodes(ref)` | Temporadas 1..N (máximo 10) desde TMDB, con `still`, `airDate` y duración. Los capítulos con `number` 0 se descartan. |
| `meta(query)` | El relleno de huecos para títulos de OTRAS fuentes. |
| `resolve(ref)` | Siempre falla con `not_found` y una frase en el idioma de la persona. `catalogOnly` hace que Kino 0.9.54+ nunca lo llame. |
| `kino.tmdb` | La puerta de Kino a TMDB (Kino 0.9.53+). **El plugin no lleva ninguna llave de TMDB** y no declara `api.themoviedb.org`: sin esa puerta no hay catálogo, y el plugin no finge lo contrario. |
| `posterServer()` | La base de las imágenes: el servidor que escriba la persona, o RatingPosterDB. Ver más abajo. |
| `imageUrl()` | La dirección de un póster o un fondo, con el tipo de medio dentro del id y `?fallback=true`. |
| `stillUrl()` | La de un fotograma de capítulo, con su propia forma de id: `episode-{serie}-S{temporada}E{capítulo}`. |

El manifiesto declara **un solo host** (`api.ratingposterdb.com`) y **tres ajustes** (`server`, `key`,
`posterType`). Todo lo demás son valores fijos y sondas a propósito: ver "Lo que se simplificó".

## Probarlo en local

Node 18 o más nuevo. Todo es offline: `kino.tmdb` y `kino.fetch` están simulados en las pruebas, así que
no hace falta ninguna llave.

```bash
node sdk/validate.mjs .      # ¿lo instalaría Kino? -> "✓ Kino would accept this plugin"
node test/plugin.test.mjs    # 15 pruebas, sin red
```

`sdk/run.mjs` sirve para probar funciones sueltas contra TMDB de verdad, pero necesita una llave:
ponla en la variable `KINO_TMDB_KEY` o en `"tmdbKey"` dentro de `sdk/config.json` (el kit no tiene la
llave de Kino, así que ahí sí hace falta una).

## Decisiones de diseño

**La comprobación de la clave de RPDB.** Un póster roto en cada título es un fallo muy visible, así que
la clave se comprueba una vez por sesión con una petición `HEAD`. Comprobado contra la API real: RPDB
contesta `403` **sin cuerpo** a una clave inválida, así que la sonda no descarga ninguna imagen. Solo un
`401`/`403` cuenta como veredicto: un `404`, un `5xx`, un `405` (RPDB sin `HEAD`) o un fallo de red no
dicen nada sobre la clave y las respuestas salen igual. Si la clave se rechaza, `serverReady()` empieza a
devolver falso y todo el catálogo cae a los pósters de TMDB.

**RPDB solo con arte de TMDB.** RPDB construye sus pósters sobre el arte de TMDB, así que un título con
`poster_path` es uno que RPDB puede servir. Aun así a RPDB se le pide el póster sin mirar esa ruta,
porque resuelve el arte por su cuenta y su `fallback` decide qué servir.

**Los fondos y los fotogramas se comprueban antes de usarlos.** Los fondos con nota son uno de los
**planes de pago** de RPDB, y esto costó un fallo entero: con una clave que no los incluye, RPDB no sirve
la imagen, y en un **televisor** Kino dibuja las tarjetas con el `backdrop`, así que la pantalla entera
se llenó de tarjetas vacías mientras en el móvil todo se veía bien (ahí las tarjetas usan el `poster`).
Como el plugin no puede saber qué plan tiene la persona, **pregunta**: antes de usar una sola imagen de
esos tipos hace un `HEAD` de prueba, una vez por sesión, y guarda el veredicto en `backdropsOn` /
`stillsOn`. La decisión **falla en cerrado**: solo un 2xx confirmado activa el tipo, porque el daño de
equivocarse (una tele en blanco) es mucho peor que el de no usarlo (una imagen sin nota). Si falla, lo
dice en el Registro y esa imagen la pone TMDB. Una comprobación por tipo y sesión, no por título.

**El tipo de medio va dentro del id (`movie-603`, `series-1399`).** Este fue otro fallo real. Los ids de
TMDB de película y de serie son **listas distintas que colisionan**: el número 1399 existe como serie
(Juego de tronos) y puede existir como película. La URL de RPDB es
`/{clave}/{id_type}/{tipo}/{id}.jpg`, así que un número pelado obliga a RPDB a **adivinar** entre los dos
espacios, y adivina **por popularidad**: el título más popular gana y el resto recibe el póster de otro
título o ninguno.

Se vio en la app antes de entenderlo: una serie mostraba el cartel de una película alemana de los años 30
y tres series más salían en blanco, mientras que Spider-Man y Ted Lasso (muy populares) salían bien. La
documentación de la API de `openposterdb` —reemplazo *drop-in* de RPDB, mismo esquema de URL— lo dice
explícitamente: para `id_type: tmdb`, `id_value` es del tipo `movie-123` o `series-456`. IMDb no lo
necesita: `tt0944947` es inequívoco, así que `meta()` los manda sin prefijo.

**Los logos no se pueden usar.** Kino solo admite `logo` en un `LiveChannel`; un `Item` de catálogo tiene
`poster`, `backdrop` y (en un capítulo) `still`, y nada más. Un servicio que sepa dibujar logos con nota
no sirve de nada aquí: no hay campo donde devolverlos.

**Idioma.** TMDB no tiene `es-CO`, así que en español se pide `es-MX` y en inglés `en-US`. Los textos que
arma el código (títulos de fila, `userMessage`) sí siguen `kino.lang`, que en Kino es `es-CO` o `en-US`.

**`meta` reutiliza la misma clave y la misma sonda** que el catálogo, así que no hay dos comprobaciones.
Solo devuelve `poster`: el fondo de un título ajeno es de su fuente, y este plugin no pide fondos a RPDB.

### Revisión de novedades: Kino 0.9.74 (26/10/2026)

Se revisó la documentación completa: **35 de 45 páginas cambiaron y hay seis nuevas** (`bytes`, `catalog`,
`images`, `nuvio-plugins`, `qr`, `resolver`, `sync-providers`). Lo que importa para un catálogo:

**Publicado hoy (0.9.71, apiVersion 11): nada que usar.** Sus novedades son de plugins que reproducen —
playlists (0.9.65), apps resolutoras externas (0.9.66), scrapers de Nuvio (0.9.71) — y un catálogo no toca
nada de eso.

**En desarrollo (0.9.74, apiVersion 12 y 13): una sola cosa nos afecta, y se aplica sola.**

| Novedad | ¿Para nosotros? |
| --- | --- |
| **`genre` abierto en las filas** | **Sí** — ver abajo |
| `catalog` + `kino.catalog` | No: es una base SQLite local para bibliotecas de hasta 100.000 ítems. Nuestra fuente es TMDB en vivo, no una biblioteca |
| `imageSource` + el export `image` | No: es para imágenes **sin URL pública** (la miniatura de un archivo de Telegram, una portada detrás de un login). La documentación lo dice: «una URL pública sigue siendo mejor cuando existe» |
| `storageLarge` (16 MB) | No: guardamos unos 200 bytes |
| `socket`, `qrScan`, `byteSource` | No: no reproducimos, no tenemos canales y no hay nada que escanear |
| `"sync": false` en un ajuste `password` | Opcional: la clave se quedaría solo en este aparato. Hoy va como `text` a propósito, para no tener el aviso «usa tu usuario y contraseña» |

**El `genre` abierto, que es lo único que cambia un resultado.** Antes una fila aceptaba **diez** ids
cerrados; desde 0.9.74 acepta cualquier categoría, guardada como slug (`[a-z0-9-]`, hasta 40 caracteres).
Y ahí estaba la nuestra: `rpdb-doramas` (y `sec-shows-doramas`) declaran `genre: "doramas"`, que **no está
entre los diez** — así que hoy esa fila se ve en Inicio pero sus títulos **no caen en una categoría
Doramas**; desde 0.9.74 sí, **sin tocar una línea de código**. Es la primera vez que una versión de Kino
mejora el plugin sin publicar nada.

Hmm. Anotado para cuando salga: con el vocabulario abierto se abren filas temáticas nuevas (por ejemplo
"novelas" o "k-dramas") sin depender de TMDB para el `genre` de la fila.

**El contrato.** El kit validaba contra `contract.json` de apiVersion 9; ahora contra el **11**, el de la
versión publicada — validar contra lo que la gente tiene, no contra lo que viene. Copia del anterior en
`kino/tmp/contract-apiVersion-9-backup.json`. Sigue en verde: `✓ Kino would accept this plugin`, 38 pruebas.

### 1.37 a 1.41, y el plan: mudar el catálogo a una pantalla (02/12/2026)

Cinco versiones en un día, más de las que queríamos: la regla del lote se rompió por dos diagnósticos míos que
resultaron falsos. Lo que quedó:

| Versión | Qué |
| --- | --- |
| 1.37.0 | Filas **Cine latinoamericano** (`with_origin_country`, 19 títulos reales) y **Clásicos** (`vote_count.gte` + antes de 2000); la pantalla abre con dos raíles de tendencias |
| 1.38.0 | **Widget del celular** (`homeWidget`, 6 títulos con su póster); **icono nuevo**; **primera versión firmada** (Ed25519, huella FFEE-0A6A-B06B-8CE6, clave en `C:\Users\Gregory\.kino\kino-author-key.pem`) |
| 1.39.0 | apiVersion 35 → **21**, con el widget por `enhancements["35"]`: se instala en cualquier Kino 0.9.82+ y el widget lo lee el 0.9.94+ |
| 1.40.0 | Botón **"Fijar PosterX en el inicio"** (`go.addShortcut`, 0.9.94, aditivo: un Kino anterior lo ignora) |
| 1.41.0 | La rejilla de la pantalla: 4 columnas en TV, antes 6 |

**La lección de la tarde.** El televisor decía «tienes la última» con la 1.36.0. Diagnostiqué el apiVersion y
era falso: la URL cruda servía la versión nueva y lo que fallaba era **la comprobación cacheada del aparato**.
Antes de subir una versión por un «no me aparece», comprobar `raw.githubusercontent.com` con cache-buster y
preguntar qué versión dice el aparato.

**El plan pendiente: mudar el catálogo a una pantalla propia.** Los pósters de una sección los dibuja Kino y
no hay propiedad de tamaño ni de columnas; los de una pantalla los dibujamos nosotros. El otro catálogo de la
tienda (Mega Catálogo) se ve grande porque **es** una pantalla: barra propia, pestañas «Inicio | Siguiendo» y
raíles. Para igualarlo: leer `screens.txt`, `screen-components.txt` y `screen-forms.txt` enteros, montar
raíles con su estado y paginación, el foco de la TV y el volver en cada nivel. La sección se queda como puerta
de entrada.

### Kino 0.9.82 = apiVersion 21, y el buscador en la pantalla (04/11/2026)

El contrato de la plantilla está ya en **apiVersion 21**. La app avisa de lo que cambia para quien escribe
plugins: *"archivos del aparato, deslizar y bordes de temas"*. Y en el aviso a la persona, una línea que sí
nos toca:

> 🔌 Los plugins ahora pueden tener su propia pantalla, **con buscador**, «Continuar viendo» y su logo.

**El buscador nativo de la pantalla es lo que hay que buscar en la próxima pasada.** Hoy la nuestra lo hace
con un `TextField` propio y un `titleGrid`; si Kino dibuja el buscador, la pantalla queda como la de Cueva
Pro en su sección, con la lupa arriba y el campo puesto por la app. En la documentación espejada `search`
aparece **solo como nombre de icono**, así que el campo vive en el bloque `screen` del manifiesto o en la
referencia de pantallas, y ninguna de las dos se ha leído todavía con el detalle que hace falta.

Revisado y descartado para un catálogo:

| Novedad | Por qué no |
| --- | --- |
| Archivos del aparato (`files`) | No leemos nada local: todo viene de TMDB |
| «Continuar viendo» en la pantalla | Un catálogo no reproduce: no hay progreso que enseñar |
| Temas, bordes, deslizar el mini reproductor | Son de la app, no del plugin |

**Publicado: 1.35.0.** El plugin sigue en apiVersion 14 porque es lo que usa; se sube cuando se estrene el
buscador nativo, con el número que esa función pida.

### Kino 0.9.81 = apiVersion 20 (03/11/2026)

Los contratos de las plantillas están en **apiVersion 20** y la app de juandrexter ya está en 0.9.81. Ojo:
la página de novedades dice «Kino 0.9.81, todavía sin publicar» — va con retraso, como pasó con 0.9.74. Se
hace caso a la app y a los contratos.

Lo que hay entre la 15 y la 20, y por qué no cambia el plugin:

| apiVersion | Qué trae | Para PosterX |
| --- | --- | --- |
| 16 | monedas de Kino, kino.sync | No |
| 17 | trabajos por perfil, **más componentes de pantalla** | No urgente: el campo de texto y 	itleGrid ya hacen el trabajo |
| 18 | temas de la app | No |
| 19 | letras, go.installPlugin | No |
| 20 | **provides/consumes** (plugins que se usan entre sí), isualBrowser | No: el catálogo descubre, y «Buscar dónde verlo» ya es de Kino |

**El plugin se queda en apiVersion 14**, que es lo que usa. El número se sube cuando se estrena una función,
no para ir a la par. **Publicado: 1.33.0.** Pendiente en el próximo lote: las etiquetas de las opciones en
inglés («English texts: 24 of 54»).

### Kino 0.9.77 = apiVersion 15: las pantallas ya están (29/10/2026, tarde)

Los contratos de las plantillas (`archive`, `own-server`) están en **apiVersion 15** y el kit ya se
actualizó a ese número, así que la app de juandrexter (0.9.77) tiene todo hasta ahí:

| apiVersion | Qué trae | ¿Para nosotros? |
| --- | --- | --- |
| 13 | `catalog` (base SQLite local), `imageSource`, `bytes`, `sockets`, `qr` | No |
| **14** | **pantallas propias** (`screen`), `rooms`, `jobs`, `library` | **Sí: es la modernización que falta** |
| 15 | `identity`, notificaciones, tiendas de plugins | No |

**El lote sigue en 1.32.0 / apiVersion 12 y sigue sin publicar** (botón "Ayuda", `devices` y `link`). No se
sube a 15 todavía: el apiVersion se sube cuando se estrena la función, no antes.

**Lo siguiente, y es un trabajo aparte: la pantalla.** Con `screen` (apiVersion 14) el plugin dibuja una
pantalla propia, con **su propio campo de búsqueda**, y se acaba el problema de la lupa. No es un retoque:
son ~175 KB de documentación nueva (`screens` 82 KB, `screen-components` 93 KB, `screen-forms` 60 KB) y
necesita una pasada en limpio, con la documentación leída entera antes de escribir la primera línea.

### Reglas de trabajo (29/10/2026), y el lote pendiente de publicar

Dos reglas que valen de aquí en adelante. La segunda es la que más cambia el día a día:

1. **La app está al día.** No se baja el apiVersion para llegar a Kinos viejos: se usa el más nuevo que tenga
   lo que el plugin necesita. (Antes se hacía al revés, siguiendo la recomendación de la documentación, y
   eso costó renunciar a `help` y `devices` durante dos versiones.)
2. **Se publica por lotes.** Nada de una publicación por cambio: cada actualización le sale a todo el mundo
   al abrir Kino, y una versión diaria es ruido. Se acumulan las mejoras y **se publica todo de una**, cuando
   se pida. Mientras haya trabajo sin publicar, `kino/explore/estado-final.mjs` lo dirá: comparar lo
   publicado con lo local tiene que dar **5 de 5 idénticos** solo después de publicar.

**El lote pendiente: 1.32.0, sin publicar.**

| Cambio | Qué hace |
| --- | --- |
| apiVersion 9 → **12** (Kino 0.9.74) | Lo que habilita las tres siguientes |
| **Botón "Ayuda"** (`help`) | Una ventana de **2.000 caracteres** con el manual: qué hace, cómo se configura, dónde se busca, el diagnóstico y lo que no hace. En español (1.253) y en inglés (1.211). Es el sitio definitivo de la explicación que vivía en un `hint` de 300 |
| **`devices: ["tv"]`** | Los cuatro ajustes que solo actúan en la tele (qué notas y tamaño, del póster y del fondo) **dejan de dibujarse en el celular** |
| **`link`** | Un botón a openposterdb.com, para quien quiera sacar su propia clave |
| Contrato del kit a **14** | Lo que el ecosistema ya asume. Con el 11 no se podía validar un manifiesto de apiVersion 12: «Este plugin necesita una versión más nueva de Kino» |

Para publicarlo: `node kino/explore/subir-todo.mjs` (con `GH_TOKEN`), y después comprobar con
`estado-final.mjs`.

### Kino 0.9.74 y el formulario bilingüe (1.30.0)

**El estado de Kino, comprobado el 29/10/2026.** Cambiaron **48 de 54 páginas** y hay seis nuevas. Lo
publicado es **0.9.74**, que trae **apiVersion 12**: tipos de ajuste `link` y `help`, `setSettings`,
`devices`, proveedores de sincronización y "¿Eres tú?". Quedan **sin publicar** la 13 (`catalog` —una base
SQLite local para bibliotecas de 100.000 ítems—, `imageSource`, `bytes`, `sockets`, `qr`) y la 14
(**pantallas** propias, `rooms`).

**Lo único que se puede usar sin dejar fuera a nadie.** Casi todo lo nuevo exige subir el apiVersion, y un
apiVersion más alto **hace desaparecer el plugin** para quien tenga un Kino anterior. Revisado uno por uno:

| Función | Necesita | Decisión |
| --- | --- | --- |
| `labelEn`, `hintEn` | 9 (0.9.55) | **Sí**: el formulario era solo español para un Kino en inglés |
| `help`, `link`, `devices` | 12 (0.9.74) | No: salió esta semana, y se dejaría sin plugin a quien no actualice |
| `enhancements` | 14 | No: solo lo lee un Kino que ya conoce el campo, y la 14 no está publicada |
| `screens` | 14 | No, por lo mismo. Es lo que más cambiaría el plugin y no hay dónde estrenarlo |
| `catalog`, `imageSource`, `bytes`, `sockets`, `qr` | 13 | No: siguen sin ser para un catálogo |

**Y una que se estrena sola.** El `genre` de las filas ya acepta cualquier categoría (0.9.74), así que
`rpdb-doramas` —que declara `genre: "doramas"`, fuera de los diez ids cerrados— **empieza a agrupar sus
títulos en la categoría Doramas sin tocar una línea**. Es lo que se anticipó en la revisión del 26/10.

**El cambio de esta versión: apiVersion 6 → 9.** El plugin ya tenía todos sus textos en inglés (`TEXT.en`)
para el Kino en inglés, pero los ajustes salían solo en español: una mezcla. Desde 0.9.55 Kino acepta
`labelEn` y `hintEn`; por debajo de 9 **se ignoran sin revisarlos**, así que el precio es declarar 9. Y el
precio tiene nombre: **un Kino 0.9.50 a 0.9.54 ya no instala el plugin** (dirá que necesita una versión más
nueva, y la tienda se lo oculta). 0.9.55 tiene meses; es el mínimo razonable.

**Lo que quedó preparado.** Cuando la 0.9.74 esté extendida, subir a 12 da dos cosas: el botón **"Ayuda"**
—una ventana de hasta **2.000 caracteres**, el sitio definitivo para la explicación de la búsqueda y para un
manual corto— y `devices: ["tv"]`, para ocultar en el celular los cuatro ajustes que solo hacen algo en la
tele. No se hizo hoy porque el coste es que **desaparece para quien no haya actualizado**, y eso lo decide
quien publica, no el plugin.

### La explicación, dentro de la app (1.29.0)

El arreglo de la 1.28.0 dejaba a la gente con la misma pregunta: *¿y por qué no hay lupa arriba?* La respuesta
la teníamos en un chat ✗, que es donde nadie va a buscarla.

**Dónde vive ahora.** En la propia pestaña de ajustes del plugin, como último bloque **«Cómo buscar»**, con
este texto (244 de los 300 caracteres que caben):

> Aquí no hay lupa arriba: Kino solo la muestra a los plugins que reproducen, y este es un catálogo. Se busca
> dentro de cada categoría: entra en Géneros, abre un género y toca «Buscar en esta categoría». También en el
> «Ver más» de cualquier fila.

**Por qué un `section` y no otra cosa.** En apiVersion 6 solo hay dos tipos de ajuste que no guardan valor y
sirven para hablar: `section` (un título con `hint`) y `status` (una línea que llena `settingsStatus()`). El
`status` ya es el Diagnóstico. Así que la explicación va en un `section`, y su `hint` es el **único texto libre
largo** que tiene un formulario en v6: **300 caracteres**, frente a los 80 de un campo cualquiera. Ese límite
es la razón de que el texto esté medido y tenga test.

**Lo que llegará y lo hará mejor.** apiVersion 12 (Kino 0.9.74, sin publicar) trae el tipo de ajuste `help`:
un botón **«Ayuda»** que abre las instrucciones del plugin en una ventana. Cuando salga, el texto largo se
muda ahí y el formulario se queda sin este bloque. Anotado, no hecho: hoy no existe en ningún Kino publicado.

Y en el README va también, en la tabla de «Si algo no va», con dos filas: por qué no hay lupa y por qué el
botón dice «Buscar dónde verlo» en vez de «Reproducir».

### Vuelve `catalogOnly`: un catálogo no finge ser una fuente (1.28.0)

Un tercer usuario, con una captura de la ficha de una película: *«Aprovechando el plugin de PosterX lo
detecta como si fueran uno de transmisión en vez de solo catálogo… Fuera bueno corregirlo»*. En su captura
el botón de la ficha decía **"▶ Reproducir"**.

Y tenía razón: era **el precio que aceptamos en la 1.27.0**. Sin `catalogOnly`, Kino trata el plugin como
una fuente que puede reproducir: pone "Reproducir", lo ofrece en "Buscar dónde verlo" y lo mete en el
"Servidor" del reproductor. Al tocarlo no hay nada, y el mensaje que aparece es el nuestro —honesto, pero
llega tarde.

**Se revierte: `"catalogOnly": true` vuelve.** El contrato dice lo que hace, y dos frases suyas deciden:

> *"El botón principal de la ficha dice «Buscar dónde verlo» en vez de «Reproducir»… Nunca es fuente de un
> título."*

> *"**Dentro de sus propias páginas** (su sección, «Ver más», **la búsqueda dentro de un «Ver más»**) su
> catálogo **se recorre y se busca como siempre**."*

**Lo que se pierde y lo que no.** Se pierde —medido en el aparato, dos veces— la **lupa de la cabecera** de
la sección: Kino la esconde en un plugin que no reproduce. **No se pierde la búsqueda**: la de dentro de
cada categoría sigue entera (`scopedSearch`, 1.26.0), y el contrato dice que ahí funciona como siempre.
Buscar se busca entrando en una categoría; lo que no hay es el atajo de arriba.

**La lección, para no repetirla.** La lupa de la cabecera y "no soy una fuente" son **incompatibles**, y las
pidieron dos usuarios distintos. No hay campo que las separe: se revisó el contrato de apiVersion 13 y solo
existe `catalogOnly`. Cuando dos pedidos chocan así, gana el que no **miente** sobre lo que el plugin es: un
botón "Reproducir" que no reproduce es un defecto; una búsqueda que se abre desde la categoría es una
molestia.

### La lupa de la cabecera y `catalogOnly` (1.27.0)

**El reporte.** Un usuario de la tienda: *«Me gustaría que tuviera una lupa para poder buscar mejor»*. Y una
captura, porque el plugin **no** mostraba la lupa en la cabecera de su sección, mientras que otro plugin
(«PelisYSeries») sí la mostraba en la de él.

**Lo que se descartó, con la documentación delante.**

| Candidato | Por qué no |
| --- | --- |
| La versión de Kino | Falso: su Kino mostraba la lupa del otro plugin |
| `scopedSearch` | Se añadió (1.26.0) y la lupa **siguió sin aparecer** en el aparato. Además, 14 plugins de la tienda tienen sección y búsqueda sin él |
| `browser: "pages"` | No es la lupa: es la vista web oculta, añade el aviso «Puede abrir páginas web ocultas» y exige **volver a aprobar** el plugin |
| `download` | El contrato lo **prohíbe** en un catálogo |
| `signature`, `telemetry`, `color`, `hosts`, `settings` | Sin relación con la búsqueda |

**La causa, y se confirmó en el aparato: `catalogOnly`.** El contrato dice que un plugin de solo catálogo
*«nunca se lista como fuente de un título (search, Ver otras fuentes, Buscar dónde verlo, el Servidor del
reproductor)»*. Si Kino no incluye sus títulos en la búsqueda, **la lupa de la cabecera no tiene a dónde
llevar** y no la muestra. PelisYSeries sí reproduce, así que para él sí tiene sentido.

**El experimento.** Se publicó la 1.27.0 sin `catalogOnly` y la persona que lo usa lo probó: **la lupa
aparecía y funcionaba**. Con el campo dentro, no. Causa confirmada, no una hipótesis.

**La decisión: dejarlo fuera.** Es lo que se pidió, y es el único reporte hasta ahora. El precio, escrito
aquí y en el README para que nadie se lleve una sorpresa:

- PosterX ahora **aparece como fuente en «Buscar dónde verlo»** ✗. Al tocarla, su `resolve` lanza
  `not_found` con *«Este catálogo no reproduce títulos: busca dónde verlo en tus otras fuentes»*, que era el
  mensaje que ya tenía y ahora por fin se puede ver.
- Se pierde la nota *«Solo catálogo: no reproduce videos»* de la validación, que era cierta y ya no se puede
  declarar.

**Si algún día molesta**, el camino de vuelta es poner `"catalogOnly": true` y la lupa desaparece otra vez.
La prueba del manifiesto lo dice con esas palabras, para que nadie lo revierta sin saber lo que está
cambiando.

### La lupa dentro de una categoría (1.26.0)

Reportado por alguien que usa el plugin desde la tienda: *«Me gustaría que tuviera una lupa para poder
buscar mejor»*. Lo primero fue comprobar que la lupa **ya existía**: el plugin declara `search` y la
sección tiene su búsqueda. Lo que faltaba era la de dentro.

**Lo que pasaba.** La página "Ver más" de un mosaico (un género) **ya tiene su lupa**, pero sin
`scopedSearch` la contesta Kino y **solo filtra los títulos que tiene cargados**. En Anime, cargados son
veinte títulos: buscar "naruto" no encontraba nada si Naruto no estaba entre esas veinte tarjetas.

**Lo que hace ahora.** Con `scopedSearch` la contesta el plugin, y le pregunta a TMDB con el **género de
la página y el texto a la vez** (`with_text_query`), así que encuentra en todo el género.

Ese parámetro se midió antes de diseñar nada:

| Prueba contra TMDB | Resultado |
| --- | --- |
| Acción: `with_text_query=tiburon` | 20.001 títulos en el género → **27** con "tiburon" |
| **¿Acierta con el título en español?** `interestelar` | **Interestelar** ✓ (el original es *Interstellar*) |
| `juego de tronos` | **Juego De Tronos** ✓ |
| `el señor de los anillos` | las tres películas ✓ |
| `tiburon`, sin la tilde | **Tiburón blanco** ✓ (tolera las tildes: importa en un teclado de tele) |

**Dos cosas que hubo que cerrar.** El parámetro solo lo entienden las rutas `/discover`: en `/movie/popular`
o en `/trending` TMDB lo ignora y la "búsqueda" devolvería la página entera, que es peor que no ofrecerla.
Ahí se devuelve **`null`** y Kino filtra lo que tiene. Y la ruta dice el tipo (`/discover/tv` son series): una
`ref` en la que ruta y tipo no cuadren construiría los pósters con el prefijo equivocado (`movie-` en una
tarjeta de serie es el póster de otro título), así que se rechaza en vez de adivinar. Lo cazó una prueba
escrita a propósito, no una revisión.

Probado contra la API real con el kit: "naruto" dentro de Anime devuelve **Naruto (2002), Naruto
Shippuden (2007), Boruto (2017)** y el SD (2012).

### Recordar entre sesiones lo que ya se comprobó (1.25.0)

**El problema.** Kino cierra el sandbox del plugin a menudo: tras cinco minutos sin usarlo, tras cualquier
tiempo agotado, al cambiar cualquier ajuste y al actualizar el plugin. La memoria normal se va con él, así
que las **tres comprobaciones de capacidad** (fondos, fotogramas, ajuste de notas) se repetían antes de la
primera imagen de cada sesión.

Y había algo peor que la lentitud: las comprobaciones **fallan en cerrado** —solo un 2xx confirmado enciende
una imagen con nota—, que es la decisión que arregló las tarjetas en blanco. El efecto secundario es que
**un solo tiempo agotado dejaba el servidor por inservible durante toda la sesión**, y la persona perdía
las notas sin ninguna explicación en pantalla.

**La solución.** `kino.storage` sobrevive a todo eso, así que un «sí» reciente se recuerda y la
comprobación no se repite. La pregunta deja de ser «¿funciona ahora mismo?» y pasa a ser «¿funcionaba hace
poco?». Medido en la prueba: en la segunda sesión, con el servidor agotando el tiempo en las tres
comprobaciones, las notas siguen puestas y se hizo **una petición en vez de cuatro**.

Dos reglas hacen que esto no sea una forma de mentirse:

- **Solo se guarda lo que funcionó.** Un «no» no se guarda nunca: si lo que falló fue el tiempo, la próxima
  sesión vuelve a preguntar en vez de arrastrar la condena doce horas.
- **La clave del almacén lleva el servidor y una huella de la clave** (un checksum sin vuelta atrás).
  Cambiar cualquiera de los dos invalida lo guardado, que es la trampa que avisa la documentación: **el
  almacén NO se borra al cambiar los ajustes**.

**Decisiones de detalle.**

| Decisión | Por qué |
| --- | --- |
| La comprobación de la **clave** no se recuerda | Es una sola petición, y una clave revocada dejaría imágenes rotas durante horas |
| TTL de **12 horas** | Dentro del tope de 30 días, y suficiente para cubrir una tarde de uso |
| El botón **«Probar el servidor» borra lo guardado** y comprueba de cero | Responder con una nota de hace doce horas sería mentir justo cuando alguien está diagnosticando |
| La línea de **Diagnóstico** sí puede responder desde lo guardado | Dice lo que el plugin va a hacer, que es lo que esa línea promete; el botón es el que prueba de verdad |
| Sin `kino.storage` todo sigue igual | El plugin no depende de que esté: solo deja de recordar |

### El kit nuevo y las pruebas con datos reales (1.24.0)

**El kit que traía el proyecto era viejo, y no solo el contrato.** Ya había cambiado `contract.json` por el
de apiVersion 9 para que `validate.mjs` entendiera `settingsLayout`, pero al intentar ejecutar el plugin
contra TMDB de verdad con `KINO_TMDB_KEY` salió esto:

> `[kino.log] TMDB no disponible (unavailable): el Inicio no aporta filas`

Y la causa: **nuestro `sdk/run.mjs` no sabe nada de `kino.tmdb`** — ni `KINO_TMDB_KEY`, ni
`KINO_TMDB_FIXTURE`, ni una sola mención. Se comprobó en los tres repositorios de plantilla:

| Plantilla | `run.mjs` | ¿Sabe de `kino.tmdb`? |
| --- | --- | --- |
| `kino-plugin-archive` (apiVersion 6) | 25.489 B | **no** ← el nuestro |
| `kino-plugin-own-server` (apiVersion 7) | 29.467 B | **no** |
| `kino-plugin-archive-audio` (apiVersion 8) | 43.952 B | **sí** |

Así que se trajo el kit del repositorio de audio (apiVersion 8, el más nuevo publicado) **conservando
nuestro `contract.json` de apiVersion 9**, que es el que entiende `settingsLayout`. Copia del viejo en
`kino/tmp/sdk-v6/`. El cambio se nota en la validación: ahora además dice *«Solo catálogo: no reproduce
videos»* y recuerda que `resolve` debe fallar con `not_found` — que es lo que hace.

**Lo que dijo TMDB de verdad.** Primero se ejecutó el plugin contra la API real
(`KINO_TMDB_KEY=… node sdk/run.mjs --raw . home`) y se analizó la respuesta:

| Comprobación | Resultado |
| --- | --- |
| Filas | 11, con sus nombres correctos |
| Títulos | 184, y **0 sin póster**, **0 sin año** |
| **Con géneros** | **173 de 184 (94 %)** |
| Géneros distintos | 19 (acción, animación, aventura, bélica, ciencia ficción, comedia, crimen, drama, entretenimiento, familia, fantasía, historia, misterio, musical, reality, romance, suspenso, terror, western) |
| Las direcciones | `…&lang=es-MX&position=bc&fallback=true` y `…&position=r&fallback=true`, como se diseñó |

O sea: **el `genre_ids` que sostiene todo el Home por categorías llega de verdad**, y las sinopsis vienen
en español porque se pide `es-MX`. Eso era exactamente lo que hasta hoy se daba por bueno «porque lo dice
la documentación».

**Y se quedó grabado.** `explore/grabar-tmdb.mjs` guarda tres respuestas **reales** de TMDB en
`test/tmdb-real.json` (la llave no está ahí: va en la URL, no en el cuerpo), y hay una prueba que mete esos
cuerpos por el camino normal del plugin. Es la prueba que **cazaría un cambio de TMDB**: un campo que se
llame distinto, o que deje de venir. Las demás pruebas siguen usando fixtures inventados —está bien, son
pruebas de lógica— pero ya no son las únicas.

**Dos cosas del kit que conviene saber** (y que no se pueden hacer, para no buscarlas en balde):

- `validate.mjs --run` **solo acepta funciones que estén en `capabilities`**. Para `settingsStatus`,
  `categories`, `theme` o `validateSettings` hay que usar `run.mjs` directamente.
- El kit **no ejecuta `meta`**: no está en su lista. La regla de los 6 segundos la cubre la prueba propia
  que comprueba que la sonda pide 2 s.

La llave de TMDB para estas pruebas vive en `kino/tmp/tmdb-key.txt`, **fuera de la carpeta que se publica**.
El plugin no la usa ni la necesita: en la app, TMDB va por la puerta de Kino.

### La clave deja de ser una "contraseña" (1.23.0)

El ajuste de la clave estaba declarado `password`, y eso hace que **la hoja de consentimiento diga "Este
plugin usa tu usuario y contraseña"**. Para el autor del plugin daba igual —ya lo había aceptado—, pero
desde que está en la tienda **es lo primero que lee un desconocido antes de instalar**, y para el 99 % de
los casos es falso: la clave que viene puesta es **pública y gratuita**, y además **viaja dentro de la
dirección de cada imagen**, así que la protección era cosmética.

Ahora es `text` y la hoja de consentimiento solo avisa de los dos servidores de imágenes.

El coste, que está escrito en el README para que nadie se lleve una sorpresa: **una clave personal se
guarda como un ajuste más, sin cifrar** (y los ajustes se sincronizan entre los aparatos de la cuenta). No
es un problema para la clave pública, y quien pague RatingPosterDB ya sabe que su clave es suya.

Detalle práctico del cambio: un `password` vive en el **Keystore** del aparato, así que al pasar a `text`
la clave guardada puede quedar huérfana. Da igual: el manifiesto trae `t0-free-rpdb` por defecto, y quien
tuviera una clave propia solo tiene que volver a escribirla una vez.

### Validar antes de guardar, y un README para quien lo instala (1.22.0)

**`validateSettings`.** Kino lo llama **antes** de guardar (20 s) y muestra cada mensaje bajo su campo;
devolver `null` acepta, y un rechazo **no guarda nada**, así que la persona conserva lo que escribió. Es
opcional: no hay campo en el manifiesto, basta el export.

Existe por un patrón que se repite: **un ajuste que se guarda y luego se ignora en silencio**. La persona
cree que funcionó y, más tarde, que el plugin está roto. Se cortan tres casos:

| Caso | Qué pasaba sin esto |
| --- | --- |
| Un tipo de póster con espacios o tildes | Se guardaba y el plugin caía a `poster-default` sin decir nada |
| La clave gratuita de OpenPosterDB **con RatingPosterDB** | El servidor la rechaza, la sonda lo nota, y **todas** las imágenes vuelven a TMDB: ni una nota, sin explicación |
| Una clave con espacios | El servidor la rechaza con un mensaje que no ayuda a nadie |

Detalles que costaron una vuelta: **una mayúscula no es un problema** (`Poster-Default` funciona, porque el
plugin normaliza a minúsculas) y **un valor vacío tampoco** (significa el de fábrica). Lo dijo la primera
versión del test, que esperaba rechazos donde no los hay: el test estaba mal, no el código.

**El README, para quien lo instala.** Había crecido hasta 21 KB y tenía cosas que **no le sirven a nadie
que lo instale**:

- **Dirigidas al autor**, no al lector: *«la serie que probaste»*, *«dime y te lo añado»*, *«es lo que
  pediste»*. En un README público eso sobra entero.
- **Datos ya falsos**: la lista de opciones de notas (faltaba una), «nueve sitios» para la posición (son
  ocho), y «nada de esto toca el celular» cuando el celular ya recibe el idioma, la posición y el
  interruptor del título.
- **Tablas de medición** (la de 1/2/3 notas y 3 tamaños, y la de por qué el tamaño se encoge): eso es para
  quien mantiene el plugin, y ya está aquí, en estas notas.
- **Decisiones internas** (que se probaron las tarjetas de apiVersion 9 y se descartaron).

Quedó en **9,8 KB**, ordenado por lo que alguien quiere saber en el orden en que lo quiere saber: qué es,
qué añade, cómo se instala, cómo se configura, qué servidor elegir, qué imágenes llevan nota, y qué hacer
si algo no va. Lo técnico se queda en este archivo, que no lee quien instala.

### La nota del fondo, centrada, y el plugin a la tienda (1.20.0)

**La posición del fondo.** Reportado con una foto del celular: en las tarjetas de fondo las notas caían en
la **esquina superior derecha**, pegadas al borde de la pantalla. La causa era doble:

- El valor por defecto era **`auto`**, que quiere decir «no mandes el parámetro» — y medido, **sin
  `position` el servidor pone `tr`**, la esquina superior derecha. O sea: el defecto era justo lo que se
  veía mal.
- Y la posición **solo se enviaba en la tele**, así que en el celular no había forma de cambiarla.

Arreglado con dos decisiones:

1. El defecto pasa a **`r`** (centrada a la derecha) y **`auto` desaparece de las opciones**: no tiene
   sentido ofrecer «como está» cuando «como está» es justo lo que se quiere evitar.
2. La posición pasa al grupo que va en **todos los aparatos**. El razonamiento: es una propiedad de la
   **imagen**, no de la pantalla — el fondo es la misma foto 16:9 en un celular y en un televisor, así que
   una esquina pegada al borde es fea en los dos. El **tamaño** de la nota sigue siendo de la tele, porque
   ese sí depende de lo pequeño que se dibuje la tarjeta (470 px en la tele).

En el póster nada cambia: va fijo abajo, centrado.

**A la tienda.** El requisito que bloqueaba era uno solo, y estaba en el manifiesto: `"discoverable": false`
hace que Kino imprima *«No aparecerá en la búsqueda de Kino»*. Quitado. Lo demás ya se cumplía o se ajustó:

| Requisito | Estado |
| --- | --- |
| Repositorio público y **no un fork** | ✓ |
| `kino-plugin.json` en la raíz, válido, y sin la línea de «No aparecerá…» | ✓ (y hay un test que lo vigila) |
| `id` propio, no el de la plantilla ni el de un plugin recomendado | ✓ `rpdb-catalog` |
| `apiVersion` lo más bajo posible, para llegar a Kinos viejos | ✓ 6 (Kino 0.9.50+) |
| Nombre y descripción en español, con qué hay y si pide algo | ✓ («no pide cuenta ni registro») |
| `icon` cuadrado de hasta 128 KB | ✓ 512×512, 20 KB |
| `categories` para el chip de la tienda | ✓ `["movies", "series"]` |
| **El topic `kino-plugin` en GitHub** | ✗ **pendiente**: es lo único que no puede hacer el plugin, y es la única forma en que Kino encuentra un repositorio |

### El mojibake real: mi comando de PowerShell (1.19.0)

La 1.18.0 se publicó con los escapes `\uXXXX` puestos… **escapando texto corrompido**. El manifiesto
publicado resolvía a `PÃ³ster`, `TamaÃ±o`, `AutomÃ¡tico`: exactamente el síntoma que se quería arreglar, y el
guardia de la 1.18.0 no lo cazó porque **un mojibake escapado sigue siendo ASCII puro**.

La cadena de causas, entera:

1. Para subir el número de versión usé, en PowerShell:
   `Get-Content -Raw` + `Set-Content -Encoding utf8`.
2. `Get-Content` **sin `-Encoding`** en Windows PowerShell 5.1 lee el archivo con la página de códigos del
   sistema (Windows-1252), así que "Póster" llegó a memoria como "PÃ³ster".
3. `Set-Content -Encoding utf8` lo escribió de vuelta: el archivo quedó con los caracteres del mojibake
   como texto legítimo, y con BOM de regalo.
4. `escape-unicode.mjs` hizo lo que dice: escapó «Ã³» a `\u00c3\u00b3`. Fiel, y equivocado: **un
   conversor automático no distingue un dato de un error**.
5. El test de la 1.18.0 solo preguntaba «¿hay caracteres no-ASCII?». La respuesta era no, y pasó.

Arreglado con `repair-mojibake.mjs`, que aplica la vuelta atrás (leer como Latin-1 y decodificar como
UTF-8) **solo a las cadenas que contienen «Ã» o «Â»**, y después se volvió a escapar. 18 cadenas
reparadas. `plugin.js` no estaba afectado (nunca pasó por `Set-Content`): sus escapes eran correctos.

**La regla, y esta vez con un test detrás**:

- **Nunca** editar `kino-plugin.json` ni `plugin.js` con `Get-Content`/`Set-Content` de PowerShell. Para
  eso están las herramientas de archivo, o `[System.IO.File]::ReadAllText` / `WriteAllText` con
  `UTF8Encoding($false)` si de verdad hace falta PowerShell.
- Y **dos guardias** en las pruebas, porque uno solo no bastaba: el de la 1.18.0 (nada de tildes literales)
  **y** uno nuevo sobre el **texto ya interpretado** (`JSON.stringify(manifest)` no puede contener «Ã» ni
  «Â»). El segundo es el que habría cazado esto.

### Las tildes en el celular: escapes `\uXXXX` (1.18.0)

Reportado desde el celular: *«las palabras con tilde y con la letra ñ no se ven bien»* — `TamaÃ±o`,
`imÃ¡genes`, `PÃ³ster`. Es el mojibake clásico de **UTF-8 leído como Latin-1**, y la investigación descartó
todo lo que se podía descartar:

| Comprobación | Resultado |
| --- | --- |
| Cabecera que manda GitHub | `text/plain; charset=utf-8` ✓ (también pidiendo `Accept: application/json`) |
| Archivo publicado vs. local | **byte a byte idénticos**; 24 secuencias UTF-8 correctas en el manifiesto |
| La tele | los mismos textos se ven **perfectos** |
| El celular | `imÃ¡genes` |

O sea: **los archivos están bien y el servidor declara la codificación**; es la app en Android la que la
ignora y decodifica como Latin-1. Eso no se puede arreglar desde un plugin, pero **sí se puede hacer que la
codificación deje de importar**: si el carácter va como `\u00f3` en lugar del byte literal, lo produce el
escape y no el archivo, así que da igual cómo se adivine la codificación. Un `\uXXXX` es JSON válido y
JavaScript válido.

- `explore/escape-unicode.mjs` lo hace por los dos archivos publicados. **En `plugin.js` escapa solo dentro
  de literales de cadena**, con una máquina de estados que respeta `//`, `/* */`, `'`, `"` y las secuencias
  ya escapadas: los comentarios se quedan legibles con sus tildes.
- El **README y este archivo conservan las tildes a propósito**: los lee GitHub en UTF-8 y nadie más. Lo que
  se escapa es lo que Kino descarga y muestra.
- Hay un **test** que lo vigila: el manifiesto tiene que ser ASCII puro, y en `plugin.js` no puede quedar
  ninguna tilde literal fuera de los comentarios.
- **Paso nuevo en la rutina**: después de tocar cualquier texto visible, `node explore/escape-unicode.mjs`
  y otra vez las pruebas. El guardia avisa si se olvida.

Y queda dicho para quien lo lea: **es un fallo de la app en Android**, no del plugin. Vale la pena
reportarlo, porque cualquier plugin en español lo sufre.

### MyAnimeList no puntúa todo (1.17.0)

Otra corrección que llegó de una foto de la tele. En la 1.13.0 escribí, y quedó en el README, que el orden
del servidor empieza por MyAnimeList y Letterboxd y que por eso «una película normal sale con IMDb,
Letterboxd y Rotten Tomatoes». **La segunda mitad era falsa**: MyAnimeList **solo puntúa anime**, así que en
una película no existe y el servidor pasa directo a IMDb. Lo que se ve en la tele es:

| | Lo que sale con «Automático» |
| --- | --- |
| Anime | `MAL 9.20` · `IMDb 8.9` · `3.5` |
| Película o serie | `IMDb 6.8` · `3.5` · `RT 86%` |

Lo de MyAnimeList primero **está bien y no hay que tocarlo**. Lo que sí es un problema, y se ve en las dos
filas, es el **`3.5`**: es Letterboxd, que puntúa **sobre 5** mientras las otras van sobre 10 o en
porcentaje — tres escalas en la misma fila.

De ahí la opción nueva `imdbRtMal` — **`IMDb y RT (+ MAL en anime)`**: orden `mal,imdb,rt,mc`, tope de tres,
y **Letterboxd, la audiencia de RT, TMDB, Trakt, MDBList y Roger Ebert excluidos**. En anime da
`MAL` + `IMDb` + `RT`; en una película, `IMDb` + `RT` + `Metacritic`.

Es la tercera vez en este proyecto que **mirar el resultado de verdad** corrige algo que la documentación
—o yo leyéndola— daba por bueno: pasó con la tabla de notas del póster, con las tarjetas de los ajustes y
ahora con MyAnimeList. El patrón es siempre el mismo: la documentación describe lo que el sistema **puede**
hacer; lo que **conviene** solo se ve mirándolo.

### Las tarjetas, probadas y descartadas (1.16.0)

En la 1.15.0 subí a apiVersion 9 para usar `settingsLayout`: cuatro **tarjetas** con su explicación dentro y
filas de dos ajustes en paralelo. La documentación las vende como *«la versión más rica»* del encabezado
`section`, y sobre el papel era mejor.

**En una tele de verdad, no.** Quien usa el plugin mandó una foto de su pantalla y el veredicto fue claro:
*«me parece muy cargado»*. Mirando la foto, tenía razón, y se ve por qué:

- Cada tarjeta suma **borde + título + una línea de explicación dentro + un separador**.
- Las **filas de dos columnas** estrechan los campos: una opción larga como «Muy grandes (imagen 4K, pesada)»
  se corta contra el borde de la tarjeta.
- Y encima estaba el problema de fondo: **pistas de ayuda bajo casi todos los campos** (9 de 11), cada una
  una línea de gris.

Se volvió a los cuatro encabezados `section` —sin borde, sin explicación dentro— y **se recortaron las
pistas a 5**, las que de verdad aportan: las que explican un comportamiento que no se deduce de la etiqueta
(que con tres notas el tamaño se encoge solo, el formato del tipo de póster, que las notas del fondo pueden
ser distintas, que la posición es solo del fondo, y que la clave ya viene puesta).

Tres cosas que quedan de esta vuelta atrás:

1. **`apiVersion` vuelve a 6.** Si no se usa la función que pide la 9, declararla solo sirve para rechazar
   Kinos más viejos. La guía lo dice: *«declara el número más bajo que tenga lo que usas»*.
2. **Hay un test que vigila el número de pistas** (`≤ 5`). La recarga visual se cuela poco a poco, una
   línea de ayuda a la vez, y un tope escrito en una prueba es lo único que la frena.
3. **La documentación describe capacidades, no lo que se ve bien en un salón.** Que algo exista y sea «la
   versión rica» no lo hace mejor para quien lo mira desde el sofá. Es la segunda vez en este proyecto que
   mirar el resultado de verdad cambia la decisión (la primera fue la tabla de notas del póster).

El `contract.json` de apiVersion 9 se queda: valida un superconjunto, así que sirve igual para un manifiesto
de apiVersion 6 y además entiende lo que vendrá.

### La documentación, espejada: `explore/docs.mjs` (1.15.0)

**Un error de método, no de código.** Durante varias versiones fui leyendo la página que necesitaba en
cada momento, y por eso se me pasó entera la de *Home por categorías* — quien usa el plugin tuvo que
señalármela. Se arregla con una herramienta:

```
node kino/explore/docs.mjs          # descarga los 38 apartados y dice qué cambió
node kino/explore/docs.mjs --full   # además imprime los títulos de sección de cada página
```

Guarda `kino/docs/<apartado>.txt` y `kino/docs/_indice.json` con el hash de cada página, así que en la
próxima actualización **el diff dice qué páginas cambiaron** en vez de confiar en la memoria. También hay
`node kino/explore/get-contract9.mjs`, que saca el `contract.json` **real** (apiVersion 9) de la página de
Referencia, y `find-contract.mjs`, que fue como descubrí que los repositorios publicados solo llegan a
apiVersion 8.

**El kit se actualiza cambiando el contrato.** El `sdk/` que trae el repositorio de plantilla lee
`contract.json` y valida desde ahí: bastó con sustituir ese archivo por el de apiVersion 9 para que
`validate.mjs` entendiera `settingsLayout`, `categories` y la apiVersion 9. El original quedó en
`contract-v6.json.bak`.

### Lo que dijo la auditoría (1.15.0)

Con las 38 páginas en local, tres auditorías en paralelo (manifiesto+contrato, límites+pruebas+publicación,
referencia+recetario+personalización) encontraron esto. Lo aplicado:

- **`settingsLayout` con tarjetas (apiVersion 9).** En la 1.13.0 dije que agrupar los ajustes «no se
  puede» y que los encabezados eran el techo. **Era falso**: desde apiVersion 9 el manifiesto admite un
  diseño de **filas, columnas y tarjetas**, y una `card` con `title` es la versión rica del `section`. Las
  cuatro cabeceras se sustituyeron por cuatro tarjetas con su explicación dentro (`text`) y filas de dos
  ajustes, que en pantalla ancha van en paralelo y en angosta se apilan.
- **`meta()` podía no responder nunca.** Kino da **6 s** a `meta()`, y la sonda usaba el tiempo por
  defecto de `kino.fetch`: **10 s**. En un sandbox frío la sonda se comía la llamada entera y el póster no
  salía; y *«tres tiempos agotados seguidos desactivan el plugin»*. Ahora `meta()` la llama con 2 s, y hay
  un test que vigila ese número.
- **`ref` hasta 4096, no 2048.** Se rechazaba cualquier `ref` de más de 2048 caracteres, pero 2048 es el
  límite del **cursor**; el `ref` admite 4096. Un `ref` guardado en la biblioteca se perdía por confundir
  los dos números.
- **Temporadas: 10 → 50.** El `slice(0, 10)` escondía de la temporada 11 en adelante, y Kino admite 50.
- **`description` de 326 caracteres.** Se corta a 300, así que la frase quedaba a medias en la hoja de
  instalación. El propio `validate.mjs` no lo revisaba.
- **`categories: ["movies", "series"]`.** Sin ese campo Kino archiva el plugin en «Utilidades».

Pendiente, con su valor, para decidir:

| Idea | Qué daría |
| --- | --- |
| `scopedSearch` + `query.within` (apiVersion 6) | Que «Buscar en esta categoría» pregunte a TMDB en vez de filtrar solo lo ya cargado. Ojo: TMDB no tiene «buscar dentro de un género», así que sería buscar y **filtrar** por el género del `ref`. |
| `validateSettings` (apiVersion 6) | Rechazar un `posterType` mal escrito **antes** de guardar, en vez de caer al valor de fábrica en silencio. |
| `kino.storage` | Recordar entre sesiones qué sirve el servidor (clave, fondos, fotogramas) y no repetir las sondas. Las claves de `storage` sobreviven a un cambio de ajustes, así que hay que separarlas por servidor. |
| Kit: `--run`, `--record/--replay`, `KINO_TMDB_FIXTURE`, `--device tv` | Probar `section` y `categories` con el propio kit, y poder grabar respuestas reales de TMDB en vez de escribirlas a mano. |
| `key` como `text` en vez de `password` | Quitaría el aviso «Este plugin usa tu usuario y contraseña» (que exagera para una clave pública), pero dejaría de guardarse cifrada. Se queda en `password`. |
| Limpiar `explore/published/` | Tiene un manifiesto viejo (1.0.4) con `api.themoviedb.org` en `hosts`; confunde al leer el proyecto. |

### El Home por categorías: `genres` en cada ítem (1.14.0)

**Esta sección corrige un error mío.** En la 1.13.0 afirmé, y quedó escrito en el README, que las
categorías eran una lista cerrada de diez y que por eso «Populares» o «Mejor valoradas» no podían ser un
chip. Era cierto **a medias**: leí la guía del repositorio de plugins y la página de la API, pero **no** la
página [Home por categorías](https://kinotvapp.github.io/kino-plugins/categories/), que es donde está todo
esto. Quien usa el plugin la señaló, y tenía razón. Lo que dice:

- Kino tiene un **Home por categorías** (un experimento, apagado por defecto): una sola lista con **una
  fila por categoría** y una tarjeta por título. Se arma **solo con lo que `home()` dejó guardado**.
- **Las filas de género se llenan con los `genres` de cada ÍTEM** (`["accion", "drama"]`), no con el
  `genre` de la fila. Un título con géneros **no** aparece en la fila genérica «Películas»; aparece en las
  de género.
- El vocabulario es **mucho más amplio** que los diez ids: hay géneros de vídeo (20), géneros de anime
  (`shonen`, `isekai`, `mecha`, `escolar`, `slice-of-life`), tipos temáticos (`anime`, `doramas`,
  `infantil`, `documentales`, `clasicos`, `deportes`, `noticias`), tipos de audio y géneros de audio.
- **Desde la próxima versión** el `genre` de una fila acepta **cualquier** categoría (se canoniza a un
  slug); un Kino anterior ignora lo que no estuviera en los diez.
- El **tipo** de un título lo decide **la primera fila en que aparece**.

Lo que se hizo con eso:

- **`KINO_GENRE_BY_TMDB` + `genresOf()`**: los `genre_ids` de TMDB (que vienen en todas las listas) se
  traducen a los ids de Kino y se ponen en `genres` de cada ítem. Varios ids de TMDB apuntan al mismo de
  Kino (`10759` Action & Adventure → `accion`, `10766` Soap → `drama`), así que se deduplica, y Kino admite
  cinco como mucho. Los ids de **tipo** no están en el mapa a propósito: Kino ignora un tipo dentro de
  `genres`.
- **Dos filas nuevas**: **Infantil** (`with_genres=16,10751`, animación Y familia) y **Doramas**
  (`with_original_language=ko` + drama). Cada una con su `genre` de tipo, así que sus títulos aparecen en
  esas filas completas.
- **Las filas temáticas van PRIMERO en `home()`** (Anime, Documentales, Infantil, Doramas y después el
  resto). Es lo que hace que un anime que también es tendencia se marque como anime y llegue a su fila.
  En el Home por categorías el orden de las filas lo pone Kino, así que ahí no se pierde nada; en el Home
  clásico solo cambia el orden.
- **En la sección NO se reordenó.** La sección no alimenta el Home por categorías, y poner las temáticas
  primero cambiaría el **destacado** (saldría un documental en vez de la película en tendencia). Cada cosa
  en su sitio.

De paso, los tests dejaron de depender del **índice** de la fila: buscaban `rows[0]`, y al reordenar se
rompieron diez de golpe. Ahora hay `filmsRow(rows)` / `showsRow(rows)` / `film0(rows)` / `show0(rows)`, que
buscan por id. Un índice es una posición; un id es un hecho.

### Pestañas, notas del fondo y póster sin texto (1.13.0)

Tres peticiones, y una de ellas se contestó con un "no" documentado.

**Pestañas en el formulario: no existen.** La documentación actual de la API lista los tipos de ajuste
—`text`, `url`, `password`, `select`, `toggle`, `list`, `section`, `status`, `action`— y no hay ninguno de
pestañas: dentro del formulario, `section` (un encabezado con su explicación) es lo único que agrupa. Un
plugin recibe **su propia pestaña en Ajustes** para todo el formulario, pero no puede partirla. Así que la
respuesta es no, y los cuatro `section` son el límite de lo que se puede hacer. Dato útil que salió en la
misma lectura: un `select` **sin** `default` vale su primera opción (nunca queda vacío), así que poner
`default` explícito siempre es lo correcto.

**Chips del Inicio: son diez y no se inventan.** `genre` es una lista cerrada (`peliculas`, `series`,
`anime`, `infantil`, `documentales`, `deportes`, `noticias`, `musica`, `entretenimiento`, `otros`), así que
"Tendencias de hoy", "Populares" o "Mejor valoradas" **no pueden ser un chip**. Donde sí caben es en las
**pestañas de la sección** (Kino admite hasta 8) y en los **mosaicos de `categories()`** (hasta 24). De ahí
la 1.13.0: la sección pasa a seis pestañas —dos por lo que el título ES y cuatro por lo que la lista ES— y
`categories()` gana cinco mosaicos de lista delante de los doce de género.

**"Todas las notas" y el póster sin texto**, los dos medidos antes de ofrecerlos:

- Los fondos aceptan mucho más de tres: con `ratings_limit=8` el servidor devuelve ocho notas **en una
  sola fila** y sin solaparse (más allá de ocho no da más: `ratings_limit=10` devuelve el mismo archivo
  que 8). Por eso `RATINGS.all` (ocho, sin exclusiones) se ofrece **solo en el grupo del fondo**: en un
  póster ocho notas se envuelven sobre el título.
- `textless=true` sí cambia la imagen (comprobado en dos títulos, con archivos de bytes distintos) y es un
  booleano documentado que el servidor acepta, así que **no necesita sonda**: cuando no hay versión sin
  texto sirve la normal. Va como `toggle` apagado por defecto y **solo en el póster**, que es donde la
  fila de notas choca con el título impreso.

**Un detalle de `kino.tmdb` que conviene tener anotado**: máximo **40 llamadas cada 10 s** por plugin, en
un balde de fichas, y **sin límite de llamadas simultáneas** (el de 6 en vuelo es de `kino.fetch`, no de
`kino.tmdb`). Además cachea 10 minutos en memoria por ruta y parámetros. Por eso las 17 llamadas de
`categories()` o las 9 del Inicio en paralelo están bien; aun así, iremos con cuidado si algún día se
suman muchas más.

### El nombre, el `genre` y los ajustes por imagen (1.12.0)

**El nombre.** Ha llevado tres, y cada cambio tuvo su motivo: «Catálogo con notas» era largo y feo, se
acortó a **OpenPoster** — que resultó ser el nombre del **servicio** de imágenes, y con el plugin ya en la
tienda eso invita a pensar que es su plugin oficial, que no lo es — y quedó en **PosterX**, que dice lo que
hace sin pisar el nombre de nadie. El **`id` nunca se ha tocado** (`rpdb-catalog`): cambiarlo haría que Kino
lo viera como otro plugin y se perderían los ajustes guardados y el consentimiento. El `name` es libre, el
`id` no.

**El `genre` de las filas.** La guía lo dice en una línea que es fácil pasar por alto: `genre` no es
`peliculas`/`series`, es una **lista cerrada de diez** (`peliculas`, `series`, `anime`, `infantil`,
`documentales`, `deportes`, `noticias`, `musica`, `entretenimiento`, `otros`) y **es lo que usa Kino para
agrupar las filas de todas las fuentes**: la pestaña Categorías las junta por ahí, y el Inicio muestra esas
categorías como chips. La fila de Anime iba marcada como `series` y la de Documentales como `peliculas`,
así que existían pero **dentro de otra categoría**: de ahí que el Inicio solo enseñara Películas y Series.
Corregido a `anime` y `documentales`. Sin `genre`, Kino lo adivina por el título de la fila.

**Los ajustes, por tipo de imagen.** La 1.10.0 dejó una sola pareja de ajustes de notas y tamaño para las
tres imágenes. Es el mismo error que ya se había corregido con la posición, y se corrige igual: `groupOf()`
reparte los ajustes en dos grupos, `poster*` y `backdrop*`, y `groupSetting(kind, "Ratings", …)` lee el que
toca. Los **capítulos van con el fondo** (los dos son 16:9), salvo su posición, que sigue fija.

- `imageSize` solo se manda cuando la imagen no es un póster: en un póster no escala nada.
- El valor por defecto pasa a ser **tres notas** (`imdbRtMc`) en los dos grupos, que es lo que se pedía y
  lo que el tope de tamaño hace que quepa.
- **Los ajustes viejos (`tvRatings`, `tvBadgeSize`, `tvBadgePosition`) quedan huérfanos**: Kino no borra lo
  guardado, pero el plugin ya no los lee, así que vuelven a su valor de fábrica. Hay que volver a elegirlos
  una vez.

Y un fallo que cazó una prueba y que merece la pena recordar: el valor de reserva de `ratingsMode()` estaba
escrito `"imdbRtMc"` (camelCase) mientras las claves de `RATINGS` son minúsculas (`imdbrtmc`), así que
`RATINGS[valor]` era `undefined` y reventaba al leer `.count`. Las claves se normalizan con
`toLowerCase()`, pero **las constantes escritas a mano no se normalizan solas**.

### Anime, Documentales y Próximamente (1.11.0)

Tres filas más, en Inicio y una en cada pestaña de la sección. No son listas de TMDB: son `/discover`, así
que van con parámetros y el `ref` de la fila tiene que llevarlos para que su "Ver más" pida lo mismo.

- **Anime** = `with_genres=16&with_original_language=ja`. El filtro de idioma **no es opcional**: sin él,
  "Animation" trae también todos los dibujos occidentales, que no es lo que nadie espera de una fila
  llamada Anime.
- **Documentales** = `with_genres=99`, que sirve igual para películas y para series.
- **Próximamente** = `/movie/upcoming`, que la sección ya usaba.

`ANIME_PARAMS` y `DOCS_PARAMS` están declarados **antes** de `ROWS` a propósito: los `const` se evalúan en
orden y usarlos desde `ROWS` antes de declararlos sería un error de zona muerta temporal, no un aviso.

El fixture de las pruebas tuvo que **aprender a responder según los parámetros**: `/discover/movie` tiene
que devolver documentales cuando se pide el género 99, y otra cosa cuando lo pide un mosaico de categoría.
El doble de `kino.tmdb` acepta ahora una función por ruta, y sin eso las dos filas no se podrían comprobar
por separado (ambas caerían en el mismo resultado y la deduplicación se llevaría una).

### Que las notas quepan en una fila (1.10.0)

Reportado con una foto de la tele: en los pósters las notas aparecían **una encima de otra**. Medido contra
el servicio real, la causa no era el apilado sino el **ancho**:

| | 1 nota | 2 notas | 3 notas |
| --- | --- | --- | --- |
| `badge_size=xl` | una fila | una fila | **2 + 1** |
| `badge_size=l` | una fila | una fila | **2 + 1** |
| `badge_size=m` | una fila | una fila | **una fila** |

Con tres notas a `l` o `xl` el servidor las envuelve: dos en una línea y la tercera debajo, justo **encima
del título del póster**. A `m` caben las tres en una sola línea. De ahí `badgeSize(kind, chosen)`: mantiene
el tamaño elegido y solo lo baja a `m` cuando son tres notas **y** la imagen es un póster. En el fondo, que
es ancho, las tres caben a `l` sin tocar nada.

Dos cosas más que se midieron y evitaron una solución equivocada:

- **`badge_direction` no era el problema.** `d` y `h` devuelven el **mismo archivo** (la disposición por
  defecto ya es horizontal); solo `v` cambia. Si se hubiera dado por hecho que "se apilan en columna", se
  habría añadido un parámetro que no arregla nada.
- **`split=true` no sirve aquí.** Con 3 notas reparte una arriba y dos abajo (queda bien), pero **con 2 las
  separa**: una arriba y otra abajo. Descartado.

Y de paso se rehizo la lista de notas. El orden propio del servidor empieza por **MyAnimeList y
Letterboxd**, así que en "automático" una película corriente salía con IMDb, Letterboxd (sobre 5) y RT:
mezcla rara. `RATINGS` declara ahora, por opción, el orden, las claves que se conservan y cuántas son; el
`ratings_exclude` se **calcula** como el resto de `RATING_KEYS`, en vez de estar escrito a mano, y solo se
manda si queda algo (una lista vacía podría ser un 400 y tumbar la imagen entera).

### La posición es por imagen, y no se repiten títulos (1.9.0)

Dos correcciones que salieron de usar el plugin de verdad:

**La posición, por tipo de imagen.** La 1.8.0 tenía una sola `tvBadgePosition` que se aplicaba a las tres
imágenes. Quien lo usa lo dijo claro: *"en los pósters siempre tiene que estar abajo centrado, en los
episodes tiene que estar arriba a la derecha y solo en los backdrops que me dé la libertad"*. Así que
`tuningQuery(mode, kind)` recibe ahora el tipo, y `positionFor(kind)` decide:

| kind | posición | Por qué |
| --- | --- | --- |
| `poster` | `bc` fija | Es vertical y su nota siempre ha ido abajo, centrada. |
| `still` | `tr` fija | La tarjeta de capítulo es 16:9 y la nota va arriba a la derecha. |
| `backdrop` | la que elija la persona | Es el único que Kino recorta a lo ancho en una tele. |

`artUrl()` y `imageUrl()` llevan el `kind` por parámetro, y las sondas también (la de la clave y la del
ajuste usan `poster`, la de fondos `backdrop` y la de fotogramas `still`). **Ojo con un detalle que casi se
cuela**: al añadir el parámetro quedaron *dos definiciones de `artUrl`* en el archivo, y en JavaScript la
última gana — habría ignorado el `kind` en silencio, sin fallar ninguna prueba. Se detectó con un `grep`
buscando funciones repetidas, y merece la pena repetir esa comprobación antes de dar por bueno un cambio.

**No repetir títulos entre filas.** Las listas de TMDB se solapan por naturaleza, y **Kino solo comprueba
repeticiones dentro de una fila**: la misma película salía en Tendencias, Mejor valoradas y En cines del
mismo Inicio. `buildRows()` lleva ahora un registro de ids ya usados y un título solo aparece en la
primera fila que lo trae. Es una regla por llamada, así que la sección y el Inicio no se estorban.

El fixture de las pruebas tuvo que rehacerse a raíz de esto: reutilizaba los mismos dos títulos en todas
las listas, así que al cruzar filas se quedaban vacías. Ahora cada lista trae títulos distintos **y uno
compartido a propósito** (el id `mv-607`), que es lo que comprueba el test nuevo.

### Dónde va la nota (1.8.0)

El servidor acepta ocho anclas en `position`: `bc`, `tc`, `l`, `r`, `tl`, `tr`, `bl`, `br`. Medido contra
el servicio real: **las ocho devuelven una imagen distinta** (póster y fondo), así que el parámetro se
respeta de verdad.

Y un detalle que no era obvio y que fija el valor por defecto: **sin `position`, el fondo sale con la nota
en `tr`** (esquina superior derecha) — la firma de bytes de una petición sin el parámetro es idéntica a la
de `position=tr`. Por eso `tvBadgePosition` trae `auto`, que significa "no mandes el parámetro": cambiar el
aspecto de quien no ha pedido nada es justo lo que se ha criticado en este plugin.

Con las ocho posiciones se descargó el fondo, se redujo a **ancho de tarjeta de tele (470 px)** y se miró
antes de ofrecerlas. Conclusión anotada también en el README: las esquinas quedan muy al borde (pueden
rozar el redondeo de la tarjeta o el cartel de "Ver más"); las centradas son las más limpias.

Un valor que no sea una de las ocho no inventa nada: `badgePosition()` devuelve cadena vacía y la
dirección sale igual que con `auto`.

### El diagnóstico en el formulario (1.7.0)

Esta es la función que habría ahorrado los tres primeros ida y vuelta de este plugin. El síntoma era
"algunas imágenes no salen" y no había forma de saber si era la clave, el plan, un parámetro o el host:
había que activar el modo debug, leer el Registro y mandarlo. Kino tiene desde apiVersion 6 dos cosas
hechas para esto, y ahora las usa:

- **`settingsStatus()`** — Kino lo llama al abrir el formulario (10 s de límite) y muestra el texto que
  devuelva bajo el ajuste `status`. Devuelve una línea como
  `clave ✓ · fondos con nota ✓ · fotogramas ✓ · ajuste de notas ✓` (máximo 200 caracteres).
- **`action("testServer")`** — el botón "Probar el servidor" (30 s). Llama a `resetProbes()` y vuelve a
  comprobar **de cero**, para que sirva justo después de cambiar la clave. Devuelve un `message` (máximo
  300 caracteres). Kino vuelve a pedir el estado después de cada acción, así que la línea se actualiza.

Los dos comparten `probeEverything()`, que son **las mismas sondas que deciden las imágenes**: lo que dice
el formulario es lo que va a pasar de verdad, no una comprobación aparte que podría mentir.

Detalle que importa: al formulario Kino le da 10 s, así que `settingsStatus()` llama a las sondas con
**2,5 s de paciencia** en vez de 10, y las tres de capacidad (fondos, fotogramas y ajuste) van **en
paralelo** (`Promise.all`, y Kino permite 6 a la vez). Peor caso: ~5 s. El botón usa 8 s, que con el
límite de 30 va sobrado.

### La sección propia y los mosaicos (1.6.0)

`section()` y `categories()` son las dos formas que da Kino a un plugin de tener su propio sitio. Ninguna
necesita capacidad nueva: la sección solo necesita el export y `"section"` en el manifiesto (Kino rechaza
la instalación si declara uno y no lo exporta), y `categories()` se descubre por el export, con `browse`
ya declarada.

- **`home()` y `section()` comparten `buildRows()`**, para que las dos no se separen nunca: mismas
  comprobaciones previas (clave, ajuste, fondos), mismas filas, mismo `ref` con "Ver más".
- El **destacado** de la sección sale del primer título de la primera fila, que ya se pidió: no cuesta
  ninguna petición.
- Una pestaña desconocida (o `null`) cae a la primera; nunca es un error.
- Los **mosaicos de género** son listas `/discover`, así que su `ref` tiene que llevar parámetros. Eso
  obligó a extender `listRef()`: un ref puede traer un objeto `params`, y `cleanParams()` deja pasar solo
  nombres (`^[a-z][a-z0-9._]{0,40}$`) y valores simples (texto, número o booleano, hasta 500 caracteres;
  como mucho 20). En `browse()`, `page` siempre gana sobre lo que venga en el ref.
- El arte de cada mosaico es el póster del título más popular de esa lista, pasado por `art()`, así que
  **el mosaico también lleva nota**.
- `"theme": { "highlight": "#F5C518" }` tiñe solo el título del grupo en Categorías. Es el único color
  que se declara: los demás tocarían el fondo y las tarjetas de la persona, y Kino tiene reglas de
  contraste que harían caer alguno en silencio.

## La pantalla de ajustes: de ocho a tres

La primera versión llegó a tener **ocho ajustes**: servidor, clave, fuente del póster, tipo, respaldo,
tipo de medio, fondos y llave de TMDB. Quien lo usa dijo, con razón, que parecía complicado. Hoy son
**cinco**, y dos de ellos solo actúan en la tele:

| Ajuste | Estado |
| --- | --- |
| `service` | **Elegido de una lista** desde 1.5.0 (antes había que escribir la dirección). Ver abajo. |
| `key` | Se queda, y desde 1.5.0 trae `default: "t0-free-rpdb"`. |
| `posterType` | Se queda. |
| `tvRatings`, `tvBadgeSize` | Se quedan, y solo se aplican con `kino.device === "tv"`. |
| `posterSource` | **Quitado.** Redundante: si la clave falla, el plugin ya cae solo a las imágenes de TMDB. |
| `fallback` | **Quitado.** Siempre `?fallback=true`, que es lo que se quiere el 99 % de las veces. |
| `idMode` | **Quitado.** El prefijo `movie-`/`series-` es la forma correcta y está probada en la app. Si hubiera que volver atrás, es una línea en `tmdbIdValue()`. |
| `withBackdrop` | **Quitado**, y sustituido por la sonda de fondos. Era **la causa** de que la tele se quedara en blanco: un interruptor que la persona no podía saber si su plan soportaba. Ahora el plugin lo comprueba él. |
| `tmdbKey` + `hosts: api.themoviedb.org` | **Quitados.** Solo servían para Kino 0.9.52 y anteriores, que no tienen `kino.tmdb`. Sin esa puerta, `home()` no aporta filas y `search()` falla con `unavailable`. |

La lección de fondo: un ajuste que la persona **no puede evaluar** ("¿mi plan incluye fondos?") es un
ajuste mal puesto. Es mejor que el plugin lo compruebe y que el ajuste desaparezca.

### Escribir la dirección del servidor, fuera

La 1.2.0 pedía la dirección en un ajuste `url`, pensando en admitir un OpenPosterDB casero. Quien lo usa
propuso algo mejor: **una lista con los servidores ya puestos, para elegir en vez de escribir**. Y tiene
una ventaja de fondo: una dirección escrita a mano solo servía para que Kino convirtiera ese host en
alcanzable, y eso se consigue igual declarándolo.

Desde 1.5.0:

- `service` es un `select` (`rpdb`, `openposterdb`) y **los dos van declarados en `hosts`**, así que Kino
  los lista en la hoja de consentimiento y `kino.fetch` llega a ambos sin ningún ajuste `url`. De paso,
  `usesRpdb()` decide con eso si el ajuste de la tele aplica.
- La clave trae `default: "t0-free-rpdb"`, así que **una instalación nueva funciona sin tocar nada**.
- El "servidor propio en casa" queda fuera a propósito (necesita el ajuste `url`). Volver a admitirlo es:
  reponer el ajuste `url`, leerlo en `posterServer()` cuando `service === "own"`, y dejar de declarar
  hosts fijos. Anotado por si se pide.
- Efecto secundario: la hoja de consentimiento pasa de tres entradas (una de ellas fantasma) a dos
  exactas.

### El `id` no se toca, aunque el nombre sí

El plugin se llamaba "Catálogo con pósters RPDB" y se renombró a **"Catálogo con notas"** en 1.3.1, porque
en 1.2.0 pasó a poder usar cualquier servidor del mismo tipo (OpenPosterDB incluido) y el nombre ya
prometía una fuente concreta que no era la única.

El campo **`id` sigue siendo `rpdb-catalog`** y no se cambia: la guía de Kino es explícita en que el `id`
es la identidad del plugin y no debe cambiarse cuando ya hay gente que lo instaló. Cambiarlo haría que
Kino lo tratara como un plugin distinto y dejaría dos instalaciones. Lo mismo vale para el nombre del
repositorio: renombrarlo rompería la dirección con la que está instalado.

### Los hosts aprobados se acumulan en Kino

Vale la pena saberlo al leer la hoja del plugin: **Kino no olvida un host que la persona ya aprobó**,
aunque una versión posterior del manifiesto deje de declararlo. La 1.0.x declaraba `api.themoviedb.org`
para el respaldo de TMDB de los Kinos anteriores a la 0.9.53; desde la 1.1.0 no se declara, pero sigue
apareciendo en "Se conectará a" de una instalación que viene de antes. No se puede limpiar desde el
manifiesto: hay que **desinstalar y volver a instalar** para que Kino pida el consentimiento de cero.

## Lo que no está verificado

Conviene tenerlo presente antes de tocar nada:

1. **Nunca se probó con una clave real de RPDB** (quien escribió esto no tiene suscripción; el autor del
   plugin sí la usa a diario). Lo verificado contra la API real es la sonda (`HEAD` → `403` sin cuerpo;
   ninguna redirección, por eso basta declarar un host) y que la dirección que arma el plugin es la que
   RPDB entiende. El camino con clave válida lo estrenó el autor y funciona: pósters con nota en móvil.
2. **El prefijo `movie-`/`series-` y la forma del fotograma están confirmados.** El prefijo salió de la
   documentación de `openposterdb`, el reemplazo *drop-in* de RPDB, y su **especificación OpenAPI**
   (`openposterdb.com/api/openapi.json`) lo dice con estas palabras: *"For TMDB prefix with `movie-`,
   `series-`, or `episode-` (e.g. `movie-550`, `series-1399`, `episode-1396-S1E1`)"*. Además está
   **probado en vivo**: con esa forma, la clave pública gratuita devuelve JPEG reales de póster
   (580×870), fondo (1920×1081) y fotograma (780×439). Y en la app, con RPDB, arregló las series que
   salían mal o vacías.
3. **La sonda de imágenes funciona en los dos servicios.** Comprobado en vivo contra OpenPosterDB: `HEAD`
   responde `302` con una clave válida y `401` con una inválida, y **la redirección se queda en el mismo
   host** (`openposterdb.com/... → openposterdb.com/c/{hash}/...`), así que la regla de hosts de
   `kino.fetch` no la bloquea. RPDB contesta `403` sin cuerpo. Por eso una sola forma de sonda sirve para
   ambos.
4. `episodes()` pide las temporadas en paralelo (11 llamadas para una serie de 10 temporadas). El límite
   es de 40 llamadas cada 10 s por plugin, así que va sobrado, pero si se añaden más temporadas habrá
   que mirarlo.

## Lo que descubrió la especificación de OpenPosterDB

Su OpenAPI (`openposterdb.com/api/openapi.json`, 23 KB) documenta más de lo que el plugin usa, y conviene
tenerlo a mano si algún día se quiere afinar la imagen sin tocar el código de Kino:

- **Una clave pública gratuita**: `t0-free-rpdb`, y un endpoint `GET /{api_key}/isValid` que responde
  `{"valid":true}`. Con ella no hace falta registrarse para nada.
- **`fallback` no hace nada ahí**: *"Accepted for RPDB compatibility but has no effect. OpenPosterDB uses
  TMDB as a fallback source instead of returning a 1x1 pixel placeholder"*. Ojo al detalle: significa que
  **RPDB sí devuelve un píxel de 1×1** cuando no puede construir la imagen. Eso explica alguno de los
  recuadros vacíos que se vieron, y es un buen motivo para no fiarse solo de un `200`.
- Parámetros de acabado: `ratings_limit`, `ratings_order`, `ratings_exclude`, `badge_style`, `badge_size`
  (`xs`, `s`, `m`, `l`, `xl`), `badge_shape`, `badge_background`, `position`, `label_style`, `imageSize`
  (`small` solo en fondos), `textless`, `fit`, `split`, y `blur` para no destripar un capítulo.

### Lo que se midió, no se supuso

Los ajustes de acabado salieron de medir contra el servicio real, no de leer el spec y confiar:

| Medición | Resultado |
| --- | --- |
| ¿Se respetan los parámetros? | Sí: `badge_size`, `imageSize`, `ratings_order` y `ratings_limit` dan bytes distintos cada uno. |
| Tamaños del fondo | `small` 1280×720 (129 KB) · por defecto **1920×1081 (172-222 KB)** · `large` 3840×2160 (1,25-1,34 MB). |
| Notas por defecto | La clave gratuita trae `ratings_limit: 5` en fondos, así que salían cinco o seis apiladas. |
| Tamaño real de las notas | Se descargó el mismo fondo con `badge_size` `xs`/`s`/`m`/`l`/`xl`, se redujo cada uno a **ancho de tarjeta de tele (470 px)** y se miró: con el `m` por defecto es una tira ilegible; con `l` y una sola nota se lee sin esfuerzo. |

### `ratings_order` NO restringe: hay que excluir

Este fue un error de apreciación que costó un ida y vuelta, y conviene no repetirlo. `ratings_order`
**solo ordena**: cuando la primera fuente no tiene dato, **cae a otra**. Pedir
`ratings_order=imdb&ratings_limit=1` no da "solo IMDb", da "IMDb si lo hay, y si no lo que sea".

Se comprobó con la serie del usuario, *Lanterns* (**TMDB 95350**, IMDb `tt26545992`), comparando tres
direcciones por capítulo: sin notas (`ratings_limit=0`), solo por orden, y con exclusión. Resultado:

| Capítulo | por orden | con exclusión | De dónde venía |
| --- | --- | --- | --- |
| S1E1 | nota | nota | **IMDb** |
| S1E2…S1E6 | nota | **sin nota** | otra fuente |

O sea: en esa serie **IMDb solo tiene nota para el capítulo 1**, y con exclusión estricta los otros cinco
se quedan sin ninguna. Eso no es un fallo: es lo que significa "solo IMDb", y por eso la interfaz ofrece
también `IMDb y TMDB si no hay` y `Automático`.

La exclusión se hace listando **todas** las claves del servidor menos `imdb`
(`mal,lb,rt,mc,rta,tmdb,trakt,mdblist,ebert`, tomadas de su propio `/api/free-key/settings`).

⚠️ **Y aquí está la trampa**: una clave que el servidor **no** conozca en `ratings_exclude` hace que
responda **`400`** y la imagen se pierde entera (comprobado: `?ratings_exclude=no-existe,imdb` → 400).
Como esa lista es del servidor y podría cambiar, el ajuste se prueba antes con una sonda propia
(`ensureTuningProbe`) y **si falla se suelta el ajuste, no las imágenes**: la dirección vuelve a la del
servidor con sus notas por defecto. Las tres sondas van separadas a propósito: la de la clave y las de
capacidad usan `mode: "none"` (sin ajuste), para que un parámetro rechazado nunca se confunda con "este
servidor no sirve fondos" ni con "la clave es mala".

### El ajuste es de la tele, y por qué

Los ajustes de un plugin **viajan con la cuenta**, así que un ajuste pensado para la tele cambiaba
también el celular — que es exactamente lo que pasó y de lo que se quejó el usuario. La solución es
`kino.device`, que es para esto: `isTv()` es `kino.device === "tv"` y **todo lo demás se trata como
celular** (es `undefined` antes de Kino 0.9.55). En el celular no se manda ningún ajuste, así que ve los
valores por defecto del servidor, que es la vista que ya le gustaba.

`test/plugin.test.mjs` fija las dos cosas: que con servidor propio y `device: "tv"` la dirección lleva el
ajuste, y que sin `device` (celular) **no** lo lleva.

**`imageSize=large` no compensa por defecto**: son 1,3 MB por imagen contra 222 KB, para una tele que casi
siempre es 1080p. Va detrás de la opción "Muy grandes", que lo dice en la etiqueta.

## Publicar y actualizar

- El repositorio tiene que ser **público** y **no un fork**: Kino deja los forks fuera de "De la
  comunidad".
- El topic **`kino-plugin`** en el repositorio es lo que hace que aparezca en la tienda de Kino. Sin él,
  el plugin funciona pero solo se instala escribiendo su dirección.
- **Sube `"version"` en cada cambio**: Kino solo instala una actualización si el número es mayor. Las
  pruebas no comprueban la versión, así que es fácil olvidarlo.
- Todo lo que Kino llama tiene que seguir exportado: `home`, `browse`, `search`, `episodes`, `meta` y
  `resolve`. Quitar uno rompe la instalación con "El plugin no carga: le falta …".
- `sdk/validate.mjs` reproduce los mensajes de la app. Si una regla del manifiesto se rompe, lo dice con
  el mismo texto que vería la persona.
