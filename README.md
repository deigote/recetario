# Recetario

Web local sin paquetes externos, sin compilación ni base de datos. Necesita Python 3. Todos los recursos se sirven desde este directorio; funciona sin conexión a internet.

## Arrancar

Haz doble clic en `Iniciar.command`, deja su terminal abierta y visita http://localhost:8765. Para detenerlo, pulsa Ctrl+C en esa terminal. También puedes ejecutar `python3 server.py` en esta carpeta.

Desde el móvil o tablet en la misma wifi: `http://IP-DEL-MAC:8765`. La IP se consulta en Ajustes del Sistema → Red. Permite conexiones locales a Python si macOS lo solicita. El Mac debe estar encendido y despierto. No hace falta abrir puertos del router.

## Añadir recetas con un agente

Ordena siempre `ingredients` por su primera utilización en los pasos de preparación, también al modificar recetas existentes. Si varios se añaden juntos, sigue el orden en que aparecen en el paso; los ingredientes que se añaden al servir van al final. Cuando haya alternativas, sigue el método habitual del usuario y conserva la alternativa en la nota. Este orden se guarda directamente en el JSON; no hace falta ordenación automática en la interfaz. No repitas ingredientes: guarda el total en una sola entrada y explica su reparto en los pasos.

Edita `data/recipes.json`. `foods` es el catálogo reutilizable. Cada alimento admite `per100g` con `kcal`, `protein`, `carbs`, `fat` (gramos excepto kcal), además de campos opcionales `source` y `notes` para registrar etiqueta, marca y si se pesó crudo o cocinado.

Cada receta tiene un `id` único, título, descripción, `defaultServings`, `ingredients`, `steps` y `photo` (ruta local como `photos/udon.jpg`, o null). Todas las cantidades se guardan por UNA ración. Los ingredientes referencian `food`; `quantity` y `unit` expresan la cantidad por ración; `grams` es su masa por ración para calcular nutrición. Por ejemplo, el udon lleva quantity: 0.6666666666666666, unit: "paquete", grams: 133.33333333333334 (dos tercios de un paquete de 200 g). Conserva la precisión en los datos: solo se redondea al mostrar. `defaultServings` únicamente fija el valor inicial del selector: 3 para el udon y 4 para el porridge. Cambiar este valor no altera cantidades guardadas ni macros por ración. El selector multiplica directamente las cantidades y nutrición por ración por las raciones elegidas. Para líquidos etiquetados por volumen, usar `per100ml` en el alimento y `quantity` con `unit: "ml"` en el ingrediente; se calcula directamente por volumen sin asumir densidad.

Las cantidades y gramos desconocidos son `null`, nunca cero. `per100g` permanece null hasta incorporar una etiqueta o fuente verificada. Los ingredientes con masa y los cuatro valores nutricionales se suman. Si faltan datos, se muestra un subtotal claramente marcado como parcial, con los nombres de los ingredientes excluidos. Si no hay ningún ingrediente completo, no se muestran cifras. Nunca se presenta un subtotal como el total completo. Excepción explícita: un ingrediente al gusto cuyo aporte el usuario considere despreciable puede llevar `negligibleNutrition: true`; se omite del cálculo y de los avisos de datos pendientes, sin inventar cantidades ni macros cero. La energía se suma desde el dato kcal; no se deduce de los macros redondeados. El total escala con las raciones y los valores por ración permanecen constantes. Los valores calculados son estimaciones según ingredientes y cantidades; documenta grasa descartada o porción comestible si corresponde.

La receta inicial refleja el relato del usuario: tres raciones, dos paquetes de udon, 24 g de aceite, 30 g de levadura. Actualización: 450 g de pollo de parte comestible (aproximados, sin hueso), 300 g de champiñones y 450 g de zanahoria en total (150 g por ración). Pesos confirmados antes de cocinar; pollo sin piel. Caldo Gallina Blanca Casero de Pollo 100% Natural: 5 kcal, 0,4 g proteína, 0,2 g hidratos y 0,3 g grasa por 100 ml. Cantidad no medida: excluido explícitamente del subtotal. Udon: paquetes de 200 g; 122 kcal, 26 g de hidratos, 3 g de proteína y 0 g de grasa por 100 g, aportados por el usuario. HSN Engevita y alimentos básicos incorporados con sus fuentes; pollo con referencia genérica ICBF. No se han inventado datos nutricionales ni tiempos. Las fotos locales actuales son imágenes generadas aportadas por el usuario; pueden sustituirse en `photos/`.

