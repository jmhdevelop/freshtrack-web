---
# Documento interno: Jekyll no lo publica (sin esto, GitHub Pages serviría el .md tal cual).
published: false
---

# FreshTrack: guía pt-BR «quanto tempo dura a comida na geladeira» · 2026-12-02

**Hecho por:** `growth-marketing` (M4). **Alcance:** solo texto. Maqueta `web-dev`; `<head>`, `hreflang`, sitemap,
JSON-LD e índice `pt/guias/` los pone `seo-indexing`. **Encargo:** orden del dueño del 2026-12-02 (marketing que se pueda
mejorar; objetivo 1.000 descargas por app el 31-03).

> **El portugués no lo ha revisado un nativo.** Es una adaptación de la guía española publicada
> (`guias/cuanto-dura-comida-cocinada-nevera.html`), con las fuentes españolas cambiadas por fuentes brasileñas.

## 0. Por qué esta página

| Dato | Valor | Fuente y fecha |
|---|---|---|
| La web en pt | Solo portada, soporte y privacidad. **Cero guías en portugués.** | `ls pt/`, 2026-12-02 |
| `/pt/` en Google | 12 impresiones, 1 clic, posición 5,5 (la portada pt ya posiciona sin contenido) | Search Console, últimos 3 meses, leído 2026-12-02 |
| Brasil en Google | 13 impresiones, 1 clic | ídem |
| Demanda del tema | Las guías de comida cocinada son lo único con consultas reales en la web: es (14+4+1 impr.), it (pasta/carne cotta), de (Eintopf, Gemüse, Gulasch) | ídem |
| Competencia en Google BR | «quanto tempo dura comida na geladeira»: CNN Brasil, Assaí, foodtosave, Terra, O Globo, receiteria; **ningún organismo público** en la primera página. Respuesta de IA arriba. | Chrome del dueño, `hl=pt-BR&gl=br`, 2026-12-02 |
| Preguntas que Google enseña | «Pode comer comida de 5 dias na geladeira?», «Quantos dias comida pronta pode ficar na geladeira?», «Posso comer arroz de 3 dias?», «Qual a validade do arroz depois de cozido?» | ídem |
| Ficha | «FreshTrack: validade e NFC», publicada en BR y PT (`lookup?id=6791699550&country=br`, resultCount 1) | 2026-12-02 |
| Descargas BR | 3 primeras descargas en noviembre (PT 1) | hub M2, `asc_detalle`, tipos `1*`, 01-11 → 30-11 |

**El hueco:** en BR la primera página es prensa y supermercados que se contradicen (3 días, 5 días), sin tabla por plato
y sin explicar por qué no coinciden. Lo que la guía española ya hace.

## 1. Ficha para `web-dev` y `seo-indexing`

| Campo | Valor |
|---|---|
| Ruta | `pt/guias/quanto-tempo-dura-comida-na-geladeira.html` + `pt/guias/index.html` (índice con esta guía) |
| Esqueleto | El de `guias/cuanto-dura-comida-cocinada-nevera.html`, sección a sección, con la misma tabla |
| `lang` | `pt-BR` (como `pt/index.html`) |
| `hreflang` | Añadir `pt-BR` a las cinco versiones de esa guía (es, en, de, fr, it) y viceversa |
| `<title>` (≤ 60) | `Quanto tempo dura a comida na geladeira: prato a prato` (53) |
| `description` (≤ 155) | `Arroz, feijão, carne, massa: quantos dias cada prato dura na geladeira segundo a FDA e a FSA, o que diz a Vigilância Sanitária e quando congelar.` (147) |
| Enlaces a la tienda | `https://apps.apple.com/br/app/id6791699550?pt=126402967&ct=web-pt-guia-geladeira[-nav|-pie]&mt=8` (constante `PT` de `_scripts/appstore-enlaces.py`) |
| Enlace interno desde | `pt/index.html` (bloque o pie «Guias») y `pt/suporte.html` |
| Fecha visible | Publicada el día que salga, por SOFTAPP SOLUTIONS LLC |

## 2. Texto (pt-BR)

**Migas:** FreshTrack › Guias › Comida na geladeira
**Kicker:** Guia

# Quanto tempo dura a comida na geladeira: prato a prato e segundo quem

*Lead:* Cada prato do pote, um por um: o que dizem a FDA dos EUA e a FSA britânica, o que diz a Vigilância Sanitária
de São Paulo, onde elas não batem e quantos dias o FreshTrack sugere em cada caso.

### Resposta curta

A comida pronta dura na geladeira **de 1 a 4 dias**, dependendo de quem você pergunta:

