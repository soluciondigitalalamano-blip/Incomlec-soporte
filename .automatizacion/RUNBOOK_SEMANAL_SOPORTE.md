# Runbook · Informe Semanal de Soporte · INCOMELEC

Operación real. **Una sola corrida por semana: martes 12:52 (hora de
Bogotá).** No hay franjas de respaldo: si esa corrida no encuentra el
insumo, nadie más lo recoge, así que avisa en vez de callarse.

El reloj de la máquina está en UTC. Saca la hora local con
`TZ=America/Bogota date '+%Y-%m-%dT%H:%M'` y nunca escribas en el informe
una hora que quede en el futuro.

---

## Paso 0 · Salidas tempranas

Busca en Gmail un correo **del dominio `incomelec.com`**, con **«Informe de
soporte» en el asunto** y un **PDF adjunto**.

Consulta sugerida: `from:incomelec.com subject:(informe soporte) has:attachment newer_than:10d`

El adjunto se llama `<DDMMAAAA> INFORME SOPORTE.pdf`. **Los separadores
varían**: pueden ser espacios o guiones bajos. No descartes un PDF por eso;
lo que importa son los ocho dígitos iniciales, que son la fecha del corte en
formato DDMMAAAA.

- **No llegó** → **avisa**: di que el informe de esta semana no llegó y que
  hay que reclamarlo y correrlo a mano. No publiques, no envíes el correo,
  no toques la Bitácora y no programes reintentos. (Antes esta salida era
  en silencio porque venían más franjas detrás; ya no las hay.)
- **Llegó, pero su corte ya está publicado** en `semana.corte` de
  `SOPORTE SEMANAL/index.html` → termina en silencio. Es el caso de que
  alguien lo haya publicado a mano.
- **Su corte es anterior al publicado** → no publiques y avisa. Nunca
  retrocedas el corte.

## Paso 1 · Descargar y renderizar

Baja el adjunto a una carpeta nueva y vacía. Renderiza las nueve páginas:

```
pdftoppm -png -r 110 informe.pdf pag
```

Lee cada página **como imagen**. El texto extraído de un PDF de Power BI
sale desordenado y mezcla columnas: no transcribas desde ahí.

## Paso 2 · Validar que el PDF viene completo  ⚠️ OBLIGATORIO

Lee en cada página la tarjeta **Max Fecha Datos** (o el segmentador de mes,
donde no haya tarjeta) y compárala con el corte del nombre del archivo.

Esto no es teórico: **el 18-nov-2026 la página 1 (TICKETS ABIERTOS) vino
congelada en 10/11/2026 07:00**, con cifras idénticas a las de la semana
anterior, mientras el resto del PDF sí traía el corte nuevo.

Si alguna página no corresponde al corte:

- no transcribas esa sección, deja publicados los valores anteriores;
- sigue con las demás páginas;
- nombra en la notificación final qué páginas venían viejas.

Nunca publiques como dato nuevo una cifra repetida de la semana anterior.

## La plantilla ya está parametrizada

Los textos de la página —encabezado, pie, títulos, insights, la etiqueta
del eje— se derivan de `DATA.semana` y de los propios valores mediante las
constantes `CORTE`, `CORTE_DM`, `CORTE_DIA`, `MES_AL`, `MES_AL_C` y `RANGO`.
**No escribas la fecha a mano en ninguna parte.** Si al revisar encuentras
una fecha literal en el código de presentación, conviértela en derivada en
vez de editarla.

Lo mismo con los textos de reaperturas y de mantenimientos: dependen de
`DATA.reabiertos` y `DATA.mantenimientos`, no de constantes.

### Los dos cortes  ⚠️ revísalo cada semana

El informe maneja **dos** fechas de corte, porque el export puede traer la
página de tickets abiertos desfasada:

| Campo | Qué rotula |
|---|---|
| `DATA.semana.corte` | todo lo demás: flujo, SLA, ANS, clientes, compromisos |
| `DATA.semana.corteAbiertos` | backlog, tickets abiertos por área y por cliente, antigüedad |

De ahí salen `CORTE` / `CORTE_DM` y `CORTE_AB` / `CORTE_AB_DM`.

