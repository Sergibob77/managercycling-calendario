# Generador de calendario ManagerCycling

Programa para Windows que prepara el calendario de una temporada de ManagerCycling a partir del calendario de la UCI y del calendario de la temporada anterior. Da el fichero listo para subir a la web en **Administración → Temporada → Calendario**.

No hace falta instalar nada: es un solo `.exe`. No necesita internet ni cuentas. Los ficheros que uses no salen de tu ordenador.

## Descargar

1. Entra en **Releases** (a la derecha en esta página) y abre la última versión.
2. Descarga `GeneradorCalendario.exe`.
3. Opcional: comprueba que no se ha alterado. En PowerShell: `Get-FileHash GeneradorCalendario.exe`. El resultado debe coincidir con el del fichero `GeneradorCalendario.exe.sha256` de la misma versión.

El programa no está firmado. La primera vez, Windows puede mostrar «Windows protegió su PC». Pulsa **Más información** y luego **Ejecutar de todas formas**.

## Qué necesitas

| Fichero | De dónde sale | ¿Obligatorio? |
| --- | --- | --- |
| Calendario UCI | El que se exporta desde el calendario de la web de la UCI (`UCICompetitions_….xls` o `.xlsx`). Vale tal cual, aunque las fechas vengan como texto. Sirven los dos formatos: el antiguo (cabecera en la fila 1) y el de diciembre de 2026 (título «ROA - AAAA» arriba y cabecera más abajo). Del listado solo se usan las pruebas de hombres élite y sub-23 (categorías ME y MU) de un día o por etapas (clases 1.x y 2.x), y solo las de la temporada. Las femeninas, júnior, criteriums (CRT, CRTP), campeonatos nacionales UCI (CN) y las del año anterior se ignoran. | Sí |
| Calendario de la temporada anterior | El `.xlsx` que se subió a la web el año anterior (columnas `id_prueba, nombre_foro, nombre, pais, tipo, categoria, inicio, final, imagen_url, dias`). | Sí |
| Ids de la temporada anterior | El `Calendario_MC_AAAA_ids.json` que dio el generador el año anterior. Hace que cada prueba conserve su número. | Muy recomendable |
| Decisiones | Tu propio `decisiones-AAAA.json`, si ya empezaste y quieres seguir. | No |
| Tabla de puntos | Ya va incluida. Solo hace falta si ha cambiado la puntuación. | No |

## Cómo se usa

Haz doble clic en `GeneradorCalendario.exe`. Se abre una ventana negra y, después, el navegador con el generador. **No cierres la ventana negra** mientras trabajas: es el programa. Si el navegador no se abre, copia la dirección que muestra la ventana negra.

### 1 · Ficheros

Carga el calendario UCI y el de la temporada anterior. Si tienes los ids y tus decisiones, cárgalos también. Aquí puedes cambiar el máximo de pruebas por día (4) y el umbral de los avisos de parecido (0,6).

### 2 · Enlaces

El generador une cada prueba UCI con la del año anterior por su nombre. Aquí decides lo que no puede decidir solo:

- **Enlaces probables**: pruebas que parecen la misma con otro nombre. Pulsa «Es la misma» o «Son distintas». También salen las que la UCI ha renombrado del todo: misma fecha (un año después, ±3 días), mismo país y misma clase, aunque el nombre no se parezca (en 2027, Trofeo Calvià → Trofeo Llucmajor). Llevan la nota «misma fecha, país y clase». La prueba conserva su número y toma el nombre UCI.
- **Sin decidir**: pruebas del año anterior que no están en el calendario UCI. Para cada una: **Añadir** (con fecha y días de carrera), **No se corre** o **Pendiente** (con el motivo).
- **Nuevas**: pruebas UCI sin pareja. Si es una del año anterior con otro nombre, elígela y pulsa «Enlazar».
- **Stand-by**: pruebas UCI 1.2 y 2.2 que no se disputaron el año anterior. «Recuperar» las mete en el calendario.
- **Descartadas y pendientes**: «Deshacer» devuelve la prueba a «sin decidir».

### 3 · Mes a mes

Cada día con sus pruebas. En rojo, los días con más de 4. «2×.2U» marca dos pruebas .2U el mismo día. Pulsa una prueba para:

- **moverla** N días respecto a su fecha UCI (negativo = antes);
- cambiar su **tipo y categoría** o su **país**;
- pasarla a **stand-by**, o marcar que **no se corre** este año.

**Proponer traslados** busca los cambios que dejan el mes en el máximo moviendo **el menor número de días en total**. Las .Pro y WT nunca se mueven, y una .2U nunca cae sobre otra .2U. Puedes aplicar todos los cambios propuestos o solo los que marques.

**Buscar hueco** encuentra N días seguidos con como mucho K pruebas (y, si quieres, sin ninguna .2U), los más cercanos a una fecha. Con una prueba elegida, pulsa un hueco para moverla allí.