## Comprobación manual

Abrir la receta y elegir 6 raciones: deben aparecer 4 paquetes, 48 g de aceite y 60 g de levadura. Volver a 3: 2 paquetes, 24 g y 30 g. Las cantidades desconocidas siguen pendientes. Comprobar navegación atrás, casillas de ingredientes y pasos, y vista estrecha desde el móvil. Las casillas se pueden marcar y desmarcar; se mantienen al cambiar raciones y se reinician al abrir de nuevo la receta o recargar, igual que las de ingredientes.

Los objetivos personales aproximados se guardan en `nutritionTargets`, por ración, y se muestran como referencia separada de la nutrición calculada. No modifican automáticamente los ingredientes.

## Porridge de desayuno

Cantidades actuales por ración: 30 g avena, 180 g leche desnatada, 125 g arándanos, 15 g miel, 15 g gelatina INKAFOODS, 5 g creatina, 10 g eritritol, 5 g canela y aproximadamente 62 g requesón Pastoret 0% (media tarrina). Cuatro raciones por defecto. Actualización del usuario tras varias preparaciones: la gelatina sustituye los anteriores 10 g de colágeno; no añadir ambos. Referencias nutricionales en foods.

Preparación: avena y leche 90 minutos en alta en Crock-Pot; canela, eritritol y gelatina al abrir; mezclar y repartir. Se mantiene el momento de incorporación anterior; el usuario no ha indicado un cambio de hidratación. Al consumir, microondas 2 minutos y después arándanos congelados, requesón y miel. Creatina al abrir junto a la gelatina; alternativa con el requesón al servir, sin duplicar dosis. Los tiempos no se multiplican con el selector. Objetivo aproximado de 300 kcal con flexibilidad; no ajustar ingredientes automáticamente para cuadrarlo.

`polyols` dentro de `per100g`/`per100ml` ya está incluido en `carbs`; se muestra por separado para explicar el eritritol. Se conserva el dato kcal de cada fuente, sin deducirlo de macros redondeados.

## Navegación y fotos

La portada agrupa las recetas por `category` (Desayuno, Comida y Postres), con foto y título. El buscador filtra el título al escribir, sin distinguir mayúsculas ni tildes, y conserva la búsqueda al volver desde una receta. La cuadrícula muestra tres columnas en escritorio, dos en tablet y una en móviles estrechos. En la ficha, la foto aparece pequeña junto al título; en pantallas estrechas pasa debajo. Para cambiar las imágenes, sustituye `photos/porridge.jpg`, `photos/udon.jpg` o `photos/helado-chocolate.jpg`, o actualiza el campo `photo`.

## Ajustes temporales al cocinar

Cada ingrediente muestra un campo editable con los gramos del lote seleccionado (ml para el caldo, cuya etiqueta es por volumen) y sus kcal/P/H/G para esa misma cantidad. El udon se edita en gramos y conserva una equivalencia orientativa en paquetes. Los valores de cabecera son por ración. Se omite el resumen numérico del lote para evitar texto redundante.

Los ajustes se mantienen solo en memoria, por receta, incluso al volver desde la portada. Al editar se divide la cantidad introducida entre las raciones actuales; al cambiar raciones se multiplica esa nueva cantidad por ración, sin redondear el estado interno. Ejemplo: 100 g para 2 raciones pasa a 50 g para 1 y a 150 g para 3. Recargar restaura el JSON original; no se escribe en disco ni en almacenamiento del navegador. Cero excluye el aporte; vacío indica cantidad desconocida y subtotal parcial. Cantidades negativas o no numéricas no se aplican.

En los pasos, las cantidades explícitas por ración pueden usar `{{food_id}}` (por ejemplo `{{honey}} g de miel`) para reflejar los ajustes. Mantén las unidades y la expresión «por ración» en el texto; los tiempos no se escalan. Evita cantidades fijas en las notas que contradigan los ajustes. Para cantidades del lote en los pasos, usa `{{batch:food_id}}`; admite una fracción, por ejemplo `{{batch:oil:8/15}}`. Las fracciones se aplican a la cantidad actual editada y a las raciones seleccionadas; los tokens antiguos sin `batch:` siguen indicando cantidades por ración.

## Helado de chocolate fit · Postres

