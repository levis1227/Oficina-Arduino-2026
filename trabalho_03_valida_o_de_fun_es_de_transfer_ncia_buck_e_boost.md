**UNIVERSIDADE FEDERAL DO CEARÁ (UFC)**  
**Departamento de Engenharia Elétrica (DEE)**  
**Engenharia Elétrica**

# TRABALHO 03: VALIDAÇÃO DE FUNÇÕES DE TRANSFERÊNCIA DOS CONVERSORES CC-CC BUCK E BOOST OPERANDO EM MODO DE CONDUÇÃO CONTÍNUA (MCC)

**Prof.:** René Pastor Torrico Bascopé  
**Local e Data:** Fortaleza, 14 de setembro de 2026  

---

## 1. INTRODUÇÃO

O objetivo do trabalho é validar as funções de transferência teóricas dos conversores CC-CC Buck e Boost mediante a função *AC Sweep* de algum simulador. O procedimento consiste em seguir os seguintes passos:

Dadas as especificações e considerações do conversor, encontrar os parâmetros do circuito de potência, que são: a indutância do indutor $L$, a capacitância do capacitor $C$, a resistência do resistor $R$, a razão cíclica $D$, a corrente $I_c$ e a tensão $V_{ap}$ em regime permanente. Logo, usando as funções de transferência teóricas obtidas em sala de aula, traçar os diagramas de Bode usando algum programa (Mathcad, Matlab ou outros). Finalmente, usando o *AC Sweep* de algum programa de simulação, obter os diagramas de Bode para logo comparar com os diagramas de Bode teóricos. Daí comparar a similaridade das curvas de ganho e fase.

---

## 2. CONVERSOR CC-CC BUCK

### 2.1 Especificações e Considerações

#### A. Especificações
* $P_o := 600 \text{ [W]}$
* $V_i := 200 \text{ [V]}$
* $V_o := 60 \text{ [V]}$

#### B. Considerações
* $f_s := 20000 \text{ [Hz]}$
* $\Delta V_o := 0.3 \text{ [V]}$
* $\Delta I_{Lo} := 2 \text{ [A]}$

---

### 2.2. Determinação de Parâmetros do Conversor

Neste tópico são encontrados os parâmetros do circuito de potência mostrado na **Fig. 1**.

> **[Fig. 1]** *(a) Topologia do conversor CC-CC Buck e (b) principais formas de onda ($v_{GS}$, $v_{Lo}$, $i_{Lo}$, $i_{Co}$).*

#### A. Razão Cíclica
$$D := \frac{V_o}{V_i} = 0.3$$

#### B. Indutor $L_o$
$$L_o := \frac{(V_i - V_o) \cdot D}{f_s \cdot \Delta I_{Lo}} = 1.05 \times 10^{-3} \text{ [H]}$$

#### C. Capacitor $C_o$
$$C_o := \frac{\Delta I_{Lo}}{8 \cdot f_s \cdot \Delta V_o} = 4.167 \times 10^{-5} \text{ [F]}$$

$$R_{se} := \frac{\Delta V_o}{\Delta I_{Lo}} = 0.15 \text{ [}\Omega\text{]}$$

#### D. Resistor de Carga $R_o$
$$R_o := \frac{V_o^2}{P_o} = 6 \text{ [}\Omega\text{]}$$

---

### 2.3. Circuito de Pequeno Sinal do Conversor CC-CC Buck

O circuito de pequeno sinal do conversor CC-CC Buck é mostrado na **Fig. 2**.

> **[Figura 2]** *Circuito de pequeno sinal do conversor CC-CC Buck (modelo da chave PWM com fonte controlada de corrente $I_c \hat{d}$, fonte controlada de tensão $\frac{V_{ap}}{D}\hat{d}$, transformador ideal $1:D$, indutor $sL$, capacitor $\frac{1}{sC}$ com $R_e$, e carga $R$).*

---

### 2.4. Validação das Funções de Transferência

#### A. FT Nº 1: $G(s) = \frac{v_o(s)}{v_i(s)}$ para $\hat{d} = 0$

$$G(s) = \frac{D \cdot R_o + (C_o \cdot D \cdot R_{se} \cdot R_o) \cdot s}{C_o \cdot L_o \cdot (R_{se} + R_o) \cdot s^2 + (L_o + C_o \cdot R_{se} \cdot R_o) \cdot s + R_o}$$

A variável de Laplace é um número complexo definido por:
$$s = j \cdot \omega$$
onde $j = \sqrt{-1}$ e $\omega = 2 \cdot \pi \cdot f$. Então, $s = j \cdot (2 \cdot \pi \cdot f)$:

