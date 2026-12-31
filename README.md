# CockroachDB y Apache Cassandra: comparación para el PFC-SGRA

Informe de la actividad TA-IC-02-FORM. El documento fuente es `main.tex` y
la bibliografía se gestiona en `referencias.bib`. El resultado de la compilación
es `informe.pdf`.

## Compilación

Se requiere una distribución TeX con `pdflatex`, Biber, soporte de español
para Babel y los paquetes `geometry`, `booktabs`, `tabularx`, `biblatex`,
`biblatex-ieee` e `hyperref`.

Desde la raíz del proyecto, ejecutar:

```sh
pdflatex -halt-on-error -jobname=informe main.tex
biber informe
pdflatex -halt-on-error -jobname=informe main.tex
pdflatex -halt-on-error -jobname=informe main.tex
```

Mientras la plantilla no tenga citas, Biber puede avisar que no encontró
entradas citadas. El PDF de esta fase contiene la estructura preliminar.
