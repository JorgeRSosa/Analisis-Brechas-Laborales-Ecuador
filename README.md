# Brechas Laborales en Ecuador 2018–2026

Análisis de la segmentación del mercado laboral ecuatoriano a partir de los datos de la ENEMDU (INEC).

**Proyecto I · Visualización de Datos · USFQ**

## Sitio web

👉 [Ver el proyecto en línea](https://TU_USUARIO.github.io/brechas-laborales-ecuador/)

## Estructura del repositorio

```
├── index.html                    # Sitio web final (autocontenido)
├── index.qmd                     # Página de inicio (Quarto)
├── data_cleaning.qmd             # Limpieza y preparación de datos (Quarto)
├── visualizations.qmd            # Generación de visualizaciones (Quarto)
├── _quarto.yml                   # Configuración del proyecto Quarto
├── styles.css                    # Estilos del sitio
├── tasas_2018_2026.csv           # Dataset: tasas laborales nacionales
└── caract_adecuado_2018_2026.csv # Dataset: caracterización del empleo adecuado
```

## Datos

- **Fuente:** ENEMDU — Encuesta Nacional de Empleo, Desempleo y Subempleo (INEC Ecuador)
- **Período:** Marzo 2018 – Enero 2026
- **Archivo original:** `202601_Tabulados_Mercado_Laboral_EXCEL.xlsx` (INEC)

## Cómo reproducir el análisis

1. Instalar [Quarto](https://quarto.org/) y Python 3
2. Instalar dependencias:
   ```bash
   pip install pandas plotly jupyter
   ```
3. Renderizar el proyecto:
   ```bash
   quarto render
   ```

## Preguntas analíticas

1. ¿Cómo ha evolucionado el empleo adecuado nacional entre 2018 y 2026?
2. ¿Cuál es la brecha urbano-rural en los principales indicadores laborales?
3. ¿Existe una brecha de género persistente en el acceso al empleo adecuado?
4. ¿Qué grupos de edad, nivel educativo y etnia tienen menor acceso al empleo adecuado?
5. ¿Cómo se compara la composición del mercado laboral pre y pospandemia?

## Fuente

Instituto Nacional de Estadística y Censos (INEC) — [www.ecuadorencifras.gob.ec](https://www.ecuadorencifras.gob.ec)
