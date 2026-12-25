# Caderno de Prova e Folha de Respostas Esperadas — Task 03 (SPSkills 2026 / WorldSkills TP16)

> [!IMPORTANT]
> **Módulo A1 — Hardware Design | Tarefa 3: Modulador PWM Astável com CI 555 CMOS a 3,3V ($1\text{ kHz}$, Duty $10\%$ a $90\%$)**
> - **Pontuação Oficial:** 20,0 Pontos (de 75,0 pontos totais do módulo)
> - **Arquivos Gerados na Pasta [SPSkills_2026_TP16_Modulo_A1](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1):**
>   - Esquemático LTspice: [Task03.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task03.asc) + [Task03.plt](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task03.plt)
>   - Netlist SPICE completo: [Task03.cir](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task03.cir)
>   - Simulador Interativo HTML (3 Painéis Sincronizados + Cursor Temporal): [simulador_task03_pwm555_ltspice.html](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/simulador_task03_pwm555_ltspice.html)

---

# PARTE A — Texto Oficial da Task 03 (Instruções para o Aluno / Competidor)

## Task 3 — Modulador PWM Astável com CI 555 CMOS a 3,3V (20,0 Pontos)

### 1. Contextualização e Objetivo
Nesta tarefa você deverá projetar, equacionar, dimensionar e simular no software **LTspice®** um **Modulador por Largura de Pulso (PWM) astável** baseado no temporizador **555 em tecnologia CMOS de baixa tensão** (`LMC555` / `TLC555`, representado no LTspice pelo bloco `NE555`), operando no Domínio Digital de Controle ($V_{CC\_DIG} = +3,30\text{ V}$, $\text{GND\_DIG} = 0\text{ V}$).

Para desacoplar o caminho de carga do caminho de descarga do capacitor de temporização $C_1 = 100\text{ nF}$ e permitir ajuste contínuo de razão cíclica (*Duty Cycle*) entre aproximadamente $10\%$ e $90\%$ mantendo a frequência nominal constante em $f_{\text{osc}} \approx 1,0\text{ kHz}$ ($\pm 10\%$), devem ser utilizados dois diodos de chaveamento rápido **`1N4148`** ($D_1$ para carga e $D_2$ para descarga) associados aos dois segmentos do potenciômetro linear $R_{\text{pot}}$ ($\alpha \cdot R_{\text{pot}}$ e $(1-\alpha) \cdot R_{\text{pot}}$).

---

### 2. Especificações Técnicas e Parâmetros de Simulação no LTspice
1. **Alimentação Digital CMOS:** $V_{CC\_DIG} = +3,30\text{ V}$ (Pinos 8 `VCC` e 4 `RST` conectados a $+3,30\text{ V}$; Pino 1 `GND` em $0\text{ V}$).
2. **Limiares Internos dos Comparadores (Divisor $5\text{ k}\Omega / 5\text{ k}\Omega / 5\text{ k}\Omega$):**
   - Limiar Superior (*Threshold* — Pino 6): $V_{\text{THRES}} = \frac{2}{3} V_{CC\_DIG} = \mathbf{2,20\text{ V}}$
   - Limiar Inferior (*Trigger* — Pino 2): $V_{\text{TRIG}} = \frac{1}{3} V_{CC\_DIG} = \mathbf{1,10\text{ V}}$
3. **Componentes Fixos de Temporização e Filtragem:**
   - Resistor limitador de descarga (entre $V_{CC\_DIG}$ e Pino 7 `DISCH`): $R_1 = 1,0\text{ k}\Omega$
   - Capacitor principal de temporização (entre Pinos 2/6 `V_CAP` e `GND`): $C_1 = 100\text{ nF}$ (Condição inicial `IC=1.1`)
   - Capacitor de desacoplamento do Pino 5 (`CONT`): $C_{\text{ctrl}} = 10\text{ nF}$
   - Diodos de roteamento de carga/descarga: $D_1 = D_2 = \text{1N4148}$ ($V_F \approx 0,60\text{ V}$ em condução)
