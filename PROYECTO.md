# Ranking Medios 2026

## Sobre el proyecto
Dashboard HTML interactivo que muestra rankings de inversión publicitaria en programas de TV y medios argentinos. Los datos vienen de un Excel con info mes a mes (Enero, Febrero, Marzo) + Acumulado 2026.

## Archivos
- `index.html` — Dashboard principal
- `data.xlsx` — Excel fuente con los datos originales

## Datos que contiene
- **Ranking de anunciantes** (clientes) con inversión total
- **Ranking de vendedores**
- **Inversión por programa de TV**: A la Barbarrosa, Bienvenidos a Ganar, Corta por Lozano, Cuestión de Peso, Escuela de Cocina, KZO, La Cocina Rebelde, Medios, Polémica en el Bar, The Balls, Gran Hermano, Es mi Sueño, Todo Cocinado
- Febrero, Marzo y Acumulado tienen vista Con/Sin Gran Hermano

## Stack
- HTML/CSS/JS puro (single page)
- Chart.js para gráficos
- Diseño dark mode profesional

## Objetivo
- Se va a hostear online para compartir con el jefe via link
- Se va a ir agregando más información

## Notas
- (acá vamos anotando cambios y pendientes)
- 2026-08: Agregados MAY, JUN y JUL 2026 (ranking clientes/vendedores/programas + Con/Sin GH),
  reconstruidos desde las grillas de facturación (`COSTO MENSUAL` = cant × costo neto por cliente).
  Acumulado 2026 (Ene–Jul, $18.11B) y Evolución actualizados. Tanda de Gran Hermano sin vendedor → TELEFE (como Abril).
  Julio salió de `GRILLA JULIO 2026 30.xlsx` (el archivo completo con grillas); el primer archivo de Julio
  venía incompleto (solo hoja resumen).
- 2026-08-18: `facturacion.html` pasa de "Marzo vs Abril" a 4 meses (Marzo · Abril · Mayo · Junio 2026)
  en TV Aire, Streaming, Cable y Radios. **Mayo y Junio son proyección**, no datos reales:
  Mayo = Abril +10% y Junio = Mayo −25%, aplicado a inversión y cantidades (PNTs / segundos) de cada
  medio; los costos por salida/segundo quedan iguales a Abril. Las columnas de meses proyectados van
  marcadas ("proy.") + banner de aviso arriba. Tablas unificadas en `buildSection()`; se agregó columna
  "Var. Mar→Jun" y buscador por fila. Fix: en Cable el `$/Seg` mostraba "-" (usaba `p.valor`, que no
  existe en esas filas) — ahora usa `abr_costo`.
- 2026-08-18 (2): pestaña "TV Cable" renombrada a **"Canales"** (ahora mezcla cable y aire) y se sumó
  **Julio 2026 con datos reales**, por ahora solo dos canales: TN $3.000M (200.000 seg @ $15.000/seg) y
  CANAL 13 $3.500M (175.000 seg @ $20.000/seg) — segundos calculados como facturación ÷ costo por segundo.
  CANAL 13 es alta nueva en la tabla de Canales (no tiene Mar–Jun; el CANAL 13 de Streaming es otra fila).
  `buildSection()` ahora muestra la columna de un mes solo si algún medio tiene dato (`s/d` si falta) y
  marca el KPI como "(parcial x/y)" cuando el mes está incompleto. Para cargar el resto de Julio: agregar
  `jul_costo`/`jul_cant`/`jul_inv` a cada fila del `DATA`.
- 2026-08-18 (3): en `facturacion.html` **nuestros programas y medios pasan a facturación real de las
  grillas** (fuente: `DATA.<mes>.programs` de `ranking.html`, Mar–Jul 2026): GH, ES MI SUEÑO, CORTA POR
  LOZANO, LA COCINA REBELDE, A LA BARBARROSA, CUESTION DE PESO, TODO COCINADO, BIENVENIDOS A GANAR,
  POLEMICA EN EL BAR y KZO (en Canales) + altas MIX TV y ARRIBA AMERICA. Esas filas llevan badge KUARZO
  y NO usan la proyección +10%/−25%; el resto del mercado (monitor) sigue proyectado y se ve con fondo
  violeta. PNTs de May–Jul derivados del precio efectivo de Abril (grilla da plata, no PNTs); en Canales
  los segundos se recalculan como plata ÷ costo/seg. Última columna pasó a "Var. vs Marzo" (contra el
  último mes con dato de cada fila, con el mes indicado al lado). **Sin dato de grilla 2026:** RCV,
  URBANA PLAY y ESCUELA DE COCINA (siguen proyectados / en cero); el bucket MEDIOS de las grillas no
  tiene fila en este informe.
- 2026-08-18 (4): URBANA PLAY pasa a facturación real de la **hoja FC** (columna INGRESOS) de
  `\\Volumes\comercial\Facturacion\2026\0X- Facturacion <Mes> 2026.xlsx` — la hoja FC es el resumen del mes
  por programa/medio y es la fuente original de los valores Mar/Abr que ya tenía el informe. Urbana:
  Mar $939,4M · Abr $684,5M · May $732,0M · Jun $1.068,3M. Segundos de May/Jun derivados del $/seg efectivo
  de Abril ($4.183). Ojo: **RCV no tiene línea en FC** (sí una hoja RCV propia, cuyo TOTAL da $12,6M/$12,9M/
  $19,3M/$21,7M para Mar–Jun, muy por debajo de los $84M/$160M que muestra el informe). El archivo
  `07- Facturacion Julio 2026.xlsx` de esa carpeta NO tiene hoja FC (solo `Hoja1` con el detalle), así que
  Julio de Urbana quedó sin dato.
