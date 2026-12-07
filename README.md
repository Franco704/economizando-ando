# Economizando Ando

Guía de estudio de **Economía 2026 (UTN-FRT)**, cátedra Ing. Ramón A. Aranda, con las gráficas en el centro: en los parciales es lo que más puntaje suma.

- **Primer parcial, Microeconomía**: qué es la economía, escasez y FPP, oferta y demanda, precios máximos y mínimos e impuestos, elasticidad, producción y costos, competencia perfecta.
- **Segundo parcial, Macroeconomía**: PIB, dinero, Banco Central, inflación, desigualdad y pobreza.
- 55 lecciones a partir de las diapositivas de la cátedra y la bibliografía (Blanco y Mankiw), con lecciones “a fondo” por tema: fallos del mercado, flujo circular, la FPP del parcial, el ajuste al equilibrio, excedentes y bienestar, elasticidad en el parcial, escala y costos, nivelación y cierre, PIB, dinero bancario, política monetaria, inflación y desigualdad.
- 28 laboratorios interactivos: curvas que se desplazan, equilibrio, controles de precios, impuestos, elasticidad e ingreso total, FPP, producción, costos, decisión de la empresa, largo plazo, multiplicador monetario, mercado de dinero y curva de Lorenz.
- Los ejercicios de los TP 1 a 6 con pistas y solución paso a paso (56 ejercicios), incluidos los **puntos de investigación** (noticias, datos del INDEC, informe de la CEPAL) desarrollados con sus fuentes.
- Los **69 cuadros grises de Blanco**, donde el libro resume cada concepto: destacados al comienzo de cada lección y todos juntos en la página Cuadros.
- **Parciales resueltos**: 15 parciales y recuperatorios reales de la cátedra (2022 a 2025), pregunta por pregunta, con lo que más se repite y qué temas pesan más (52 ejercicios nuevos).
- 489 preguntas de repaso, incluido el banco de verdadero/falso y opción múltiple de Blanco (de donde salen muchas preguntas de parcial), cuestionario por tema, simulacro por parcial, **integral** con reloj (preguntas que cruzan temas y 6 problemas con grilla de corrección), repaso de las falladas, taller de gráficas y hoja de fórmulas.

Sitio en GitHub Pages: [franco704.github.io/economizando-ando](https://franco704.github.io/economizando-ando/)

No necesita instalación ni compilación: es HTML, CSS y JavaScript con módulos ES. Como los navegadores no cargan módulos desde `file://`, para usarlo sin internet descargá el repositorio, levantá un servidor estático en la carpeta (por ejemplo `python3 -m http.server`) y abrí `http://localhost:8000`. El progreso se guarda en el navegador de cada persona.

Pruebas: `npm test` (carga todo el temario y valida lecciones, laboratorios, preguntas, parciales y fórmulas).

## Cómo está organizado

La estructura cuenta de qué trata la materia (arquitectura *screaming*):

```
index.html              armazón: barra, índice, dock inferior en móvil
src/main.js             raíz de composición: rutas por hash y vistas
src/temario/            microeconomia/ y macroeconomia/ (un archivo por tema), catálogo y ayudantes de redacción y gráficas
src/bibliografia/       preguntas de Blanco (V/F y opción múltiple) y sus cuadros grises
src/practicos/          puntos de investigación de los TP
src/examenes/           parciales reales resueltos e integral
src/laboratorios/       gráficas interactivas y laboratorios genéricos
src/estudio/            progreso, preguntas, ejercicios, fórmulas y otras guías
src/vistas/             inicio, lección, cuestionarios (tema, simulacro, repaso, integral) y recursos
src/ui/ src/nucleo/     armazón, íconos, barras de avance; DOM, almacenamiento y rutas
styles/                 tokens, base, armazón, contenido, estudio, laboratorios, vistas y animaciones
```

El diseño es *mobile-first*: en el celular todo se alcanza desde el dock inferior (Inicio, Índice, Gráficas, Parciales, Repasar) y el índice completo con buscador; desde 1024 px el índice queda fijo y las herramientas pasan a la barra superior.

## También probá

### 1.er año

- [Proyectando Ando](https://franco704.github.io/proyectando-ando/): Álgebra y Geometría Analítica ([repositorio](https://github.com/Franco704/proyectando-ando))
- [Programando Ando](https://franco704.github.io/programando-ando/): Algoritmos y Estructuras de Datos ([repositorio](https://github.com/Franco704/programando-ando))

### 2.º año

- [Integrando Ando](https://franco704.github.io/integrando-ando/): Análisis Matemático II ([repositorio](https://github.com/Franco704/integrando-ando))
- [Operando Ando](https://franco704.github.io/operando-ando/): Sistemas Operativos ([repositorio](https://github.com/Franco704/operando-ando))
- [Induciendo Ando](https://franco704.github.io/induciendo-ando/): Física II ([repositorio](https://github.com/Franco704/induciendo-ando))

### 3.er año

- [Consultando Ando](https://franco704.github.io/consultando-ando/): Gestión de Datos ([repositorio](https://github.com/Franco704/consultando-ando))
- [Backeando Ando](https://franco704.github.io/backeando-ando/): Desarrollo de Software, backend ([repositorio](https://github.com/Franco704/backeando-ando))
- [Fronteando Ando](https://franco704.github.io/fronteando-ando/): Desarrollo de Software, frontend ([repositorio](https://github.com/Franco704/fronteando-ando))
- [Diseñando Ando](https://franco704.github.io/disenando-ando/): Diseño de Sistemas de Información ([repositorio](https://github.com/Franco704/disenando-ando))
- [Iterando Ando](https://franco704.github.io/iterando-ando/): Matemática Superior ([repositorio](https://github.com/Franco704/iterando-ando))
- [Modulando Ando](https://franco704.github.io/modulando-ando/): Comunicación de Datos ([repositorio](https://github.com/Franco704/modulando-ando))
- [Probando Ando](https://franco704.github.io/probando-ando/): Probabilidad y Estadística ([repositorio](https://github.com/Franco704/probando-ando))

## Agradecimientos

A **Juana Vicente**, que compartió sus apuntes de clase y su resumen de la cursada 2026 (página *Apuntes*, `#/apuntes`; los PDF están en `apuntes/`).

A **Mateo Rusconi**, autor original de las animaciones que esta guía hereda de Backeando Ando: la pantalla de entrada a cada tema, los glifos animados de las lecciones y los microefectos de los cuestionarios vienen de su "Laboratorio Frontend DSW".
