# PROCOLMAT — Asistente Virtual Web (Prototipo Local)

Aplicación web interactiva en **React + TypeScript + Vite + Tailwind CSS v4** que implementa la interfaz de chat y el motor conversacional local del asistente virtual de **PROCOLMAT (Productora Colombiana de Materiales)**.

No utiliza APIs externas de IA en esta versión: todas las respuestas se generan localmente mediante un motor de reglas con coincidencia difusa (tolerante a errores de escritura) que consulta el catálogo oficial en `src/data/catalogoProcolmat.ts`, el CSV de precios y el documento corporativo PDF incluidos en `public/assets/aistudio/`.

---

## Estructura del proyecto

```text
/
├── index.html                                  # Fuentes (Plus Jakarta Sans, DM Sans, JetBrains Mono) y metadatos SEO
├── package.json                                # Dependencias y scripts de Vite
├── tsconfig.json                               # Configuración TypeScript
├── vite.config.ts                              # Configuración Vite + Tailwind v4
├── README.md                                   # Documentación general del proyecto
├── LOVABLE_PROMPT.md                           # Especificación exacta y prompt maestro para replicar en Lovable
├── public/
│   └── assets/
│       └── aistudio/
│           ├── Contexto_para_el_chat_bot_0ef28ac8.pdf           # Contexto corporativo, identidad y 10 FAQ
│           ├── Procolmat_precios_y_fichas_tecnicas_a087d091.csv # Lista oficial de 35 referencias y precios COP
│           └── image_9caa8e1f.png                               # Guía visual y paleta oficial de marca PROCOLMAT
└── src/
    ├── main.tsx                                # Punto de entrada React
    ├── index.css                               # Variables de tema PROCOLMAT y animación de "pensando"
    ├── App.tsx                                 # Layout limpio de 3 zonas (Header, Chat centrado, Footer)
    ├── components/
    │   └── ProcolmatChat.tsx                   # Interfaz de chat con aviso de IA, sugerencias, tablas y fuentes
    ├── data/
    │   └── catalogoProcolmat.ts                # Constantes de marca, fuentes verificables y 35 productos del CSV
    └── engine/
        └── procolmatChatEngine.ts              # Motor local tolerante a errores ortográficos y reglas de negocio
```

---

## Identidad visual y reglas de negocio

- **Empresa:** PROCOLMAT — Productora Colombiana de Materiales (Medellín, Colombia, más de 7 años de experiencia).
- **Posicionamiento:** Empresa **FABRICANTE** de acabados arquitectónicos y soluciones para la construcción (nunca tienda ni ferretería).
- **Canales oficiales:**
  - Sitio web: `https://www.procolmat.com`
  - WhatsApp Comercial / Asesor: `+57 317 5152559` (`https://wa.me/573175152559`)
- **Paleta oficial de marca (`image_9caa8e1f.png`):**
  - Naranja PROCOLMAT: `#FF9119`
  - Azul Marino Corporativo: `#1E2B3D`
  - Negro Carbón: `#111315`
  - Blanco / Superficie neutra: `#FFFFFF` / `#F8FAFC`
- **Requisitos funcionales implementados:**
  1. **Aviso visible de IA** en la parte superior del chat: *"Estás hablando con una IA y esta puede cometer errores."*
  2. **Estado vacío con sugerencias** clicables.
  3. **Estado "Pensando"** con animación de puntos (`thinking-dot-1/2/3`) y retardo simulado de 750 ms (preparado para futura latencia de API).
  4. **Fuentes verificables** al pie de cada respuesta: `www.procolmat.com`, el CSV para productos/precios y el PDF para información corporativa/FAQ.
  5. **Fallback controlado** cuando falta información o la consulta está fuera de alcance: *"Ahora no puedo ayudarte con eso, pero te puedo agendar con un asesor"* con enlace directo a `https://wa.me/573175152559`.

---

## Ejecución local

```bash
npm install
npm run dev
```

Compilación de producción:

```bash
npm run build
```
