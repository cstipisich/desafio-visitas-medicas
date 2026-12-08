# desafio-visitas-medicas
#Lavia-Ram-Salazar-Stipisich
¿Conviene visitar a los que nadie visita?

**Laboratorio A · línea salud femenina · AMBA ampliado**

## 1. El problema
La gerencia evalúa contratar 5 representantes para visitar a 1.000 de los 2.955
ginecólogos/obstetras que en el corte C no visitaba nadie. Dos preguntas:
(a) ¿cuántas recetas más por año ganaría A?; (b) ¿a qué 1.000 conviene visitar?

## 2. Grafo causal (DAG)
La visita no es aleatoria: el laboratorio arma las listas ordenando por quintil de
recetas, antigüedad de matrícula y especialidad, y los médicos con tendencia previa
alta tienen más chance de estar en lista. Por eso comparamos médicos que ENTRAN a
lista (A→B, B→C) contra médicos que NUNCA estuvieron, antes vs después del corte,
con efectos fijos por médico. Ver `dag.png`.

## 3. Estimación
| Corte | Efecto (pp de share) | p-valor |
|-------|----------------------|---------|
| A→B   | +1,45                | 0,11    |
| B→C   | −0,53                | 0,54    |
| **Combinado** | **+0,52**    | —       |
| **IC 95% (bootstrap por médico)** | **[−1,04 ; +1,52]** | — |

**Recetas extra/año (cota superior optimista):**
- Archivo (muestra): **490**
- Mercado real (×4–5): **~1.960 – 2.450**

**Los 1.000 médicos a visitar:** ranking por receta extra esperada, priorizando
categoría alta y volumen → `top1000_a_visitar.csv`.

## 4. Pruebas de robustez
| Prueba | Resultado | Interpretación |
|--------|-----------|----------------|
| **Paralelismo pre-corte A→B** | dif. pendientes = −0,48 pp/mes, p=0,29 | No se rechaza (DiD válido) ✔ |
| **Paralelismo pre-corte B→C** | dif. pendientes = −0,16 pp/mes, p=0,69 | No se rechaza (DiD válido) ✔ |
| **Placebo** (visita falsa, mes 16) | +0,31 pp, p=0,37 | Sin efecto ✔ |
| **Marcas no promocionadas** | +0,50 pp, p=0,40 | Mismo tamaño que el efecto principal ✘ |
| **Marcas promocionadas** (canal esperado) | A→B: +0,25 pp (p=0,75); B→C: −1,03 pp (p=0,17) | Sin efecto ✘ |
| **Ventana ±12 meses (A→B)** | +1,44 pp, p=0,09 | No acumula efecto ✘ |

Ver `tendencias_AB.png` y `tendencias_BC.png`: antes del corte las curvas van
paralelas; después del corte los tratados NO se despegan de los controles.

## 5. Supuestos
- **Paralelismo** (DiD): *verificado* con test formal y visualmente (p=0,29 y p=0,69).
- **No anticipación**: los médicos no cambian receta antes de entrar a lista.
- **SUTVA**: la visita a un médico no afecta la receta de otro.
- **Muestra representativa**: el archivo registra ~20–25% de las recetas reales;
  el share no se ve afectado, los volúmenes se expanden ×4–5.
- **No se observa intensidad**: el archivo dice si el médico estaba en lista, no
  cuántas veces lo visitaron ni qué le dijeron. Limita detectar dosis-respuesta.

## 6. Limitaciones
- Baja potencia: 390/348 tratados reales con efecto esperado chico.
- Ventanas de 6–12 meses; efectos de largo plazo no observables.
- Contaminación posible: médicos "nunca visitados" podrían haber recibido visitas
  fuera de los cortes (los datos son 3 fotos, no la película de visitas).

## 7. Recomendación
Con la evidencia disponible, **no se puede afirmar que convenga** contratar 5
representantes para visitar a los 1.000 no visitados: el efecto estimado es
indistinguible de cero (+0,52 pp; IC [−1,04 ; +1,52]) y las pruebas no respaldan
causalidad (el efecto en marcas promocionadas es nulo, y el de no promocionadas es
igual al principal).

Si la gerencia quiere avanzar, conviene un **piloto aleatorizado**: asignar al azar
500 de los 1.000 a visita y 500 a no visita, y medir el share a 6–12 meses. Eso
resolvería la falta de potencia y el sesgo de selección de una vez.
