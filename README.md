# Tecnología Buck Síncrono y Buck Dual Interleaved (180°)

### Introducción y alternativas de estudio para cargadores MPPT — arquitectura para la transición energética del 99%

> **Qué es este documento.** Una introducción técnica a dos topologías de
> conversión DC-DC para cargadores solares MPPT: el **buck síncrono** (base) y su
> evolución, el **buck síncrono dual interleaved** (dos fases desfasadas 180°). Se
> presenta como material de **estudio y prototipado** — alternativas para quien
> quiera diseñar, construir y validar un cargador solar accesible y de alta
> eficiencia.
>
> **Alcance honesto.** Esto es un documento introductorio y de orientación de
> arquitectura, NO un diseño validado ni un esquema de construcción. Los conceptos
> y cálculos son correctos y verificables, pero cualquier construcción real requiere
> diseño detallado, selección de componentes verificada y **validación en banco con
> instrumentos**. Medir antes de creer.

---

## 1. Por qué un MPPT importa para la transición energética

Un panel solar no entrega su máxima potencia automáticamente. Su punto de máxima
potencia (MPP) cambia con la luz, la temperatura y la carga. Un controlador **MPPT**
(*Maximum Power Point Tracking*) ajusta continuamente las condiciones para extraer
la mayor potencia posible del panel en cada momento.

La diferencia es real: un cargador MPPT bien hecho puede extraer 20-30% más energía
de los mismos paneles que un cargador simple (PWM básico). Para alguien con
recursos limitados —el 99% al que apunta este trabajo— ese 20-30% extra de los
mismos paneles es la diferencia entre tener energía suficiente o no. Un MPPT no es
un lujo: es exprimir cada vatio del panel que ya se compró.

Por eso un MPPT abierto, eficiente y construible es una pieza central de una
transición energética accesible. No basta con generar; hay que aprovechar bien lo
generado.

---

## 2. El buck síncrono — la base

### 2.1 Qué es un convertidor buck

Un **buck** es un convertidor DC-DC reductor: toma un voltaje de entrada alto y lo
convierte en uno más bajo, conservando la potencia (baja el voltaje, sube la
corriente). Para MPPT solar es la topología correcta cuando el panel entrega más
voltaje que la batería — por ejemplo, paneles de 100-200V cargando una batería de
48V.

El principio: un interruptor (MOSFET) conmuta rápidamente, troceando el voltaje de
entrada. Un inductor y un capacitor promedian esos trozos en un voltaje de salida
suave y menor. El ciclo de trabajo (qué fracción del tiempo el interruptor está
encendido) determina el voltaje de salida:

```
Vout = D × Vin       (D = ciclo de trabajo, de 0 a 1)
```

### 2.2 Qué hace "síncrono" al buck síncrono

Un buck simple usa **un MOSFET + un diodo**. El diodo conduce la corriente de
retorno del inductor cuando el MOSFET está apagado. El problema: un diodo pierde
energía (cae ~0.5-0.7V × la corriente que pasa). A corrientes altas, esa pérdida es
grande y se vuelve calor.

El buck **síncrono** reemplaza ese diodo por un **segundo MOSFET** (el MOSFET de
lado bajo o *low-side*). Los dos MOSFETs forman un **medio puente**:

- **MOSFET de lado alto (high-side):** conmuta la entrada hacia el inductor.
- **MOSFET de lado bajo (low-side, síncrono):** reemplaza al diodo, conduce la
  corriente de retorno con la resistencia baja de su canal (Rds_on) en vez de la
  caída de un diodo.

El resultado: **mucha menos pérdida en la conducción de retorno.** A 50-60A, donde
un diodo perdería decenas de vatios, el MOSFET síncrono pierde una fracción. Por eso
todos los cargadores MPPT serios usan rectificación síncrona.

### 2.3 El dead-time — la misma disciplina del puente H

Como los dos MOSFETs forman un medio puente, aplica la misma regla de oro que en un
inversor: **nunca pueden conducir los dos a la vez** (sería un cortocircuito de la
entrada a tierra — *shoot-through*). Entre apagar uno y encender el otro se inserta
un **dead-time**: un pequeño retardo de seguridad.