$$G(\omega) := D \cdot \frac{1 + (C_o \cdot R_{se}) \cdot (j \cdot \omega)}{C_o \cdot L_o \left(\frac{R_{se}}{R_o} + 1\right) \cdot (j \cdot \omega)^2 + \left(\frac{L_o}{R_o} + C_o \cdot R_{se}\right) \cdot (j \cdot \omega) + 1}$$

* **Faixa de frequência (Mathcad):** $\omega := 6.283, 50 .. 6283185$
* **[Fig. 3]** *Diagrama de Bode teórico da FT $G(s)$: (a) ganho $20 \cdot \log(|G(\omega)|)$, (b) fase $\arg(G(\omega)) \cdot \frac{180}{\pi}$.*
* **[Fig. 4]** *Circuito de simulação para obter o diagrama de Bode da FT $G(s)$ usando AC Sweep do PSIM.*
* **[Fig. 5]** *Diagrama de Bode da FT $G(s)$ usando AC Sweep do programa PSIM: (a) ganho, (b) fase.* *(Observação no documento: **REFAZER**)*

---

#### B. FT Nº 2: $G_1(s) = \frac{v_o(s)}{d(s)}$ para $\hat{v}_i = 0$

$$G_1(s) = \frac{V_i \cdot R_o + (V_i \cdot C_o \cdot R_{se} \cdot R_o) \cdot s}{C_o \cdot L_o \cdot (R_{se} + R_o) \cdot s^2 + (L_o + C_o \cdot R_{se} \cdot R_o) \cdot s + R_o}$$

Simplificando em função de $\omega$:
$$G_1(\omega) := V_i \cdot \frac{1 + (C_o \cdot R_{se}) \cdot (j \cdot \omega)}{C_o \cdot L_o \left(\frac{R_{se}}{R_o} + 1\right) \cdot (j \cdot \omega)^2 + \left(\frac{L_o}{R_o} + C_o \cdot R_{se}\right) \cdot (j \cdot \omega) + 1}$$

* **[Fig. 6]** *Diagrama de Bode teórico da FT $G_1(s)$: (a) ganho, (b) fase.*
* **[Fig. 7]** *Circuito de simulação para obter o diagrama de Bode da FT $G_1(s)$ usando AC Sweep do PSIM.* *(Observação no documento: **REFAZER**)*
* **[Fig. 8]** *Diagrama de Bode da FT $G_1(s)$ usando AC Sweep do PSIM: (a) ganho, (b) fase.* *(Observação no documento: **REFAZER**)*

---

#### C. FT Nº 3: $G_2(s) = \frac{v_i(s)}{d(s)}$ para $\hat{v}_o = 0$

$$G_2(s) = \frac{[-(R_i \cdot C_i \cdot s + 1)] \cdot (D \cdot V_i + L_o \cdot I_c \cdot s)}{C_i \cdot L_o \cdot s^2 + (C_i \cdot R_i \cdot D^2) \cdot s + D^2}$$

Considerando:
* $r_v := \frac{V_i}{V_o} = 3.333$
* $C_i := r_v^2 \cdot C_o = 4.63 \times 10^{-4} \text{ [F]}$
* $R_i := \frac{R_{se}}{r_v^2} = 0.014 \text{ [}\Omega\text{]}$
* $I_c := \frac{P_o}{V_o} = 10 \text{ [A]}$

Em função de $\omega$:
$$G_2(\omega) := \frac{[-[R_i \cdot C_i \cdot (j \cdot \omega) + 1]] \cdot [D \cdot V_i + L_o \cdot I_c \cdot (j \cdot \omega)]}{C_i \cdot L_o \cdot (j \cdot \omega)^2 + (C_i \cdot R_i \cdot D^2) \cdot (j \cdot \omega) + D^2}$$

* **[Figura 9]** *Diagrama de Bode teórico da FT $G_2(s)$: (a) ganho, (b) fase.*
* **NOTA:** *Acredita-se que em baixa frequência o ângulo de fase é $+180^\circ$ elétricos, porém, devido a limitações do Mathcad, em baixa frequência o ângulo de fase é mudado para $-180^\circ$ elétricos. Ideal é verificar usando Matlab.*
* **[Fig. 10]** *Circuito de simulação para obter o diagrama de Bode da FT $G_2(s)$ usando AC Sweep do PSIM.*
* **[Fig. 11]** *Diagrama de Bode da FT $G_2(s)$ usando AC Sweep do PSIM: (a) ganho, (b) fase.* *(Observação no documento: **REFAZER**)*

---

#### D. FT Nº 4: $G_3(s) = \frac{i_{Lo}(s)}{d(s)}$ para $\hat{v}_i = 0$

