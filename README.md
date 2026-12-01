# Predicción del atraso temprano en crédito automotriz

**Marco Antonio Benítez Dueñas & Rodrigo Abel de Cárcer Gandarilla**  
Máster en Big Data.

El proyecto estudia qué créditos automotrices, estando al corriente, pasan a un atraso de 1 a 30 días en el siguiente cierre mensual. Compara cuatro técnicas de ensamble —voting, bagging, stacking y boosting— y examina cuánto aporta conocer la historia de pagos.

[Repositorio del proyecto](https://github.com/MarkABD/tfm-mora-temprana-credito-automotriz)

## Contenido de la carpeta

| Archivo o carpeta | Contenido |
|---|---|
| `Analisis_Credito_Automotriz.ipynb` | Contiene el Análisis completo: fuentes, preparación, variables, exploración, modelos, tablas y figuras. |
| `datos/originales/` | Los 52 archivos mensuales descargados, de `2018-05.parquet` a `2022-08.parquet`. |
| `resultados/tablas/` | 19 tablas CSV con las estadísticas y los resultados de los modelos. |
| `resultados/figuras/` | Las figuras reportadas en el informe. |


## Datos utilizados

La fuente es **Santander Drive Auto Receivables Trust 2018-3**, una emisión estadounidense respaldada por créditos automotrices. Sus reportes mensuales originales se publican en la SEC, la autoridad del mercado de valores de Estados Unidos. Utilizamos su conversión a tablas, publicada por DenyTranDFW en Hugging Face.

- [Conjunto de datos](https://huggingface.co/datasets/DenyTranDFW/Santander_Drive_Auto_Receivables_Trust_2018_3_1742444).
- [Archivos de la versión utilizada](https://huggingface.co/datasets/DenyTranDFW/Santander_Drive_Auto_Receivables_Trust_2018_3_1742444/tree/929a71903350e1058ad2e033dda22e57dce3a50a).

En la sección 2 del notebook se muestra la tabla con **las 52 URL de descarga y los enlaces a sus publicaciones en la SEC**. Se selecciona un archivo por mes y, para mayo de 2018, se utiliza la versión corregida.

Los 52 archivos de `datos/originales/` son copias de las descargas utilizadas. Juntos contienen **2,143,052 observaciones de 67,191 créditos**.


## Variables y comparación

Se construyen **293 variables candidatas**: 68 de origen y situación actual, y 225 históricas. Incluyen ventanas de **2, 3, 6, 9, 12, 18 y 24 meses**, rangos de saldo y plazo, puntaje crediticio, pagos, prórrogas y cambios de comportamiento. Los 73 renombres al español, las fórmulas, los cruces y el tratamiento de faltantes aparecen comentados dentro del código.

La selección final conserva **96 variables: 23 actuales o de origen y 73 históricas**. La selección, la sustitución de faltantes y la transformación de categorías se aprenden con los meses de entrenamiento. Los meses de prueba se mantienen posteriores.

**Average precision (AP)** resume si los futuros atrasos quedan entre los créditos de mayor riesgo; un valor mayor es mejor y no equivale al porcentaje total de aciertos. **Brier** mide el error de las probabilidades frente a lo ocurrido; un valor menor es mejor.

Resultados del informe, promediados entre julio de 2021 y julio de 2022:

| Técnica | AP ↑ | Brier ↓ |
|---|---:|---:|
| Voting | 0.4268 | 0.07334 |
| Bagging | 0.4123 | 0.07396 |
| Stacking | 0.4329 | 0.07279 |
| Boosting | 0.4290 | 0.07299 |

Stacking obtiene el mejor resultado numérico entre las cuatro técnicas, aunque su ventaja frente a Boosting no alcanza los dos mínimos de mejora establecidos: 0.01 en AP y 0.002 en Brier. El historial de pagos aporta una mejora mayor frente a utilizar únicamente características actuales.

La respuesta corresponde a créditos activos y observados en ambos cierres, con destino de cero a treinta días de atraso. Los créditos sin seguimiento, las salidas y los saltos a atrasos mayores quedan fuera de esta comparación.

## Documentación consultada

- [Métodos de ensamble de scikit-learn](https://scikit-learn.org/1.8/modules/ensemble.html).
- [Average precision](https://scikit-learn.org/1.8/modules/generated/sklearn.metrics.average_precision_score.html).
- [Brier](https://scikit-learn.org/1.8/modules/generated/sklearn.metrics.brier_score_loss.html).
- [Calibración de probabilidades](https://scikit-learn.org/1.8/modules/calibration.html).

El inventario completo de los 52 meses, sus descargas y sus enlaces de origen está dentro del notebook.
