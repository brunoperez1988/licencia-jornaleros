# Licencia de jornaleros

Calculadora de días de licencia generados por trabajadores jornaleros, a partir del PDF del histórico de liquidaciones (reporte de liquidación por funcionario).

## Cómo se usa

1. Abrí `index.html` en Chrome o Edge (hace falta conexión a internet).
2. Elegí uno o varios PDF. Si un mismo año está repartido en varios archivos, cargalos todos juntos.
3. Revisá las horas y guardá el resultado en el registro si lo necesitás.

## Cómo se calcula

- Suma las horas de descanso trabajado (también nocturno), horas simples, horas nocturnas y feriado trabajado. Los conceptos se reconocen por el nombre, sea cual sea el código. No suman horas extras (tampoco abreviadas, como EXT. o H.E.), descanso intermedio, feriado no trabajado ni los códigos de "Códigos que no suman" en los parámetros (142 por defecto).
- Jornales = horas ÷ horas por jornal (8 por defecto; se puede cambiar por funcionario).
- Días = jornales × 0,066, con tope de 20 y redondeo hacia arriba.
- Licencia ($) = días × jornal, con jornal = último valor hora del PDF × horas por jornal. El valor hora sale de la liquidación más reciente del funcionario, del código indicado en los parámetros (30 por defecto); si no aparece, del concepto que suma con más horas, y se puede escribir a mano.
- Salario vacacional ($) = licencia − montepío 15 % − FONASA − FRL 0,1 %. El FONASA es 4,5 % por defecto (en los parámetros) y se puede escribir a mano en cada funcionario.
- El código del valor hora, el coeficiente, el tope y los porcentajes de descuento se cambian en "Parámetros del cálculo". Quedan recordados en ese navegador.
- Si una liquidación de la misma fecha aparece en más de un PDF, se cuenta una sola vez. Si las horas difieren, se toma la cantidad mayor de cada concepto y se avisa.

## Datos

Los PDF se leen en el navegador y no se suben a ningún servidor. El registro queda guardado solo en ese navegador; se puede descargar e importar en Excel.

**Este repositorio es público: no subas PDF ni planillas con datos de funcionarios.**