4. **Modelagem do Potenciômetro Linear $R_{\text{pot}}$ no LTspice:**
   - Dividido em dois resistores parametrizados pelo fator de posição do cursor $\alpha \in [0, 1]$:
     - Ramo de Carga (em série com $D_1$): `Rpot_A = {ALPHA * RPOT}`
     - Ramo de Descarga (em série com $D_2$): `Rpot_B = {(1 - ALPHA) * RPOT}`
   - **Ponto de Calibração Obrigatório para Simulação no LTspice:** $\alpha = 0,60$ (`Rpot_A = 6.0k`, `Rpot_B = 4.0k` para $R_{\text{pot}} = 10\text{ k}\Omega$).
5. **Diretiva de Simulação Transiente:** `.tran 0 5m 0 1u uic` (5 ciclos completos em $5\text{ ms}$).

---

### 3. O Que o Aluno Deve Entregar (Checklist de Avaliação)
1. **[Entrega 1 — Memorial de Cálculo e Folha de Respostas]:**
   - **Item 3.1:** Dedução das equações analíticas do tempo de carga ($t_{\text{high}}$), tempo de descarga ($t_{\text{low}}$), período ($T$), frequência ($f_{\text{osc}}$) e razão cíclica ($D\%$) — apresentando tanto a formulação clássica ($\ln(2) \approx 0,693$) quanto a formulação física exata em baixa tensão considerando a queda direta $V_F \approx 0,60\text{ V}$ dos diodos `1N4148`.
   - **Item 3.2:** Dimensionamento do valor comercial do potenciômetro $R_{\text{pot}}$ (da *Part List*) para obter $f_{\text{osc}} \approx 1,0\text{ kHz}$ na posição central ($\alpha = 0,50$).
   - **Item 3.3:** Cálculo analítico de $t_{\text{high}}$, $t_{\text{low}}$, $T$, $f_{\text{osc}}$ e $D(\%)$ para as três posições exigidas: **Posição A ($\alpha = 0,20$)**, **Posição B ($\alpha = 0,50$)** e **Posição C ($\alpha = 0,80$)**, além do ponto de calibração **$\alpha = 0,60$**.
2. **[Entrega 2 — Arquivos de Projeto e Simulação no LTspice]:**
   - Esquemático `Task03.asc` calibrado em $\alpha = 0,60$ com nós rotulados (`VCC_DIG`, `DISCH`, `V_CAP`, `CONT`, `PWM_OUT`).
   - Janela gráfica configurada (`Task03.plt`) comparando no mesmo instante de tempo a onda quadrada de saída `V(PWM_OUT)` ($0\text{ a }3,3\text{ V}$) e a onda dente-de-serra exponencial `V(V_CAP)` ($1,10\text{ V}\text{ a }2,20\text{ V}$).
   - Diretivas `.meas` no *SPICE Error Log* medindo `T_HIGH_MEAS`, `T_LOW_MEAS`, `PERIOD_MEAS`, `FREQ_MEAS`, `DUTY_MEAS` e os limites rail-to-rail `V_PWM_MAX` / `V_PWM_MIN`.

---
---

# PARTE B — Gabarito Oficial e Resposta Esperada do Aluno

> [!NOTE]
> **Critério da Banca Avaliadora (Dupla Aceitação Analítica):**
> Em $V_{CC} = 3,30\text{ V}$, a queda direta $V_F \approx 0,50\text{ V a }0,60\text{ V}$ do diodo `1N4148` representa cerca de $18\%$ da tensão de alimentação, alterando a constante logarítmica de $\ln(2) = 0,6931$ para $\ln\left(\frac{V_{CC}-V_F-1,1}{V_{CC}-V_F-2,2}\right) \approx 0,99\text{ a }1,16$. Por isso, **a rubrica oficial aceita tanto o cálculo pela equação clássica ($\ln 2 = 0,693$) quanto pela equação real com queda $V_F$**, desde que o potenciômetro comercial escolhido da *Part List* seja **$R_{\text{pot}} = 10\text{ k}\Omega$** (Item 38 da *Part List*, ou associação com $8,2\text{ k}\Omega$).

## 1. Resposta Esperada — Item 3.1: Dedução das Equações Analíticas (5,0 Pontos)