- 2026-08-18 (5): **RCV no figura en la hoja FC de ningún mes** (verificado Ene a Jul 2026: la FC lista
  ES MI SUEÑO, LCR, TC, BAG, CORTA, CDP, GEORGINA, GH, PB, ARRIBA AMERICA, KZO, MIXTV, URBANA PLAY y
  SEG+MEDIOS; en la primera solapa "Facturacion" solo aparecen filas `RCV - TANDA` / `RCV - PNT`).
  RCV se toma entonces de su **hoja RCV** (total TANDA + PNT) y los segundos de la columna
  "Total Segundos": Mar $12,6M/20.282s · Abr $12,9M/16.134s · May $19,3M/27.308s · Jun $21,7M/26.072s ·
  Jul $16,3M/43.092s. Antes el informe mostraba $84M/$160M para Mar/Abr (venían del monitor, no de las
  grillas). URBANA PLAY: FC + segundos "Seg. c/ Cargo" de la hoja URBANA; Jul $997,5M.
  **Julio completo está en `/Users/maxiburlet/Desktop/varios/GRILLA JULIO PARA EL CIERRE.xlsx`** (el
  `07- Facturacion Julio 2026.xlsx` de la carpeta comercial solo tiene `Hoja1`, sin FC ni hojas de programa).
  PENDIENTE: la FC y las grillas por programa no coinciden en GH, POLEMICA y BIENVENIDOS (la FC de
  BIENVENIDOS es "segs + tanda"); definir con el usuario cuál manda para el informe.
- 2026-08-18 (6): **Canales May–Jul con segundos reales** de `/Volumes/comercial/canales a hoy.xlsx`
  (hoja "Parte Control": un spot por fila, 01/05 a 31/07/2026, todos "Corte Comercial"; agrupar por
  Vehículo + mes sumando `Dur.Av.`). Inversión = segundos reales × el $/seg promedio que ya tenía cada
  canal. Cubre TN, LN+, C5N, A24, Canal 26, Cinecanal, Discovery, AMC y Magazine. **No cubre** CRONICA ni
  CIMEMAX (no están en el export → siguen proyectados) ni CANAL 13 (es aire; queda con los $3.500M de Julio
  que pasó el usuario). **KZO queda con FC**, NO con el monitor: el parte de control le da 175.127 seg ×
  $627 = $109,8M en Mayo contra $59,4M reales de FC. Validación: TN Mayo = 201.364 seg × $15.000 = **$3,02B**,
  que es exactamente los "3 mil millones" que el usuario había pasado para TN (los había cargado en Julio;
  Julio real da $1,90B con 126.741 seg). La etiqueta "proy." del encabezado ahora sale sola solo si más de
  la mitad de las filas de ese mes siguen proyectadas.
- 2026-08-18 (7): **RCV corregido**: el usuario pasó la facturación total de Radio con Vos —
  May $173.129.278,78 · Jun $176.632.584,61 · Jul $170.584.051,34. Mar/Abr vuelven a la serie original
  ($84,0M / $160,0M). O sea que el total de la hoja RCV de la grilla ($12–22M/mes) es solo la parte que
  factura Kuarzo, NO la facturación de la radio: para este informe NO sirve. Segundos de May–Jul derivados
  del $/seg efectivo de Abril ($1.006).
- 2026-08-18 (8): **MITRE y LA 100 con dato real** pasado por el usuario: AM (Mitre) $6.300M y FM (La 100)
  $5.184M de **enero a junio** — el reparto entre ambas da 54,9% / 45,1%, que confirma el "55 y 45" que
  mencionó. Como el dato es un total de 6 meses y no un mes a mes, se cargó el **promedio mensual plano**:
  Mitre $1.050M/mes (188.544 seg a $5.569) y La 100 $864M/mes (146.242 seg a $5.908), Mar–Jun. Julio queda
  s/d (el dato llega hasta junio). Antes el informe las tenía en $1,2–1,6B/mes (monitor) y con La 100 arriba
  de Mitre; ahora Mitre queda primera, como corresponde al 55/45. Si aparece el desglose mes a mes, cambiar
  el plano por los valores reales.
- 2026-08-18 (9): **Rankings reordenados.** Antes las tablas iban fijas por Abril, así que con 5 meses
  cargados el orden no se correspondía con lo que se ve (ej. Canal 26 debajo de Cinecanal). Ahora
  `buildSection()` ordena por **promedio mensual** (no por total, porque las filas no tienen los mismos
  meses cargados: ordenar por total castigaba a Mitre/La 100, que no tienen Julio). Se agregó columna
  "Prom. mes" (promedio + subtítulo "N meses · total") y **todas las columnas son clickeables para
  reordenar** (`ordenar(cat,key)` + estado en `SORT`); las filas sin dato en la columna elegida van
  siempre al final. Se sacó la columna "Var. Mar→Abr" de la tabla (queda en los KPIs).
- 2026-08-19: **Radios May–Jul con segundos reales** de `radios a hoy.xlsx` (mismo formato "Parte Control"
  que el de canales; vehículos con prefijo AM-/FM-). Inversión = segundos reales × el $/seg de cada emisora.
  Cubre RADIO 10, RIVADAVIA, ASPEN, POP (FM-POP RADIO), VALE y BLUE. **No cubre MEGA ni ROCK AND POP**
  (siguen proyectados y en s/d en Julio) ni MITRE/LA 100 (van con el dato del usuario: $6.300M y $5.184M
  ene–jun). Con esto la solapa Radios queda 10 de 12 emisoras con dato real.
- 2026-08-19 (2): `radios a hoy.xlsx` se generó con **solo 6 vehículos en el filtro** (hoja "Resumen":
  AM-RIVADAVIA, FM-ASPEN, AM-RADIO 10, FM-POP RADIO, FM-VALE, FM-BLUE). **No hay forma de sacar los
  segundos reales de MITRE ni LA 100 de ese archivo**: hay que pedir el export de nuevo agregando
  "RA / AM-MITRE" y "RA / FM-LA 100" (y de paso MEGA y ROCK AND POP, que tampoco están).
  Mientras tanto, las cantidades **derivadas** (calculadas como plata ÷ $/seg o ÷ precio efectivo de Abril,
  no medidas por el monitor) se muestran con **≈** en cursiva: campo `est:[meses]` por fila. Hoy están
  marcadas: los 9 programas Kuarzo de TV (May–Jul), KZO y CANAL 13 en Canales, y MITRE, LA 100 y RCV en Radios.
