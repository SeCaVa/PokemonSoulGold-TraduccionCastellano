# Pokémon SoulGold — Castellano

Traducción no oficial al **castellano de España** de *Pokémon SoulGold*, el hack de GBA que rehace Johto y Kanto
al estilo de Oro HeartGold y Plata SoulSilver sobre Pokémon Esmeralda.

> Este repositorio **no contiene ninguna ROM**. El parche BPS está en la página de la versión: necesitas tu propia
> copia de Pokémon Esmeralda (USA). No hace falta el parche original de SoulGold.

## Estado

Versión de prueba (**v0.999**), en desarrollo, sobre la versión **1.2.1** del hack. Revisado en emulador: pantalla de inicio, intro, elección de
personaje, teclado de nombres, menú, Mochila, Opciones, Ficha de Entrenador, datos del Pokémon, equipo,
Guía, guardar y textos de combate.

Puede haber frases que no encajen bien con su contexto, textos cortados o algún resto en inglés. Si encuentras
alguno, [avísame con el formulario de fallos](../../issues/new?template=fallo.yml) y una captura.

## Qué está traducido

- Diálogos, menús, combate, objetos, movimientos, habilidades y Pokédex.
- Nombres oficiales en castellano: Pokémon, lugares de Johto y Kanto (los de Oro HeartGold y Plata SoulSilver),
  objetos, MT/MO, megapiedras y movimientos Gigamax.
- Frases según el sexo del protagonista («Estás cansado/cansada»).
- «El Pidgey salvaje», «el Pidgey rival», «tu equipo» / «el equipo rival» en combate.
- Teclado de nombres con **ñ** y vocales acentuadas, y rótulos del teclado en castellano.
- Unidades métricas en la Pokédex («1,2 m», «34,5 kg»).
- Pantalla de opciones del hack, Mochila y menú de pausa.

Lo inventado por el hack (megapiedras de tipo, hierbas, etc.) tiene un nombre propio con el estilo de los juegos
oficiales.

## Cómo aplicar el parche

1. Consigue la ROM de **Pokémon Esmeralda (USA)**:

   | Dato | Valor |
   |---|---|
   | CRC32 | `1F1C08FB` |
   | SHA-1 | `f3ae088181bf583e55daf962a92bb46f4f1d07b7` |

   Si el CRC32 no coincide (Esmeralda española, otra región o una ROM ya parcheada), el juego no funcionará bien.