Cantidades originales de MFP para cuatro raciones: 15 g de yema, 20 g de azúcar moreno, 350 ml de leche Suprema semidesnatada, 4 g de Maizena, 25 g de cacao puro desgrasado Valor, 50 g de skyr Milsani y 40 g de chocolate praliné Nestlé Postres. Se guardan divididas entre cuatro y con `defaultServings: 4`. La nueva categoría aparece automáticamente. Imagen del plato aportada posteriormente por el usuario: `photos/helado-chocolate.jpg`, visible en portada y ficha. Las capturas de MFP se usaron solo como referencia de ingredientes y macros.

El usuario confirma el praliné de la captura, pero varía la tableta: prefiere un chocolate algo más dulce que para comer solo. Se conserva Nestlé Postres como referencia de macros y se indica en el ingrediente. Modelo/capacidad de CREAMi todavía pendientes. No equiparar cuatro raciones con cuatro tarros, ni masa con volumen. Respetar siempre MAX FILL y repartir sobrante si es necesario. `nutritionTargets: {perServing: null}` evita heredar el objetivo de 600 kcal de las comidas.

Cálculo inicial con las referencias documentadas en `foods`: 168,45 kcal, 8,44625 g de proteína, 16,71625 g de hidratos y 7,09875 g de grasa por ración. `originalMfp` conserva por separado el total original redondeado (168 kcal, 8,4 P, 17 H, 7,1 G). No forzar los alimentos para cuadrar MFP. El skyr usa una referencia secundaria provisional, no una etiqueta confirmada. Las cantidades inferiores a 0,5 g/100 g de proteína y grasa de Maizena se aproximan a cero y se documentan.

Preparación adaptada, todavía no probada: método recordado de Thermomix a 75 °C y chocolate fuera del calor; referencia Ninja de gelato de chocolate a 74–79 °C, enfriado y congelación de 24 h. No fijar minutos/velocidades ni escalarlos automáticamente. Maizena dispersada en frío, sin prometer gelatinización completa a 75 °C. Fuente: https://www.sharkninja.co.uk/rich-chocolate-gelato/REC4662EU.html .

Variante de colágeno aceptada y aplicada: sustituir los 350 ml de Suprema semidesnatada del lote por 350 ml de Suprema desnatada y añadir 10 g de colágeno HSN, manteniendo skyr, eritritol y los demás ingredientes. Se guardan 87,5 ml de leche y 2,5 g de colágeno por ración. El colágeno va después del chocolate, con el calentamiento desactivado; ingrediente y pasos en ese orden. La leche ahorra 45,5 kcal por lote y el colágeno estimado añade 40 kcal. La textura queda por probar: si resulta demasiado helado, revisar con el usuario. Para comparar o recuperar la versión anterior: Suprema semidesnatada en igual volumen, sin colágeno. La proteína del colágeno se contabiliza sin equipararla nutricionalmente a la proteína láctea.

Actualización de eritritol: el usuario recuerda añadir aproximadamente tanto como azúcar. Guardados 5 g por ración (20 g para cuatro), además de los 20 g de azúcar del lote. Momento propuesto con yema y azúcar, antes de calentar; ingredientes ordenados por uso. Dulzor orientativo del eritritol: 65–70 % del azúcar según Cargill, por lo que 20 g aportan el equivalente aproximado a 13–14 g de azúcar. No se presenta esta proporción como receta probada ni se vinculan los campos al editar. Fuente: https://www.cargill.com/doc/1432136521904/formulating-low-sugar-products.pdf .

Nutrición actual del helado por ración, con la variante aceptada: 167,075 kcal, 10,94625 P, 21,71625 H incluyendo 5 g de polialcoholes (16,71625 H excluyéndolos), 5,78625 G. Se mantienen intactos los valores históricos de MFP en `originalMfp`, que corresponden a la versión original con semidesnatada, sin colágeno y sin eritritol anotado. Con eritritol se propone LITE ICE CREAM / Helado light, de acuerdo con la recomendación de Ninja para recetas con edulcorantes: https://ninjakitchenapac.zendesk.com/hc/en-au/articles/5369888572303-Product-Setup-How-to-Use .

## Curry caldoso de patata y pollo · Comida

Cuatro raciones por defecto, cantidades guardadas por una ración. Se conservan los 60 g de gelatina neutra en polvo para el lote (15 g por ración), sin sustituirla por colágeno. Foto aportada por el usuario: `photos/curry-patata-pollo.png`, usada en portada y ficha. Se conserva el identificador `curry-cremoso-patata-pollo` para mantener los enlaces existentes. Ingredientes ordenados por primer uso, incluido pelar las verduras mientras se dora el pollo.

