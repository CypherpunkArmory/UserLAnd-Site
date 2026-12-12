---
path: '/privacidad'
title: 'Política de privacidad'
lang: 'es'
description: 'Política de privacidad de los productos de UserLAnd Technologies.'
---

*[Read in English](/privacy/)*

Publicada: 11 de diciembre de 2026

Vigente: 11 de diciembre de 2026

Esta política describe qué datos recopila UserLAnd Technologies, LLC ("nosotros") cuando usas
nuestras apps para Android (UserLAnd, sus apps de Linux independientes y nuestras apps de juegos) y
UserLAnd Cloud, para qué, con qué base legal, cuánto tiempo los conservamos y qué puedes hacer al
respecto. Somos el responsable del tratamiento de estos datos. En la UE, el EEE y el Reino Unido,
nuestro representante es DataRep (ver más abajo). Esta versión en español tiene el mismo valor que
la versión en inglés.

## Las apps

Nuestras apps funcionan en tu dispositivo. Los entornos de Linux que instalan, y todo lo que haces y
guardas en ellos, permanecen en tu dispositivo; no los recopilamos.

- **Informes de fallos.** Si lo aceptas cuando Google Play te lo pregunta, Google Play nos envía
  informes cuando una app falla o deja de responder: el modelo del dispositivo, la versión de
  Android y los detalles técnicos del fallo. Los usamos solo para corregir problemas. No usamos
  ningún otro servicio de informes de fallos ni de analítica.
- **Compras.** Las compras y suscripciones de nuestras apps se hacen a través de Google Play. Google
  gestiona el pago; nosotros recibimos un registro de lo que se compró, nunca tus datos de pago.
- **Descargas.** Las apps descargan distribuciones de Linux, paquetes y, en las apps de juegos,
  juegos desde servidores de terceros (por ejemplo, GitHub, los servidores espejo de paquetes de
  las distribuciones e Internet Archive). Esos servidores ven tu dirección IP, como en cualquier
  descarga, según sus propias políticas.
- **Disponibilidad de UserLAnd Cloud.** UserLAnd pregunta a nuestro servidor en qué países se ofrece
  UserLAnd Cloud. Como toda solicitud, nos llega con la dirección IP de tu dispositivo, que se guarda
  solo en los registros del servidor, durante 30 días como máximo.

## UserLAnd Cloud

UserLAnd Cloud ejecuta tu entorno de Linux en nuestros servidores en lugar de en tu dispositivo.
Para prestarlo recopilamos:

| Qué | Para qué | Base legal (EEE y Reino Unido) |
|---|---|---|
| La dirección de correo electrónico y el ID de tu cuenta de Google, al iniciar sesión con Google | Para identificar tu cuenta y escribirte sobre ella y tus máquinas | Contrato |
| El nombre de cada dispositivo (su marca y modelo) y la parte pública de una clave SSH que la app crea en él | Para que solo tus dispositivos puedan acceder a tus máquinas | Contrato |
| Tus máquinas en la nube: sus archivos, el software que instales, su configuración y sus contraseñas | Es el servicio; ver más abajo | Contrato |
| Cuánto tiempo funcionan tus máquinas cada mes | Las horas de tu plan | Contrato |
| Tus suscripciones a UserLAnd Cloud: el registro de compra de Google Play, el plan, el estado y la fecha de renovación | Para darte el plan que pagaste | Contrato |
| Direcciones IP y horas de las conexiones a nuestros servidores, en registros | Para prestar el servicio, mantenerlo seguro y corregir problemas | Intereses legítimos |
| Recuentos de la actividad de red de tus máquinas, y un registro de lo que hayan provocado (ver más abajo) | Para proteger otras redes y nuestro servicio de ataques hechos desde nuestros servidores | Intereses legítimos |
| Los correos que nos envías | Para responderlos | Contrato o intereses legítimos |

"Contrato" significa que necesitamos los datos para prestar UserLAnd Cloud como describen nuestros
[términos](/terminos/): se necesita una cuenta de Google para usarlo y, sin el resto, no puede
funcionar. "Intereses legítimos" significa que usamos los datos por los motivos indicados, que hemos
sopesado frente a tus intereses; puedes oponerte (ver "Tus derechos").

