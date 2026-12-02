---
# Documento interno: Jekyll no lo publica (sin esto, GitHub Pages serviría el .md tal cual).
published: false
---

# FreshTrack: guía es «caducidad o consumo preferente», producto a producto · 2026-12-02

**Hecho por:** `growth-marketing` (M4). **Alcance:** solo texto. Maqueta `web-dev`; `<head>`, sitemap, JSON-LD e
índice `guias/` los pone `seo-indexing`. **Encargo:** orden del dueño del 2026-12-02.

## 0. Por qué esta página, y por qué con este enfoque

| Dato | Valor | Fuente y fecha |
|---|---|---|
| Cabecera «caducidad o consumo preferente» | Primera página: Comunidad de Madrid, ACSA (Generalitat), EFSA, AESAN (vídeo y página), Mercadona, BBVA y un curso de manipulador. **Vista de IA arriba.** Imposible para nosotros por la cabecera. | Chrome del dueño, `hl=es&gl=es`, 2026-12-02 |
| Cola larga que Google autocompleta | «yogures / huevos / kéfir / burrata / mantequilla / leche / cerveza / salmón ahumado **caducidad o consumo preferente**» | `suggestqueries.google.com`, `hl=es&gl=es`, 2026-12-02 |
| «yogur caducidad o consumo preferente» | Primera página **sin ningún organismo público**: una academia de nutrición, Eroski (2), Facebook, YouTube, una cooperativa, Danone, La Razón | Chrome, 2026-12-02 |
| Preguntas que enseña Google | «¿Cuánto tiempo se puede consumir un producto con consumo preferente?», «¿Cuánto duran los huevos después de la fecha de consumo preferente?», «¿Es seguro comer yogur vencido sin abrir?» | ídem |
| FreshTrack en Google | La web ya tiene impresiones en guías es (posición 44,8 la de comida cocinada) e indexa sus páginas nuevas | Search Console, 3 meses, 2026-12-02 |

**El enfoque:** no competir por la definición (la dan cinco organismos), sino por la pregunta de detrás: *«¿y este
producto concreto qué lleva y qué hago con él?»*. Cada producto de la cola larga, con su respuesta y su fuente. Lo que
casi nadie dice y la norma sí: **la etiqueta decide, no el tipo de producto** (dos yogures pueden llevar fechas distintas).

## 1. Ficha para `web-dev` y `seo-indexing`

| Campo | Valor |
|---|---|
| Ruta | `guias/caducidad-o-consumo-preferente.html` + entrada en `guias/index.html` |
| Esqueleto | El de `guias/cuanto-dura-comida-cocinada-nevera.html` (migas, kicker, `h1`, lead, byline, índice, `h2 id=`, tabla `.table-wrap`, `p.fine`, `.cta`, descargo) |
| `<title>` (≤ 60) | `Caducidad o consumo preferente: qué lleva cada producto` (55) |
| `description` (≤ 155) | `Yogur, huevos, leche, cerveza, salmón ahumado: qué fecha lleva cada uno, qué dice la ley y qué hacer cuando ha pasado. Con la letra de la norma.` (146) |
| Enlaces a la tienda | `https://apps.apple.com/es/app/id6791699550?pt=126402967&ct=web-es-guia-fechas[-nav|-pie]&mt=8` |
| Enlace interno desde | `guias/index.html`, la guía de comida cocinada (§«Por qué el olor no sirve», frase sobre «fecha de caducidad») y la del congelador |
| `hreflang` | Ninguno de momento (solo es) |

## 2. Texto

**Migas:** FreshTrack › Guías › Caducidad o consumo preferente
**Kicker:** Guía

# Caducidad o consumo preferente: qué lleva cada producto y qué hacer cuando pasa la fecha

*Lead:* Dos fechas que no son lo mismo, la frase exacta que las distingue en el envase y, producto a producto
(yogur, huevos, leche, cerveza, embutido, salmón ahumado…), qué suele llevar cada uno y qué dice la norma.

### La respuesta corta

- **Fecha de caducidad = seguridad.** Pasada esa fecha, el alimento ya no se considera seguro. No se come.
- **Consumo preferente = calidad.** Hasta esa fecha, el fabricante garantiza sabor, textura y aroma. Después, según la
  AESAN, «el alimento sigue siendo seguro para el consumo pero puede empezar a perder sabor y textura», siempre que el
  envase esté intacto y se haya guardado como dice la etiqueta.

No depende del producto, sino de lo que ponga la etiqueta de *ese* envase. Por eso lo primero es leer la frase, no la fecha.

### Cómo distinguirlas en el envase: la frase exacta

Las dos fórmulas están fijadas por el Reglamento (UE) 1169/2011 (anexo X) y no se pueden cambiar:

| Lo que pone el envase | Qué es | Cómo viene la fecha |
|---|---|---|
| **«Fecha de caducidad: …»** | Caducidad | Siempre día y mes (y a veces año), en cada porción envasada, junto con cómo conservarlo |
| **«Consumir preferentemente antes del …»** | Consumo preferente | Con día: «antes del 12/03» |
| **«Consumir preferentemente antes del fin de …»** | Consumo preferente | Sin día: «antes del fin de 03/2027» o «del fin de 2028» |