Igual que en el inversor, el dead-time se mide en **nanosegundos** (decenas a
cientos), nunca en microsegundos. Es una fracción pequeña del periodo de
conmutación. Un dead-time del tamaño del periodo apagaría el convertidor; un
dead-time nulo destruiría los MOSFETs. El valor correcto está atado al tiempo de
conmutación real de los MOSFETs y los drivers, y se valida midiendo.

---

## 3. El buck dual interleaved (180°) — la evolución

### 3.1 Qué es

El **buck síncrono dual interleaved** son **dos convertidores buck síncronos en
paralelo**, cada uno con su propio inductor (toroidal) y su propio medio puente,
compartiendo la entrada (panel) y la salida (batería). La clave: **conmutan
desfasados 180°** — cuando una fase está en su periodo de encendido, la otra está
en el opuesto, alternándose.

```
         +--- [medio puente 1] --- [inductor 1] ---+
Panel ---+                                          +--- Bateria
         +--- [medio puente 2] --- [inductor 2] ---+
              (desfasado 180 grados respecto al 1)
```

### 3.2 La magia del desfase de 180°: cancelación de rizado

Como las dos fases entregan corriente en momentos opuestos del ciclo, sus rizados
de corriente **se cancelan parcialmente** en la salida. Esto produce dos beneficios:

**El rizado de corriente de salida se reduce drásticamente.** Las dos ondas de
rizado, desfasadas 180°, se suman cancelándose. La batería ve una corriente mucho
más suave — mejor para su vida útil y menos estrés en los capacitores.

**La frecuencia efectiva del rizado se duplica.** Aunque cada fase conmute a, por
ejemplo, 50 kHz, la salida ve rizado a 100 kHz. Rizado de mayor frecuencia es más
fácil de filtrar: se necesita menos capacitancia, componentes más pequeños y
baratos.

### 3.3 El beneficio decisivo: repartir la corriente

Aquí está la razón principal por la que el interleaved importa a corrientes altas, y
es pura física. Las pérdidas de conducción van con el **cuadrado de la corriente**
(I²×Rds_on). Repartir la corriente entre dos fases tiene un efecto cuadrático:

| Configuración | Corriente por MOSFET | Pérdida relativa por MOSFET |
|---------------|---------------------|------------------------------|
| 1 fase (buck simple) | I completa (ej. 60A) | referencia (ej. ~144 W*) |
| 2 fases (interleaved) | I/2 (ej. 30A) | **la cuarta parte** (ej. ~36 W*) |

*Ejemplo ilustrativo con Rds_on de 40 mΩ para un MOSFET de 250V. Los valores reales
dependen del MOSFET elegido; la **proporción (factor 4)** es la que importa.

Partir la corriente a la mitad reduce la pérdida de conducción a **la cuarta parte
por MOSFET** (porque la mitad de la corriente, al cuadrado, es un cuarto). A
corrientes altas (50-60A), esto es la diferencia entre un diseño térmicamente
viable y uno imposible de enfriar. **Por eso los MPPT de alta corriente usan
interleaved: no es sofisticación gratuita, es lo que hace viable la potencia alta.**

### 3.4 Ventajas resumidas del interleaved

- Menor rizado de salida y de entrada (mejor para la batería y para el seguimiento
  del MPP — el panel "ve" una carga más estable).
- Reparto de corriente: cada fase y cada componente maneja la mitad, con menos
  calor por punto y componentes más accesibles.
- Frecuencia de rizado duplicada: filtrado más fácil y barato.
- Calor distribuido en dos zonas en vez de concentrado: más fácil de disipar.
- Eficiencia alta sostenida en un rango amplio de corriente.

---

## 4. Caso de estudio: rangos de un MPPT de ~3 kW

Para aterrizar los conceptos, un ejemplo de objetivos de diseño (valores de estudio,
a validar en construcción real):

