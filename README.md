# HAIL SEITAN! v7.0 — The Fortnight Tour

Plan de 14 días con almuerzo, cena y desayuno opcional; dos listas independientes, cantidades por porciones, compras marcables, extras, exportación y respaldo JSON. Migra los cinco almuerzos anteriores si existen. Las 109 recetas y módulos previos se conservan.

## GitHub Pages
1. Crea un repositorio separado `hail-seitan` o usa el existente si corresponde.
2. Sube el contenido del ZIP a la raíz de `main` (no el ZIP como archivo único).
3. En Settings > Pages, elige Deploy from a branch, `main`, `/ (root)`.
4. Abre la URL publicada en Safari y usa Compartir > Añadir a pantalla de inicio.

Sin API ni dependencias. El plan se guarda por navegador/origen; exporta JSON antes de migrar. Los valores nutricionales son estimaciones, no DIAAS. Las ilustraciones siguen siendo locales; no son fotografías. No es una dieta médica.

## Documentación anterior
# HAIL SEITAN! v6.0

109 recetas: 71 anteriores + 14 tortillas, snacks y wraps + 24 ensaladas nuevas. Protein Factory incluye tres guías de elaboración (tofu, seitán lavado, seitán con gluten). Wrap & Roll suma nutrición de tortilla y relleno. Se conservan IDs y almacenamiento local.

## GitHub Pages
1. Crea un repositorio separado, por ejemplo `hail-seitan`.
2. Sube **el contenido** de este ZIP a la raíz de la rama `main` (no la carpeta contenedora).
3. Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. Abre la URL que muestra GitHub Pages; en iPhone, Safari → Compartir → Añadir a pantalla de inicio.
5. Visita la app una vez conectado para que el service worker pueda guardar los archivos offline.

## Contenido
- `recipes.js`: datos y pasos de cada receta; cantidades para una porción.
- `nutrition.js`: tabla genérica editable y cálculo de calorías, proteína, grasas, carbohidratos y fibra.
- `app.js`: filtros, favoritos, despensa, porciones, planificador y lista de compras, academia e ilustraciones locales.
- `index.html`: interfaz; `sw.js`, manifiesto e iconos para PWA.

## Límites de v6.0
- Las imágenes son ilustraciones SVG generadas localmente, **no fotografías de los platos**. No hay imágenes remotas ni dependencias de conexión. Para una edición fotográfica futura, incorporar imágenes propias/licenciadas y conservar su atribución.
- Los valores nutricionales son aproximaciones de alimentos genéricos, no datos certificados por marca. Referencia general: USDA FoodData Central (https://fdc.nal.usda.gov/). Pesos de pasta, cuscús y soya texturizada secos; granos/legumbres marcados cocidos. Chochos comerciales desamargados, no semillas crudas. Las cifras dependen del producto, preparación y cantidades. No se calcula hierro, calcio, B12 ni costo en esta edición.
- El motor fridge.js reconoce ingredientes en texto libre, arma un bowl o sopa mediante reglas y sugiere recetas existentes. No usa IA, no interpreta cantidades ni negaciones; revisa los ingredientes reconocidos. Los tiempos presuponen ingredientes cocidos cuando se indica. El modo Rest in Peas no es una dieta médica personalizada.
- GitHub Pages y funcionamiento en iPhone requieren comprobación tras publicar. El ZIP anterior se mantiene intacto.

## v6.0 — Combinaciones PRO
109 recetas originales conservadas. Nueva herramienta interactiva para cantidades cocidas de legumbre y cereal, semillas opcionales y cálculos de macronutrientes. Referencias: https://doi.org/10.3389/fnut.2026.1752697 y https://doi.org/10.1111/1541-4337.70571. La proporción 2:1 es una observación, no una regla ni un DIAAS calculado.