**El contenido de tus máquinas.** Todo lo que hay en una máquina en la nube se guarda en nuestros
servidores. No lo miramos, salvo en la medida necesaria para mantener el servicio en
funcionamiento, para investigar abusos de nuestros términos (como ataques a terceros o envíos
masivos de correo) o cuando lo exija la ley. Las conexiones a UserLAnd Cloud están cifradas (HTTPS y
SSH). El disco de tu máquina no está cifrado por separado en el servidor en el que funciona, así que
no guardes en él nada que no puedas permitirte que quede expuesto si alguien vulnerara nuestros
servidores. Una máquina que no se ha usado durante una semana también se copia, cifrada, a un
almacenamiento en otro centro de datos, y puede trasladarse allí hasta que la vuelvas a iniciar; la
copia se elimina junto con la máquina.

**Actividad de red y pausas automáticas.** Nuestros servidores cuentan las conexiones de red de cada
máquina: cuánto envía, a cuántas direcciones y puertos se conecta y cuántos inicios de sesión en
otros servidores inicia. No leen lo que se envía. Si una máquina parece estar atacando otros
sistemas (saturando una red, explorando muchas direcciones o puertos, o adivinando contraseñas), se
pausa automáticamente y te enviamos un correo con lo que se detectó. La tercera vez en un día, la
máquina se detiene hasta que uno de nosotros lo haya revisado. Tus archivos se conservan. Si crees
que una pausa o una detención es un error, responde al correo y una persona lo revisará.

**Dónde.** UserLAnd Cloud funciona en servidores alquilados a OVHcloud en centros de datos de los
Estados Unidos (Virginia, y Oregón para las copias almacenadas y nuestras copias de seguridad). Tus
datos se almacenan y tratan allí, conforme a la ley de los EE. UU., que puede permitir a las
autoridades estadounidenses solicitar acceso a ellos. Si estás en el EEE o en el Reino Unido, nos
entregas tus datos directamente, y el RGPD (o el RGPD del Reino Unido) se aplica a cómo los
tratamos.

**Quién más interviene.** Estas empresas tratan datos por cuenta nuestra, con contratos que las
limitan a hacerlo siguiendo nuestras instrucciones:

- OVH US LLC (OVHcloud): nuestros servidores y almacenamiento.
- Google LLC (Google Workspace): el correo electrónico que enviamos y recibimos.

Google también proporciona el inicio de sesión, la facturación de Google Play y las notificaciones
que Play nos envía sobre tus suscripciones; para eso, Google trata los datos según su propia
política de privacidad. No vendemos tu información, no la usamos para publicidad y no la compartimos
con nadie más, salvo que la ley lo exija.

**Cuánto tiempo la conservamos.**

- Tu cuenta y todo lo que contiene, hasta que la elimines, o hasta que la cerremos según los
  términos.
- Una máquina en la nube, sus archivos y su copia almacenada, hasta que elimines la máquina o tu
  cuenta. Si ya no tienes una suscripción ni tiempo de prueba, podemos eliminar tus máquinas 30 días
  después de que terminen (la app te lo advierte al abrirla); ver los [términos](/terminos/).
- Registros del servidor, 30 días.
- Registros de lo que provocó una máquina (cuándo, qué máquina y qué se detectó), 90 días. Si
  eliminas tu cuenta, dejan de indicar de quién era la máquina.
- Tus correos con nosotros, 1 año.
- Copias de seguridad de nuestra base de datos de cuentas (que no incluyen los archivos de tus
  máquinas), 14 días.
- Después de que elimines tu cuenta, conservamos solo un hash unidireccional del ID de tu cuenta de
  Google junto con el tiempo de prueba gratuita que usó, para que un nuevo registro no obtenga una
  segunda prueba. Lo conservamos mientras UserLAnd Cloud ofrezca una prueba gratuita. No puede
  convertirse de nuevo en tu cuenta ni en tu correo.

## Eliminar tus datos