**Qué hacer cada semana**, según lo que diga la tarjeta *Max Fecha Datos*
de la página «INFORME TICKETS ABIERTOS» (Paso 2):

- Si corresponde al corte nuevo: transcribe esas secciones y pon
  `corteAbiertos` **igual** a `corte`.
- Si viene desfasada: no transcribas esas secciones y **deja
  `corteAbiertos` con la fecha que indique la tarjeta**, no con la del
  corte nuevo. Nunca lo dejes con el valor de la semana pasada por
  descuido: si no lo tocas, la página seguirá afirmando una fecha falsa.

Si el export deja de traer el desfase, `corteAbiertos` queda igual a
`corte` y la distinción desaparece sola de la pantalla.

## Paso 3 · Transcribir

Sigue `MAPA_PDF_A_DATA.md`, que dice qué página alimenta cada sección. No
inventes correspondencias que no estén ahí.

**Ubica cada sección por el título de la página, nunca por su número.** El
número de páginas cambia de un export a otro: el del 10-nov trajo diez y el
del 18-nov, nueve. Si un título no aparece esta semana, deja publicados los
valores anteriores de esa sección y dilo en la notificación.

Edita **solo** el bloque `const DATA = { … }` de
`SOPORTE SEMANAL/index.html`, incluidos `semana.label`, `semana.corte` y
`semana.hora`. Nada más de ese archivo.

## Paso 4 · Verificar  ⚠️ OBLIGATORIO, antes del commit

No improvises comprobaciones. Ejecuta el script del repositorio, **con los
cambios todavía sin commitear** para que pueda compararlos con lo publicado:

```
python3 .automatizacion/verificar.py
```

Comprueba treinta y pico de cosas en tres bloques: que los totales cuadren
entre sí (SLA, prioridad, áreas, mantenimientos, ANS, reaperturas,
informes), que las series tengan los meses que deben y los porcentajes
estén en rango, y que los meses ya cerrados no se hayan movido respecto a
la versión publicada.

- **Sale con código 0** → se puede publicar.
- **Sale con código 1** → hay un FALLA. **No publiques**, no envíes el
  correo, no toques la Bitácora: avisa con la salida del script.
- **AVISO** no detiene la publicación, pero sí exige que vuelvas al PDF y
  confirmes ese punto a ojo antes de seguir. El más importante: si cambia
  un mes ya cerrado (enero a octubre), casi siempre es una lectura
  equivocada, no un cambio real del dato.

Pega la salida completa del script en la notificación final. Es la prueba
de que la transcripción se revisó.

## Paso 5 · Fecha del portal

En el `index.html` **raíz**, dentro de `window.PORTAL`, actualiza el campo
`actualizado` del informe con `id: 'semanal'` a la fecha y hora del corte,
en formato `AAAA-MM-DDTHH:MM`. Es lo que hace que la tarjeta del portal deje
de decir «Por actualizar».

## Paso 6 · Publicar

Commit y push a `main`. Cloudflare Pages despliega solo el proyecto
`incomelec-soporte`.

El despliegue de Cloudflare tarda entre uno y cuatro minutos desde el
push. Espera y vuelve a consultar con un parámetro distinto en la URL
(`?v=<algo>`) para no leer la copia en caché; no des por fallido el
despliegue antes de cinco minutos. Comprueba que
`https://incomelec-soporte.pages.dev/SOPORTE%20SEMANAL/` responda y muestre
el corte nuevo. Esa es la URL a la que apunta el botón del correo. **Si no
sirve todavía el contenido nuevo, no envíes el correo**: avisa que el
despliegue no llegó.

**No poder comprobarlo cuenta como despliegue fallido.** El 26-nov-2026 el
proxy de salida rechazó `incomelec-soporte.pages.dev` con 403 («host no
permitido») y WebFetch se quedó esperando una aprobación que nadie podía
dar en una corrida automática. En ese caso tampoco se envía el correo ni se
toca la Bitácora: se avisa nombrando el motivo exacto, para que se arregle
el permiso del dominio en Configuración › Capacidades de la cuenta.

## Paso 7 · Correo al área de soporte