### 4 · Generar

- El generador revisa el calendario **con las mismas reglas que la web**: nombres únicos, fechas dentro del año, días de carrera correctos y que cada tipo y categoría dé puntos. Si sale «Listo para subir», la web lo aceptará.
- Si falta la bandera de un país nuevo, añádela con su número de la colección de biciciclismo (`bandera-N.png`; India = 92).
- Si una prueba nueva es WorldTour (`1.UWT`, `2.UWT`), dale su nivel (WT1, WT2 o WT3) en «Tipo y categoría».
- La comparativa muestra pruebas y días de carrera por mes frente al año anterior.
- **Convertir pruebas .2 en .1 (opcional).** Si este año salen menos días de carrera que el anterior, abre «Convertir pruebas .2 en .1». Verás cuántos días faltan, en total y por mes, y la lista de pruebas que se pueden convertir. Son las UCI 1.2 y 2.2 que están en stand-by por no haberse corrido el año anterior; las .2U nunca. Al convertirla, una 1.2 pasa a 1.1 y una 2.2 a 2.1.
  - **Fecha propuesta.** Para cada prueba se buscan las fechas a ± 14 días de su fecha UCI (se puede cambiar en «Mover como mucho ± N días»). Gana la que tiene menos pruebas ya puestas esos días; a igualdad, la que menos se mueve. Nunca deja un día por encima del máximo ni sale del año. Si no hay ninguna, la prueba sale sin marcar y al final.
  - La tabla muestra la fecha UCI y la propuesta, cada una con las pruebas que ya hay cada día (por ejemplo 2·3·3·4·4 → 0·1·2·3·3), cuántos días se mueve (puedes cambiarlo) y el país.
  - Primero salen las que caben, luego las que caen en meses con menos días y luego las que van a días más vacíos.
  - Marca las que quieras y verás al momento cuántos días faltan o sobran.
  - «Proponer hasta igualar» las marca por ti, en ese orden, hasta que no falten días. Cada fecha se elige contando las que ya ha marcado. Se salta las que no tienen bandera («Falta la bandera de ECU»: añádela antes en «banderas»). Las .2U, .Pro y WT no se tocan.
  - Desmarca las que no quieras y pulsa «Convertir las marcadas». Cada conversión queda en las decisiones (`convertidas`), y su traslado en `traslados`. «Deshacer» quita las dos cosas y la prueba vuelve a stand-by en su fecha UCI.
  - Si no tocas nada, no se convierte ninguna.

Descarga los cuatro ficheros:

| Fichero | Para qué |
| --- | --- |
| `Calendario_MC_AAAA_web.xlsx` | Subirlo a la web. |
| `Calendario_MC_AAAA.xlsx` | Borrador para revisar: calendario, pruebas por día, stand-by, descartadas y pendientes. |
| `Calendario_MC_AAAA_ids.json` | **Guárdalo.** El año que viene mantiene los números de carrera. |
| `decisiones-AAAA.json` | **Guárdalo.** Con él se repite este mismo calendario o se sigue otro día. |

Para salir, pulsa «Cerrar el generador» o cierra la ventana negra.

## Reglas que aplica

- Como mucho **4 pruebas por día** (se puede cambiar).
- Las pruebas UCI **1.2 y 2.2 no disputadas** el año anterior quedan en **stand-by**. Una prueba que ya se corrió no va a stand-by aunque la UCI la baje a 1.2.
- Las **.Pro y WorldTour no se mueven**. Si las mueves a mano, avisa.
- **Nunca dos .2U el mismo día**: avisa, y las propuestas no lo provocan.
- Los **Campeonatos nacionales** pasan a la misma semana del año siguiente (364 días después: mismo día de la semana).
- Cada nombre vale como **nombre de archivo de Windows**: `/`, `:`, `*`, `?`, `"`, `<`, `>`, `|` y `` pasan a `-`; «p/b» pasa a «pb»; sin punto final. Δ, & y los acentos se quedan.
- Cada prueba lleva el **nombre del listado UCI**. La que era U25 conserva esa marca, aunque la UCI la llame U23. Los Nacionales y las pruebas añadidas a mano, que no están en el listado, conservan su nombre.
- Cada prueba conserva el **país y la bandera** del año anterior. Los países UCI se traducen a los de ManagerCycling: SUI→SWI, CHN→CHI, ROU→ROM, TPE→TWN, MRI→MUS.
- Si una prueba no corría todos los días de su periodo (días de descanso), conserva sus **días de carrera**.

## El fichero de decisiones

Es un JSON que puedes abrir con el Bloc de notas. El generador lo escribe por ti; solo hace falta tocarlo a mano en casos raros.