| Parámetro | Valor |
|-----------|-------|
| Voltaje de entrada (panel) | 100 – 200 V |
| Corriente de entrada máxima | 30 A |
| Voltaje de salida (batería) | 48 V |
| Corriente de salida | 50 – 60 A |
| Potencia de salida máxima | ~2880 W |
| Ciclo de trabajo (D = Vout/Vin) | 24 % (a 200V) a 48 % (a 100V) |
| Corriente por fase (interleaved) | ~30 A cada una |

### Punto crítico de seguridad — voltaje de los MOSFETs

En un buck, **los MOSFETs ven el voltaje de ENTRADA completo**, más las
sobretensiones de conmutación (ringing, típicamente 20-50% extra). Con entrada de
hasta 200V:

```
voltaje minimo del MOSFET = 200V × 1.3 (margen) = 260V
-> usar MOSFETs de 250-300V (NO de 100V)
```

**Advertencia:** los MOSFETs de 100V (comunes en etapas de 48V como un inversor) se
destruirían al instante con 200V de entrada. El MPPT con entrada de alto voltaje es
otra categoría de componente. Esto debe verificarse en el datasheet de cada MOSFET
antes de cualquier construcción.

---

## 5. Ruta de prototipado recomendada (estudio incremental)

Fiel al método de no saltar a la complejidad antes de dominar la base:

```
PASO 1   Validar UNA fase de buck sincrono (~30A)
         -> control PWM, dead-time en ns, medio puente, sensado, MPPT basico
         -> medir en banco: onda de conmutacion, eficiencia, termica
PASO 2   Replicar a DOS fases con desfase de 180 grados
         -> generar las dos PWM desfasadas, validar cancelacion de rizado
         -> validar reparto de corriente entre fases (balanceo)
PASO 3   Integrar el algoritmo MPPT completo y la gestion de carga de bateria
```

**Diseñar la fase 1 pensada para replicarse** (mismo inductor, mismo medio puente,
mismos MOSFETs) hace que agregar la fase 2 sea un paso natural, no un rediseño. Es
el mismo principio de construir la base lista para la extensión futura.

**Cada paso se valida en banco antes del siguiente.** El interleaved sobre una fase
validada es elegante; sobre una base no entendida, es difícil de depurar.

---

## 6. Validación comercial: una arquitectura probada, no experimental

Un argumento de credibilidad importante para quien dude de adoptar esta topología:
**no es experimental ni teórica — es una arquitectura con más de 15 años de uso
probado en productos comerciales de gama alta.**

El caso de referencia más claro es la familia **OutBack FlexMax 60/80**, cargadores
MPPT comerciales serios. Datos verificables de su documentación:

- Su manual del propietario data de 2008 — más de 15 años en el mercado.
- Manejan corrientes de salida de 60 y 80 amperios respectivamente — exactamente el
  rango alto donde el interleaved se justifica.
- Reducen voltaje de panel alto (hasta 150V DC en el FM60) a una batería de menor
  voltaje — la topología buck reductor.
- Operan a su corriente máxima nominal gracias a gestión térmica activa — el manejo
  de calor que el reparto de corriente del interleaved facilita.
- Aumentan el rendimiento del arreglo solar hasta 30% frente a controladores no-MPPT.

**Evidencia física de la topología (observación directa de hardware).** Al abrir un
FlexMax, se observan **dos componentes magnéticos grandes (inductores toroidales)**.
Dos inductores es la firma física característica de un buck de **dos fases**: cada
fase tiene su propio inductor. Esta observación directa del hardware —más confiable
que cualquier hoja de marketing— es fuertemente consistente con una arquitectura
dual interleaved.

**Honestidad de la inferencia:** la documentación pública del fabricante describe el
*qué* (MPPT, buck reductor, 60-80A, gestión térmica) pero no detalla públicamente la
*topología interna exacta*. La conclusión de que es dual interleaved es una
inferencia técnica fuerte, basada en: (a) la observación física de dos inductores,
(b) que a 60-80A el interleaved es la solución estándar de la industria para
repartir corriente y calor, y (c) que es la práctica de ingeniería típica para ese
rango de potencia. Es una inferencia sólida y bien fundada, no una confirmación
documental de la topología interna.

