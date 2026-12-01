# Preentrega 3 — Catálogo de Remeras Temáticas

Aplicación web frontend desarrollada con Vite y TypeScript en modo estricto (`strict: true`) sobre el proyecto de las Preentregas 1 y 2 para un catálogo de remeras temáticas (Fútbol, Películas, Cómics, Series y Música).

## Funcionalidades Incorporadas en Preentrega 3

- **Formulario de alta (`index.html`)**: Permite cargar nuevas remeras con nombre, categoría temática, precio base, estado de stock, referencia cultural, talles disponibles (`S`, `M`, `L`, `XL`) y descripción opcional, con etiquetas `<label>` asociadas, atributos `name` y diseño responsivo.
- **Captura con `FormData` y validaciones (`src/main.ts`)**: Procesa el evento `submit` con `event.preventDefault()`, verifica los tipos de `FormDataEntryValue` y valida nombre (mínimo 4 caracteres), precio numérico (`>= 1000`) y selección de al menos un talle, mostrando errores visibles en `#mensajes-formulario` si corresponde.
- **Integración con modelos y renderizado dinámico**: Construye objetos tipados con la interfaz `Remera` de la Preentrega 2 y actualiza el listado en memoria y en el DOM mediante `createElement()`, `DocumentFragment`, `textContent` y `replaceChildren()`.
- **Interacciones sobre el catálogo**: Mediante delegación de eventos en `#lista-remeras`, permite alternar el estado de stock de cada remera (`disponible` → `ultimas_unidades` → `agotada`) o eliminarla del listado.

## Instalación y Ejecución

```bash
npm install
npm run dev
npm run build