$$G_3(s) = \frac{V_i \cdot [C_o \cdot (R_{se} + R_o) \cdot s + 1]}{C_o \cdot L_o \cdot (R_{se} + R_o) \cdot s^2 + (L_o + C_o \cdot R_{se} \cdot R_o) \cdot s + R_o}$$

Colocando em função de $\omega$, resulta:
$$G_3(\omega) := \frac{V_i \cdot [C_o \cdot (R_{se} + R_o) \cdot (j \cdot \omega) + 1]}{C_o \cdot L_o \cdot (R_{se} + R_o) \cdot (j \cdot \omega)^2 + (L_o + C_o \cdot R_{se} \cdot R_o) \cdot (j \cdot \omega) + R_o}$$

* **[Fig. 12]** *Diagrama de Bode teórico da FT $G_3(s)$: (a) ganho, (b) fase.*
* **[Fig. 13]** *Circuito de simulação para obter o diagrama de Bode da FT $G_3(s)$ usando AC Sweep do PSIM.*
* **[Fig. 14]** *Diagrama de Bode da FT $G_3(s)$ usando AC Sweep do PSIM: (a) ganho, (b) fase.* *(Observação no documento: **REFAZER**)*

---

#### E. FT Nº 5: $G_4(s) = \frac{v_o(s)}{i_{Lo}(s)}$ para $\hat{d} = 0$

$$G_4(s) = \frac{R_o \cdot (C_o \cdot R_{se} \cdot s + 1)}{C_o \cdot (R_{se} + R_o) \cdot s + 1}$$

Colocando em função da frequência, tem-se:
$$G_4(\omega) := \frac{R_o \cdot [C_o \cdot R_{se} \cdot (j \cdot \omega) + 1]}{C_o \cdot (R_{se} + R_o) \cdot (j \cdot \omega) + 1}$$

* **[Fig. 15]** *Diagrama de Bode teórico da FT $G_4(s)$: (a) ganho, (b) fase.*
* **[Fig. 16]** *Circuito de simulação para obter o diagrama de Bode da FT $G_4(s)$ usando AC Sweep do PSIM.*
* **[Fig. 17]** *Diagrama de Bode da FT $G_4(s)$ usando AC Sweep do PSIM: (a) ganho, (b) fase.* *(Observação no documento: **REFAZER**)*

---

#### F. FT Nº 6: $G_5(s) = \frac{v_i(s)}{i_{Lo}(s)}$ para $\hat{d} = \hat{v}_o = 0$

$$G_5(s) = -D \cdot \frac{(C_i \cdot R_{se} \cdot s + 1)}{C_i \cdot s}$$

Colocando em função da frequência $\omega$, resulta:
$$G_5(\omega) := -D \cdot \frac{[C_i \cdot R_{se} \cdot (j \cdot \omega) + 1]}{C_i \cdot (j \cdot \omega)}$$

* **[Figura 18]** *Diagrama de Bode teórico da FT $G_5(s)$: (a) ganho, (b) fase.* *(Observação no documento: **REFAZER**)*
* **[Figura 19]** *Circuito de simulação para obter o diagrama de Bode da FT $G_5(s)$ usando AC Sweep do programa PSIM.*
* **[Figura 20]** *Diagrama de Bode da FT $G_5(s)$ usando AC Sweep do programa PSIM: (a) ganho, (b) fase.* *(Observação no documento: **REFAZER**)*

---

## 3. CONVERSOR CC-CC BOOST

### 3.1 Especificações e Considerações

#### A. Especificações
* $P_o := 600 \text{ [W]}$
* $V_i := 60 \text{ [V]}$
* $V_o := 200 \text{ [V]}$

#### B. Considerações
* $f_s := 20000 \text{ [Hz]}$
* $\Delta V_o := 1 \text{ [V]}$
* $\Delta I_{Li} := 2 \text{ [A]}$

> **BASEADO NO BUCK, COMPLETAR PARA O CONVERSOR BOOST**

---

## 4. CONCLUSÕES

> **ESCREVER**

---

## REFERÊNCIAS BIBLIOGRÁFICAS

1. Vatché Vorpérian, *"Simplified Analysis of PWM Converters Using Model of PWM Switch Part I: Continuous Conduction Mode"*. IEEE Transactions on Aerospace and Electronic Systems, Vol. 24, No. 3, May 1990, pp. 490-496.
2. René P. T. Bascopé, *"Funciones de Transferencia de Convertidores CC-CC PWM Funcionando em Modo de Conducción Contínua - MCC"*, Notas de aula da disciplina de Eletrônica Industrial, 2026.
3. Programa Mathcad, Versión 13.
4. Programa PSIM, Version 9.1.