Caldo y aceite en una única entrada cada uno: 550 g y 15 g por lote. Los pasos reparten el caldo en 500 g para hidratar/cocer y 50 g para maicena, y el aceite en 8 g para pollo y 7 g para cebolla. Los tokens de lote con fracciones conservan este reparto al editar cantidades o raciones.

Fuentes en foods: patata y leche entera FEN por 100 g; cebolla blanca FEN como aproximación a morada. El usuario confirma las verduras pesadas ya peladas: todos los pesos son los que entraron en la cazuela. Caldo pesado: referencia Gallina Blanca con aproximación de 1 g/ml en broth_weighed, sin alterar el caldo en ml del udon. Curry, ajo y sal al gusto con cantidad y nutrición null y negligibleNutrition: true, omitidos del cálculo y de avisos por petición expresa del usuario. Se conserva la documentación nutricional en preparationNotes, sin mostrar el párrafo de estimaciones en la ficha.

La alternativa aportada por el usuario es 30–35 g de nata ~18 % MG en lugar de 100 g de leche por lote: se guarda como proporción del 30–35 % para escalar, sin sumar ambas opciones. Macros calculados con leche. No se inventan tiempos de cocción. El peso de 700–800 g por ración es orientativo para el lote original y depende de evaporación; pesar el resultado para repartir.

Gelatina confirmada: INKAFOODS bovina 200 Bloom, ASIN B07PN64WRC. Etiqueta fotografiada en https://www.amazon.es/dp/B07PN64WRC : por 100 g, 340 kcal, 85 g proteína, 0 g hidratos y 0 g grasa. Consultada el 2026-09-21. Se aplica la hidratación en frío de al menos 30 minutos del envase al caldo indicado por el usuario. Subtotal por ración con leche y 15 g de aceite por lote: 701,7375 kcal, 60,975 g proteína, 67,7875 g hidratos y 18,00875 g grasa; especias sin pesar excluidas.

## Pollo con salteado tailandés y arroz · Comida

Dos raciones por defecto; cantidades por una ración: 55 g de arroz blanco seco, 62,5 g de caldo de pollo, 160 g de contramuslo sin piel, 5 g de aceite y 300 g (medio paquete) de salteado tailandés La Sirena. Soja en un chorro pequeño y especias, sobre todo ajo en polvo, al gusto; aporte omitido con negligibleNutrition. Sin ingredientes repetidos, ordenados por primer uso. Foto aportada por el usuario el 2026-09-25: `photos/pollo-salteado-tailandes-arroz.png`, visible en portada y ficha.

Bolsa de 600 g y macros del salteado consultados en la ficha oficial el 2026-09-23: https://www.lasirena.es/es/salteado-tailandes-3381/p . Por 100 g: 34 kcal, 2,4 P, 5,1 H y 0 G. Arroz variable (último usado: La Fallera), con referencia genérica FEN de arroz blanco seco: https://www.fen.org.es/MercadoAlimentosFEN/pdfs/arroz.pdf . Caldo: referencia Gallina Blanca ya usada, aproximando 1 g/ml. Totales por ración: 582,025 kcal, 41,54 P, 62,725 H y 16,8775 G; condimentos al gusto omitidos.

Método del usuario: arroz con unos 125 g de caldo para los 110 g secos del lote, 4 minutos a presión alta y hasta 10 de despresurización natural sin abrir la válvula; abrir solo una vez sin presión. No escalar tiempos ni vincular automáticamente arroz/caldo al editar. Mientras, pollo a fuego fuerte con tapa; retirar, añadir aceite y salteado, colocar pollo encima y tapar. Cuando empieza a agarrarse, retirar el pollo, añadir soja y remover. Momento propuesto para ajo/especias: con la soja al final. Sin notas nutricionales redundantes en la ficha.

## Puré de patata con champiñones y chuletas de pavo al ajillo · Comida

Dos raciones por defecto; cantidades por ración: 200 g champiñones, 150 g caldo, 125 g leche desnatada, 20 g gelatina INKAFOODS, 31,2 g quesitos La Vaca que Ríe (dos porciones de 15,6 g), 57,5 g copos secos, 15 g levadura HSN, 3 g AOVE y 225 g pavo al ajillo Coren sin hueso. Sobre confirmado de 115 g; bandeja de pavo nominal de 500 g pero el usuario pesa aproximadamente 450 g sin hueso. Ingredientes únicos en orden de primer uso. Foto del plato aportada el 2026-10-29: `photos/pure-patata-champinones-pavo-ajillo.png`, visible en portada y ficha.

