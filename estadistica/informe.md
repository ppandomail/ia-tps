# Informe – Trabajo Final: Métodos Estadísticos para IA

**Datos:** estación meteorológica San Pedro (Buenos Aires), registros diarios.
**Código:** `TPFinal_Estadistica.ipynb` (Python: pandas, scipy, statsmodels, seaborn). Se usaron únicamente las técnicas vistas en clase (Unidades 1, 3 y 4: `describe()`, tablas de frecuencias, QQ-plots, `statsmodels.OLS`, residuos estandarizados, Durbin-Watson, Breusch-Pagan, VIF, Shapiro-Wilk/Francia).
**Nivel de significación usado en todos los tests:** α = 0,05.

---

# Parte I – Estadística descriptiva

## 1. Análisis de los datos

- **506 observaciones** diarias y 5 columnas, del 01/05/2023 al 23/11/2024. Sin valores nulos ni duplicados.
- El calendario del período tiene 573 días: **faltan 67**, casi todos en un único hueco (31/03/2024 a 04/06/2024, 66 días) más un día suelto (26/07/2024). No es una serie diaria completa.
- Tipos de variables:

| Variable | Tipo | Unidad |
|---|---|---|
| `Fecha` | temporal | día |
| `Temperatura_Abrigo_150cm` | cuantitativa continua | °C |
| `Humedad_Media` | cuantitativa discreta (enteros) | % |
| `Presion_Media` | cuantitativa continua | hPa |
| `Radiacion_Global` | cuantitativa continua | MJ/m² por día (aprox.) |

## 2. Descripción numérica

| | Temp. (°C) | Humedad (%) | Presión (hPa) | Radiación |
|---|---|---|---|---|
| Media | 17,16 | 75,33 | 1011,54 | 11,27 |
| Mediana | 17,34 | 75,00 | 1011,13 | 10,02 |
| Mín – Máx | 1,49 – 31,50 | 41 – 100 | 994,8 – 1030,1 | 0 – 25,24 |
| Q1 – Q3 | 12,59 – 22,09 | 65 – 85 | 1007,3 – 1015,3 | 5,75 – 17,75 |
| Desvío estándar | 6,11 | 12,93 | 6,20 | 7,00 |
| Varianza | 37,28 | 167,24 | 38,44 | 49,04 |
| IQR | 9,50 | 20 | 8,04 | 12,00 |
| Coef. variación | 35,6 % | 17,2 % | 0,6 % | 62,1 % |
| Asimetría | −0,13 | 0,00 | 0,19 | 0,21 |
| Curtosis (exceso) | −0,71 | −0,71 | −0,02 | −1,19 |

- Media y mediana son muy parecidas en todas las variables (distribuciones aproximadamente simétricas). Radiación es la más dispersa en términos relativos (CV 62 %); presión la menos (0,6 %).
- Las curtosis negativas de temperatura, humedad y sobre todo radiación (−1,19) indican distribuciones más "chatas" que la normal, coherente con la mezcla de estaciones y de días nublados/despejados.
- Criterio 1,5·IQR: solo `Presion_Media` tiene 5 atípicos (bajas presiones asociadas a frentes), sin evidencia de errores de medición. No se eliminó ningún dato.
- **Tablas de frecuencias** (k = √506 ≈ 22 clases, con fi, Fi, hi y Hi) en el notebook para temperatura y radiación. La temperatura se concentra entre 11 y 25 °C (≈ 75 % de los días); la radiación reparte frecuencias casi parejas entre 0 y 24, sin una moda marcada (la moda numérica = 0 no es representativa).
- Normalidad (Unidad 4): Shapiro-Wilk rechaza normalidad para temperatura (p = 7e−5), humedad (p = 3e−5) y radiación (p = 2e−12); **no** rechaza para presión (p = 0,13). Shapiro-Francia (R² del Q-Q plot) da el mismo orden: presión 0,996 (≈ normal), temperatura 0,987, humedad 0,986 y radiación 0,950 (la más alejada).
- Correlaciones de Pearson: Radiación–Humedad **−0,72**; Temperatura–Presión **−0,68**; Temperatura–Radiación **0,50**; Humedad–Temperatura −0,22; Radiación–Presión −0,11.

## 3. Descripción gráfica

El notebook incluye: histogramas con KDE (media y mediana marcadas), distribución acumulada empírica (ECDF) contra la normal teórica, gráficos Q-Q, boxplots, series temporales de las cuatro variables, `pairplot`, mapa de calor de correlaciones y ciclo anual medio. Lo observado:

- **ECDF y Q-Q:** presión se ajusta bien a la normal; radiación pierde claramente la forma de S (distribución casi uniforme), consistente con su curtosis de −1,19.
- **Series temporales:** temperatura y radiación siguen un ciclo anual claro (máximos en dic.–feb., mínimos en jun.–jul.). La presión tiende a ser más alta en invierno y más baja en primavera/verano (la correlación con la temperatura es −0,68).
- **Radiación:** histograma ancho, casi plano, con una concentración de valores muy bajos (días cubiertos, ≈0–3) y otra de valores altos (días despejados de primavera/verano). Esto explica la curtosis negativa.
- **Humedad vs radiación:** nube de puntos claramente decreciente: los días húmedos son los nublados.
- **Temperatura vs radiación:** relación positiva pero con mucha dispersión, porque la temperatura depende también de la masa de aire y de la estación.