- **FSA (Reino Unido):** sobras em até **48 horas**. Arroz, em até **24 horas**.
- **FDA (EUA):** sobras em **3 a 4 dias**.
- **Vigilância Sanitária de São Paulo (COVISA), para as sobras da ceia:** o que vai ser comido **no dia seguinte**
  fica na geladeira; o resto, **congelar ou descartar**.

Todas concordam no começo: a comida vai para a geladeira logo depois da refeição, em pote fechado, e a geladeira
precisa estar fria (abaixo de 5 °C, segundo a COVISA; 0 a 5 °C, segundo a FSA; 4 °C ou menos, segundo a FDA).
O que muda é a margem que cada uma dá depois.

Se você já sabe que não vai comer a tempo, congele no mesmo dia, não no último. A −18 °C a comida fica segura
indefinidamente; os meses que aparecem abaixo são de qualidade, não de segurança.

### Prato a prato

O FreshTrack traz dez tipos de comida pronta (e dois crus, carne e peixe, que não entram neste guia). Para cada um:
o que dizem as duas agências e quantos dias o app sugere por padrão.

*Caption:* Dias na geladeira e meses no freezer da comida pronta segundo a FDA e a FSA, e valores padrão do FreshTrack

| Prato | Geladeira (FDA) | Geladeira (FSA) | Freezer (FDA, qualidade) | FreshTrack por padrão (geladeira / freezer) |
|---|---|---|---|---|
| Arroz cozido | 3-4 dias† | 24 horas | sem número | 2 dias / 3 meses |
| Massa cozida | 3-4 dias† | 48 horas† | sem número | 3 dias / 2 meses |
| Feijão, leguminosas, ensopado | 3-4 dias | 48 horas† | 2-3 meses | 3 dias / 3 meses |
| Sopa / creme | 3-4 dias | 48 horas† | 2-3 meses | 3 dias / 3 meses |
| Carne cozida | 3-4 dias | 48 horas† | 2-3 meses | 3 dias / 3 meses |
| Peixe cozido | 3-4 dias | 48 horas† | 4-6 meses | 2 dias / 2 meses |
| Legumes cozidos | 3-4 dias† | 48 horas† | sem número | 3 dias / 2 meses |
| Omelete / ovo | 3-4 dias† | 48 horas† | sem número | 2 dias / 1 mês |
| Molho caseiro | 3-4 dias† | 48 horas† | sem número | 4 dias / 3 meses |
| Doce caseiro | 3-4 dias† | 48 horas† | sem número | 3 dias / 1 mês |

*Fine:* Fontes: FDA, *Refrigerator & Freezer Storage Chart* (março de 2018) e *Food Safety Tips for Healthy Holidays*;
FSA, *Cooking your food* e *Home food fact checker* (em inglês). Dias do FreshTrack: valores de fábrica do app.
† Não há número próprio para esse prato. Nessas casas vai a regra geral de sobras: «use as sobras em três a quatro
dias» (FDA) e «coma as sobras em 48 horas» (FSA). Nenhuma casa foi preenchida com um número que as agências não dão.

Três detalhes para ler a tabela:

- **Feijão e ensopados, sopas e cremes** usam a linha «Soups & stews» da FDA (com legumes ou carne). Feijão cozido é o
  prato que mais se guarda no Brasil e nenhuma das duas agências tem linha própria para ele: entra na de ensopados.
- **Molhos:** a FDA só dá número para molho de carne (*gravy*): 1-2 dias na geladeira e 2-3 meses no freezer. Para um
  molho de tomate caseiro, nenhuma agência dá número. O app sugere 4 dias.
- **Ovo e massa:** a FDA dá 1 semana para ovo cozido e 3-5 dias para saladas caseiras de ovo, frango, atum, presunto ou
  macarrão; as duas, «não congelar». Omelete não é ovo cozido, e macarrão ao sugo não é salada de macarrão: por isso
  vão com a regra geral.

Siga a coluna que seguir, conte a partir do dia em que cozinhou e escreva a data na tampa. A Vigilância Sanitária de
São Paulo pede o mesmo para as marmitas: «identificadas com data de preparo para um melhor controle da validade».

### O caso do arroz

É o prato em que as agências mais se afastam, e o único com prazo próprio, mais curto, na FSA. Segundo a FSA, o arroz
cru pode trazer esporos de *Bacillus cereus*, e esses esporos sobrevivem ao cozimento. Quanto mais tempo o arroz
cozido fica em temperatura ambiente, maior a chance de a bactéria ou as toxinas dela o tornarem inseguro.

Por isso a FSA é taxativa: o arroz pode ser comido frio se esfriar rápido; leve à geladeira e consuma **em 24 horas**.
E deixa claro: o problema não é requentar, é como o arroz foi guardado antes.

