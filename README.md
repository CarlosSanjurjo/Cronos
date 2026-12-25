# Cronos · colección privada de relojes

Una app privada para inventariar la colección de relojes y aprender de relojería: cada reloj fotografiado con lupa, con su ficha, su historia y con qué combina, más una enciclopedia de marcas, modelos legendarios, glosario, historia y cuidados. Sin precios.

## Dónde se guarda cada cosa (privacidad)

- **Fotos y fichas**: solo en una carpeta del Google Drive del dueño, «Vitrina de relojes», con una subcarpeta por reloj. Dentro hay un archivo `vitrina-relojes.json` con las fichas.
- **La app** (`index.html`) es una página sin servidor y sin base de datos. No guarda nada en el móvil: las fotos se descargan de Drive al entrar, viven en memoria y se borran al salir.
- **Quién la ve**: solo quien tenga la carpeta compartida en Drive **y** esté apuntado como usuario de prueba en Google (paso 1). Aunque alguien encuentre la dirección de la página, ve una pantalla de entrada vacía: el código no contiene ni una foto ni un dato.
- **Cierre automático**: se cierra sola tras 10 minutos sin usarla (se cambia en `AUTO_LOCK_MIN`). Al cambiar de app se difumina, para que no se vea en la vista de apps abiertas. El candado de arriba la cierra al momento.
- **Página blindada**: una política de seguridad (CSP) impide que la página hable con cualquier sitio que no sea Google Drive y Wikipedia, y le dice a los buscadores que no la indexen.
- **Internet**: el botón «Buscar información» envía a Wikipedia solo la marca y el modelo, nunca fotos ni datos personales.
- **Lo más importante**: la seguridad real es la de la cuenta de Google. Activa la **verificación en dos pasos** en la cuenta de tu padre (y en la de cualquiera con acceso). No actives nunca «Cualquier persona con el enlace» en la carpeta.

## Ponerla en marcha (una sola vez, unos 15 minutos)

### 1. Pedir a Google un «ID de cliente»

1. Entra en <https://console.cloud.google.com/> y crea un proyecto llamado «Vitrina».
2. *APIs y servicios* › *Biblioteca* › **Google Drive API** › *Habilitar*.
3. *Pantalla de consentimiento de OAuth* (o *Google Auth Platform*):
   - Tipo: **Externo**. Nombre: «Vitrina». Tu correo como contacto.
   - Permisos: `drive.readonly` y `drive.file`.
   - **Usuarios de prueba**: añade solo el Gmail de tu padre y de quien él quiera. Nadie más podrá entrar. Deja la app en estado «Prueba».
4. *Credenciales* › *Crear credenciales* › *ID de cliente de OAuth* › **Aplicación web**. En *Orígenes de JavaScript autorizados* pon la dirección del paso 2 (por ejemplo `https://carlossanjurjo.github.io`).
5. Copia el ID (termina en `.apps.googleusercontent.com`) y pégalo al principio de `index.html`:

   ```js
   const GOOGLE_CLIENT_ID = '1234-abcd.apps.googleusercontent.com';
   ```

Google avisará de que «la app no está verificada». Es normal en una app privada: *Continuar*.

> Se puede reutilizar el mismo proyecto de Google de la galería familiar: basta con añadir el origen nuevo y los usuarios de prueba.

### 2. Colgar la página

Necesita una dirección `https` (la cámara solo funciona así). Con GitHub Pages, igual que la bodega:

1. Crea un repositorio (solo contiene el código, ningún dato de la colección), por ejemplo `vitrina`, y sube `index.html`, `enciclopedia.js`, `manifest.webmanifest`, `icon-192.png` e `icon-512.png`.
2. *Settings* › *Pages* › rama `main` › *Save*. Queda en `https://TU_USUARIO.github.io/vitrina/`.

### 3. Primera entrada y dar acceso

1. Tu padre entra con su cuenta y acepta crear la vitrina: se crea la carpeta «Vitrina de relojes» en **su** Drive, así los relojes son suyos.
2. Para dar acceso a alguien: compartir esa carpeta en Drive como **Lector** y añadir su Gmail como usuario de prueba (paso 1). Para quitarlo, dejar de compartir.
3. En el móvil: Compartir › *Añadir a pantalla de inicio*. Queda como una app con su icono.

Solo quien creó la vitrina puede añadir y editar relojes; los lectores la ven.

## Uso

- **Escanear** (botón dorado): la app guía en dos pasos con un círculo en pantalla: la esfera y la trasera. En cada paso, «Máxima calidad» abre la cámara normal del iPhone para sacar la foto a toda resolución. Después, marca, modelo y año; lo demás es opcional.
- **Se rellena solo**: en cuanto hay foto de la esfera, la app lee en el propio móvil el color de la esfera, el metal de la caja y el color y tipo de correa. Al escribir marca, modelo y año, propone el estilo, el movimiento y las funciones a partir de la ficha base de los modelos conocidos, de pistas del nombre (Chrono, GMT, Diver, Date…) y de la edad (vintage). Si hay conflicto, manda lo que se ve en la foto. Todo lo propuesto lleva un punto dorado y un resumen arriba, y se cambia con un toque. No se envía nada a ningún servidor ni a ninguna IA.
- **Más calidad**: «Añadir fotos de la galería» acepta fotos hechas con la cámara normal del móvil (más resolución para la lupa). Se encuadran arrastrando y pellizcando, con giro, luz y contraste.
- **Ver un reloj**: arrastrar para girarlo, doble toque o pellizco para la lupa (carga la foto a máxima resolución), miniaturas para la esfera, trasera y detalles.
- **Inventario**: la colección entera en lista (por marca, año o últimos añadidos), recuentos por marca, época y movimiento, y «Fichas por completar», que dice qué le falta a cada reloj (trasera, referencia, nº de serie…). Desde ahí se guarda en PDF o se descarga para Excel.
- **Aprender**: enciclopedia con 42 marcas (fundación, fundador, momentos clave, modelos legendarios y curiosidades), 36 modelos icónicos, 80 términos explicados (del rotor al tourbillon), la historia de la relojería de 1510 a hoy, consejos de cuidado y curiosidades. Tiene buscador, y la ficha de cada reloj de la colección enlaza con su marca y, si lo es, con su modelo legendario. En la vitrina sale una curiosidad distinta cada día. El contenido está en `enciclopedia.js` y se puede ampliar.
- **Combinar**: eliges ocasión, color de ropa o zapatos, y ordena los relojes de mejor a peor combinación, con el porqué.
- **Ficha**: texto automático («Omega De Ville automático de 1968… Tiene 58 años»), su historia, con qué combina, texto de Wikipedia, ficha técnica, con qué combina y aviso de revisión si hace más de 5 años del último mantenimiento.
- **PDF** (icono de impresora o pestaña Inventario): lista con foto, referencia y número de serie, útil para el seguro o en caso de robo.
- **Demostración**: en la pantalla de entrada, con relojes dibujados y sin cuenta de Google. No se guarda nada.

## Para más adelante

- Precios y valor de la colección (dejado fuera a propósito).
- Recordatorio de revisión por correo.

## Fotos en PNG

La foto completa de cada reloj se guarda en Drive en **PNG** (sin pérdida, ideal para la lupa). Además se guarda una copia ligera en JPEG para que la vitrina cargue rápido en el móvil.

## Entrar desde el icono del iPhone

Al abrir la app desde el icono de la pantalla de inicio, la entrada con Google se hace en la misma ventana. Para que funcione, en Google Cloud › Credenciales › el cliente OAuth › «URIs de redirección autorizados» tiene que estar `https://carlossanjurjo.github.io/Cronos/`.