- 2026-08-19 (3): sacada la solapa **Digital** completa (pestaña, contenedor, `buildDigital()` y su llamada
  en `showContent`). Eran datos sueltos de Febrero 2026 (share de sitios, anunciantes y media mix) que no
  seguían el formato mes a mes del resto del informe. Quedan cuatro solapas: TV Aire, Streaming, Canales y Radios.
- 2026-08-19 (4): la variación ahora es **último mes contra el anterior**, no contra Marzo. Por fila,
  `varTot()` toma los dos últimos meses **con dato de esa fila** (muestra "Jul/Jun", "Jun/May", etc.), así
  las que no tienen Julio comparan Jun contra May en vez de quedar sin dato. En los KPIs quedó una sola
  tarjeta "Var. <mes ant.> → <último>", calculada **solo sobre las filas que tienen los dos meses**
  (indica cuántas son) — si no, Julio parcial contra Junio completo mostraría una caída falsa.
- 2026-08-19 (5): agregado `vercel.json` con `Cache-Control: public, max-age=0, must-revalidate` para todo
  el sitio — sin eso Vercel/el navegador servían la versión vieja después de cada deploy y parecía que los
  cambios no se habían aplicado. Además el encabezado muestra "actualizado dd/mm hh:mm" tomado de
  `document.lastModified`, para poder confirmar de un vistazo si se está viendo la última versión.
- 2026-08-19 (6): alta de **CANAL 9** en Canales con $1.200M de facturación, cargado en **Julio** (mismo
  criterio que CANAL 13, que también es aire y no está en el parte de control). Queda sin `$/seg` ni
  segundos: falta que el usuario pase el valor por segundo para completarlos, igual que hizo con los
  $20.000 de Canal 13.
- 2026-08-19 (7): **LA NACION + recalculada a $6.000/seg** (antes $8.142) en los cinco meses, con los mismos
  segundos. Baja de $4,9B a $4,9B de total... (Mar $852,0M · Abr $878,2M · May $1.272,3M · Jun $997,4M ·
  Jul $856,2M) y cae del 4º al 6º puesto del ranking de Canales. Con esto queda en 3,4% de la tarifa de
  lista del monitor, dentro de la banda de TN/C5N/A24 (2,3–2,8%); antes estaba en 4,7%, que era el desvío
  que se había marcado.
- 2026-08-19 (8): auditadas TODAS nuestras filas contra las grillas: coinciden exacto con la suma por
  programa, salvo **CORTA POR LOZANO y CUESTION DE PESO en Marzo**, que seguían con el número del monitor
  ($471,1M y $159,7M) porque las hojas de programa de Marzo no los tienen. Corregidos con la **hoja FC de
  Marzo**: $377,0M y $149,2M. Ninguna fila nuestra (programas, KZO, Urbana, RCV) se calcula como
  segundos × valor promedio: la plata siempre sale de la grilla o del dato del usuario, y la cantidad se
  deriva de esa plata (por eso va con ≈).
- 2026-08-19 (9): **KZO 100% real** (plata de la hoja FC de cada mes: $46,1M · $45,8M · $59,4M · $58,2M · $72,1M): plata de la grilla y segundos MEDIDOS — Mar/Abr del monitor
  original (70.000 y 75.000) y May–Jul del parte de control de `canales a hoy.xlsx` (175.127 / 137.633 /
  84.638). El $/seg pasa a ser el efectivo real de cada mes ($658, $587, $341, $421, $825) en vez del
  $627 fijo. Se le sacó el marcador `est`.
- 2026-08-19 (10): KZO pasó de la suma de la hoja KZO TANDA a los **INGRESOS de la hoja FC** de cada mes
  (diferencias chicas salvo Julio: $69,8M → $72,1M). Ojo: FC y las hojas de programa siguen sin coincidir
  en GH, POLEMICA y BIENVENIDOS (la línea de FC es "segs + tanda") — esos tres siguen con la suma de la
  grilla por programa; falta que el usuario defina cuál manda.
- 2026-08-19 (11): **TODOS nuestros programas pasan a la hoja FC** (INGRESOS del mes, decisión del usuario),
  dejando de usar la suma de las hojas de programa. Los que cambian: GRAN HERMANO (Mar $1.244,7→$1.265,6M,
  Abr $1.168,6→$1.214,0M, Jul $1.007,8→$1.016,8M), ES MI SUEÑO, TODO COCINADO, POLEMICA (Abr $40,8→$50,8M)
  y sobre todo **BIENVENIDOS A GANAR**, que en FC es "segs + tanda" y sube de ~$60M a ~$120M por mes.
  A LA BARBARROSA sale de la línea **GEORGINA** de la FC. Mapeo de fila→línea FC en el commit.
  Las cantidades estimadas se recalcularon con el nuevo precio efectivo de Abril.
- 2026-08-19 (12): nueva solapa **Información** (`buildInfo()`), pensada para ir acumulando los datos de
  contexto que pasa el usuario. Todo el contenido vive en la constante `INFO` (titulares, mercado, canales,
  radios, notas) — para agregar algo nuevo se toca solo ese objeto. Contiene: caída −10% nominal / −40% real,
  15 de 18 rubros peor que hace un año, situación de laboratorios / consumo masivo / bancos / pauta pública,
  presupuestos reforecasteados; tabla de canales facturación vs prometido (Canal 13 $3.500M vs $5.000M
  prometidos, TN $3.000M vs $4.500M, América $1.500M tanda y $2.300M con PNTs, Canal 9 $1.200M y $2.000M,
  Magazine $50M); Mitre/La 100 ene–jun con el reparto 55/45; y la nota de Telefe con los paquetes del Mundial
  hasta septiembre. El banner de proyección se oculta en esta solapa.