- **Tu cuenta de UserLAnd Cloud:** en la app UserLAnd, abre el menú → Cuenta de UserLAnd Cloud →
  Eliminar cuenta, o ve a [cloud.userland.tech/delete-account](https://cloud.userland.tech/delete-account)
  e inicia sesión con la misma cuenta de Google. Tus máquinas con sus archivos y copias almacenadas,
  tus dispositivos y tus registros de uso y de compra se eliminan de inmediato; lo que queda en las
  copias de seguridad de nuestra base de datos desaparece en 14 días. Cualquier suscripción a
  UserLAnd Cloud se cancela, y Google Play reembolsa la parte no usada del periodo actual.
  Desinstalar la app no elimina la cuenta.
- **Cualquier otra cosa,** o una copia de lo que conservamos sobre ti: escribe a
  [support@userland.tech](mailto:support@userland.tech).

## Tus derechos

Según dónde vivas, tienes derechos sobre tus datos personales. Si estás en el EEE o en el Reino
Unido, tienes derecho a:

- obtener una copia de tus datos (acceso) y recibirlos en un formato portable;
- que se corrijan o se eliminen;
- que limitemos cómo los usamos;
- oponerte a cómo los usamos con base en intereses legítimos;
- retirar cualquier consentimiento que hayas dado, por ejemplo para los informes de fallos, en la
  configuración de Google de tu dispositivo (Uso y diagnóstico).

Las personas que viven en California y en otros lugares tienen derechos similares. Para ejercer
cualquiera de ellos, escribe a [support@userland.tech](mailto:support@userland.tech) desde la
dirección de correo de tu cuenta de Google (o dinos de qué cuenta se trata y confirmaremos que es
tuya). En la UE, el EEE o el Reino Unido también puedes hacerlo a través de nuestro representante
(ver más abajo). Respondemos en un plazo de un mes, o antes si la ley de tu país lo exige (ver
"Información por país").

También tienes derecho a presentar una reclamación ante una autoridad de protección de datos, por
ejemplo la del país donde vives o trabajas.

## Nuestro representante en la UE, el EEE y el Reino Unido

Hemos designado a DataRep (Data Protection Representative Limited, que opera como DataRep) como
nuestro representante de protección de datos en la Unión Europea y el Espacio Económico Europeo,
conforme al artículo 27 del RGPD, y en el Reino Unido, conforme al artículo 27 del RGPD del Reino
Unido. Si estás en uno de estos países, puedes dirigirte a DataRep en lugar de a nosotros con una
pregunta sobre tus datos personales, o para ejercer cualquiera de tus derechos:

- escribe a [datarequest@datarep.com](mailto:datarequest@datarep.com), con "UserLAnd Technologies,
  LLC" en el asunto;
- usa el formulario web de DataRep en [datarep.com/data-request](https://www.datarep.com/data-request); o
- escribe por correo postal a DataRep, a la dirección de tu país que aparece abajo.

**Dirige las cartas a "DataRep", no a UserLAnd Technologies, LLC,** o puede que no lleguen a
DataRep, e indica en la carta que se refiere a UserLAnd Technologies, LLC. Antes de atender una
solicitud podemos pedirte una prueba de tu identidad, para entregar tus datos solo a ti. El
[aviso de privacidad](https://www.datarep.com/privacy-policy) de DataRep explica cómo trata lo que
le envíes.

| País | Dirección |
|---|---|
| Alemania | DataRep, 3rd and 4th floor, Altmarkt 10 B/D, Dresden, 01067, Germany |
| Austria | DataRep, City Tower, Brückenkopfgasse 1/6. Stock, Graz, 8020, Austria |
| Bélgica | DataRep, Rue des Colonies 11, Brussels, 1000, Belgium |
| Bulgaria | DataRep, 25 Vitosha blvd. Fl. 2, office 4, 1000, Sofia, Bulgaria |
| Chequia | DataRep, Platan Office, 28. Října 205/45, Floor 3&4, Ostrava, 70200, Czech Republic |
| Chipre | DataRep, Victory House, 205 Archbishop Makarios Avenue, Limassol, 3030, Cyprus |
| Croacia | DataRep, Ground & 9th Floor, Hoto Tower, Savska cesta 32, Zagreb, 10000, Croatia |
| Dinamarca | DataRep, Lautruphøj 1-3, Ballerup, 2750, Denmark |
| Eslovaquia | DataRep, Apollo Business Centre II, Block E / 9th floor, 4D Prievozska, Bratislava, 821 09, Slovakia |
| Eslovenia | DataRep, Trg. Republike 3, Floor 3, Ljubljana, 1000, Slovenia |
| España | DataRep, Calle de Manzanares 4, Madrid, 28005, Spain |
| Estonia | DataRep, 2nd Floor, Tornimae 5, Tallinn, 10145, Estonia |
| Finlandia | DataRep, Luna House, 5.krs, Mannerheimintie 12 B, Helsinki, 00100, Finland |
| Francia | DataRep, 72 rue de Lessard, Rouen, 76100, France |
| Grecia | DataRep, Ippodamias Sq. 8, 4th floor, Piraeus, Attica, Greece |
| Hungría | DataRep, 1054 Honved street, 8 1/2, Budapest, Hungary |
| Irlanda | DataRep, 77 Camden Street Lower, Dublin, D02 XE80, Ireland |
| Islandia | DataRep, Laugavegur 13, 101 Reykjavik, Iceland |
| Italia | DataRep, Viale Giorgio Ribotta 11, Piano 1, Rome, Lazio, 00144, Italy |
| Letonia | DataRep, 4th & 5th floors, 14 Terbatas Street, Riga, LV-1011, Latvia |
| Liechtenstein | DataRep, City Tower, Brückenkopfgasse 1/6. Stock, Graz, 8020, Austria |
| Lituania | DataRep, 44A Gedimino Avenue, 01110 Vilnius, Lithuania |
| Luxemburgo | DataRep, BPM 335368, Banzelt 4 A, 6921, Roodt-sur-Syre, Luxembourg |
| Malta | DataRep, Tower Business Centre, 2nd floor, Tower Street, Swatar, BKR4013, Malta |
| Noruega | DataRep, C.J. Hambros Plass 2c, Oslo, 0164, Norway |
| Países Bajos | DataRep, De Nieuwe Erven 3 Unit – 15162, 5431 NV Cuijk, Netherlands |
| Polonia | DataRep, Budynek Fronton ul Kamienna 21, Krakow, 31-403, Poland |
| Portugal | DataRep, Torre de Monsanto, Rua Afonso Praça 30, 7th floor, Algès, Lisbon, 1495-061, Portugal |
| Reino Unido | DataRep, 107-111 Fleet Street, London, EC4A 2AB, United Kingdom |
| Rumania | DataRep, 15 Piaţa Charles de Gaulle, nr. 1-T, Bucureşti, Sectorul 1, 011857, Romania |
| Suecia | DataRep, S:t Johannesgatan 2, 4th floor, Malmo, SE - 211 46, Sweden |

## Información por país

**Panamá** (Ley 81 de 2019 y Decreto Ejecutivo 285 de 2021). Tratamos tus datos porque son
necesarios para nuestro contrato contigo (Ley 81, artículos 6 y 8), y los transferimos a los
Estados Unidos, donde están nuestros servidores, porque es necesario para esa relación jurídica
(artículo 33). Tienes los derechos de acceso, rectificación, cancelación, oposición y portabilidad.
Respondemos a las solicitudes de acceso o portabilidad en un plazo de 10 días hábiles, y a las de
rectificación, cancelación u oposición en un plazo de 5 días hábiles, sin costo. Si no lo hacemos,
puedes acudir a la Autoridad Nacional de Transparencia y Acceso a la Información (ANTAI), Dirección
de Protección de Datos Personales, [protecciondedatos@antai.gob.pa](mailto:protecciondedatos@antai.gob.pa).

**República Dominicana** (Ley 172-13). Tus datos forman parte de una base de datos de UserLAnd
Technologies, LLC, que se usa para prestar UserLAnd Cloud. Respondemos a las solicitudes de acceso
en un plazo de 5 días hábiles, y a las de rectificación o eliminación en un plazo de 10 días
hábiles, sin costo. No hay una autoridad de protección de datos; puedes ejercer la acción de hábeas
data ante los tribunales (Constitución, artículo 70).

## Niños

Nuestras apps y UserLAnd Cloud no están dirigidas a menores de 13 años, y no recopilamos a sabiendas
datos personales de ellos. Para usar UserLAnd Cloud debes tener edad suficiente para tener tu propia
cuenta de Google donde vives (en algunos países son 16 años). Si crees que un menor nos ha dado
datos personales, contáctanos y los eliminaremos.

## Cambios

Podemos revisar esta política de vez en cuando y publicaremos aquí la versión vigente. Si una
revisión reduce de forma significativa tus derechos, te lo comunicaremos en la app o por correo
electrónico antes de que entre en vigor.

## Contacto

¿Preguntas o inquietudes sobre privacidad? Escribe a
[support@userland.tech](mailto:support@userland.tech) o llama al +1 503 765 6071. UserLAnd Technologies, LLC, 10258 SW 67th
Ave., Tigard, OR 97223, EE. UU. En la UE, el EEE o el Reino Unido, también puedes dirigirte a
nuestro representante, DataRep (ver arriba).