Então, «posso comer arroz de 3 dias?». Pela regra geral da FDA, ainda está no prazo; pela FSA, passou dois dias.
Se tiver que escolher, fique com a FSA. O que vale em qualquer caso:

- Esfrie em menos de uma hora, se puder (FSA).
- Divida em porções pequenas: esfria mais rápido.
- Não deixe esfriar na panela nem na panela elétrica.
- Requente uma vez só, até sair vapor do meio.
- Se for congelar, congele na primeira hora depois de cozinhar (FSA). Descongele na geladeira.

### O que diz a Vigilância Sanitária

Nenhuma página oficial brasileira que lemos dá uma tabela de dias por prato para a casa. O que a Vigilância
Sanitária do município de São Paulo (COVISA) publica para o consumidor:

- **Geladeira abaixo de 5 °C** e freezer nunca acima de −15 °C.
- **Comida pronta nas prateleiras de cima** (ou do meio), em potes com tampa, **nunca a panela direto na geladeira**,
  e separada dos alimentos crus.
- **Marmitas identificadas com a data de preparo.**
- **Depois de descongelar, consumir em até 24 horas** (carnes e peixes, em até 12 horas), e não congelar de novo.
- **Sobras da ceia:** tirar da mesa logo depois da refeição, guardar em potes fechados, dividir as carnes em porções
  pequenas para esfriar rápido; o que vai ser comido no dia seguinte vai para a geladeira, **o que não for comido nesse
  prazo deve ser congelado ou descartado**, e tudo bem requentado antes de comer.

O prazo de «dia seguinte» é o mais curto de todos que vimos. É para sobras de festa, que passaram horas na mesa:
a lógica é que o tempo fora da geladeira já gastou parte da margem.

*Fine:* Fontes: Prefeitura de São Paulo, COVISA, *Como armazenar alimentos de forma segura* (2022) e *Cuidados com a
preparação de alimentos durante as festas de fim de ano* (PDF), consultadas em 2 de dezembro de 2026.

### Por que as agências não batem

Nenhuma delas explica, nas páginas para o consumidor que lemos, por que escolheu 24 horas, 48 horas ou 3-4 dias, e não
vamos inventar um motivo. O que se vê é o ponto de partida: a FDA calcula os prazos para uma geladeira a 4 °C ou menos;
a FSA aceita 0 a 5 °C e dá menos dias; a COVISA fala de sobras que já ficaram na mesa.

Qual seguir é com você. Para a maior margem, o prazo mais curto da tabela. Se a sua geladeira está a 4 °C ou menos
(meça com um termômetro: a porta e a prateleira de baixo costumam ser mais quentes) e você esfria rápido, o de 3-4 dias
é o da FDA.

E o FreshTrack, onde fica? Nem sempre do lado mais prudente, e é bom saber:

- **Arroz cozido: 2 dias.** A FSA diz 24 horas. O app dá o dobro.
- **Massa, feijão, sopa, carne, legumes e doce: 3 dias; molho: 4.** A FSA diz 48 horas. É a ponta baixa dos 3-4 dias
  da FDA, mas mais do que a FSA permite.
- **Peixe cozido e omelete: 2 dias.** Igual à FSA.

Se preferir a linha da FSA, dá para mudar: **Ajustes → Prazos de vencimento**, toque no tipo (por exemplo «Arroz
cozido») e baixe «Geladeira» para 1 dia. A mudança vale para os potes que você preencher depois.

### A partir de quando contar os dias

Nenhuma das agências define o «dia um» com mais precisão do que «sobras». A leitura prudente, e a que usamos, é contar
do dia em que você cozinhou, não do dia em que abriu o pote. Requentar não zera o prazo, e só se requenta uma vez.

No FreshTrack, o dia um é o dia em que você preenche o pote no app. Se cozinhou no domingo e registrou na segunda, o
app te dá um dia a mais: registre ao guardar.

### A regra das duas horas e como esfriar rápido

- **No máximo duas horas** entre cozinhar e a comida estar na geladeira ou no freezer; **uma hora** se estiver acima de
  32 °C. É a regra da FDA, e no verão brasileiro a de uma hora vale muitos dias.
- **Porções pequenas e potes rasos**, nunca a panela quente inteira.
- **Tampado e na prateleira de cima**, separado do cru.

### Quando passar para o freezer e quanto dura lá

- **Congele quando decidir, não quando faltar um dia.** A FSA pede congelar sobras e comida caseira o quanto antes, já
  frias e em porções.
