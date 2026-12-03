# EVAL-PARES-EXP1 · Informe de evaluación de pares de la exposición EXP-1

Informe individual de evaluación de pares de la exposición EXP-1 (GA-SUM-02) de Ingeniería de Requerimientos (ISR-401), paralelo B.
Evaluador: Vélez Vinces Jostin Gustavo (equipo CNRV).
Equipos evaluados en la sesión del 2 de diciembre de 2026: APS, CMR y GR.

## Archivos

```
EVAL-PARES-EXP1/
├── README.md     este archivo
├── main.tex      archivo principal
├── main.pdf      PDF compilado
└── figuras/      logo-uteq.png, logo-fcc.png
```

## Cómo compilar

| Elemento | Valor |
|---|---|
| Compilador | `pdflatex` (TeX Live 2024 o posterior, o MiKTeX) |
| Archivo principal | `EVAL-PARES-EXP1/main.tex` |
| Bibliografía | No tiene |
| Paquetes | `inputenc`, `fontenc`, `lmodern`, `babel`, `geometry`, `amsmath`, `graphicx`, `array`, `xcolor`, `colortbl`, `enumitem`, `fancyhdr`, `url`, `hyperref`; todos vienen en TeX Live completo, en MiKTeX y en Overleaf |

En una computadora, desde la carpeta del repositorio clonado:

```bash
cd EVAL-PARES-EXP1
pdflatex main
pdflatex main
```

En Overleaf: subir `main.tex` y la carpeta `figuras`, elegir *Compiler* = **pdfLaTeX** y *Main document* = **main.tex**, y pulsar **Recompilar**.