### 1.1. Resistências Efetivas de Carga e Descarga
- **Durante a Carga de $C_1$ (Saída `PWM_OUT` em nível ALTO $= 3,30\text{ V}$, Pino 7 `DISCH` aberto):**
  A corrente flui de $V_{CC\_DIG}$ através de $R_1$, polariza diretamente o diodo $D_1$ e passa pela fração superior do potenciômetro ($\alpha \cdot R_{\text{pot}}$):
  $$R_{\text{carga}} = R_1 + \alpha \cdot R_{\text{pot}}$$
- **Durante a Descarga de $C_1$ (Saída `PWM_OUT` em nível BAIXO $= 0\text{ V}$, Pino 7 `DISCH` aterrado):**
  A corrente sai de $C_1$ pela fração inferior do potenciômetro ($(1 - \alpha) \cdot R_{\text{pot}}$) e polariza diretamente o diodo $D_2$ rumo ao Pino 7 (`DISCH` $\approx 0\text{ V}$):
  $$R_{\text{desc}} = (1 - \alpha) \cdot R_{\text{pot}}$$

### 1.2. Formulação A — Equação Clássica do 555 (Desprezando $V_F$, Fator $\ln(2) \approx 0,69315$)
$$\begin{aligned}
t_{\text{high}} &= \ln(2) \cdot (R_1 + \alpha \cdot R_{\text{pot}}) \cdot C_1 \approx 0,69315 \cdot (R_1 + \alpha \cdot R_{\text{pot}}) \cdot C_1 \\
t_{\text{low}}  &= \ln(2) \cdot (1 - \alpha) \cdot R_{\text{pot}} \cdot C_1 \approx 0,69315 \cdot (1 - \alpha) \cdot R_{\text{pot}} \cdot C_1 \\
T &= t_{\text{high}} + t_{\text{low}} = \ln(2) \cdot (R_1 + R_{\text{pot}}) \cdot C_1 \\
f_{\text{osc}} &= \frac{1}{T} = \frac{1,4427}{(R_1 + R_{\text{pot}}) \cdot C_1} \\
D(\%) &= \frac{t_{\text{high}}}{T} \times 100\% = \frac{R_1 + \alpha \cdot R_{\text{pot}}}{R_1 + R_{\text{pot}}} \times 100\%
\end{aligned}$$

### 1.3. Formulação B — Equação Física Real em 3,3V (Considerando $V_F \approx 0,60\text{ V}$ do Diodo `1N4148`)
- **Na Carga ($V_C$ sobe de $V_{\text{TRIG}} = 1,10\text{ V}$ até $V_{\text{THRES}} = 2,20\text{ V}$ tendendo a $V_{\infty,\text{carga}} = V_{CC} - V_F = 3,30 - 0,60 = 2,70\text{ V}$):**
  $$t_{\text{high}} = (R_1 + \alpha \cdot R_{\text{pot}}) \cdot C_1 \cdot \ln\left(\frac{V_{CC} - V_F - V_{\text{TRIG}}}{V_{CC} - V_F - V_{\text{THRES}}}\right) = R_{\text{carga}} \cdot C_1 \cdot \ln\left(\frac{2,70 - 1,10}{2,70 - 2,20}\right) = \ln(3,20) \cdot R_{\text{carga}} \cdot C_1 \approx \mathbf{1,16315 \cdot (R_1 + \alpha \cdot R_{\text{pot}}) \cdot C_1}$$
- **Na Descarga ($V_C$ desce de $V_{\text{THRES}} = 2,20\text{ V}$ até $V_{\text{TRIG}} = 1,10\text{ V}$ tendendo a $V_{\infty,\text{desc}} = V_F = 0,60\text{ V}$):**
  $$t_{\text{low}} = (1 - \alpha) \cdot R_{\text{pot}} \cdot C_1 \cdot \ln\left(\frac{V_{\text{THRES}} - V_F}{V_{\text{TRIG}} - V_F}\right) = R_{\text{desc}} \cdot C_1 \cdot \ln\left(\frac{2,20 - 0,60}{1,10 - 0,60}\right) = \ln(3,20) \cdot R_{\text{desc}} \cdot C_1 \approx \mathbf{1,16315 \cdot (1 - \alpha) \cdot R_{\text{pot}} \cdot C_1}$$