Y cuánto se precisa la fecha depende de lo que dura el producto:

- Dura **menos de 3 meses**: basta con día y mes.
- Entre **3 y 18 meses**: basta con mes y año.
- Más de **18 meses**: basta con el año.

Si ves solo mes y año, es consumo preferente y vale hasta el último día de ese mes. (Así lo hace también FreshTrack
cuando lee una etiqueta que solo trae mes y año.)

*Fine:* Fuente: Reglamento (UE) n.º 1169/2011, artículo 24 y anexo X (DOUE L 304, 22-11-2011).

### Qué alimentos llevan cada fecha

La caducidad es para los alimentos «microbiológicamente muy perecederos y que por ello puedan suponer un peligro
inmediato para la salud humana» (artículo 24). En la práctica, según la AESAN:

- **Caducidad:** alimentos muy perecederos, como **carne y pescado frescos**.
- **Consumo preferente:** **congelados, harina, legumbres, arroz, pasta, galletas, conservas, aceite o miel**, entre otros.

Y hay alimentos que **no necesitan llevar ninguna fecha** (anexo X, punto 1.d):

- fruta y verdura fresca **sin pelar ni cortar** (sí la llevan las ensaladas en bolsa y los brotes);
- vino, cava, vermut y sidras de fruta;
- bebidas de **10 % de alcohol o más**;
- pan y bollería que se comen en el día;
- vinagre, sal de cocina, azúcar sólido, caramelos de solo azúcar y chicle.

### Producto a producto

Lo que más se busca, con lo que dice la norma o la fuente. Donde la norma deja elegir al fabricante, lo decimos: en
esos casos manda tu envase.

| Producto | Qué fecha lleva | De dónde sale |
|---|---|---|
| **Yogur** | **La que elija el fabricante.** Desde 2013 la ley española ya no le obliga a poner caducidad ni a venderlo en 28 días: por eso puedes encontrar yogures con una fecha o con la otra. Mira el tuyo. | Real Decreto 271/2014, preámbulo (recoge la derogación del RD 176/2013) |
| **Huevos** | **Consumo preferente**, como máximo **28 días desde la puesta**, y deben llegar al consumidor dentro de esos 28 días. | AESAN, *Huevos y ovoproductos* |
| **Leche, kéfir, mantequilla, quesos frescos, burrata** | **La que elija el fabricante** según el producto: el criterio de la norma es si es «muy perecedero», y eso lo valora él. Lee la frase en cada envase, también entre dos leches de la misma marca. | Reglamento 1169/2011, art. 24 (el criterio es «muy perecedero»), y RD 271/2014 (el fabricante «determina el tipo de fecha») |
| **Carne y pescado frescos** | **Caducidad**. | AESAN |
| **Salmón ahumado, embutido loncheado, platos preparados refrigerados** | **La que elija el fabricante**; si pone «fecha de caducidad», no se come después aunque huela bien. | Reglamento 1169/2011, art. 24 |
| **Cerveza** | **Consumo preferente** obligatorio: la exención es solo para bebidas de 10 % o más, y casi ninguna cerveza llega. Las que pasen de 10 % pueden no llevar fecha. | Reglamento 1169/2011, anexo X 1.d |
| **Vino** | **Ninguna fecha obligatoria.** | Reglamento 1169/2011, anexo X 1.d |
| **Pasta, arroz, legumbres, harina, galletas, conservas, aceite, miel** | **Consumo preferente**. | AESAN |
| **Congelados** | **Consumo preferente**. La carne, los preparados cárnicos y el pescado sin transformar congelados llevan además «fecha de congelación». | AESAN; Reglamento 1169/2011, anexo III punto 6 y anexo X punto 3 |
| **Fruta y verdura fresca sin cortar** | **Ninguna fecha obligatoria.** Las ensaladas en bolsa, sí. | Reglamento 1169/2011, anexo X 1.d |

*Fine:* Fuentes consultadas el 2 de diciembre de 2026: AESAN, *¿Sabes la diferencia entre la fecha de consumo preferente
y la fecha de caducidad?* (16-10-2024) y *Huevos y ovoproductos*; Reglamento (UE) 1169/2011 (copia del DOUE en boe.es);
Real Decreto 271/2014 (BOE-A-2014-4515).

### Ha pasado la fecha de consumo preferente: qué hacer

Ninguna fuente oficial da un número de días «extra» por producto, y no vamos a inventarlo. Lo que sí se puede hacer:

1. **Mira el envase:** cerrado, sin hinchar, sin óxido ni golpes en las latas.
2. **Mira cómo se ha guardado:** si la etiqueta decía «conservar en frío» y ha estado en la nevera, bien; si ha pasado
   horas fuera, no.
3. **Ábrelo, mira y huele.** En consumo preferente, esto sí tiene sentido: lo que se pierde es calidad, y eso se ve y se
   huele. (En caducidad no: las bacterias que enferman no se huelen.)