```json
{
  "formato": 1,
  "temporada": 2027,
  "anterior": 2026,
  "ajustes": { "maximoPorDia": 4, "umbralParecido": 0.6, "ventanaConversion": 14 },
  "renombres": { "Nombre UCI": "Nombre del año anterior", "Nombre UCI|1.2U": "Nombre del año anterior U25" },
  "enlacesRechazados": ["Nombre UCI que no es la del año anterior"],
  "traslados": { "Nombre en el calendario": -1 },
  "altas": [{ "prueba": "Nombre del año anterior", "inicio": "2027-03-03", "dias": 4 }],
  "descartadas": ["Nombre del año anterior"],
  "pendientes": { "Nombre del año anterior": "motivo" },
  "standbyManual": { "Nombre UCI": "motivo" },
  "fueraDeStandby": ["Nombre UCI"],
  "convertidas": ["Nombre UCI de una 1.2 o 2.2 en stand-by"],
  "tipos": { "Nombre del año anterior": { "tipo": "1", "categoria": "1" } },
  "paises": { "Nombre del año anterior": "FRA" },
  "paisesUciMc": { "SUI": "SWI", "CHN": "CHI", "ROU": "ROM", "TPE": "TWN", "MRI": "MUS" },
  "banderas": { "IND": 92 }
}
```

- `|1.2U` (o la clase que sea) separa dos pruebas UCI con el mismo nombre.
- `traslados`: días respecto a la fecha UCI (o a la fecha de alta). Negativo = antes.
- `altas`: `dias` solo si cambian los días de carrera. Si el listado UCI trae después esa misma prueba, manda la UCI (su fecha) y el generador avisa de que el alta sobra.
- `convertidas`: solo aparece si has convertido alguna prueba. Si se mueve, su traslado va en `traslados` con el nombre UCI.
- `ventanaConversion`: los días que se puede mover una prueba convertida (0 a 60). Solo aparece si no es 14.

## Ejemplo: la temporada 2027

El calendario 2027 se hizo con este proceso sobre el listado UCI del 18/12/2026: 28 renombres, 45 traslados, 10 altas, 19 descartadas y 10 pruebas .2 convertidas en .1. El resultado son 291 carreras y 711 días de carrera (los mismos que en 2026), sin ningún error en la revisión de la web. Con esos mismos ficheros, el generador da exactamente el calendario subido y los mismos números de carrera:

- Trofeo Calvià pasa a llamarse **Trofeo Llucmajor** (misma fecha, país y clase) y conserva el número 33.
- **1000 Hills Classic** (1.1, Ruanda) es nueva en el listado y entra sola con el 282.
- Lloyds Tour of Britain Men sale del listado UCI, ya sin alta.
- Las diez conversiones, del 283 al 292, en el orden en que se eligieron: Tour of Samsun (+2 días), De HIVE Slag om Woensdrecht (+1), Memoriał Andrzeja Trochanowskiego, Tour of Mauritius Men (+6), À travers les Hautes Fagnes, Gran Premio Ezio Del Rosso (−2), La Classique Puisaye Forterre (+1), Flèche Ardennaise (−2), Memorial Polese (−4) y Ronde van de Achterhoek.
- Presidential Cycling Tour of Turkiye sigue en su fecha UCI (las .Pro y WT no se mueven).

### Qué guardar para 2028

Para empezar la temporada 2028 hacen falta dos ficheros de 2027:

| Fichero | Para qué |
| --- | --- |
| `Calendario_MC_2027_web_711.xlsx` | El calendario subido a la web: es el «Calendario de la temporada anterior». |
| `Calendario_MC_2027_ids.json` | Los números de carrera de 2027: así cada prueba conserva el suyo en 2028. |

Con ellos y el listado UCI 2028 se empieza de cero. `decisiones-2027.json` solo sirve para repetir 2027.

## Modo consola (para repetir un calendario)

```powershell
.\GeneradorCalendario.exe --uci UCICompetitions_2027.xls --anterior Calendario_MC_2026_web.xlsx --decisiones decisiones-2027.json --ids Calendario_MC_2026_ids.json --salida resultado
```

Escribe los cuatro ficheros en la carpeta `resultado`. Termina con error si el calendario no pasaría la revisión de la web. `--ayuda` muestra todas las opciones.

## Problemas frecuentes

- **«El archivo es un Excel antiguo»**: el fichero es un `.xls` de verdad. Ábrelo en Excel y guárdalo como `.xlsx`.
- **«Falta la columna …»**: el calendario UCI no tiene esa cabecera. Debe tener Date From, Date To, Name, Country, Category y Class (Calendar es opcional).
- **«No hay ninguna fila con la columna «Date From»»**: el fichero no es el listado de la UCI, o le han quitado la cabecera.
- **«… no está en el calendario 2026»**: un nombre del fichero de decisiones no existe en el calendario anterior. Revisa cómo está escrito.
- **La página dice «Sesión no válida»**: usa la dirección completa que muestra la ventana negra (lleva `?t=…`).