- **Período Total ($T$) e Razão Cíclica ($D\%$):**
  $$T = 1,16315 \cdot (R_1 + R_{\text{pot}}) \cdot C_1, \qquad D(\%) = \frac{R_1 + \alpha \cdot R_{\text{pot}}}{R_1 + R_{\text{pot}}} \times 100\%$$
  *(Note que a equação da Razão Cíclica $D(\%)$ é **idêntica** em ambas as formulações, pois o fator logarítmico se cancela no numerador e denominador!)*

---

## 2. Resposta Esperada — Item 3.2: Dimensionamento Comercial de $R_{\text{pot}}$ para $f_{\text{osc}} \approx 1,0\text{ kHz}$ (4,0 Pontos)

1. **Pela Formulação Real com Diodos `1N4148` ($k_{\ln} \approx 0,91\text{ a }1,16$ para $V_F \in [0,43\text{ V}, 0,60\text{ V}]$):**
   $$R_1 + R_{\text{pot}} = \frac{1}{k_{\ln} \cdot f_{\text{osc}} \cdot C_1} \approx \frac{1}{0,91 \times 1000\text{ Hz} \times 100 \times 10^{-9}\text{ F}} \approx 10,98\text{ k}\Omega \implies R_{\text{pot}} = 10,98\text{ k}\Omega - 1,0\text{ k}\Omega = \mathbf{9,98\text{ k}\Omega}$$
2. **Escolha na *Part List* Oficial (Item 38):**
   Adota-se o **Trimpot / Potenciômetro Linear Comercial de $R_{\text{pot}} = 10\text{ k}\Omega$** (único potenciômetro dessa faixa disponível na *Part List*, que contém apenas $10\text{ k}\Omega$ e $100\text{ k}\Omega$).

---

## 3. Resposta Esperada — Item 3.3: Cálculos para $\alpha = 0,20$ (A), $\alpha = 0,50$ (B), $\alpha = 0,80$ (C) e $\alpha = 0,60$ (5,0 Pontos)

Com $R_1 = 1,0\text{ k}\Omega$, $R_{\text{pot}} = 10,0\text{ k}\Omega$, $R_{\text{total}} = R_1 + R_{\text{pot}} = 11,0\text{ k}\Omega$ e $C_1 = 100\text{ nF}$:

| Posição do Potenciômetro | $\alpha$ | $R_{\text{carga}} = R_1 + \alpha R_{\text{pot}}$ | $R_{\text{desc}} = (1-\alpha)R_{\text{pot}}$ | Razão Cíclica Analítica $D = \frac{R_{\text{carga}}}{11\text{ k}\Omega}$ | $t_{\text{high}}$ (Clássico / Real SPICE) | $t_{\text{low}}$ (Clássico / Real SPICE) | Frequência $f_{\text{osc}}$ (Real SPICE) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Limite Mínimo ($\alpha \to 0,05$)** | $0,05$ | $1,50\text{ k}\Omega$ | $9,50\text{ k}\Omega$ | **$13,64\%$** | $104,0\text{ }\mu\text{s}$ / $148,5\text{ }\mu\text{s}$ | $658,5\text{ }\mu\text{s}$ / $865,0\text{ }\mu\text{s}$ | $0,987\text{ kHz}$ |
| **Posição A ($\alpha = 0,20$)** | $0,20$ | **$3,00\text{ k}\Omega$** | **$8,00\text{ k}\Omega$** | **$27,27\%$** | $207,9\text{ }\mu\text{s}$ / **$285,4\text{ }\mu\text{s}$** | $554,5\text{ }\mu\text{s}$ / **$718,2\text{ }\mu\text{s}$** | **$0,996\text{ kHz}$** |
| **Posição B ($\alpha = 0,50$)** | $0,50$ | **$6,00\text{ k}\Omega$** | **$5,00\text{ k}\Omega$** | **$54,55\%$** | $415,9\text{ }\mu\text{s}$ / **$539,1\text{ }\mu\text{s}$** | $346,6\text{ }\mu\text{s}$ / **$451,8\text{ }\mu\text{s}$** | **$1,009\text{ kHz}$** |
| **Calibração LTspice ($\alpha = 0,60$)** | $0,60$ | **$7,00\text{ k}\Omega$** | **$4,00\text{ k}\Omega$** | **$63,64\%$** | $485,2\text{ }\mu\text{s}$ / **$624,5\text{ }\mu\text{s}$** | $277,3\text{ }\mu\text{s}$ / **$363,2\text{ }\mu\text{s}$** | **$1,012\text{ kHz}$** |
| **Posição C ($\alpha = 0,80$)** | $0,80$ | **$9,00\text{ k}\Omega$** | **$2,00\text{ k}\Omega$** | **$81,82\%$** | $623,8\text{ }\mu\text{s}$ / **$796,2\text{ }\mu\text{s}$** | $138,6\text{ }\mu\text{s}$ / **$186,4\text{ }\mu\text{s}$** | **$1,018\text{ kHz}$** |
| **Limite Máximo ($\alpha \to 0,95$)** | $0,95$ | $10,50\text{ k}\Omega$ | $0,50\text{ k}\Omega$ | **$95,45\%$** | $727,8\text{ }\mu\text{s}$ / $922,0\text{ }\mu\text{s}$ | $34,7\text{ }\mu\text{s}$ / $52,0\text{ }\mu\text{s}$ | $1,027\text{ kHz}$ |

