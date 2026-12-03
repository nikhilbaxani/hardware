# Memoria Downfall (CVE-2022-40982) — proyecto Overleaf

Proyecto listo para Overleaf basado en la plantilla **UMA TFG ETSI Informática**
(Mario Pascual González, LPPL 1.3c), con la memoria sobre la vulnerabilidad
**Downfall / Gather Data Sampling** ya redactada.

## Cómo abrirlo en Overleaf

1. Comprime esta carpeta en un `.zip` (o usa el `memoria-downfall-overleaf.zip`
   que se entrega al lado) y en Overleaf: **New Project → Upload Project**.
2. **Menu → Settings**:
   - **Main document: `main.tex`**.
   - **Compiler:** sirve cualquiera.
     - **pdfLaTeX** (el que trae Overleaf por defecto): compila directamente y
       es el más rápido; usa Source Sans / Source Serif en lugar de Malacitana.
     - **LuaLaTeX**: usa las fuentes corporativas Malacitana (`.otf`). Es más
       lento; en el plan gratuito puede pasarse del tiempo de compilación.
   - TeX Live reciente (2023 o posterior).
3. Compila. El `latexmkrc` ya configura Biber y la nomenclatura.

## Qué se ha cambiado respecto a la plantilla original

- **Portada y Resumen/Abstract eliminados** según las normas del trabajo
  (`La memoria... eliminando la portada y resumen`). Los generadores de portada
  quedan **comentados** en `main.tex` por si se quieren reactivar.
- Se eliminó el bloque de *Agradecimientos* de ejemplo (opcional; se puede
  recuperar con el entorno `umaacknowledgments`).
- `main.tex` contiene la memoria completa: Introducción, Descripción,
  Mitigaciones, Resultados, Conclusiones y Apéndices (A–C) + Bibliografía.
- `references.bib` trae las 11 referencias (IEEE) citadas con `biblatex`.
- Se añadieron los paquetes `tikz` y `enumitem` (dos figuras de diagrama y el
  glosario) y `\numberwithin{lstlisting}{chapter}`.

## Pendiente de rellenar por el grupo

- **Tabla «Inventario de estado GDS»** (sección Resultados): datos de cada equipo.
- **Tabla «Coste del parche»** (sección Resultados): medida propia si hay un
  equipo afectado.

Ambas están marcadas en el texto como *(a completar)*.

## Estructura

```
main.tex              <- memoria (editar aquí)
references.bib        <- bibliografía
latexmkrc            <- LuaLaTeX + Biber + nomenclatura
template/            <- clase, fuentes Malacitana, logos (NO tocar)
examples/            <- ejemplos de portada de la plantilla original
README.txt           <- README de la plantilla original
```