- 2026-08-20: **tablas rearmadas para que se lean mejor.** `buildSection()` ahora tiene **tres vistas**
  conmutables (`VISTA[cat]` + `verVista()`): **Facturación** (todo en millones de $, unidad pareja para poder
  comparar de un vistazo), **Cantidad** (PNTs / segundos) y **Costo unitario** ($ por PNT o por segundo, mes a
  mes — antes había una sola columna `$/seg` con el valor del último mes, que mentía cuando el costo variaba,
  ej. KZO de $658 a $339 a $852). Una métrica por celda, sin sub-líneas. Se agregó **fila TOTAL** al pie
  (en la vista de costo unitario no va: ahí el total es el promedio ponderado). Encabezados fijos con fondo
  sólido (con `rgba` se transparentaban al scrollear), zebra, hover, y **# y nombre fijos al scrollear en
  horizontal** para mobile. Los KPI muestran "parcial · N de M" y la tarjeta de variación va en verde.
- 2026-08-20 (2): **TV Aire con PNTs reales** de `admedia maxi.xlsx` (Parte Control, eltrece + América +
  elnueve, 01/05 a 30/06/2026; los PNT son las filas con Tipo Compra **"En Artistico"**, la tanda es
  "Corte Comercial"). Ojo: la columna "Inversión" de ese archivo es **tarifa bruta** (cientos de veces lo
  real), NO se usa. Método: PNTs medidos × el valor por salida efectivo de Abril de cada programa.
  Actualizados Mayo y Junio de OTRO DIA PERDIDO, LAM, AHORA CAIGO, SQP, BENDITA, INTRUSOS,
  LOS PROFESIONALES y PURO SHOW (dejan de estar proyectados). En **nuestros** programas la facturación
  sigue siendo la de FC y solo se reemplazó la cantidad estimada por la medida (se les cae el ≈ en May/Jun).
  El parte no trae Telefe, así que GH, CORTA POR LOZANO, A LA BARBARROSA y LA PEÑA DE MORFI quedan igual.
  ARRIBA AMERICA aparece con 141 y 172 PNT en May/Jun pero la FC no le tiene facturación esos meses: se dejó
  sin cargar. En TV solo quedan proyectados LA PEÑA DE MORFI y ESCUELA DE COCINA.
- 2026-08-20 (3): **Julio estimado para los programas de terceros.** El parte de control de TV llega al
  30/06, así que Julio se calculó aplicando el **−15,4%** que dieron Junio→Julio nuestros diez programas
  con facturación real de FC (contraste: canales de terceros −23,5%, radios −0,7%). Por fila:
  `jul_cant = round(jun_cant × 0,8461)` y `jul_inv = jul_cant × (jun_inv/jun_cant)`. Alcanza a OTRO DIA
  PERDIDO, LAM, AHORA CAIGO, SQP, BENDITA, INTRUSOS, LOS PROFESIONALES, PURO SHOW y LA PEÑA DE MORFI.
  Se agregó el campo **`proyM`** (lista de meses proyectados por fila) porque hasta ahora lo proyectado se
  marcaba solo por columna (`m.proy`), y Julio no es un mes proyectado para todos. `esReal()` lo contempla
  y el encabezado marca "proy" según la mayoría de las filas con dato de ese mes.
- 2026-08-20 (4): llegó `julio.xlsx` (mismo parte de control, 01/07 a 31/07/2026, eltrece + América +
  elnueve) y **Julio pasa a PNTs medidos**: se borran las estimaciones del punto anterior. Terceros:
  PNTs reales × valor por salida. Nuestros: la plata sigue de FC y la cantidad ahora es medida (se cae el ≈
  en todos los meses). El estimador del −15,4% funcionó bien salvo en LOS PROFESIONALES (164 estimados vs
  245 reales) e INTRUSOS (223 vs 260). ARRIBA AMERICA ya tiene su cantidad de Julio (126 PNT).
  LA PEÑA DE MORFI figura con 0 en el parte porque es Telefe y ese canal no está en el export: queda
  proyectada. En TV solo quedan proyectados LA PEÑA DE MORFI y ESCUELA DE COCINA.
- 2026-08-20 (5): **CANAL 26 pasa de $1.000 a $3.600 el segundo** (dato del usuario), recalculada la
  inversión de los cinco meses con los mismos segundos: sube de $118M a $426M en Marzo y de $167M a $601M
  en Julio. Salta del puesto 9 al 7 de Canales. **OTRO DIA PERDIDO (Pergolini)**: el usuario pasó que Mayo
  facturó **$600M**; con los 146 PNT medidos eso da **$4.109.589 por salida** (se venía usando $3.333.333,
  el `valor` viejo del monitor). Se recalibraron con ese precio los tres meses que salen de PNTs medidos
  (May $600,0M · Jun $550,7M · Jul $505,5M); Marzo y Abril quedan como estaban porque vienen del monitor
  con su propio precio. Pasa a ser el 3er programa de TV.
- 2026-08-20 (6): **+10% de tarifa unitaria desde Junio en todo lo que no es nuestro** (supuesto del
  usuario: los medios deben haber actualizado tarifas a mitad de año). Se recalculó `costo` e `inv` de
  **Junio y Julio** (Julio también: un aumento de tarifa no se revierte al mes siguiente) sobre la tarifa
  efectiva que traía cada fila, con las cantidades intactas. 33 filas: los 9 programas de TV de terceros,
  los 5 de Streaming, 11 canales y 8 radios. **Excluidos**: todo lo `kuarzo` (va con FC) y las filas cuya
  plata es un dato real que pasó el usuario — MITRE, LA 100, CANAL 13 y CANAL 9.