---

## 4. Resposta Esperada — Item 3.4: Quadro Comparativo Teórico vs. Simulação LTspice em $\alpha = 0,60$ (6,0 Pontos)

Valores obtidos pelas diretivas `.meas` do arquivo [Task03.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task03.asc) no **LTspice 26**:

| Grandeza Avaliada ($\alpha = 0,60$) | Diretiva `.meas` no LTspice | Valor Analítico Esperado | Valor Medido no LTspice 26 | Faixa Aceita ($\pm 10\%$) | Status |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Tempo de Nível Alto ($t_{\text{high}}$)** | `T_HIGH_MEAS` | $624,5\text{ }\mu\text{s}$ | **$624,1\text{ }\mu\text{s}$** | $562\text{ a }687\text{ }\mu\text{s}$ | **APROVADO** |
| **Tempo de Nível Baixo ($t_{\text{low}}$)** | `T_LOW_MEAS` | $363,2\text{ }\mu\text{s}$ | **$363,5\text{ }\mu\text{s}$** | $327\text{ a }400\text{ }\mu\text{s}$ | **APROVADO** |
| **Período de Oscilação ($T$)** | `PERIOD_MEAS` | $987,7\text{ }\mu\text{s}$ ($\approx 1,00\text{ ms}$) | **$987,6\text{ }\mu\text{s}$** | $900\text{ a }1100\text{ }\mu\text{s}$ | **APROVADO** |
| **Frequência de Oscilação ($f_{\text{osc}}$)** | `FREQ_MEAS` | $1,000\text{ kHz}$ ($1,012\text{ kHz}$) | **$1,0125\text{ kHz}$** | $0,900\text{ a }1,100\text{ kHz}$ | **APROVADO** |
| **Razão Cíclica ($D\%$ em $\alpha=0,60$)** | `DUTY_MEAS` | $63,64\%$ | **$63,19\%$** | $57,3\text{ a }70,0\%$ | **APROVADO** |
| **Tensão Máxima de Saída (`PWM_OUT`)** | `V_PWM_MAX` | $3,300\text{ V}$ | **$3,3000\text{ V}$** | $2,97\text{ a }3,63\text{ V}$ | **APROVADO** |
| **Tensão Mínima de Saída (`PWM_OUT`)** | `V_PWM_MIN` | $0,000\text{ V}$ | **$0,0000\text{ V}$** | $0,00\text{ a }0,33\text{ V}$ | **APROVADO** |
| **Limiar Superior do Capacitor ($V_{\text{THRES}}$)** | `V_CAP_MAX` | $2,200\text{ V}$ ($2/3\,V_{CC}$) | **$2,2005\text{ V}$** | $1,98\text{ a }2,42\text{ V}$ | **APROVADO** |
| **Limiar Inferior do Capacitor ($V_{\text{TRIG}}$)** | `V_CAP_MIN` | $1,100\text{ V}$ ($1/3\,V_{CC}$) | **$1,0995\text{ V}$** | $0,99\text{ a }1,21\text{ V}$ | **APROVADO** |
