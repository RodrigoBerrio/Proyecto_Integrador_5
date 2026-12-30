Inicialmente estamos creando la estructura general del proyecto.
Se crean las carpetas .gitignore, requirement.txt y set_up.bat


Matriz definitiva de tratamiento de valores atípicos

| Criterio | Edad | Salario | Capital prestado |
|---|---:|---:|---:|
| Outliers según Tukey | 150 | 718 | 550 |
| Porcentaje | 1,39 % | 6,67 % | 5,11 % |
| Registros por intervenir | 150 | 74 | 0 |
| Diagnóstico | Edades poco creíbles | Posibles errores de registro | Montos plausibles |
| Tratamiento propuesto | Convertir a `NaN` | Convertir a `NaN` | Conservar |
| Imputación propuesta | Mediana | Mediana por tipo laboral | No aplica |
| Filas eliminadas | 0 | 0 | 0 |

Las imputaciones se calcularán exclusivamente con los datos de entrenamiento para evitar *Data Leakage*.

!!Objetivo: conservar los 10.763 registros originales.¡¡