**Lo que esto significa.** Quien adopte esta arquitectura no apuesta por algo
exótico: converge en la misma solución que un fabricante de gama alta empleó durante
más de una década para resolver el mismo problema (corrientes altas, gestión
térmica, MPPT eficiente). La diferencia no está en la física —que es probada— sino
en la **filosofía de acceso**: el producto comercial es cerrado, caro, y cuando
falla se repara en servicio o se descarta; una versión abierta de la misma
arquitectura puede entenderse, construirse, repararse y enseñarse. Misma ingeniería
madura, distinta accesibilidad.

---

## 7. Por qué esta arquitectura es para el desarrollo futuro del 99%

Esta es la argumentación de por qué el buck síncrono interleaved merece ser una
arquitectura de referencia para quien quiera participar en una transición energética
accesible:

**Exprime cada vatio del panel.** Un MPPT eficiente extrae 20-30% más de los mismos
paneles. Para quien no puede comprar más paneles, sacar más de los que tiene es la
forma más accesible de tener más energía.

**Reparte la corriente en componentes accesibles.** El interleaved permite manejar
corrientes altas (50-60A, ~3kW) sin necesitar componentes exóticos o carísimos.
Cada fase usa MOSFETs e inductores de gama media que cualquiera puede conseguir, en
vez de un único componente gigante de gama alta. Es potencia alta con piezas
accesibles.

**Es escalable y modular.** La misma arquitectura de una fase se replica: dos fases
para más corriente, tres o cuatro si se necesita aún más. Quien domina una fase
domina el patrón completo. Esto la hace ideal para aprender, construir por etapas, y
crecer según el presupuesto y la necesidad lo permitan.

**Es comprensible y reparable.** A diferencia de un cargador comercial cerrado (caja
negra que cuando falla se tira), un diseño abierto basado en esta arquitectura puede
entenderse, repararse y mejorarse. El conocimiento queda a la vista. Quien lo
construye, lo entiende; quien lo entiende, puede arreglarlo y enseñarlo.

**Es eficiente donde importa.** La rectificación síncrona y la cancelación de rizado
dan eficiencia alta — menos energía desperdiciada en calor significa más energía
útil de la batería y menos necesidad de disipación costosa.

En conjunto: una arquitectura que entrega **mucha potencia de forma eficiente, con
componentes accesibles, de manera comprensible y reparable, escalable según el
bolsillo**. Eso es exactamente lo que una transición energética para el 99%
necesita — no la tecnología más cara y cerrada, sino la que pone energía eficiente
en manos de quien la necesita, con el conocimiento para mantenerla.

---

## 8. Lo que este documento NO es (honestidad de alcance)

- **No es un diseño validado.** Es una introducción de arquitectura y material de
  estudio. Cualquier construcción requiere diseño detallado de inductores,
  selección de MOSFETs verificada, esquema de control, y protecciones.
- **No sustituye la validación en banco.** Los conceptos son correctos; el
  comportamiento real (eficiencia, térmica, rizado, estabilidad del MPPT) se mide
  con instrumentos, no se asume.
- **Los valores numéricos son de estudio.** Los cálculos del caso de ejemplo son
  correctos para esos supuestos, pero los valores reales de cada componente se
  verifican en su datasheet y se confirman midiendo.
- **Involucra alto voltaje y corrientes altas.** La construcción requiere
  competencia en electrónica de potencia y respeto a las normas de seguridad.

---

*Documento de estudio y orientación de arquitectura para la transición energética
abierta. Presentado como alternativa para quien quiera diseñar, prototipar y validar
un cargador MPPT eficiente y accesible. El objetivo: que el conocimiento de cómo
aprovechar bien la energía solar esté disponible para quien lo necesite —no como
caja negra, sino con el porqué a la vista, para entender, construir, reparar y
enseñar. Medir antes de creer.*