## 4. Conclusión de la Parte I

El conjunto es limpio, pero es una **serie temporal con estacionalidad y un hueco de ~2 meses** (abril–junio 2024), por lo que las observaciones consecutivas no son independientes. Las variables no son normales (salvo presión). Las relaciones más fuertes son humedad–radiación (negativa) y temperatura–presión (negativa); la relación temperatura–radiación es moderada (r = 0,50) y está parcialmente "mediada" por la estación del año.

---

# Parte II – Regresión lineal

## 5. Regresión lineal simple (Y = Temperatura, X = Radiación)

$$\hat{T} = 12{,}21 + 0{,}439\cdot \text{Rad}$$

(calculado con las fórmulas de clase S_xx, S_xy y verificado con `statsmodels`: S_xx = 24765,0; S_xy = 10873,4; SST = 18825,6; SSE = 14051,6; σ̂² = 27,88; σ̂ = 5,28).

Interpretación: por cada unidad adicional de radiación global, la temperatura media aumenta ≈ 0,44 °C; con radiación nula la temperatura esperada es ≈ 12,2 °C.

## 6. Análisis de residuos – ¿es válido el modelo?

| Supuesto | Evidencia | Resultado |
|---|---|---|
| Media cero | media = 0 (por construcción) | Cumple |
| Normalidad | Histograma y Q-Q plot; Shapiro-Wilk p = 0,026; Shapiro-Francia R² = 0,9945; Jarque-Bera p = 0,084 | Desvío leve (Shapiro rechaza por poco, JB no); con n = 506 el test t es razonablemente robusto |
| Homocedasticidad | Gráfico residuos vs ajustados; Breusch-Pagan p = 3e−5 | **No cumple** |
| Independencia | Durbin-Watson = **0,50** (ideal ≈ 2); autocorrelación lag-1 = **0,75**; residuos vs tiempo en rachas | **No cumple (grave)** |
| Linealidad | Dispersión + residuos vs ajustados con LOWESS | Cumple solo parcialmente (estructura sin modelar por la estacionalidad) |
| Residuos estandarizados | 16 de 506 (3,2 %) fuera de [−2, 2] (esperado ≈ 5 %) | Sin exceso de atípicos |
| Observaciones influyentes | 15 con distancia de Cook > 4/n | Ninguna domina el ajuste |

El gráfico de residuos en el tiempo muestra rachas largas de residuos positivos y negativos (ciclo estacional no modelado), tal como advierte la teoría para series temporales. **El modelo, tal como está planteado, no es plenamente válido**: viola independencia y homocedasticidad, y los estimadores de β siguen siendo insesgados, pero los **errores estándar clásicos están subestimados**.

## 7. Coeficiente de determinación

R² = **0,2536** (R² ajustado 0,2521; r = 0,5036). La radiación explica solo el **25,4 %** de la variabilidad de la temperatura; el 74,6 % restante depende de otros factores (estación, masas de aire, viento, nubosidad nocturna, etc.). Es un ajuste modesto (RMSE = 5,27 °C; MAE = 4,31 °C). Como verificación, el test sobre la correlación r da T₀ = 13,09 con p = 6,9·10⁻³⁴, idéntico al test de la pendiente.

## 8. Test de hipótesis sobre la pendiente

Se propone que la radiación solar calienta el aire, por lo que se espera β₁ > 0.

- **H₀: β₁ = 0 vs H₁: β₁ ≠ 0**, α = 0,05.
- Estadístico: T₀ = (β̂₁ − 0)/√(σ̂²/S_xx) ~ t₍n−2₎ = t₍504₎.
- β̂₁ = 0,4391; error estándar = 0,0336; **T₀ = 13,09**; valor crítico ±1,965.
- **p-valor = 6,9·10⁻³⁴** (unilateral H₁: β₁ > 0: 3,4·10⁻³⁴). IC 95 % para β₁: **(0,373; 0,505)**.
- **Decisión: se rechaza H₀.** Hay evidencia de relación lineal significativa y positiva.
- Test adicional H₀: β₁ = 0,5 → t = −1,82, p = 0,070: no se rechaza (0,5 está dentro del IC).

## 9. Supuestos y validez de la conclusión

El test t exige que los errores sean **independientes, normales, de media 0 y varianza constante**, y que la relación sea lineal; es decir, las variables aleatorias Yᵢ|xᵢ deben ser normales, independientes e idénticamente varianciadas. Lo observado:

- La **independencia no se cumple** (observaciones diarias consecutivas, Durbin-Watson = 0,50) y tampoco la homocedasticidad (Breusch-Pagan). La normalidad se cumple de forma aproximada.
- **Transformaciones** (corrección propuesta en clase para varianza no constante): con √Temp y log(Temp) el Durbin-Watson sigue en ≈ 0,45–0,48, Breusch-Pagan sigue rechazando y R² baja (0,236 y 0,201). No sirven: el problema no es la forma de la varianza sino la dependencia temporal/estacional.
- **Efecto de la estacionalidad:** al estimar la pendiente dentro de cada estación el resultado cambia mucho: invierno −0,35 (p < 0,001), primavera +0,26 (p < 0,001), otoño +0,18 (p = 0,09) y verano +0,07 (p = 0,18). La pendiente global de 0,44 se debe en buena medida a que **ambas variables varían juntas con la estación del año**.
- **Conclusión:** con los supuestos incumplidos, el p-valor ≈ 10⁻³⁴ y el IC (0,373; 0,505) **no son confiables** (los errores estándar están subestimados por la autocorrelación positiva). Lo que sí puede afirmarse es que existe una **asociación positiva** entre radiación y temperatura; no que 0,44 °C por unidad sea un efecto estable ni causal. Una conclusión válida requeriría observaciones independientes o un modelo que incorpore la estacionalidad.

## 10. Regresión lineal múltiple (Y = Radiación global)

Predictoras: temperatura, humedad y presión.

$$\widehat{\text{Rad}} = -192{,}11 + 0{,}574\cdot\text{Temp} - 0{,}325\cdot\text{Hum} + 0{,}216\cdot\text{Pres}$$

| Coeficiente | Estimación | Error est. | t | p |
|---|---|---|---|---|
| Intercepto | −192,11 | 42,89 | −4,48 | < 0,001 |
| Temperatura | 0,574 | 0,043 | 13,31 | < 0,001 |
| Humedad | −0,325 | 0,015 | −21,62 | < 0,001 |
| Presión | 0,216 | 0,042 | 5,19 | < 0,001 |

- **R² = 0,666; R² ajustado = 0,664;** F = 333,3 (p = 5·10⁻¹¹⁹): el modelo en conjunto es significativo y explica ≈ 67 % de la variabilidad de la radiación.
- La **humedad** es la variable más importante (más nubosidad → menos radiación). A igual humedad y presión, una temperatura mayor se asocia con más radiación. Presión aporta un efecto menor pero significativo.
- **Multicolinealidad:** VIF = 2,12 (temp.), 1,16 (hum.), 2,03 (pres.), todos muy por debajo de 5-10. El número de condición alto del resumen (2,4·10⁵) se debe a la escala de la presión (≈1000), no a colinealidad real.
- **Comparación de modelos:**

| Modelo | R² aj. | AIC |
|---|---|---|
| Solo temperatura | 0,252 | 3260,6 |
| Solo humedad | 0,522 | 3033,8 |
| Temp + Humedad | 0,646 | 2882,6 |
| **Temp + Hum + Presión** | **0,664** | **2858,1** |

  Cada variable agregada mejora R² ajustado y reduce el AIC, por lo que se conserva el modelo completo.
- **IC 95 %:** Temp (0,489; 0,659), Humedad (−0,355; −0,295), Presión (0,134; 0,297). Ninguno contiene al 0.
- **Error de predicción:** RMSE = 4,05 y MAE = 3,25 (vs. desvío de la radiación 7,00). Ejemplo de predicción (IC de la media / IP de una observación): T = 20 °C, H = 70 %, P = 1010 hPa → 14,3 (IC 13,9–14,7; IP 6,3–22,3).
- **Residuos:** normales (Shapiro p = 0,99), pero **heterocedásticos** (Breusch-Pagan p = 8·10⁻⁸) y aún **autocorrelacionados** (DW = 1,10, mucho mejor que 0,50 pero lejos de 2). Los p-valores deben tomarse con cautela por la dependencia temporal.

---

# Conclusiones generales

1. Dataset de 506 días con huecos (en particular abril–junio 2024); variables continuas salvo la humedad (discreta). Temperatura y radiación son fuertemente estacionales.
2. La regresión simple Temperatura ~ Radiación tiene pendiente positiva y significativa (β̂₁ = 0,44, p ≈ 10⁻³⁴), pero R² = 0,25 y los residuos incumplen independencia y homocedasticidad.
3. Por la dependencia temporal y la estacionalidad (pendientes distintas, incluso de signo opuesto, según la estación), el resultado del test debe leerse como asociación, no como efecto causal.
4. La regresión múltiple de la radiación (R² aj. = 0,66) mejora mucho el ajuste respecto de la simple; la humedad es la mejor predictora.
5. **Mejoras sugeridas:** modelar explícitamente la estacionalidad (variables de mes/estación o términos seno-coseno), considerar modelos que contemplen la dependencia temporal (más allá del alcance de la materia) y considerar que la presencia del hueco abril–junio 2024 limita la cobertura anual.
