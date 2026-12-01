# Sim-IPT — Caracterización FEM 3D de un Acoplador Inductivo Planar Cuadrado

[![Software](https://img.shields.io/badge/FEM-COMSOL%20Multiphysics-005596)](https://www.comsol.com/)
[![Automation](https://img.shields.io/badge/Automatizaci%C3%B3n-MATLAB-e16737)](https://www.mathworks.com/)
[![Document](https://img.shields.io/badge/Paper-LaTeX%20%28IEEEtran%29-008080)](./ALL_xx-TIE-xxxx.tex)
[![Frequency](https://img.shields.io/badge/Frecuencia-85%20kHz-blue)](#parámetros-geométricos-y-físicos)
[![Institution](https://img.shields.io/badge/Universidad%20de%20Zaragoza-M%C3%A1ster%20Ing.%20Electr%C3%B3nica-9d2235)](#autores-y-contexto-académico)

Este repositorio contiene el artículo científico en LaTeX (**formato IEEE Transactions on Industrial Electronics**) y las figuras de resultados correspondientes al modelado tridimensional por elementos finitos (FEM) y caracterización paramétrica de un **acoplador magnético planar cuadrado con esquinas redondeadas y blindaje pasivo ferrita-aluminio** para sistemas de **transferencia de potencia inductiva (IPT)** operando a **85 kHz**.

> 📄 **Documento compilado:** [`Trabajo_Articulo_FEM_875159_884104.pdf`](./Trabajo_Articulo_FEM_875159_884104.pdf)  
> 📝 **Fuente LaTeX principal:** [`ALL_xx-TIE-xxxx.tex`](./ALL_xx-TIE-xxxx.tex)

---

## 📋 Resumen del Proyecto

Mediante una plataforma de simulación automatizada que acopla **MATLAB** y **COMSOL Multiphysics**, se evalúan las inductancias propias ($L_{TX}$, $L_{RX}$), la inductancia mutua ($M$) y el factor de acoplamiento ($k$) de dos bases magnéticas idénticas (transmisora y receptora) frente a:

1. **Separación vertical ($d_z$)** entre bobinas alineadas.
2. **Desalineamiento lateral en el plano $XY$ ($d_x, d_y$)** a una distancia vertical fija.

Tomando como criterio de viabilidad técnica y eficiencia un umbral mínimo de acoplamiento de $k = 0{,}15$, el acoplador diseñado permite operar hasta una **separación vertical de $\approx 175\text{ mm}$** y tolera **desalineamientos laterales de hasta $\approx 140\text{ mm}$** (con $d_z = 50\text{ mm}$), evidenciando además el punto nulo ($M = 0$) y la inversión de flujo ($M < 0$) para desplazamientos superiores.

<p align="center">
  <img src="Figuras/capas_acoplador.png" alt="Disposición 3D del acoplador planar" width="460"/>
  <br/>
  <em>Disposición tridimensional del devanado conductor cuadrado con esquinas redondeadas, concentrador de ferrita y blindaje de aluminio.</em>
</p>

---

## Parámetros Geométricos y Físicos

El sistema está formado por dos acopladores simétricos (TX y RX) con las siguientes especificaciones de diseño y propiedades de material:

| Elemento | Parámetro / Propiedad | Valor |
| :--- | :--- | :---: |
| **Devanado (TX / RX)** | Longitud interior ($l_{int}$) | $195\text{ mm}$ |
| | Ancho de sección ($w$) | $85\text{ mm}$ |
| | Radio interior de esquina ($r_{int}$) | $40\text{ mm}$ |
| | Espesor ($t$) | $5\text{ mm}$ |
| | Número de espiras ($n$) | $8$ |
| | Corriente nominal ($I$) | $10\text{ A}$ |
| **Ferrita (TX / RX)** | Ancho $\times$ Profundidad ($W_{fer} \times d_{fer}$) | $410 \times 410\text{ mm}$ |
| | Espesor ($t_{fer}$) | $7\text{ mm}$ |
| | Permeabilidad relativa ($\mu_r$) | $2000$ |
| | Conductividad eléctrica ($\sigma_{fer}$) | $0{,}2\text{ S/m}$ |
| **Blindaje de Aluminio (TX / RX)** | Ancho $\times$ Profundidad ($W_{Al} \times d_{Al}$) | $500 \times 580\text{ mm}$ |
| | Espesor ($t_{Al}$) | $10\text{ mm}$ |
| | Conductividad eléctrica ($\sigma_{Al}$) | $2{,}2 \times 10^7\text{ S/m}$ |
| **Sistema General** | Frecuencia de operación ($f$) | $85\text{ kHz}$ |
| | Radio del dominio esférico de aire ($R_{air}$) | $3\text{ m}$ |

---

## ⚙️ Modelado FEM y Metodología de Simulación

### Configuración en COMSOL Multiphysics
* **Física:** Módulo de Campos Magnéticos (*Magnetic Fields*, `mf`) en el dominio de la frecuencia ($f = 85\text{ kHz}$).
* **Dominio y contornos:** Esfera de aire de radio $R_{air} = 3\text{ m}$; concentradores de ferrita mediante ley de Ampère en sólidos (comportamiento lineal, $\mu_r = 2000$); blindaje de aluminio mediante *Impedance Boundary Condition*.
* **Mallado:** Elementos tetraédricos libres (*Free Tetrahedral*) con refinamiento en zonas de mayor gradiente y tamaño acotado en el devanado entre $t/4$ ($1{,}25\text{ mm}$) y $3t$ ($15\text{ mm}$).

### Flujo Automatizado MATLAB–COMSOL y Barridos Paramétricos

```mermaid
flowchart LR
    A["1. Generación de modelos (.mph)<br/>Geometría y excitaciones (dx, dy, dz, ITX, IRX)"] --> B["2. Ejecución del solver FEM<br/>Resolución automática en COMSOL"]
    B --> C["3. Extracción de variables<br/>LTX, LRX y M"]
    C --> D["4. Posprocesado en MATLAB<br/>Cálculo de k y generación de gráficas"]
```

Cada posición geométrica se simula con dos excitaciones independientes ($I_{TX} = 0\text{ A}, I_{RX} = 10\text{ A}$ y viceversa) para obtener $L_{TX}$, $L_{RX}$, $M$ y el factor de acoplamiento:

$$k = \frac{\lvert M \rvert}{\sqrt{L_{TX} L_{RX}}}$$

* **Barrido en el eje $z$ (separación vertical):** $d_z \in [10, 300]\text{ mm}$ con paso de $10\text{ mm}$ (**30 posiciones**, con $d_x = d_y = 0$).
* **Barrido transversal en $XY$ (desalineamiento lateral):** $d_x, d_y \in [-200, +200]\text{ mm}$ con incremento de $40\text{ mm}$ por eje (**121 posiciones** en malla $11 \times 11$, con $d_z = 50\text{ mm}$).

---

## 📊 Resultados Principales

### 1. Variación de la distancia vertical ($d_z$)
* Las autoinductancias $L_{TX}$ y $L_{RX}$ coinciden exactamente por simetría y decrecen conforme aumenta el entrehierro hasta estabilizarse en el valor del acoplador aislado.
* La inductancia mutua $M$ presenta un decaimiento aproximadamente exponencial hacia cero.
* Para el criterio $k \ge 0{,}15$, el rango operativo vertical alcanza **$\approx 175\text{ mm}$**.

| Autoinductancia ($L_{TX}, L_{RX}$) | Inductancia mutua ($M$) | Factor de acoplamiento ($k$) |
| :---: | :---: | :---: |
| <img src="Figuras/inductancia10.svg" alt="Autoinductancia vs dz" width="270"/> | <img src="Figuras/inductanciaMutua.svg" alt="Inductancia mutua vs dz" width="270"/> | <img src="Figuras/factorAcomp.svg" alt="Factor de acoplamiento vs dz" width="270"/> |

### 2. Variación del desalineamiento lateral ($d_x, d_y$) a $d_z = 50\text{ mm}$
* Las autoinductancias disminuyen hacia las esquinas del dominio barrido donde el solapamiento es mínimo.
* La inductancia mutua se anula en el punto de cancelación de flujos ($\phi_b = \phi_t \Rightarrow M = 0$) y pasa a ser negativa ($M < 0$) cuando la bobina receptora concatena principalmente el flujo de retorno.
* Con $k \ge 0{,}15$, el acoplador admite desalineamientos laterales de hasta **$\approx 140\text{ mm}$**.

| Autoinductancia Receptor ($L_{RX}$) | Autoinductancia Transmisor ($L_{TX}$) |
| :---: | :---: |
| <img src="Figuras/inductanciaL_RX3D.svg" alt="Autoinductancia RX 3D" width="380"/> | <img src="Figuras/inductanciaL_TX3D.svg" alt="Autoinductancia TX 3D" width="380"/> |

| Inductancia Mutua ($M$) | Factor de Acoplamiento ($k$) |
| :---: | :---: |
| <img src="Figuras/inductanciaMutua3D.svg" alt="Inductancia mutua 3D" width="380"/> | <img src="Figuras/factorAcopl3D.svg" alt="Factor de acoplamiento 3D" width="380"/> |

---

## 📁 Estructura del Repositorio

```text
Sim-IPT/
├── .gitignore                             # Exclusión de archivos auxiliares de LaTeX y temporales
├── README.md                              # Documentación del repositorio
├── ALL_xx-TIE-xxxx.tex                    # Manuscrito principal en LaTeX (plantilla IEEE TIE)
├── IEEEtranTIE.cls                        # Clase de documento IEEE Transactions on Industrial Electronics
├── Trabajo_Articulo_FEM_875159_884104.pdf # Versión final compilada del artículo
├── Bibliography/
│   ├── BIB_xx-TIE-xxxx.bib                # Base de datos bibliográfica (15 referencias)
│   ├── IEEEtranTIE.bst                    # Estilo de bibliografía IEEE
│   └── ...                                # Archivos auxiliares IEEEabrv / IEEEfull / IEEEexample
├── docs/
│   └── Cambios.png                        # Notas y criterios de revisión del trabajo
├── Figuras/
│   ├── capas_acoplador.png                # Esquema 3D de capas del acoplador
│   ├── inductancia10.svg                  # LTX y LRX frente a dz
│   ├── inductanciaMutua.svg               # M frente a dz
│   ├── factorAcomp.svg / .pdf             # Factor k frente a dz
│   ├── inductanciaL_RX3D.svg              # LRX frente a (dx, dy)
│   ├── inductanciaL_TX3D.svg              # LTX frente a (dx, dy)
│   ├── inductanciaMutua3D.svg             # M frente a (dx, dy)
│   └── factorAcopl3D.svg                  # Factor k frente a (dx, dy)
└── svg-inkscape/                          # Archivos PDF/PDF_TEX generados por el paquete svg de LaTeX
```

---

## 🛠️ Compilación del Artículo (LaTeX)

### Requisitos
* Distribución LaTeX completa (TeX Live o MiKTeX) con soporte para `pdflatex` y `bibtex`.
* **Inkscape** accesible desde el `PATH` del sistema (necesario para que el paquete `\usepackage{svg}` convierta las figuras `.svg` mediante `--shell-escape`).

### Comandos de compilación

```bash
pdflatex -interaction=nonstopmode -shell-escape ALL_xx-TIE-xxxx.tex
bibtex ALL_xx-TIE-xxxx
pdflatex -interaction=nonstopmode -shell-escape ALL_xx-TIE-xxxx.tex
pdflatex -interaction=nonstopmode -shell-escape ALL_xx-TIE-xxxx.tex
```

---

## Autores y Contexto Académico

* **Carlos Ríos** — `875159@unizar.es`
* **Lydia Virto** — `884104@unizar.es`

Trabajo desarrollado para la asignatura de **Simulación Electromagnética por Elementos Finitos**, del **Máster en Ingeniería Electrónica** de la **Universidad de Zaragoza** (Zaragoza, España — Octubre de 2026).
