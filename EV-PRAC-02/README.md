# EV-PRAC-02 · Evaluación parcial de las unidades I y II

Estudiante: Vélez Vinces Jostin Gustavo · ISR-401 · Paralelo B · 9 de diciembre de 2026.

`main.tex` contiene la guía-rúbrica y el enunciado de la parte P (caso del dispensario comunitario de San Carlos), con la transcripción fiel de la prueba escrita a mano debajo de cada tarea (T1 a T4). Las fotografías de las hojas están en `evidencias/` y no se incluyen en el PDF.

## Estructura

```
EV-PRAC-02/
├── main.tex          archivo principal
├── referencias.bib   referencias (estilo IEEE, IEEEtranN)
├── main.pdf          PDF compilado
├── figuras/          logo-uteq.png, logo-fcc.png
└── evidencias/       hoja-01.jpg ... hoja-04.jpg (fotografías de las hojas)
```

## Compilación

Compilador: `pdflatex` (TeX Live o MiKTeX). Archivo principal: `main.tex`. Hay que compilar dentro de la carpeta `EV-PRAC-02/`.

```
cd EV-PRAC-02
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

También compila con Tectonic: `tectonic main.tex`.

En Overleaf: suba la carpeta `EV-PRAC-02/` completa, elija `main.tex` como documento principal y el compilador pdfLaTeX.

## Dependencias

Paquetes de LaTeX: `inputenc`, `fontenc`, `helvet`, `geometry`, `graphicx`, `array`, `tabularx`, `longtable`, `pdflscape`, `colortbl`, `xcolor`, `enumitem`, `fancyhdr`, `lastpage`, `tcolorbox` (opción `most`), `amsmath`, `natbib`, `url`, `caption` y `hyperref`. Estilo bibliográfico: `IEEEtranN.bst`. Todos vienen en una instalación completa de TeX Live o MiKTeX.