4. **Prueba un poco.** Si sabe a rancio, a cartón o está seco, ya no está bueno, aunque no sea peligroso.

Los secos y las conservas aguantan mucho mejor que lo refrigerado. Un yogur de consumo preferente pasado unos días,
cerrado y en la nevera, no es lo mismo que uno abierto hace una semana.

### Ha pasado la fecha de caducidad: qué hacer

No se come. Lo único que se puede hacer es **antes**: según la AESAN, «antes de que los alimentos caduquen se pueden
congelar en casa y así alargar su conservación». Congélalo el día que veas que no llegas, no el último.

### Y una vez abierto, ninguna de las dos vale

Las dos fechas son para el envase **cerrado** y guardado como indica. Abierto, manda la otra frase de la etiqueta,
del tipo «una vez abierto, consumir en 3 días». La AESAN pide seguir siempre las instrucciones de conservación y,
una vez abierto, las de consumo.

### ¿Se puede vender algo con la fecha cerca?

Sí, y la Ley 1/2025 de prevención de las pérdidas y el desperdicio alimentario lo anima: entre las medidas voluntarias
para las tiendas está «incentivar la venta de productos con la fecha de consumo preferente o de caducidad próxima»
(artículo 12.2.c). Las estanterías de «fecha corta» con descuento son eso. Lo que no cambia: un producto con la
caducidad pasada no se vende.

*Fine:* Fuente: Ley 1/2025, de 1 de abril (BOE-A-2025-6597), texto consolidado, consultado el 2 de diciembre de 2026.

### A mano, o con FreshTrack

Lo que hace tirar comida no es confundir las dos fechas: es no verlas a tiempo. Funciona igual de bien la costumbre de
poner delante lo que antes caduca y repasar la nevera cada pocos días.

Si prefieres que te avisen, para eso hicimos FreshTrack: escaneas el código de barras al guardar la compra, la app lee
la fecha de la etiqueta con la cámara (también las que solo traen mes y año) y te avisa una vez al día de lo que caduca
esta semana. Si tienes varias unidades con fechas distintas, se gasta primero la que antes vence. Es gratis, sin
anuncios ni cuenta, y es nuestra.

**[CTA, insignia App Store]** Descargar FreshTrack en el App Store

*Fine (descargo):* Esta guía resume la norma y las recomendaciones oficiales; no sustituye la fecha ni las instrucciones
de tu envase. Ante la duda, no lo consumas. FreshTrack guarda una sola fecha por producto y no distingue si es de
caducidad o de consumo preferente: lee la etiqueta.

## 3. Fuentes (enlazar cada una donde se cita)

| Fuente | URL | Leída |
|---|---|---|
| AESAN, diferencia entre fechas (16-10-2024) | https://www.aesan.gob.es/es/actualidad/actualidad-noticias/fechas | 2026-12-02, texto completo |
| AESAN, Huevos y ovoproductos | https://aesan.gob.es/seguridad-alimentaria/higiene-alimentos/huevos-ovoproductos | 2026-12-02 |
| Reglamento (UE) 1169/2011, DOUE L 304 (copia en BOE) | https://www.boe.es/doue/2011/304/L00018-00063.pdf | 2026-12-02, art. 24 y anexo X leídos |
| Real Decreto 271/2014, yogur | https://www.boe.es/buscar/act.php?id=BOE-A-2014-4515 | 2026-12-02, preámbulo |
| Ley 1/2025, desperdicio alimentario | https://www.boe.es/eli/es/l/2025/04/01/1/con | 2026-12-02, art. 12 y 14 |

EUR-Lex devuelve 202 sin cuerpo a `curl`: por eso la copia del DOUE en boe.es. Enlazar esa.

## 4. Lo que he comprobado en el producto para no prometer de más

- La app lee las dos fórmulas («CADUCIDAD», «CONSUMIR PREFERENTEMENTE», «BEST BEFORE», «USE BY»…):
  `FreshTrack/Services/LabelDateParser.swift:90-91`.
- Con solo mes y año toma el último día del mes: `LabelDateParser.swift:527-531`.
- **No guarda el tipo de fecha** (no hay campo para ello en el modelo): de ahí la última frase del descargo. Si
  `product-manager` quiere distinguirlas algún día, esta guía es el argumento; no es mío decidirlo.
- Avisos «una vez al día», multipacks y «se gasta primero lo que antes vence»: ficha es de la App Store, 2026-12-02.

## 5. Cómo se mide y cuándo se revisa

- Indexación a los 7 días (inspección de URL).
- Search Console a las 4 y 8 semanas, filtro de página `caducidad-o-consumo-preferente`: ¿entra por la cola larga
  (yogur, huevos, cerveza) aunque no por la cabecera? Ese es el éxito esperable.
- Punto de parada: < 20 impresiones a las 8 semanas → no se hacen versiones de/fr/it (en esos países las fórmulas son
  otras: «zu verbrauchen bis / mindestens haltbar bis», «à consommer jusqu'au / de préférence avant»).
- Descargas: ASC → Campaigns, `ct=web-es-guia-fechas*`.
