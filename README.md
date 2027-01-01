# SURVIVAL

**Oleadas de zombis en una ciudad abandonada, en un centro comercial a oscuras, en un circo que nadie apagó y en un puerto de caricatura en blanco y negro, solo o con hasta tres amigos.** Para Android, iPhone y PC.

![Menú principal de Survival](imagenes/portada.jpg)

🎮 **[Página de descargas con tráiler y botones](https://manuelguz8-cell.github.io/survival-juego/)**

## Tráiler

[![Ver el tráiler de Survival](imagenes/horda.jpg)](https://github.com/manuelguz8-cell/survival-juego/releases/latest/download/Survival-trailer-1080p.mp4)

▶ **[Tráiler en HD 1080p](https://github.com/manuelguz8-cell/survival-juego/releases/latest/download/Survival-trailer-1080p.mp4)** · [versión ligera, 26 MB](https://github.com/manuelguz8-cell/survival-juego/raw/main/videos/survival-trailer.mp4) (se descargan para verlos)

## Descargar

| | Archivo | Tamaño | Necesitas |
|---|---|---|---|
| **Android** | [Survival-Android.apk](https://github.com/manuelguz8-cell/survival-juego/releases/latest/download/Survival-Android.apk) | 1.4 GB | Android 7 o superior, de 64 bits |
| **iPhone** | [Survival-iPhone.ipa](https://github.com/manuelguz8-cell/survival-juego/releases/latest/download/Survival-iPhone.ipa) | 904 MB | iOS 15 o superior y una app para firmarla |
| **PC** | [Survival-Windows.zip](https://github.com/manuelguz8-cell/survival-juego/releases/latest/download/Survival-Windows.zip) | 993 MB | Windows de 64 bits y tarjeta de video con Vulkan |

**Los de Android y PC traen la 0.17.0 completa: se instala y se juega.** El de iPhone trae la 0.13.2 y, al abrirlo, el juego te ofrece la 0.18.0 (unos 238 MB). Descárgalos con WiFi. Las versiones que salgan después llegan dentro del juego: cuando te avise, toca **ACTUALIZAR**, ciérralo y vuelve a abrirlo. Para jugar en línea, todos deben tener la misma versión: la tuya se lee arriba a la izquierda, en el menú.

**¿No te sale el aviso para actualizar?** Descarga el archivo de tu equipo e instálalo **encima, sin desinstalar**: conservas tu progreso y desde ahí el juego busca las versiones nuevas con más insistencia, te dice si algo falló y te deja reintentar tocando la versión en el menú. En PC, descomprime el ZIP nuevo y usa esa carpeta en lugar de la anterior.

**¿Ya lo tienes al día?** No hace falta volver a descargarlo, pero instalar este archivo encima hace que las siguientes actualizaciones pesen mucho menos.

### Cómo se instala

<details>
<summary><b>Android</b></summary>

1. Descarga la APK y ábrela.
2. Android te pedirá permiso para instalar apps desde el navegador: acéptalo solo para esta instalación.
3. Es posible que Play Protect avise que no conoce la app. Es porque no viene de Google Play.

</details>

<details>
<summary><b>iPhone</b></summary>

La IPA **no está firmada**, así que no se instala con solo tocarla: hace falta una app que la firme. La más fácil, desde el propio iPhone, es **ESign**, que funciona en cualquier versión de iOS (desde una PC también sirven AltStore o Sideloadly). Con un certificado gratuito la firma dura unos 7 días y hay que repetirla; por eso mucha gente usa un certificado «nuevo» (recién salido, aún sin revocar) y el DNS de más abajo.

**Paso a paso con ESign**

1. **Instala ESign.** En **Safari del iPhone**, desde la **[página de descargas](https://manuelguz8-cell.github.io/survival-juego/)**, toca **«Instalar ESign»**: sale el aviso **«…intenta instalar ESign»** → **Instalar**, y el icono aparece en la pantalla de inicio (no descarga un archivo; en PC no hace nada). Como alternativa, descarga la **[IPA de ESign](https://github.com/davidum19/Delt4-OTA/releases/download/266/hanke.ipa)** y fírmala con otra herramienta.
2. **Confía en ESign.** La primera vez no abre. Ve a **Ajustes → General → VPN y gestión de dispositivos**, toca el certificado de ESign y dale **Confiar**. Ahora sí abre.
3. **Mete un certificado en ESign.** Para firmar, ESign necesita un certificado (archivos `.p12` y `.mobileprovision`, a veces juntos en un `.zip`). Consíguelo de una fuente de confianza, ábrelo con ESign o impórtalo en **Ajustes de ESign → Certificado**; si el `.p12` tiene contraseña, te la pide.
4. **Baja el juego.** Descarga `Survival-iPhone.ipa` de la tabla de arriba; queda en **Archivos**.
5. **Impórtalo y fírmalo.** En ESign toca **+** (o compártelo a ESign desde Archivos), elige el IPA y dale **Firmar** con tu certificado. Al terminar, **Instalar**; iOS pregunta → **Instalar**.
6. **Confía en el juego.** Otra vez **Ajustes → General → VPN y gestión de dispositivos**, toca el certificado del juego y **Confiar**. Ya puedes abrir Survival.
7. Si a los pocos días deja de abrir, vuelve a firmarlo en ESign (paso 5). Para que aguante más, mira lo del DNS aquí abajo.

ESign, el certificado y esos enlaces son de terceros, no míos: revísalos antes de usarlos, y no metas tu contraseña de Apple en sitios raros.

**Que la firma no se caiga (DNS anti-revoke, opcional)**

Con una cuenta gratuita, Apple puede invalidar la firma y la app deja de abrir antes de los 7 días. Un perfil de DNS evita esa parte: al instalar una app, el iPhone le pregunta a los servidores de Apple si el certificado sigue valiendo (`ocsp.apple.com`, `valid.apple.com` y otros); el perfil manda esas consultas por un DNS que no deja llegar a esos servidores, así la comprobación no se completa y la firma aguanta. No quita nada del iPhone: borras el perfil y todo vuelve a la normalidad.

Pasos:

1. Desde la **[página de descargas](https://manuelguz8-cell.github.io/survival-juego/)** toca **«Instalar el DNS»** (o abre [este perfil](https://davidum19.github.io/ios-perfil/CFDNS-CP144%20(1).mobileconfig) en **Safari**; es de WSF Team). Otros navegadores no instalan perfiles.
2. Sale el aviso **«Este sitio web intenta descargar un perfil de configuración»** → toca **Permitir**.
3. Aparece **«Perfil descargado»** → toca **Cerrar**. El perfil aún no está puesto.
4. Entra a **Ajustes**. Arriba del todo sale **«Perfil descargado»**; tócalo (si no aparece: **Ajustes → General → VPN y gestión de dispositivos**, y ahí está). Apple muestra esta pantalla con captura en su [guía oficial](https://support.apple.com/es-es/102400).
5. Arriba a la derecha, **Instalar**. Te pide el **código del iPhone**.
6. Sale un aviso de que es de un creador que no es Apple → **Instalar** otra vez, y **Instalar** para confirmar. Luego **Listo**.
7. Si al terminar el iPhone **pide reiniciar**, acepta. Si no lo pide, queda activo de inmediato; y si después una app no abre, reinícialo igual (varias guías lo recomiendan como arreglo).
8. Para quitarlo: **Ajustes → General → VPN y gestión de dispositivos**, tocas el perfil y **Eliminar perfil**.

Dos avisos de iOS al instalar cualquier perfil: tienes **8 minutos** desde que lo descargas o se borra solo, y si no estás en un sitio habitual quizá debas **apagar un momento «Protección de dispositivo robado»** (Ajustes → Face ID y código) y volver a encenderla al terminar.

Cuidados, porque es de terceros y toca el iPhone entero:

- **Usa la versión normal o de solo instalación, no la que bloquea actualizaciones** («+ UB» / «Update Blocker»): esa deja tu iPhone sin actualizaciones de iOS, y con ellas se quedan fuera los parches de seguridad.
- Todo tu tráfico pasa por ese DNS, así que quien lo hizo podría ver a qué te conectas. Instálalo solo si confías en la fuente.
- No es de Apple ni mío, y no siempre funciona. Si algo se pone raro, borra el perfil.

</details>

<details>
<summary><b>PC</b></summary>

1. Descomprime el ZIP completo en una carpeta.
2. Abre `Survival.exe`. El archivo `Survival.pck` debe quedarse junto a él.
3. Windows puede avisar que no reconoce la app, porque no tiene firma de código. Si la bajaste de aquí, elige **Más información → Ejecutar de todas formas**.

</details>

## De qué va

El mundo cayó y solo quedas tú, con una pistola y lo que encuentres. Cada oleada trae más zombis, más rápidos y más resistentes. Entre una y otra, registra los edificios, compra lo que puedas y prepárate: **cada cinco oleadas llega un jefe.** Y no cuentes con subirte a un techo: los zombis saltan, trepan y, si no llegan, te arrojan lo que tengan a mano.

![Una horda bajo la tormenta](imagenes/horda.jpg)

| | |
|---|---|
| ![Zombis de cerca, de noche y con lluvia](imagenes/zombi-noche.jpg) | ![Zombis de cerca en un día nublado](imagenes/zombi-dia.jpg) |

En calidad Media o Alta, los zombis que tienes más cerca se ven con todo su detalle.

### Una ciudad que cambia en cada partida
Hospital, centro comercial, comisaría, gasolinera y decenas de casas y locales en los que se puede entrar. El clima, los carros, los árboles y los objetos se reparten de forma distinta cada vez.

| | |
|---|---|
| ![Calle al atardecer con un carro en llamas](imagenes/ciudad-atardecer.jpg) | ![El hospital durante una tormenta](imagenes/ciudad-tormenta.jpg) |
| ![El retén entre la neblina](imagenes/ciudad-neblina.jpg) | ![Estacionamiento del centro comercial](imagenes/ciudad-centro-comercial.jpg) |

### Plaza Cenit, un centro comercial a oscuras
Tres pisos que se quedaron vacíos en plena Navidad: el árbol se vino abajo, los adornos siguen colgados y las escaleras ya no suben. Hay cine, área de comida, locales y pasillos con botín. Al fondo sigue encendido **Space Zone**, un salón de juegos láser con su cohete y sus luces de neón, y de ahí sale su propia horda. Aquí vende una señora montada en un dinosaurio de los que se rentan, con su carrito de súper.

![Space Zone, el salón de juegos láser](imagenes/plaza-space.jpg)

| | |
|---|---|
| ![El patio, con el árbol de Navidad caído](imagenes/plaza-navidad.jpg) | ![Space Zone desde el pasillo](imagenes/plaza-patio.jpg) |

![El área de comida](imagenes/plaza-comida.jpg)

### El Circo de la Risa
Un circo de noche con los focos todavía encendidos. Defiéndete en la pista de la gran carpa, súbete al carrusel y a la rueda de la fortuna, que siguen girando, camina por las vías de la montaña rusa, busca botín en los puestos y los remolques, o entra a la **Casa de la Risa**: pasillos torcidos, una sala de espejos y un teatro de títeres. Hay luna llena, neblina o lluvia, y la barda se rompe por sitios distintos en cada partida. La horda también es del circo: payasos de pista, mozos y acróbatas. Aquí el primer jefe siempre es el Payaso.

![La entrada del circo](imagenes/circo-entrada.jpg)

| | |
|---|---|
| ![La gran carpa](imagenes/circo-carpa.jpg) | ![La Casa de la Risa](imagenes/circo-casa-risa.jpg) |
| ![El carrusel y la rueda de la fortuna](imagenes/circo-carrusel.jpg) | ![La sala de los espejos](imagenes/circo-espejos.jpg) |

![La avenida de la feria](imagenes/circo-avenida.jpg)

![La horda del circo](imagenes/circo-horda.jpg)

### Puerto Ceniza, un mapa de caricatura
Blanco, negro y tinta, como una caricatura de los años 30. Son dos escenarios de la misma bahía: **Los Muelles**, con grúas, almacenes y un barrio de casas torcidas, y **El Faro**, una punta rocosa con su caserío. El mapa está dividido en secciones con portones que se abren con los puntos que ganas. La horda tiene mañas propias: el marinero te lanza un calamar que mancha la pantalla, el estibador embiste y el grumete te salta encima.

![La horda de Puerto Ceniza en los muelles](imagenes/puerto-muelles.jpg)

| | |
|---|---|
| ![El Faro](imagenes/puerto-faro.jpg) | ![Frenesí en Los Muelles](imagenes/puerto-horda.jpg) |

### Jefes con sus propias mañas
Cada cinco oleadas llega un jefe, y cada mapa tiene los suyos.

**En la ciudad y en Plaza Cenit:** el **Líder Infectado** llama a la horda, el **Bruto** embiste y arranca el asfalto para lanzártelo, el **Soldado Fantasma** se vuelve casi invisible y la **Enfermera Corrupta** infecta y levanta a los caídos.

| | |
|---|---|
| ![El Líder Infectado](imagenes/jefe-lider.jpg) | ![El Bruto](imagenes/jefe-bruto.jpg) |

![El Soldado Fantasma](imagenes/jefe-soldado.jpg)

**En el circo:** el **Payaso Psicológico** provoca pánico. El **Maestro de ceremonias** hace entrar a la horda y te encierra en un aro de fuego. **Boca en el pecho** abre las fauces, te aspira y muerde a quien no se alejó. Y el **Payaso de dos cabezas** avanza con los cuatro brazos hechos un molino y hace malabares con pelotas que revientan.

| | |
|---|---|
| ![El Maestro de ceremonias](imagenes/jefe-maestro.jpg) | ![Boca en el pecho](imagenes/jefe-boca.jpg) |
| ![El Payaso de dos cabezas](imagenes/jefe-doscabezas.jpg) | ![El Payaso Psicológico](imagenes/jefe-payaso.jpg) |

### Minijefes que vuelven con refuerzos
También en el circo, entre un jefe y otro. El **Lanzacuchillos** se arranca los cuchillos que lleva clavados y te los lanza en abanico: agáchate o cúbrete. El **Domador** te jala con su cadena y azuza a los zombis cercanos para que corran más. Cada vez que regresan son más.

| | |
|---|---|
| ![El Lanzacuchillos](imagenes/circo-lanzacuchillos.jpg) | ![El Domador](imagenes/circo-domador.jpg) |

### Un arsenal para armar a tu gusto
- **30 armas** en seis clases: pistolas, subfusiles, escopetas, fusiles, precisión y ametralladoras. No salen las mismas en todos los mapas.
- **Accesorios:** más de veinte miras, silenciador, compensador, láser, empuñadura y cargador ampliado.
- **Acabados** que se ganan cumpliendo misiones con cada arma.
- **Cuchillo** para cuando los tienes encima.
- **Granada, molotov y señuelo con sirena** para cuando la calle se llena.
- **Un vendedor ambulante** que llega justo antes de cada jefe: en camioneta blindada, en monociclo o en un coche de época, según el mapa.

![La armería, con los acabados de un fusil](imagenes/armeria.jpg)

### Mejor acompañado
Cooperativo de hasta **4 jugadores**, por internet con un código de sala o en la misma red WiFi. Hay lista de amigos con invitaciones, chat de texto y de voz (con todo el equipo o solo con quien tengas cerca), y puedes levantar a un compañero caído.

### Modos
- **Supervivencia** (en el circo, **Última función**)**:** oleadas cada vez más duras, con un respiro entre cada una.
- **Frenesí:** en todos los mapas; sin descanso, con más zombis y los rápidos desde el principio.
- **Entrenamiento:** una plaza pequeña para aprender a moverte y apuntar.

## Controles

**En el celular** todo está en pantalla: para correr, usa el botón o arrastra la palanca hacia arriba. En **Ajustes → Personalizar controles** puedes mover, agrandar o aclarar cada botón, y ocultar los que no uses. También se puede apuntar con el giroscopio.

**En PC:**

| Acción | Tecla | Acción | Tecla |
|---|---|---|---|
| Moverse | W A S D | Disparar | Clic izquierdo |
| Correr | Shift | Apuntar | Clic derecho |
| Saltar o trepar | Espacio | Recargar | R |
| Agacharse | C o Ctrl | Cambiar de arma | Rueda, X o 1 a 3 |
| Usar o recoger | E | Lanzar | G (mantener y soltar) |
| Curarse | Q | Mochila | Tab o I |
| Mapa | M | Chat | T |
| Cuchillo | V | Hablar | B |

## Antes de jugar
- Tiene **violencia y sangre**. La sangre y las marcas de bala se quitan en Ajustes.
- Algunos jefes usan efectos de pantalla intensos (pánico e infección) que por ahora no se pueden reducir.
- El juego sigue en desarrollo: puede haber fallos, y en teléfonos modestos conviene bajar la calidad en Ajustes. Si algo falla, cuéntalo en [Issues](https://github.com/manuelguz8-cell/survival-juego/issues) con el modelo de tu equipo.

## Créditos
Hecho con [Godot Engine](https://godotengine.org). Movimientos de base de [Quaternius](https://quaternius.com) (CC0), iconos de [Lucide](https://lucide.dev) y letra Oswald. Los textos completos están en [LICENCIAS.txt](LICENCIAS.txt).

Aquí están solo los instaladores; el código del juego no es público.