- **A −18 °C a comida fica segura indefinidamente** (FDA): os prazos da tabela são de qualidade (textura, sabor).
- **Descongele na geladeira** e consuma em 24 horas (FSA e COVISA).
- **O que não aguenta o freezer:** a FDA marca «não congelar» ovo cozido e saladas caseiras de ovo, frango, atum,
  presunto ou macarrão.

### Por que o cheiro não serve de teste

«Está com cheiro bom, posso comer?» As agências dizem que não basta. A FDA: a comida pode fazer muito mal «mesmo quando
não parece, não cheira nem tem gosto de estragada», porque as bactérias que causam intoxicação não são as que fazem o
alimento «azedar». Sobras não têm data impressa: a data é você. Se não sabe quando cozinhou, na dúvida, jogue fora.

### Na mão, ou com o FreshTrack

Dá para fazer tudo na mão, com a tabela acima, uma caneta e um pedaço de fita crepe: escreva na tampa o dia em que
cozinhou e olhe a tabela quando chegar a hora. Se preferir não escrever, uma etiqueta NFC na tampa faz o mesmo sem tinta.

Nós fizemos o FreshTrack porque não queríamos fazer essa conta todo domingo. Ao preencher um pote, você escolhe o que
é (os tipos da tabela) e se vai para a geladeira ou para o freezer; o app calcula a data com esses dias, mostra quando
vence e avisa uma vez por dia, com a antecedência que você escolher. É grátis, sem anúncios, e é nosso.

**[CTA, insignia App Store]** Baixar o FreshTrack na App Store

*Fine (descargo, el mismo de la guía española, en pt):* As datas que o FreshTrack calcula são estimativas baseadas em
padrões gerais de conservação de alimentos. Não substituem a data de validade impressa na embalagem nem o seu próprio
critério sobre aparência, cheiro ou sabor do alimento. Na dúvida, não consuma.

*Pie:* Leia este guia em espanhol · em inglês · em alemão · em francês · em italiano (enlaces a las cinco versiones).

## 3. Fuentes (para `web-dev`: enlazar cada una donde se cita)

| Fuente | URL | Leída |
|---|---|---|
| FDA, Refrigerator & Freezer Storage Chart | https://www.fda.gov/media/76116/download | la usa la guía es (30-09) |
| FDA, Food Safety Tips for Healthy Holidays | https://www.fda.gov/consumers/consumer-updates/food-safety-tips-healthy-holidays | ídem |
| FSA, Cooking your food | https://www.gov.uk/government/publications/cooking-your-food/cooking-your-food | ídem |
| FSA, Home food fact checker | https://www.gov.uk/government/publications/home-food-fact-checker/home-food-fact-checker | ídem |
| COVISA-SP, Como armazenar alimentos de forma segura (2022) | https://www.prefeitura.sp.gov.br/cidade/secretarias/upload/saude/Como_armazenar_alimentos_forma_segura_covisa.pdf | 2026-12-02, 200, texto completo |
| COVISA-SP, Cuidados … festas de fim de ano | https://www.prefeitura.sp.gov.br/cidade/secretarias/upload/saude/Cuidados_Festas_de_fim_de_ano_covisa.pdf | 2026-12-02, 200, texto completo |

**Descartadas:** las notas de prensa que atribuyen a la Anvisa «3 dias abaixo de 4 °C» (O Liberal, DGABC) o «5 dias»
(CNN Brasil, Metrópoles) se contradicen y **no he encontrado la página de la Anvisa** de la que salen; el «5 dias» de la
RDC 216/2004 es para servicios de alimentación, no para casa. No se cita ninguna de las dos cifras como de la Anvisa.

## 4. Sin comprobar

- Que los valores de fábrica sigan iguales en la versión que haya en la tienda al publicar: comprobados hoy en
  `FreshTrack/Services/SeedData.swift:13-24` (master `a8999290`), coinciden con la tabla.
- Los textos de la app en pt-BR usados: «Ajustes», «Prazos de vencimento», «Geladeira», nombres de los tipos, leídos en
  `Localizable.xcstrings`; no vistos en un iPhone en portugués.
- Lectura nativa del portugués.

## 5. Cómo se mide y cuándo se revisa

- **Indexación:** inspección de la URL en Search Console a los 7 días de publicar. Si sigue «Descubierta» o «no reconoce»,
  `seo-indexing` pide indexación una vez.
- **Impresiones:** Search Console, filtro de página `/pt/guias/`, a las 4 y a las 8 semanas. Punto de parada: si a las 8
  semanas tiene menos de 20 impresiones, no se traduce ninguna otra guía al portugués y se apunta en `knowledge/marketing.md`.
- **Descargas:** ASC → Analytics → Campaigns, `ct=web-pt-guia-geladeira*`, a las 8 semanas.
