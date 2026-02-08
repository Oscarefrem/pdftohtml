# Flujo de trabajo: agente IA para PDF → TL;DR + resumen detallado en HTML

Este documento describe un flujo de trabajo para recibir un PDF, generar un TL;DR y un resumen detallado, y entregar un HTML continuo con diseño moderno y centrado en la experiencia del usuario.

## Objetivos

- **Entrada simple**: cargar un PDF y obtener resultados en segundos/minutos.
- **TL;DR primero**: entregar un resumen breve y accionable en la parte superior.
- **Resumen detallado**: expandir la información en secciones navegables.
- **HTML continuo**: una sola página con scroll fluido, sin paginación.
- **Interactividad**: filtros, búsqueda local, resaltado y chips de temas.
- **UX profesional**: tipografía legible, espaciado consistente, contraste AA.

## Arquitectura del flujo

1. **Carga de PDF**
   - Usuario sube el PDF (web o API).
   - Validación: tamaño, tipo MIME, número de páginas.
2. **Extracción de texto**
   - PDF → texto + metadatos (título, autor, secciones si existen).
   - Guardar posiciones/offsets para trazabilidad.
3. **Normalización**
   - Limpieza de texto: encabezados, pies, líneas sueltas.
   - Detección de idioma y tokenización por secciones.
4. **Resumen TL;DR**
   - Prompt breve y estructurado.
   - Salida: 3–6 bullets con impacto y palabras clave.
5. **Resumen detallado**
   - Estructura en secciones (Introducción, Hallazgos, Implicaciones, etc.).
   - Señales de confianza: “Basado en…”, “Limitaciones”.
6. **Anotaciones para interactividad**
   - Temas y subtemas (topic modeling o etiquetado semántico).
   - Marcadores para resaltar términos y citas.
7. **Render HTML continuo**
   - Generación con plantilla HTML + CSS/JS.
   - Inyección de contenido y metadatos.
8. **Entrega**
   - Descargar HTML o ver en web.
   - Opción para exportar a PDF/Markdown.

## Recomendaciones de UX

- **Jerarquía visual clara**: encabezados H1–H3 y tarjetas para ideas clave.
- **TL;DR fijo**: módulo superior con bullets y etiquetas.
- **Búsqueda local**: input con resaltado en el resumen detallado.
- **Secciones colapsables**: para reducir carga cognitiva.
- **Navegación lateral opcional**: índice de secciones (scroll spy).
- **Modo oscuro/claro**: conmutador accesible.

## Prompts sugeridos (plantillas)

### TL;DR

```
Eres un analista experto. Resume el documento en 3–6 bullets.
Reglas: máximo 18 palabras por bullet, lenguaje claro, sin jerga.
Devuelve solo bullets.
```

### Resumen detallado

```
Genera un resumen detallado y estructurado con secciones:
1) Contexto
2) Hallazgos clave
3) Implicaciones
4) Riesgos o limitaciones
5) Recomendaciones
Usa un tono profesional y conciso. Incluye términos clave en negrita.
```

## Salidas esperadas

- **JSON** intermedio con:
  - `tldr[]`, `sections[]`, `topics[]`, `highlights[]`, `metadata`.
- **HTML** final generado desde plantilla.

## Control de calidad

- Validar longitud de TL;DR.
- Chequear redundancias en resumen detallado.
- Asegurar accesibilidad (contraste, tamaños, aria-labels).

## Extensiones futuras

- Resaltado basado en PDF original.
- Panel de “Citas” con links a páginas.
- Comparación de versiones del documento.