Solo si el Paso 6 terminó bien. Sale por **Resend**, nunca por Gmail: el
conector de Gmail reescribe las direcciones y borra las imágenes externas.

Con `mcp__Resend__send-email`:

- `from`: `LIDATO <operaciones@lidato.site>`
- `to`: `["diego.munoz@incomelec.com", "Linda.Silva@incomelec.com", "vanessa.patino@incomelec.com"]`
- `subject`: `Actualización informe soporte`
- `html`: el contenido de `correo-aviso.html`, **tal cual, sin reemplazar nada**
- `text`: el contenido de `correo-aviso.txt`, también tal cual. Es
  obligatorio junto al html; no lo omitas.
- `attachments`: **ninguno**. Esta plantilla trae el logo y el icono como
  imágenes remotas (`src` a raw.githubusercontent.com), no como adjuntos
  `cid:`. No le agregues adjuntos ni conviertas las imágenes a `cid:`.

La plantilla no lleva fecha ni marcadores: no hay `{{FECHA_CORTE}}` que
sustituir. No le agregues la fecha del corte al cuerpo ni al asunto.

No toques el enlace del botón ni lo envuelvas en nada: Resend lo entrega
intacto y el cliente entra con un solo clic.

Después de enviar, con el `id` que devuelve llama a `mcp__Resend__get-email`
y comprueba en el HTML enviado que aparezca
`href="https://incomelec-soporte.pages.dev/"` sin `google.com/url`. Reporta
el resultado en una línea.

Si Resend falla, avisa el error y **no reintentes por Gmail**.

## Paso 8 · Bitácora en Notion

Solo si el correo salió. Base `LIDATO QUEST · Bitácora`
(`collection://4204c6f8-c23f-8158-bae8-000bdfbb3f41`).

Fila: `Registro` exactamente
`INCOMELEC · Informe Semanal de Soporte · <YYYY-MM>` (hoy es la N.º 47). Si
no existe la fila del ciclo, **no la crees** y no inventes el `Total`:
avisa que falta.

### El contador va por entrega, no por día de trabajo  ⚠️

El `Total` del ciclo son los **viernes del mes**: el compromiso con el
cliente es semanal, con fecha el viernes. Lo que se cuenta es la entrega,
no el día en que el agente la publicó.

Por eso la pregunta no es «¿ya marqué hoy?» sino **«¿ya está contada la
entrega que cubre este informe?»**:

1. Calcula la **entrega que cubre el corte**: el viernes de la semana a la
   que pertenece `DATA.semana.corte`. Un corte del miércoles 18-nov cubre
   la entrega del viernes 20-nov.
2. Mira el campo `Fecha` de la fila: guarda la **última entrega contada**,
   no la última vez que corrió el agente.
3. Si `Fecha` es igual o posterior a esa entrega, **ya está contada: no
   toques nada**.
4. Si es anterior o está vacía, marca: `Hecho` = el valor leído **más 1**,
   `date:Fecha:start` = la **fecha de la entrega** (el viernes), no la de
   hoy, y `date:Fecha:is_datetime` = 0.

Comparar contra «hoy» o contra «la semana en curso» es incorrecto y hace
doble conteo: publicar el lunes 24 un informe con corte del 18 cubre la
entrega del viernes 20, no la del 27.

- Si el nuevo `Hecho` iguala a `Total`: `Estado` = `Entregado a tiempo`.
  Si queda por debajo: `Estado` = `Parcial`. Si lo superaría: no escribas
  nada y avisa.
- No cambies ninguna otra propiedad.
- Si `Fecha` está vacía pero el campo `Detalle` dice que ya hay entregas
  contadas, **no marques**: avisa, porque la fila no tiene todavía la
  referencia que necesita el candado y marcar podría duplicar.

Al terminar, relee la fila y di en una línea qué pasó: `contador 3 → 4,
entrega del 27 nov` o `la entrega del 20 nov ya estaba contada, no se tocó`.

Si Notion falla, el correo ya salió y eso no se deshace: avisa que falta
marcar la entrega y no reintentes en bucle.

## Si algo falla

Transcripción, reconciliación o push fallidos: avisa el error con detalle,
**no envíes el correo** y **no escribas en la Bitácora**.
