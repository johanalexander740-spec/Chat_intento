# Especificación y Prompt Maestro para Lovable — Chatbot PROCOLMAT

Usa este documento si subes el proyecto (vía GitHub o archivos del ZIP) a **Lovable** y deseas que construya o mantenga exactamente este mismo asistente virtual sin cambiar diseño, reglas ni fuentes.

---

## 1. Prompt listo para copiar y pegar en Lovable

> Crea una aplicación web en React + TypeScript + Tailwind CSS con una interfaz de chat web limpia y minimalista (NO estilo WhatsApp, sin paneles laterales que sobrecarguen al usuario) para el asistente virtual de **PROCOLMAT (Productora Colombiana de Materiales)**.
>
> **Restricción técnica:** No conectes ninguna API externa de IA. Toda la lógica debe correr 100% en el navegador usando un motor local tolerante a errores ortográficos y fonéticos en español (Levenshtein + normalización sin tildes/fonética) que consulte los datos de `src/data/catalogoProcolmat.ts`, el archivo `/assets/aistudio/Procolmat_precios_y_fichas_tecnicas_a087d091.csv` y el PDF `/assets/aistudio/Contexto_para_el_chat_bot_0ef28ac8.pdf`.
>
> **Paleta de colores oficial (`public/assets/aistudio/image_9caa8e1f.png`):**
> - Naranja marca: `#FF9119` (hover `#E57F10`)
> - Azul marino corporativo: `#1E2B3D`
> - Negro carbón: `#111315`
> - Blanco y fondo neutro: `#FFFFFF` y `#F8FAFC`
>
> **Tipografía:** `Plus Jakarta Sans` (títulos), `DM Sans` (cuerpo) y `JetBrains Mono` con `tabular-nums` (precios y horas).
>
> **Reglas obligatorias de interfaz y flujo:**
> 1. **Aviso superior visible y llamativo:** Banner fijo en `#1E2B3D` con borde inferior `#FF9119` que advierta exactamente: *"Estás hablando con una IA y esta puede cometer errores. Este chat automatizado es informativo; confirma vigencia de precios, disponibilidad y especificaciones técnicas con un asesor humano de PROCOLMAT."*
> 2. **Estado vacío:** Mostrar el lema *"En Procolmat encuentras variedad, calidad y un equipo que te respalda."* y 6 sugerencias clicables iniciales.
> 3. **Estado respondiendo (Pensando):** Al enviar un mensaje, mostrar durante ~750 ms una animación de 3 puntos con el texto *"Pensando y consultando las fuentes de PROCOLMAT..."*.
> 4. **Identidad de marca:** PROCOLMAT es una empresa colombiana **FABRICANTE** (nunca tienda ni ferretería) ubicada en Medellín con más de 7 años de experiencia. Sitio web: `https://www.procolmat.com`. WhatsApp comercial: `+57 317 5152559` (`https://wa.me/573175152559`).
> 5. **Fuentes verificables en cada respuesta:**
>    - Si responde sobre **productos o precios**: mostrar tabla compacta (Producto, Presentación, Precio COP, Observaciones) y enlazar como fuentes `www.procolmat.com` y `/assets/aistudio/Procolmat_precios_y_fichas_tecnicas_a087d091.csv`.
>    - Si responde sobre **información corporativa o preguntas frecuentes** (quiénes son, diferencia entre pegante cerámico y alto desempeño, exteriores/zonas húmedas, envíos a domicilio, cómo comprar): enlazar `/assets/aistudio/Contexto_para_el_chat_bot_0ef28ac8.pdf` y `www.procolmat.com`.
> 6. **Fallback obligatorio:** Si no existe información en el catálogo o PDF, responder exactamente: *"Ahora no puedo ayudarte con eso, pero te puedo agendar con un asesor"* junto con un botón directo a `https://wa.me/573175152559`.

---

## 2. Arquitectura exacta de archivos a conservar en Lovable

1. **`index.html`**: Carga `Plus Jakarta Sans`, `DM Sans` y `JetBrains Mono` desde Google Fonts, idioma `lang="es"`.
2. **`src/index.css`**: Define `--color-brand-orange: #ff9119`, `--color-brand-navy: #1e2b3d`, `--color-brand-black: #111315` y los keyframes `@keyframes procolmat-thinking-dot` respetando `prefers-reduced-motion`.
3. **`src/data/catalogoProcolmat.ts`**:
   - `EMPRESA_PROCOLMAT`: Razón social, lema, ciudad Medellín, sitio web y URL `https://wa.me/573175152559`.
   - `FUENTES_PROCOLMAT`: Referencias a `www.procolmat.com`, `/assets/aistudio/Procolmat_precios_y_fichas_tecnicas_a087d091.csv` y `/assets/aistudio/Contexto_para_el_chat_bot_0ef28ac8.pdf`.
   - `CATALOGO_PROCOLMAT`: Arreglo con las 35 filas exactas del CSV (`Pegantes`, `Estucos y masillas`, `Impermeabilizantes`, `Lechadas`, `Pinturas`).
   - `GUIAS_PRODUCTOS`: Descripciones técnicas y alias/sinónimos de cada producto.
4. **`src/engine/procolmatChatEngine.ts`**:
   - `normalizeBase`, `phoneticKey`, `levenshtein`, `fuzzyIncludes` (tolerante a errores como *porselanato*, *pisina*, *draywall*, *impermiabilizante*, *lechda*, *eposica*, evitando falsos positivos).
   - `generateBotResponse`: Resuelve asesoría, FAQ del PDF, coincidencia específica de productos del CSV, familias de productos, catálogo general, saludos y fallback obligatorio.
5. **`src/components/ProcolmatChat.tsx`**:
   - Banner superior de advertencia IA + botón `Reiniciar`.
   - Estado vacío con `SUGERENCIAS_INICIALES`.
   - Lista de mensajes con tabla compacta de precios, botón naranja `#FF9119` de WhatsApp y pie de **Fuentes**.
   - Indicador animado de *"Pensando..."* y barra de entrada inferior.
6. **`src/App.tsx`**:
   - Header de 3 zonas (`PROCOLMAT`, enlaces a `Sitio web`, `Precios CSV`, `Información PDF` y botón `Hablar con asesor`).
   - Contenedor centrado `max-w-3xl` con `<ProcolmatChat />`.
   - Footer discreto con razón social, web y teléfono.
7. **`public/assets/aistudio/`**:
   - Contiene los 3 archivos originales (`.pdf`, `.csv`, `.png`) servidos estáticamente en `/assets/aistudio/...`.

---

## 3. Cómo subir este ZIP a Lovable

- **Opción recomendada (proyecto completo idéntico):** Descomprime el ZIP, súbelo a un repositorio de **GitHub** e impórtalo desde Lovable (*Import from GitHub*). Lovable cargará exactamente los mismos archivos `src/`, `public/assets/aistudio/`, `index.html` y estilos sin tener que regenerar código desde cero.
- **Opción alternativa (desde cero con el prompt):** Si creas un proyecto nuevo en Lovable sin GitHub, adjunta en el chat de Lovable el PDF, el CSV, la imagen de marca y el contenido de este archivo `LOVABLE_PROMPT.md`.