- 2026-08-20 (7): **trazabilidad de los datos.** Nuevo campo `nota` por fila: se muestra como una "i" al
  lado del nombre con el detalle en el tooltip. Puesto en TN, CANAL 13 y CANAL 9 ("cifra informada por el
  canal, no medida por el monitor") y en MITRE y LA 100 ("lineal: la radio pasó el acumulado y se dividió
  por los meses transcurridos"). Además, nueva sección **"De dónde sale cada número"** en la solapa
  Información (`INFO.origen`), con el origen de cada bloque del informe.
- 2026-08-21: **solapa Información rearmada con el informe de CAAM** del 1er semestre 2026
  (https://agenciasdemedios.com.ar/caam-informa-la-inversion-publicitaria-en-medios-de-argentina-del-1-er-semestre-2026/):
  inversión total $1.012.533M (+41% nominal, **+5,6% real**), inflación IPC INDEC **33,5%** interanual a
  junio, volumen físico −1% y cantidad de avisos −6%. Media mix en barras (Digital 50,8% · TV 30,9% ·
  Vía Pública 11,5% · Radio 5,5% · Cine y Gráfica 0,7%) y el desglose de Digital. Nueva sección
  **"El mercado contra nosotros"**: con la inflación oficial del 33,5% nuestra facturación Ene–Jul da
  **−25,1% real** y el copro **−19,5%**, contra un mercado que creció +5,6% real — la diferencia es Digital,
  que se lleva más de la mitad de la torta. **OJO**: el Excel `FC 2025-2026` trae la celda de inflación en
  50% (era el supuesto del usuario); con 33,5% las variaciones reales de esa planilla cambian.
- 2026-08-21 (2): sacada la sección "El mercado contra nosotros" y **rubros rearmado con datos medidos**.
  Se agregó a `INFO` (`avisos`, `gruposRubro`, `topAnunciantes`) el conteo de **avisos emitidos** por rubro
  y por anunciante en eltrece + América + elnueve, Mayo a Julio, sacado de las columnas `Anunciante` y
  `Segmento` de los dos partes de control (`admedia maxi.xlsx` + `julio.xlsx`). Los rubros se arman con un
  mapa de palabras clave sobre el nombre del anunciante (ver scratchpad `rubros_grupos.json`): cubren el
  66% de los avisos. Totales: May 32.059 · Jun 32.691 · Jul 27.578 (**−14%**). Confirma la lectura del
  usuario: bancos −43%, pauta pública −64%, automotrices y energía −52%; laboratorios cae 21% pero sigue
  siendo un tercio de todos los avisos; retail es el único que crece fuerte (+42%).
- 2026-08-21 (3): tanda de cambios pedidos por el usuario:
  · **Se saca la vista "Cantidad"** (PNTs / segundos) de las cuatro solapas: distorsionaba la lectura.
    Quedan **Facturación** y **Costo unitario**. `VISTAS.unit` ahora toma primero `<mes>_costo` y solo
    despeja `inv/cant` si no hay tarifa cargada; el promedio del período pasa a ser el promedio simple de
    las tarifas de los meses con dato (antes era ponderado por cantidad).
  · **Tarifas reales de lo que pagamos al cursar** (la facturación NO se toca, se recalcula la cantidad
    implícita): CANAL 13 $43.000, A 24 $17.000, LA NACION + $14.000, LA 100 $10.000 y MITRE $8.000.
  · **CANAL 9** pasa de $1.200M (solo tanda) a **$2.000M** (tanda + PNTs), que es la cifra completa que
    figuraba en la solapa Información.
  · **MIX TV** se mueve de TV Aire a Canales.
  · Nueva **columna "Observaciones"** en las cuatro tablas: etiqueta corta + tooltip con el origen del dato
    (`obs()` + constante `OBS`; el campo `fuente` en la fila marca 'canal' o 'lineal'). Mismo contenido que
    la sección "De dónde sale cada número" de Información, ahora también fila por fila.
- 2026-08-24: sacado el banner violeta (`proj-note`) que estaba arriba de las solapas con todas las
  aclaraciones de método: quedó redundante desde que cada fila tiene su columna **Observaciones** con el
  origen del dato y la solapa Información tiene la sección "De dónde sale cada número". Se eliminó el div,
  su CSS y la línea de `switchTab` que lo ocultaba en Información.
- 2026-09-29: pestaña **Canales** suma columna **"Rating ago"** al lado del nombre: rating TV Paga agosto 2026,
  Kantar IBOPE Media, lun a dom 7-24 hs (fuente: TotalMedios nota 65039, top 20). Campo `rating` en cada fila de
  `DATA.cable`; los que no están en el top 20 llevan `rating_nd:'top'` (se ve "—") y CANAL 13 / CANAL 9 `rating_nd:'aire'`.
  Mapeo: LA NACION + = LN+, MAGAZINE = Ciudad Magazine, CIMEMAX = Cinemax. KZO, MIX TV, CINECANAL y AMC no figuran.
  Para actualizar el mes: cambiar los `rating`, el texto de `RATING_SRC` y el `card-sub` de cable.
- 2026-09-29 (2): alta **AMERICA** en Canales (pedido del usuario, dato de la solapa Información): `jul_inv` $2.300M
  (tanda + PNTs; $1.500M solo tanda en la nota), `fuente:'canal'`, cargado igual que CANAL 9. Sin costo por segundo.

- 2026-09-29 (3): rating de **KZO (0,10)** y **MIX TV (0,01)** en la columna "Rating ago" — dato que pasó el usuario
  (tabla Rat% lun a dom 7-24 hs, ene–sep 2026). La serie mensual va en `rating_hist` (tooltip de la celda).
  KZO: ene–abr 0,06 · may 0,07 · jun 0,08 · jul 0,08 · ago 0,10 · sep* 0,07. MIX TV: may–ago 0,01 · sep* 0,02.
- 2026-09-29 (4): el usuario pasó el ranking completo de agosto (top 40, aire + cable, Rat% lun a dom 7-24 hs,
  01/08–31/08/2026). Se completaron CANAL 13 = eltrece 3,78 · AMERICA = América TV 1,69 · CANAL 9 = elnueve 1,44 ·
  CINECANAL 0,11. AMC no figura en el top 40 ("—"). Ya no hay filas "aire".
- 2026-09-29 (5): columna de audiencia también en **Radios** ("Share", Kantar IBOPE lun a dom 24 hs, share dentro de
  su banda AM o FM — no comparable entre bandas) y **Streaming** ("Audiencia", Data Trip, top 6). Config por solapa
  en `RATCFG` (encabezado, fuente, formato, textos de "—"). Radios: MITRE 31,99 AM · RADIO 10 15,28 AM ·
  RIVADAVIA 10,15 AM · LA 100 20,8 FM · ASPEN 15,3 · ROCK AND POP 9,8 · MEGA 6,0 · URBANA PLAY 5,7 · POP 3,9;
  RCV/VALE/BLUE fuera del top 10. Streaming: LUZU 79.786 · TELEFE STREAM (=Telefe) 42.805 · BONDI 25.036 ·
  OLGA 23.046; BLENDER/CANAL 13/GELATINA fuera del top 6. Las capturas que pasó el usuario no dicen el mes.
- 2026-10-06: **Agosto y Septiembre 2026 para nuestros programas y medios** (los de terceros quedan s/d hasta que
  lleguen el parte de control y los monitores de Ago/Sep). Plata = INGRESOS de la hoja FC de
  `~/Downloads/08 - AYR CIERRE Agosto 2026.xlsx` (versión del 07/09; la de `08 - CIERRE` del 01/09 tenía PODEMOS
  HABLAR en $205,3M, el AYR y la columna AGOSTO de la grilla de Septiembre dicen $268,2M) y de
  `~/Downloads/GRILLA SEPTIEMBRE 2026 28.xlsx` (14:04; la "Copia ... CIERRE OK" de las 13:57 tiene LCR $157,2M y
  CDP $153,7M en vez de $160,4M / $157,3M). **Alta PODEMOS HABLAR** (Telefe, línea PH de la FC): Ago $268,2M · Sep $330,0M.
  Cantidades (todas con ≈ hasta que llegue el control): EMS, LCR, CDP, TC, BAG, PB, ARRIBA AMERICA y PODEMOS HABLAR =
  columna **Q** de su hoja de grilla (validado contra Julio medido: EMS 158=158, CDP 182 vs 183, TC 232 vs 234; desvía
  en BAG 157 vs 141, PB 97 vs 118 y ARRA 49 vs 126). GH, CORTA y BARBARROSA = plata ÷ precio efectivo de Julio (la Q de
  la grilla de GH no son PNTs: Julio da 140 contra 307). KZO = plata ÷ $/seg de Julio ($852); la columna Seg. de la
  hoja KZO TANDA da ~41–54 mil contra 85 mil medidos. URBANA: segundos reales "Seg. c/ Cargo" (Ago 129.941 · Sep 147.694).
  RCV: Sep $145.251.510 de `INFORME RCV SEPTIEMBRE.xlsx` (hoja VENTAS GRAL); **Agosto RCV sin dato**. MIX TV solo plata.
  OJO: la columna JULIO de la FC de Septiembre no coincide con el cierre de Julio cargado (GH $1.080,5M vs $1.016,8M,
  BARBARROSA $238,8M vs $209,0M, BAG $119,9M vs $111,1M, EMS $438,0M vs $434,6M, CORTA $365,2M vs $361,2M): Julio no se tocó.
- 2026-10-06 (2): **Julio actualizado con la columna JULIO de la FC de Septiembre** (pedido del usuario): GH $1.080,5M,
  BARBARROSA $238,8M, BAG $119,9M, EMS $438,0M, CORTA $365,2M; Ago/Sep de GH/CORTA/BARBARROSA recalculadas con el nuevo
  precio de Julio. **RCV = línea AFAKOT** al pie de la hoja FC (es Radio con Vos): Jul $171,9M · Ago $154,5M · Sep $149,6M
  (antes Jul $170,6M y Sep $145,3M de los informes de la radio). Segundos ≈ plata ÷ $1.006.
- 2026-10-06 (3): **ranking.html suma AGO y SEP 2026** (clientes, vendedores, programas, Con/Sin GH) reconstruidos desde las
  grillas por programa (`COSTO MENSUAL`; MEDIOS = `TOTAL`) de `08 - AYR CIERRE Agosto 2026.xlsx` y `GRILLA SEPTIEMBRE 2026 28.xlsx`.
  Totales: Ago $2.879,6M (sin GH $2.175,3M) · Sep $2.880,8M (sin GH $2.306,2M). Acumulado Ene–Sep $23.965M. Nuevo programa
  **PODEMOS HABLAR** (hoja PH). Cantons a monto facturado al cliente: Ago con la hoja Facturacion (TOTAL CLIENTE, $121,9M);
  Sep con la misma tarifa al cliente de Agosto porque la hoja Facturacion de Septiembre está vacía. Clientes nuevos con
  vendedor dominante no-canal en `SELLER_MAP`. GPBA / "GOBIERNO DE LA PROVINCIA" quedan como GOBIERNO PCIA. BS. AS. (no se
  suman a GCBA); SIMPLICITY → FARMACITY. Evolución y top-10 de clientes extendidos a Septiembre.
  Validación del método: Julio reconstruido de `GRILLA JULIO PARA EL CIERRE.xlsx` da $2.949M contra $2.975M publicado (el
  publicado salió de otra versión de la grilla + Cantons facturado). Scripts en el scratchpad de la sesión (build_month.py,
  norm.py, merge.py, patch_ranking.py) — se pierden; el método está acá.
- 2026-10-06 (4): **Canales y Radios Ago/Sep con segundos medidos** del monitor Ibope (`~/Downloads/informe_tv_ago_sept_11926.xlsx`
  y `informe_tv_ago_sept_11928.xlsx` — el segundo es de RADIO aunque se llame "tv"; indicador **Segundos**, columnas por vehículo).
  OJO: los informes 11918/11920/11922/11924 traen **Pesos** (tarifa bruta), no sirven. Al sumar hay que saltear las filas
  con "TOTAL" y, en TV, las filas sin Tipo de Compra (son subtotales); radio cierra exacto contra TOTAL GENERAL. En Canales
  se toma solo **Corte Comercial**. Inversión = segundos × la tarifa de Julio (o Junio si no había Julio).
  Septiembre es **preliminar** (dato final del monitor hasta 31/08). Nuevos medidos: CRONICA, CIMEMAX, MEGA y ROCK AND POP
  (antes proyectados). KZO: plata FC, segundos medidos (Ago 52.913 · Sep 83.651), sale el ≈. LN+ y A24 suben ~2,5× sus
  segundos contra Julio (el export de Julio era otro). **Sin tocar**: MITRE y LA 100 (lineal del dato de la radio; con sus
  segundos medidos × tarifa darían ~2× lo informado), CANAL 13 / CANAL 9 / AMERICA (cifra del canal, solo Julio), Urbana y
  RCV (FC), MIX TV, Streaming (el monitor da segundos, no PNTs, y solo Agosto) y los programas de TV Aire (el informe no
  abre por programa: hace falta el parte de control con Programa + Tipo de Compra "En Artistico").
- 2026-10-06 (5): pedido del usuario: **CANAL 13, CANAL 9 y AMERICA** Ago = Jul +5% y Sep = Ago +3% (C13 $3.675M/$3.785M ·
  C9 $2.100M/$2.163M · América $2.415M/$2.487M), marcados como proyectados. **A 24 y LA NACION +** no pueden facturar más
  que TN ("algo está mal" en el monitor de Ago/Sep, que les da ~2,5× los segundos de Julio): se estiman con los segundos de
  Julio × la variación promedio medida de TN, C5N y Canal 26 (Ago +11,4%, Sep +15,5%). A24 $1.253M/$1.448M, LN+ $1.049M/$1.213M.
  Nueva fuente `estim` en `OBS` ("Estimado Ago/Sep") con nota por fila.
- 2026-10-06 (6): **regla del usuario: usar SIEMPRE la última grilla del mes (la del 30 o 31)**, que está en
  `/Volumes/comercial/Grilla/` (una por día; la del último día hábil = cierre; coincide con
  `/Volumes/comercial/Facturacion/2026/0X - Facturacion <Mes> 2026.xlsx`). Septiembre pasa de la grilla del 28 a
  `GRILLA SEPTIEMBRE 2026 30.xlsx`: **Urbana $901,3M** (antes $666,0M; 153.046 seg c/cargo), Corta $354,7M, Barbarrosa $184,9M,
  BAG $101,8M, LCR $159,1M, TC $79,4M, CDP $156,6M, PB $69,0M, KZO $69,0M, MIX TV $21,2M, AFAKOT $151,8M.
  **RCV = AFAKOT en todos los meses** (Mar $84,2M · Abr $157,7M · May $173,8M · Jun $175,4M), antes Mar/Abr venían del
  monitor y May/Jun del dato de la radio. Mar–Jun del resto ya coincidían con la última grilla de cada mes. Jul y Ago quedan
  con los valores corregidos posteriores (cierre/AyR), que son los que figuran en las columnas JULIO/AGOSTO de la grilla
  del 30/09. ranking.html: Septiembre rearmado con la grilla del 30 (total $2.964,1M, acumulado Ene–Sep $24.048,7M).
- 2026-10-06 (7): **TV Aire Ago/Sep con PNTs medidos** del parte de control `~/Downloads/Control 20261006122051.xlsx` (01–31/08)
  y `Control 20261006123819.xlsx` (01–30/09): America, eltrece, elnueve **y TELEFE** (primera vez que el export trae Telefe).
  PNT = filas con Tipo Compra "En Artistico", agrupando variantes de nombre por regex (ES MI SUEÑO + SEGUNDA TEMP/ETAPA,
  SALVESE QUIEN PUEDA (T)+(SAB M), INTRUSOS + ESPECIAL, GRAN HERMANO II./GALA/LA NOCHE/GRAN FINAL, LA PEÑA DE MORFI I/II,
  "PH PODEMOS HABLAR" I/II). Terceros: PNTs × valor por salida de Julio (OTRO DIA PERDIDO Ago $547,0M / Sep $605,8M, LAM
  $272,3M/$305,2M, etc.); LA PEÑA DE MORFI deja de estar proyectada. Nuestros: plata FC, cantidad medida (sale el ≈ en Ago/Sep,
  incluidos GH, CORTA, BARBARROSA y PODEMOS HABLAR). Sin dato: ESCUELA DE COCINA (no figura en el parte).
- 2026-10-06 (8): alta **TELEFE** en Canales: **$11.000M de tanda + PNTs, informado por el canal**, cargado en **Septiembre**
  (`fuente:'canal'`, sin $/seg ni rating: nuevo `rating_nd:'sd'`). También en la tabla de canales de Información
  (`INFO.canales`) y en "De dónde sale cada número". Corregido el texto de origen de RCV (ahora AFAKOT).
- 2026-10-08: **Streaming Septiembre**: BLENDER **$60M (todo pauta pública)** y BONDI **$50M**, informados por el
  streaming (dato del usuario), cargados en `sep_inv` con `fuente:'canal'` y nota. Sin PNTs ni $/PNT. El resto de
  Streaming sigue s/d en Jul–Sep (el KPI de Septiembre queda "parcial 2/7").
- 2026-10-23: pedido del usuario: **MITRE y LA 100 Jul–Sep = mismo valor que Junio** ($1.050M / $864M, misma tarifa y
  segundos, marcados ≈; sigue `fuente:'lineal'`). Alta **LA FABRICA PODCAST** en Streaming: **$350M informado**, cargado en
  Septiembre (`fuente:'canal'`, como Blender/Bondi). Nueva solapa **Namings** (`NAMINGS` + `buildNamings()`), montos en
  dólares informados: Changomás (River, Mas Monumental) **US$ 5M** y Movistar Arena **US$ 4M** — no se pasaron a pesos ni se
  dijo el período. Subtítulo del encabezado pasa a "Marzo a Septiembre 2026".
- 2026-12-03: **Noviembre 2026** (preliminar) sobre la carga de Octubre del 13/11 (se respetan sus ajustes: Intrusos, RCV,
  Cinecanal/Cinemax −35%, canales informados). Nuestros: plata de la hoja FC de `GRILLA NOVIEMBRE 2026 30.xlsx`
  (EMS $639,9M, LCR $211,6M, TC $102,3M, BAG $126,8M, Corta $416,5M, CDP $96,4M, Barbarrosa $263,5M, PH $284,7M,
  PB $58,4M, Arriba América $3,25M, KZO $90,1M, MIX TV $30,3M, AFAKOT/RCV $139,2M). **NOW pasa a fila propia en Radios** y
  Urbana se reexpresa Jul–Nov sin NOW con las columnas de la grilla del 30/11 (Urbana Nov = "urb hoy" $838,2M, NOW Nov $51,6M).
  Terceros desde AdInsight (informes "TV aire programa x tipo aviso" y "Pay TV y Radio por vehiculo" con Nov agregado):
  TV aire = PNTs (no-Film) de Nov × valor por salida de Octubre; canales y radios = segundos de Oct × (Nov/Oct del informe)
  × tarifa de Oct; LN+ y A24 = Oct × variación promedio de TN, C5N y Canal 26 (−9,4%). Telefe, Canal 13, Canal 9, América,
  Mitre y La 100: Nov = Oct (estimado). Streaming sin dato.
- 2026-12-03 (2): **OTRO DIA PERDIDO −25% en el valor por PNT** (pedido del usuario: quedaba muy arriba de Es Mi Sueño, no es
  real): $4.520.548 → **$3.390.411** por salida en Jun–Nov, mismas cantidades (Oct $481,4M, Nov $525,5M). Mayo sigue $600M informado.
- 2026-12-03 (3): **MAGAZINE con facturación real** de la planilla por holding y mes de emisión (pasada por el usuario; copia en
  el scratchpad `mag/b.xlsx`): Mar $30,9M · Abr $30,5M · May $46,3M · Jun $40,5M · Jul $39,9M · Ago $42,3M · Sep $48,1M ·
  Oct $51,9M · Nov $38,6M. Segundos sin cambio (Nov = monitoreo AdInsight `magazine_13508.xlsx`, 99.059 seg Film), el $/seg
  sale de facturado ÷ segundos. Nuevo `DETALLE` + `verDetalle()`: el nombre MAGAZINE es clickeable y abre un panel con lo
  facturado por cliente Ene–Nov y el $ x segundo de cada cliente en Noviembre. Para sumar otro medio, agregar su clave en `DETALLE`.
- 2026-12-16: pedido del usuario: **TELEFE = PNTs + tanda, abierto: PNTs $4.300M + tanda $6.700M** (total $11.000M sin cambio,
  Sep–Nov). Nuevo campo `sub` en DATA (etiqueta roja `.sub-tag` bajo el nombre); nota de la fila actualizada; en
  `INFO.canales` Telefe pasa a tanda 6.700 / total 11.000.
- 2026-12-16 (2): pedido del usuario: el resto de Canales es **solo tanda, sin PNTs** → etiqueta gris "Solo tanda (sin PNTs)"
  (`sub` + `.sub-tag.gris`) en todas las filas menos TELEFE (PNTs+tanda), CANAL 9 y AMERICA (sus notas dicen tanda + PNTs:
  C9 $2.000M con $1.200M de tanda, América $2.300M con $1.500M de tanda) — consultado al usuario.
- 2026-12-16 (3): el usuario confirma que **CANAL 9 y AMERICA están cargados solo con tanda** → también "Solo tanda (sin PNTs)"
  y nota corregida (antes decía tanda + PNTs). Queda solo TELEFE con PNTs + tanda. `INFO.canales` (cifras originales
  informadas por los canales) sin tocar.
- 2026-12-16 (4): **Streaming Jul–Nov estimado = PNTs × tarifa** (pedido del usuario: estimar cómo vienen facturando y cuánto
  facturan hoy). PNTs: promedio Mar–Abr (monitor) movido con el **índice de PNTs medidos de terceros en TV aire** (Jun=100:
  Mar 95 · Abr 81 · Jul 92 · Ago 94 · Sep 97 · Oct 103 · Nov 105). Tarifa = $ por PNT de Abril +10% (regla de Junio). BONDI,
  BLENDER y LA FABRICA anclados en su Septiembre informado (Sep plata real, resto con el índice); La Fábrica con tarifa
  supuesta = Telefe Stream ($2,2M). May/Jun sin tocar (proyección original). GELATINA sin dato. Fuente `estream` en `OBS`,
  Jul–Nov en `proyM`. Nuevo bloque `buildStreamEst()` en la solapa Streaming: Nov ≈ **$3.599M** (1.538 PNTs, $2,3M prom.),
  +21% Abr→Nov sin La Fábrica. Ojo: Bondi y Blender informaron bastante menos que lo que daba el monitor → los grandes
  podrían estar sobreestimados. Script: scratchpad `stream_est.py`.
- 2026-12-16 (5): pedido del usuario: **tarifa promedio por PNT de LUZU $3,8M y OLGA $3,1M** (primero 3,4M/2,3M, corregido enseguida) en Jul–Nov (mismos PNTs; Mar–Jun
  sin tocar). Luzu Nov $2.041M, Olga Nov $1.073M; total streaming Nov ≈ $4.336M, +49,1% Abr→Nov sin La Fábrica.
- 2026-12-16 (6): pedido del usuario: **Anunciantes por Plataforma sin mes** (se sacó la columna Mes, el "Mayo & Junio" del
  título, el KPI Periodo y el conteo por mes). Los registros repetidos entre meses (mismo programa + anunciante + formato) se
  muestran una sola vez (`ADVU`): 212 → 180. `ADV_STREAMING` sigue guardando el mes.
