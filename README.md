# Licencia de jornaleros

Calculadora de días de licencia generados por trabajadores jornaleros, a partir del PDF del histórico de liquidaciones (reporte de liquidación por funcionario).

## Cómo se usa

1. Abrí `index.html` en Chrome o Edge (hace falta conexión a internet).
2. Elegí uno o varios PDF. Si un mismo año está repartido en varios archivos, cargalos todos juntos.
3. Revisá las horas y guardá el resultado en el registro si lo necesitás.

## Cómo se calcula

- Suma las horas de los códigos 30, 454 y 455 de cada año.
- Jornales = horas ÷ horas por jornal (8 por defecto; se puede cambiar por funcionario).
- Días = jornales × 0,066, con tope de 20 y redondeo hacia arriba.
- Los códigos, el coeficiente y el tope se cambian en "Parámetros del cálculo".
- Si una liquidación de la misma fecha aparece en más de un PDF, se cuenta una sola vez. Si las horas difieren, se toma la cantidad mayor de cada concepto y se avisa.

## Datos

Los PDF se leen en el navegador y no se suben a ningún servidor. El registro queda guardado solo en ese navegador; se puede descargar e importar en Excel.

**Este repositorio es público: no subas PDF ni planillas con datos de funcionarios.**