2. Descarga `Pokemon-SoulGold-Castellano.bps` de la [última versión](../../releases/latest) y aplícalo
   **directamente** sobre esa ROM con [Floating IPS](https://github.com/Alcaro/Flips),
   [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js/) o cualquier otra herramienta compatible con BPS.
   No apliques antes el parche de SoulGold en inglés.
3. El resultado es la ROM en castellano:

   | Dato | Valor |
   |---|---|
   | Tamaño | 32 MB |
   | CRC32 | `D5FAF8CD` |
   | SHA-1 | `be3b3668004da8eb7132d63f4c3aa45e36cd0561` |

Empieza partida nueva. No cargues estados guardados de la versión en inglés.

## Aleatorizador (opcional)

Desde la v0.994 el juego incluye un **aleatorizador integrado**, para jugar a SoulGold con el mundo mezclado. Es totalmente opcional: si no lo
activas, el juego es el de siempre.

**Cómo se activa.** En Pueblo Primavera, junto a la casa de tu personaje, hay un **Slowking**. Habla con él antes de salir del pueblo:
te pregunta «¿Cómo quieres que sea tu viaje?» y puedes elegir entre cuatro modos.

| Modo | Qué hace |
|---|---|
| **Como siempre** | No cambia nada. |
| **Sorpresa suave** | Cambian de especie los Pokémon salvajes, los regalos y los iniciales, pero cada uno conserva su etapa (lo que evoluciona sigue evolucionando y lo ya evolucionado, también). Los legendarios se quedan donde están. |
| **Sorpresa total** | Se mezcla todo lo de la lista de abajo, sin respetar etapas: los legendarios pueden salir desde el principio y cualquier especie puede aparecer en cualquier sitio. |
| **A mi manera** | Eliges tú, línea por línea, qué se mezcla y qué no. |

En **A mi manera** (y también al elegir Suave o Total, que abren la lista ya marcada) ves una lista con **Sí/No** por línea: con A cambias
la línea y, al acabar, eliges **Listo**. Con **Mejor no** (o con B) vuelves atrás sin fijar nada.

**Qué se puede mezclar** (cada línea es independiente):

- Pokémon salvajes (hierba, cuevas y agua), los **nueve iniciales**, regalos y huevos, Pokémon estáticos (incluidos los legendarios) e intercambios con entrenadores.
- Equipos de los **entrenadores** y, por separado, de los **líderes de Gimnasio, el Alto Mando y los campeones**. Si un rival cambia de especie, usa los movimientos de su nivel.
- **Objetos del suelo**, **objetos ocultos** y **tiendas** (venden otros objetos, a sus precios de siempre).
- **Habilidades**, **movimientos** que aprenden las especies (también en el recordador de movimientos), **tipos** (cada tipo cambia por otro; la eficacia, no) y **estadísticas base** (cada especie reparte de otra forma ataque, defensa, velocidad y especiales; los PS no cambian).
- **MT**: cada MT enseña otro movimiento y su nombre y su descripción son los del movimiento nuevo («MT17 Premonición»). Las MO no cambian.
- **IV al azar** en los Pokémon de los rivales.
- **Sin etapas**: cualquier especie puede salir en cualquier sitio. Los legendarios se intercambian con los que no lo son.

**Cosas que conviene saber**

- **La semilla se fija al salir de Pueblo Primavera** o al recibir el inicial (lo primero). A partir de ahí **no hay vuelta atrás**: Slowking solo te enseña un resumen de lo elegido, y la lista pasa a ser de solo lectura.
- Para jugar con el aleatorizador, **empieza partida nueva**.
- Con **Como siempre** (o si no hablas con Slowking), el juego es idéntico a la v0.993.
- Algunas misiones que piden una especie concreta aceptan también la especie que la sustituye, para que ninguna quede imposible.
- Límites conocidos: la lista no tiene páginas con izquierda/derecha y algún detalle suelto puede seguir mostrando el tipo de siempre.
- Está pensado para jugar de la forma normal. Si algo te rompe la partida, [cuéntamelo con el formulario de fallos](../../issues/new?template=fallo.yml) con el modo que elegiste y una captura.

## Cambios

**24-dic-2026 (v0.999)**
- Casino: el rótulo «FICHAS» del Blackjack ya está centrado en su cartel, y las entrevistas de la tele (Ruleta y encargado) usan el texto oficial y caben en su caja.
- Estuche de Pokécubos: la pantalla de sabores usa el diseño oficial en castellano, con «ÁCIDA» acentuada y el marco completo.
- Textos que seguían en inglés: la sugerencia de mote del Pokémon, la opción «Plantar baya» y varios rótulos de lugares y estados («Env. grave», Gruta Desértica, Casa del Buscatesoros, Casa del Fosilmaníaco, Posada del Tunelero, Inst. Meteorológico, Taller de Vidrio).
- Ticket del ferry con los nombres de las islas (Isla Prima, Secunda y Tera) y descripciones de un movimiento y de una cinta con el texto oficial.
- Resumen del Pokémon: «Df. esp.» con su punto, la naturaleza con el nivel y el lugar en una sola línea, y «Cerdo Ígneo» como categoría de Emboar.
- Varios diálogos con los saltos de línea corregidos.
- Las partidas de la v0.998 siguen valiendo.

**15-dic-2026 (v0.998)**
- Llamadas del PokéNav: nueve llamadas más (con el lugar o el Pokémon que dice el Entrenador) ya caben en la caja del teléfono sin cortarse por la derecha.
- Nombres de lugar enteros en una línea: «Lago de la Furia», «Centros Pokémon de Johto» y «Ciudad Trigal».
- «Pantalla de Luz» se escribe igual en el rótulo que en la lista de movimientos y «Gyarados rojo» igual que en el resto del juego.
- Unos 20 diálogos más con los saltos de línea repartidos para que se lean mejor.
- La letra «N» de las fuentes del juego es más gruesa para que no se confunda con la «M» en las pantallas de datos.
- Las partidas de la v0.997 siguen valiendo.

**12-dic-2026 (v0.997)**
- Saltos de línea repartidos de nuevo en unos 300 diálogos para que se lean mejor (menos cajas casi vacías y menos nombres de lugar partidos en dos líneas).
- Llamadas del PokéNav de cinco Entrenadores: las líneas ya caben en la caja.
- «Campo Eléctrico», «Campo de Hierba», «Campo de Niebla», «Campo Psíquico», «Bofetón Lodo» y «Velo Sagrado» se escriben igual en todo el juego.
- Recuperadas frases del inglés que se habían perdido: el «¡Fantástico!» del premio por tu valentía y la despedida de Azul.
- Retoques: «hechos unos pinceles», «las Poké Balls», «encendió el PC».
- Las partidas de la v0.996 siguen valiendo.

**8-dic-2026 (v0.996)**
- **Slowking, nuevas opciones del aleatorizador**: Evoluciones barajadas, Rutas por tipo, Puertas aleatorias, Semilla (se teclea dígito a dígito y Slowking la repite) y Megas de entrenadores. Con todo desactivado, el juego es idéntico al de la v0.995.
- **Modo Nuzlocke**: tope de nivel, primer encuentro por zona, shinies siempre capturables, caídos a la última caja (Caja 21), vidas de 1 a 99 o una vida por jefe, y fin del Nuzlocke con reinicio al quedarse sin vidas.
- **Menú rápido (START + R)**: PC, Curar equipo, Objetos, Dinero máximo y ajustes del Nuzlocke.
- Las partidas de la v0.994 y la v0.995 siguen valiendo.

**6-dic-2026 (v0.995)**
- Pinball de Spinarak del Casino: el cartel «GAME OVER» es ahora «FIN DE PARTIDA» y el «WIN!» es «¡GANAS!», con el mismo estilo del resto de rótulos del casino.
- Tragaperras del Casino: el rótulo «JACKPOT» pasa a «¡BOTE!».

**3-dic-2026 (v0.994)**
- **Aleatorizador opcional** con Slowking en Pueblo Primavera: cuatro modos (Como siempre, Sorpresa suave, Sorpresa total y A mi manera) y una lista de 17 opciones (salvajes, iniciales, regalos, estáticos, intercambios, entrenadores, líderes, objetos del suelo y ocultos, tiendas, habilidades, movimientos, MT, tipos, IV, estadísticas y sin etapas). Más detalles en la sección «Aleatorizador».
- Con el aleatorizador, las MT enseñan otro movimiento y su nombre y descripción se actualizan en la tienda, la Mochila y los mensajes. 30 descripciones de movimientos, demasiado largas para el cuadro de la Mochila, tienen una versión corta propia.

**30-nov-2026 (v0.993)**
- Al final del juego sale «FIN» en vez de «THE END».
- Ficha del Pokémon: 23 descripciones cortas de habilidades que se cortaban en la página de Rasgos ya caben enteras; la de Cabeza Roca dice ya «Evita el daño de retroceso».
- Ficha de un Huevo: el texto de «va a tardar mucho» ya no se sale.
- Vitaminas Máx: las seis descripciones con la misma frase.

**25-nov-2026 (v0.992)**
- Tienda del Salón Arcade de Ciudad Trigal: las vitaminas Máx vuelven a costar su precio. Solo la Chansey de tu cuarto las regala, junto con los Caramelos Raros.
- Nombres de tienda que se montaban sobre el precio: «Manusc. Aguas» y «Manusc. Sombras» (Manuscrito Aguas y Manuscrito Sombras), «Genoma Iris» y «Armad. Auspiciosa» (Armadura Auspiciosa).
- «la Df. Esp.» y «la Vía Subterránea» en los dos textos que decían «el».

**25-nov-2026 (v0.991)**
- Llamadas del Pokégear: cinco llamadas que se salían de la caja del teléfono (Atlas, el Prof. Elm, Treto y el Guarda Baoba) caben ya enteras.
- La Chansey de tu cuarto regala los Caramelos Raros y las seis vitaminas Máx (Más PS Máx, Proteína Máx, Hierro Máx, Calcio Máx, Zinc Máx y Carburante Máx). Los límites de nivel del juego siguen valiendo.

**25-nov-2026 (v0.99)**
- Trofeos: 35 nombres que se salían del aviso de trofeo, acortados para que se lean enteros (por ejemplo «Vigía del Arcoíris», «Pide un Deseo» o «Pokédex Avanzada»).
- El aviso dice ahora «¡Trofeo!»: «¡Nuevo trofeo!» pisaba el contador de trofeos.
- Tormenta Arena y Foco Resplandor, con el nombre de HeartGold/SoulSilver como el resto de movimientos.

**24-nov-2026 (v0.98)**
- Megapiedras de tipo: la descripción dice ahora «Algunos Pokémon megaevolucionan a tipo …» para los 18 tipos.
- Vitaminas: «Zinc Máx», «Hierro Máx», «Calcio Máx», «Proteína Máx», «Carburante Máx» y «Más PS Máx» (también en plural), en lugar de «EX».
- Descripciones de movimientos: 157 se salían por la derecha de la ventana del tutor de movimientos. Ahora todas caben en dos líneas.
- Textos de la cafetería corregidos con sus plurales.

**24-nov-2026 (v0.97)**
- Saltos de línea revisados en todo el juego: más de 3000 textos que cortaban mal (palabra suelta al final, línea que acababa en «el», «de», «que»…) repartidos de nuevo y, cuando no salía limpio, reescritos. Los textos oficiales de Esmeralda, Rojo Fuego y HeartGold/SoulSilver se quedan como el oficial.
- Seis cajas de texto que dejaban una palabra suelta al final de la página (MT Tormento, Torre Bellsprout, Chica Kimono, Magnetotrén, Dojo de Kanto y el regalo de la Ruta 32, ahora con su texto oficial de HeartGold/SoulSilver).
- Lista de premios: «Has elegido este premio: …» en lugar de nombrar el objeto sin artículo.
- Erratas sueltas, como «persiguí» en lugar de «perseguí».

**23-nov-2026 (v0.95)**
- Términos del juego con mayúscula como en HeartGold/SoulSilver: Entrenador, Baya, Medalla, y Gimnasio, Huevo y Líder cuando son términos del juego (más de 400 textos).
- «Karate» sin tilde (Rey del Karate, Dojo Karate) y varias frases que sonaban a traducción literal.
- Textos oficiales de Esmeralda con su redacción oficial.
- Saltos de línea revisados en todos los textos tocados, también en la Pokédex.

**22-nov-2026 (v0.94)**
- Revisión de calidad de más de 160 textos: sexo de tu personaje en los diálogos, personajes femeninos que hablaban en masculino, nombres de lugares con sus mayúsculas oficiales, carteles de Kanto como en Rojo Fuego, revanchas de los Líderes, «Superdesafío» y «Superasalto» y los textos de las Fichas.
- Saltos de línea revisados en unos 75 diálogos: sin palabras sueltas al final ni cortes detrás de «de», «que» o «pero».
- Tienda: los objetos que ya tienes ponen «Tienes» en lugar de «Agotado», que tapaba el final de los nombres largos de MT.
- Ampharos ya se ve bien de espaldas en combate.

**21-nov-2026 (v0.92)**
- Corrección interna de un dato de sonido que una versión anterior había alterado sin querer. No cambia ningún texto.

**20-nov-2026 (v0.91)**
- Género de quien habla corregido en varios personajes (Débora, el intercambio de Ciudad Endrino, la experta en rutas de Costa Trigal, la Maestra de Movimientos Tutor y la Maestra de movimientos Huevo).
- Rival de Pueblo Primavera: «Estoy bastante segura/seguro de que…» según el sexo de tu personaje.

**19-nov-2026 (v0.9)**
- «del Cascabel Claro» y «del Cascabel Oleaje» en los diálogos de las chicas Kimono (Ho-Oh y Lugia): ya no sale «de el».

**19-nov-2026 (v0.89)**
- Chistes y frases hechas revisados para que funcionen en castellano: el chiste de Lance y Dragonite en Ciudad Azulona, el espejo de Blancanieves, el saludo del Director del juego y la frase de Bai.
- «Obj. clave» escrito igual en todo el juego (texto del Pokégear sobre los objetos registrados en Select).

**16-nov-2026 (v0.88)**
- Guarida Dragón, test del anciano: respuestas revisadas (oficiales de HeartGold y SoulSilver cuando coinciden) y «Pal» en castellano.
- Salón de la Fama: bienvenida y felicitación completas, número de Pokédex, dificultad «Difícil» y «Defensa n.º» del título en castellano.

**16-nov-2026 (v0.87)**
- Mapa de las bestias de Johto: «Fly» y «Map» pasan a «Volar» y «Mapa».
- Pokédex, página de evolución: la evolución con Megapiedra ya no deja letras pintadas detrás del texto.
- Derrota en combate: la primera línea del mensaje de la pantalla negra ya no sale cortada.
- Marcador de la Frontera de Batalla («Victoria»), Pokédex («Descon.») y recuadro del Safari («Restantes:») en castellano.

**14-nov-2026 (v0.86)**
- Eclosión de un Huevo: ya no salen recuadros a los lados de la plataforma (también en la pantalla de intercambio).

**14-nov-2026 (v0.85)**
- Los carteles con el nombre del pueblo o la ruta ya no salen en verde y a rayas: vuelven a ser blancos con letras negras.
- Ruta 44 y otros tres mapas: corregidas unas baldosas que salían como trozos de edificio encima de los árboles.
- Ficha del Pokémon: las descripciones de movimientos ya no se salen de la caja (Carantoña, Doble Golpe y 36 más) y el rótulo «EFFECT» pasa a «EFECTO».
- Sala de reunión (juego en grupo): el aviso «faltan jugadores» ya sale en castellano.

**14-nov-2026 (v0.84)**
- Combate: mensajes que no cabían con nombres largos, ahora en dos líneas (descongelarse, transformarse, Velo Sagrado, Conjuro, trampas de enredaderas, fuego y rocas, Safari).
- Saludos «¡Bienvenido/a!» según el personaje (tiendas, centros, Ruleta Rocket) y Tactio «fantástico/a».
- Interjecciones inglesas adaptadas (Bruno y otros) y unidades de la Pokédex en kg y m.
- «¡El Pokémon logró escapar!» y otros textos con mayúscula inicial.

**13-nov-2026 (v0.83)**
- Menú de equipo: la barra de vida pone «PS» en vez de «HP» (estilos BN y HGSS).
- Elegir equipo (Ruleta Rocket, combate junto a Lance): ya no quedan rayas tras «Primero», «Segundo» y «Tercero» en el estilo BN.
- Ruleta Rocket: «Empezar» y título en castellano; también un rótulo de los cuadros del concurso y «Pulsa START para seguir.».

**13-nov-2026 (v0.82)**
- Recordador de movimientos: títulos cortos («Mov. Nivel», «Mov. Huevo», «Mov. MT», «Mov. Tutor») que ya no tapan las flechas.
- Mochila: ordenar objetos en castellano («¿Cómo ordenar?», «¡Ordenados por tipo!»).
- Casino: la lista de premios ya no tapa la caja de fichas («Salir» cortado); ruleta, cintas y Pokécubos traducidos.

**13-nov-2026 (v0.81)**
- Pokédex, página de evoluciones: ya no sale texto basura detrás de «Macho» (Espurr) ni en otras condiciones
  (Girar, Intercambio, NO de día/mañana/atardecer, Naturaleza, belleza), y sin el punto doble de «Descon.» y «Hada mov.».

**13-nov-2026 (v0.8)**
- El estuche de MT de la Mochila sale en castellano: TIPO, POTENC., PRECIS. y PP, y los tipos (AGUA, VOLAD., ACERO…),
  redibujados con la letra del hack.

**13-nov-2026 (v0.79)**
- Unas 600 frases que en inglés son idénticas a las de HeartGold y SoulSilver usan ahora el texto oficial en castellano de esos juegos,
  con los nombres del hack (Mochila, Caramelo Raro, Repelente Máximo, Zona Safari, Cascabel Oleaje).
- Se mantiene la traducción propia donde la oficial perdía chistes, la forma de hablar de algún personaje o hablaba de «vosotros» a una sola persona.

**12-nov-2026 (v0.78)**
- Atenea, del Team Rocket, ya habla en castellano en el combate doble de la Torre Radio.
- Traducidos los últimos textos sueltos en inglés: el compañero de Magno en el Centro Espacial, un Entrenador que te pregunta si eres de Johto,
  dos nadadores de la Ruta 41, «Aliado» en combate y el aviso de emulador poco preciso.

**10-nov-2026 (v0.77)**
- Nombres unificados en todo el juego: «Torre Campana», «Cascabel Claro» y «Cascabel Oleaje» (como en la Mochila), «Campo Abrasado»,
  «Ases del Frente», «Monte Cimanieve» y «Pueblo Caoba» en el letrero de la Ruta 44.
- Las frases de los entrenadores del Frente Batalla (Charla Fácil) vuelven a tener sentido: antes eran una ensalada de palabras.
- Palabras que se partían con guion al saltar de línea en descripciones de objetos («paraliza-/dos», «Zigza-/Goon», «Smoo-/Chum»): ahora enteras.
- Las llamadas del guardián Baoba por el Pokégear (apertura y ampliaciones de la Zona Safari) ya salen en castellano.
- Máscaras (Fuente, Horno y Cimiento) y «Energía Potenciadora» con su nombre oficial en las descripciones, que seguían en inglés.
- Erratas corregidas («asestan golpes críticos», «estimulado», «resplandeciente», «aumentar», «eléctrico», «estos», «del Claro Oculto»).
- Más de 150 nombres de lugar en las listas, el mapa y el Pokénav con su mayúscula («Cueva Diglett», «Guarida Rocket», «Cámaras Sete», «Ciudad Portual»…) y «Dodrio a por bayas».

**9-nov-2026 (v0.76)**
- La descripción del Polvo Brillo ya cabe entera en la Mochila.
- Traducido el grito del Wooper del laboratorio del Prof. Elm.

**9-nov-2026 (v0.75)**
- Siglas cortas en las estadísticas de la Pokédex (Atq, Def, AtE, DfE, Vel): ya no tapan los números.
- Fondos de caja del PC traducidos (CORAZÓN, ALMA, DISTORSIÓN, GALAXIA…), «Pokécubo Dorado», «Llamar» en el teléfono y «Chat» en el Club Unión.
- Textos que aún salían en inglés: «¡Todo ordenado!», «Anónimo» y «Han rechazado tu oferta».
- Una descripción de la Pokédex que se salía de la caja, reajustada.

**3-nov-2026 (v0.74)**
- Nombres del clima en castellano en la Pokédex («Nv↑50, clima lluvia»).
- Salto Pokémon con los rótulos oficiales de Esmeralda («EXCELENTE +500», «MUY BIEN +200»…).
- Cartel del Santuario Dragón y una frase del mezclador de Pokécubos traducidos.
- Rótulos en minúsculas como en el hack («Polvo de bayas», «Bofetón Lodo», «Bajo el agua») y frase oficial «El 2.º equipo está preparado».

**29-oct-2026 (v0.73)**
- Casino traducido: rótulos de la Lotería, el Derby de Trigal, el Pachinko, Beautifly, el Blackjack, Giravoltorb y
  Block Builder, tienda de fichas y ventana de saldo («Fichas»).
- Descripciones de habilidad de la pestaña RASGOS acortadas para que no se corten, y aviso de innata bloqueada en
  castellano («Se desbloquea al nivel…»).
- Símbolo de número «N.º» como en los juegos oficiales (Pokédex, ficha, MT).
- «Los Claros Ocultos» y otros textos corregidos.

**27-oct-2026 (v0.72)**
- Unos 80 textos de Esmeralda con la frase oficial en castellano.
- Ficha de bayas: sabores en castellano y fila de dureza sin basura («DUR. / Blanda»).
- Mapa del Pase del Frente, carteles «PULSA A», «META» y «PELIGRO» en castellano.
- Decoraciones (muñecos) con sus nombres oficiales, y arreglados los datos de las decoraciones, los intercambios con
  entrenadores y un minijuego, que leían de un sitio equivocado.
- Arreglada la basura detrás de algunos efectos del combate, de condiciones de evolución de la Pokédex y de
  «¿Cuántos…?».

**27-oct-2026 (v0.71)**
- Arreglado el nombre por defecto «Amigo», que podía romper el juego al ser demasiado largo.
- Nombres oficiales: Treto (Scott) y Maya (Dawn).

**26-oct-2026 (v0.7)**
- Actualizada a la versión 1.2.1 de SoulGold: textos nuevos traducidos (efectos activos del combate, búsqueda en
  las Cajas, innatas nuevas, llamadas de Elm…).
- Arreglado el cuelgue al poner mote a un Pokémon recién capturado.
- Botones del teclado de nombres en castellano («otros», «BORRA / BOTÓN B», «FIN / START», «MAYÚS», «minús»).
- Menús de Esmeralda que seguían en inglés: PC, Pokénav, marcas de los Pokémon, Pase del Frente, tragaperras,
  concursos, Ficha de Kanto, chat de la Sala Unión y otros.
- Derby: los motes de los corredores se traducen y ya no salen con basura.
- Entrada de la Pokédex de Meganium, rival en Ciudad Olivo, Pirámide y Sierpe Batalla, Tactio y otros textos
  que seguían en inglés.
- Menú tras una captura («Unir al equipo») y ayuda de «Salir» en Ajustes, que se salían del cuadro.
- Nombres de zona demasiado largos para el mapa acortados (p. ej. «Lab. Abandonado»).
- Radio del Pokégear traducida entera (antes había frases en inglés o cortadas), blackjack, gritos de Pokémon y otros textos que seguían en inglés.
- Signos «¡ !» en la radio (contraseña de Buena) y en los gritos de los Pokémon («¡Rat!», «¡Zig!»).
- Iconos de estado en castellano en combate, en el equipo y en la ficha (ENV, PAR, DOR, CON, QUE, DEB).
- Mochila: icono «MO» en las máquinas ocultas.
- Pokédex: «PS» en los datos y el número de la MT ya no se sale del cuadro.
- Combate: «…se han registrado en la Pokédex», «Velocidad de X bajó mucho», «Ataque y At. Esp.», y frases
  largas como «quiere aprender el movimiento…» que se cortaban.
- Pokédex: grupos huevo, condiciones de evolución y buscador (SELECT) en castellano.
- DexNav y radio («SINTONÍA») traducidos.
- Trofeos: arreglada la basura que salía junto a los trofeos conseguidos.
- Pokédex: categorías en orden castellano («Pokémon Semilla»).
- Ficha: información de habilidad sin basura y con las descripciones enteras; «EV»/«IV»; recordador de movimientos.
- Combate: el cartel de habilidad ya no pone «Pidgeotto’s».

**24-oct-2026 (v0.6.1)**
- Combate: «PS» en las barras de vida y botón «INFO MOV.» (antes «HP» y «MOVE INFO»).
- Nombres oficiales: «Nao Abandonada», «Malvalanova» y «Vía Subterránea».

**24-oct-2026 (v0.6)**
- Arreglado el bloqueo con sonidos raros al recibir un objeto en algunas casas (la de la Miltank tras Ciudad
  Cerezo y otras): el juego mostraba «Obtuvo ????????» sin parar.
- Arreglados los fallos gráficos del Pokégear.
- Datos del Pokémon en castellano: rótulos (PERFIL, HABILIDAD, NOTAS DEL EO, OBJETO, AMISTAD, DATOS, RASGOS,
  INNATA, MOVIM., DESCRIPCIÓN), «Naturaleza Afable. Visto con Nv 5, en…», «Rasgos», «Ver IV/EV» y «Mote».
- Iconos de tipo en castellano (PLA, NOR, LUC, VOL, FUE, AGU…) y de estado (ENV, DOR, CON, QUE, DEB).
- «Nv» en lugar de «Lv» en todo el juego, «PS» en combate y «Objeto» en el equipo.
- Información del movimiento en combate (CAT., POT., PRE.), «¡Nuevo trofeo!» y pantalla de trofeos.
- Ficha de Entrenador: «Nombre:» y «N.º ID».
- «Cristal» en lugar de «Crystal», también en los entrenadores del modo Difícil, que seguían en inglés.
- Frase de Cristal al salir del laboratorio y cartel «Laboratorio del Prof. Elm».
- La «p» y la «q» de las descripciones de habilidad ya no se salen del cuadro.

**24-oct-2026 (v0.5)**
- Cabecera del teclado de motes corregida: ahora pone «¿Mote de Sprigatito?».

**23-oct-2026 (v0.4)**
- Pantalla de inicio traducida: aviso del arranque y «PULSA START».
- Ficha de Entrenador y medallas redibujadas en castellano, y «Mapa» en el Pokégear.
- Traducidos los textos que seguían en inglés: unos 110 diálogos de scripts (Plata en el laboratorio de Elm…),
  descripciones de movimientos, entradas de la Pokédex, habilidades, mensajes del Pokémon compañero y de combate.
- Palabras del Easy Chat con la lista oficial de Pokémon Esmeralda.
- Pantalla de opciones: valores alineados en todas las filas, «Compañero» en lugar de «Seguidores» y ayudas que ya
  no se salen de la ventana.
- Los dos puntos («:») quedan a la altura correcta en todas las fuentes.
- Siglas (GBA, S.S. Anne, K.O.), mayúsculas y frases que no cabían en su cuadro.

**23-oct-2026 (v0.3)**
- El parche se aplica directamente sobre Pokémon Esmeralda (USA), sin el parche de SoulGold en inglés.

**22-oct-2026 (v0.2)**
- Traducidos diálogos que seguían en inglés (Eusine, Lance, Plata, Giovanni, Pokégear, aviso de medallas…),
  llamadas del Pokégear, menús de listas y la pantalla Guía (códigos QR).
- Plurales correctos de todos los objetos y clase «Entrenadora» para las entrenadoras.
- Nombres oficiales más recientes de movimientos en tablas y diálogos (sin restos de Gen 3) y nombres de
  entrenador de Oro HeartGold y Plata SoulSilver.
- Descripciones de objetos y habilidades que se salían del cuadro, mayúsculas, signos ¡¿ y tildes actuales
  («solo», «ese»).

**22-oct-2026 (v0.1)**
- Primera versión de prueba.

## Créditos

- Traducción al castellano y herramientas: SeCaVa.
- *Pokémon SoulGold*: su autor y colaboradores (ver los créditos del propio juego).
- Textos oficiales de referencia: Pokémon Edición Oro HeartGold / Plata SoulSilver y Pokémon Edición Esmeralda.
- Pokémon es una marca de Nintendo, Creatures Inc. y GAME FREAK inc. Proyecto sin ánimo de lucro, no afiliado.

## Apoya el proyecto

Si te gusta esta traducción, puedes apoyarme en:

- Ko-fi: https://ko-fi.com/secava
- Patreon: https://www.patreon.com/secava
- GitHub Sponsors: https://github.com/sponsors/SeCaVa