Copos según foto de etiqueta del usuario del 2026-10-29: por 100 g secos, 345 kcal, 7,5 P, 73,6 H, 0,8 G. Quesitos según imagen enlazada por el usuario: https://m.media-amazon.com/images/I/71QUSk8DvPL._AC_SL1200_.jpg ; por 100 g, 179 kcal, 11 P, 5,5 H y 12,5 G; porción de 15,6 g. Los macros del pavo son provisionales, de FatSecret para Coren Chuleta de Pavo al Ajillo: 115 kcal, 17 P, 0,4 H y 5,2 G por 100 g; fuente registrada en foods. Amazon confirma producto/ingredientes, pero no se pudo verificar su etiqueta nutricional. No presentar esta referencia como etiqueta del envase. Resto de alimentos reutiliza las referencias existentes.

Macros estimados por ración: 775,343 kcal, 78,9445 P, 62,336 H y 20,982 G, contando gelatina y AOVE. Método del usuario: champiñones 30 min a presión; mezcla caldo/leche/gelatina 10–20 min; casi ebullición, quesitos y champiñones; fuera del fuego copos y levadura, reposo 5 min; chuletas a la sartén. No escalar los tiempos. Líquido de cocción de los champiñones no especificado: no inventar volumen ni restarlo del caldo para el puré. La captura inicial se usa como referencia nutricional; la foto del plato aportada después se usa en portada y ficha.

## Lentejas de la mama · Comida

Cantidades por ración recibidas directamente, defaultServings 4 para batch cooking. Cuatro pasos de recordatorio: hidratar/disolver gelatina, primera cocción, sofrito y patata, levadura y reposo. Preferencia del usuario para nuevas recetas: cuantos menos pasos mejor y quitar obviedades, pues son platos que ya prepara.

Caldo editable de 375 ml (rango dado 350–400 ml), reserva de un quinto para hidratar. Mantener unidad ml y etiqueta Gallina Blanca per100ml, sin conversión de densidad. Pesos orientativos comestibles: media cebolla pequeña 50 g, cuarto de puerro/cebolleta 25 g, un ajo 4 g; notas visibles como aproximaciones. Referencias FEN en foods para lentejas secas, cebolla, puerro y ajo; se conservan alimentos compartidos anteriores. Laurel/comino/clavo y pimentón/sal agrupados por momento de uso, aporte despreciable omitido. Foto aportada por el usuario: `photos/lentejas-de-la-mama.jpg`, visible en portada y ficha. Cantidades originales por ración y tiempos del usuario conservados; no escalar tiempos ni duplicar ingredientes.

## Ensalada de zanahoria y dátiles · Comida

Una ración por defecto, un solo paso. 150 g zanahoria, 50 g tomate, 70 g navajuelas, 65 g sardinillas escurridas, 10 g vinagre de manzana, 15 g levadura HSN, 3 g psyllium, 5 g aceite y 80,5 g dátiles sin hueso para rondar 600 kcal. Foto del plato aportada por el usuario: `photos/ensalada-zanahoria-datiles.png`, visible en portada y ficha. Sardinillas Eroski actualizadas con valores aproximados aportados por usuario, interpretados por 100 g escurridos: 240 kcal, 21,2 P, 0,4 H, 16,5 G. La lata aporta 156 kcal y sustituye los anteriores valores provisionales. Base 369,02 kcal; dátiles a 287 kcal/100 g: 80,48 g, redondeados a 80,5 g. No confundir escurrido con peso neto ni sumar aceite de lata aparte. Datos de navajuelas del usuario, hidratos/grasa estimados despreciables; restantes fuentes en foods. No recalcular automáticamente dátiles al editar otros ingredientes.

## Pan con tomate y pan con huevo · Desayuno

Una ración por defecto y un solo paso cada uno. Pan con tomate: 80 g pan de barra, 200 g tomate y 7 g AOVE. Pan con huevo: 60 g pan, dos huevos estimados como 100 g comestibles sin cáscara y 2 g AOVE. Pan y huevo con referencias genéricas FEN registradas en foods. Fotos pendientes. Cantidades por ración, editables y escalables; no asumir tamaño exacto de huevo ni añadir ingredientes.

Foto de pan con huevo aportada por el usuario: `photos/pan-con-huevo.jpg`, visible en portada y ficha. La foto de pan con tomate sigue pendiente.
