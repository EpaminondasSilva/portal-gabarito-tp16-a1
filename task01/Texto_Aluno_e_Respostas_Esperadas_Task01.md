# Caderno de Prova e Folha de Respostas Esperadas — Task 01 (SPSkills 2026 / WorldSkills TP16)

> [!IMPORTANT]
> Este documento está estruturado em **duas partes prontas para uso**:
> - **PARTE A — Enunciado Oficial para o Aluno (Caderno de Prova):** Define exatamente o cenário técnico, os parâmetros de simulação no LTspice e o checklist de entregas obrigatórias.
> - **PARTE B — Folha de Respostas Esperadas (Gabarito Oficial do Avaliador):** Contém todas as respostas analíticas, tabelas, equações, esquemáticos e os resultados exatos extraídos da simulação no **LTspice 26** ([Task01.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task01.asc) e [Task01.log](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task01.log)).

---

# PARTE A — Texto Oficial da Task 01 (Instruções para o Aluno / Competidor)

## Task 1 — Multiplexador Digital 8:1 com Portas Universais NAND2 e Filtro Passa-Baixas RC (15,0 Pontos)

### 1. Contextualização e Objetivo
Nesta tarefa você deverá projetar, equacionar e simular no software **LTspice®** um **Multiplexador Digital 8:1** responsável por coletar sinais de telemetria provenientes de 8 sensores industriais digitais ($D_0$ a $D_7$) operando no Domínio Digital de Controle CMOS de baixa tensão ($V_{CC\_DIG} = +3,3\text{ V}$, $\text{GND\_DIG} = 0\text{ V}$).

O roteamento dos 8 canais para a linha única de saída lógica (`MUX_RAW`) é comandado por um barramento de seleção binária de 3 bits ($S_2$ MSB, $S_1$, $S_0$ LSB). A função lógica combinacional deve ser deduzida, analisada via Mapa de Karnaugh e implementada empregando **exclusivamente portas universais NAND de 2 entradas (`NAND2`)**. Para a simulação no LTspice, a porta `NAND2` deverá ser construída a partir dos blocos lógicos comportamentais nativos **`AND`** e **`NOT` (`INV`)** em uma biblioteca dedicada (`NAND2.lib`). Na saída do multiplexador, deve ser conectado um **Filtro Passa-Baixas RC passivo** ($R_f = 100\text{ }\Omega$ e $C_f = 10\text{ nF}$) gerando o sinal filtrado de telemetria (`MUX_OUT`).

---

### 2. Especificações Técnicas e Parâmetros de Simulação no LTspice
1. **Domínio de Alimentação Digital:** $V_{CC\_DIG} = +3,30\text{ V}$ e $\text{GND\_DIG} = 0,00\text{ V}$ (Limiar de comutação CMOS: $V_{\text{ref}} = 1,65\text{ V}$).
2. **Modelo da Porta Universal `NAND2` (`NAND2.lib`):**
   - Composta internamente por 1 porta `AND` nativa (`Digital\and`) em cascata com 1 porta `NOT` nativa (`Digital\inv`).
   - Parâmetros SPICE obrigatórios dos blocos nativos: `Vhigh=3.3 Vlow=0 Ref=1.65 Td=2n Trise=1n Tfall=1n`.
3. **Barramento de Seleção ($S_2, S_1, S_0$) para Varredura Sequencial dos 8 Canais ($100\text{ }\mu\text{s}$ por canal $\to 800\text{ }\mu\text{s}$ ciclo total):**
   - `V_S0` (nó `S0`, LSB): `PULSE(0 3.3 100u 10n 10n 100u 200u)`
   - `V_S1` (nó `S1`): `PULSE(0 3.3 200u 10n 10n 200u 400u)`
   - `V_S2` (nó `S2`, MSB): `PULSE(0 3.3 400u 10n 10n 400u 800u)`
4. **Sinais de Estímulo dos 8 Sensores Industriais ($D_0$ a $D_7$) para Comparação Temporal Entrada vs. Saída:**
   - **Canal 0 (`D0`, janela $0\text{ a }100\text{ }\mu\text{s}$):** Pulso de nível alto estável de $60\text{ }\mu\text{s}$ $\to$ `PULSE(0 3.3 20u 10n 10n 60u 100u)`
   - **Canal 1 (`D1`, janela $100\text{ a }200\text{ }\mu\text{s}$):** Onda quadrada de $20\text{ kHz}$ ($T = 50\text{ }\mu\text{s}$) $\to$ `PULSE(0 3.3 5u 10n 10n 25u 50u)`
   - **Canal 2 (`D2`, janela $200\text{ a }300\text{ }\mu\text{s}$):** Nível baixo ($0\text{ V}$) com pulso central de $20\text{ }\mu\text{s}$ $\to$ `PULSE(0 3.3 40u 10n 10n 20u 100u)`
   - **Canal 3 (`D3`, janela $300\text{ a }400\text{ }\mu\text{s}$):** Onda quadrada de $33,3\text{ kHz}$ ($T = 30\text{ }\mu\text{s}$) $\to$ `PULSE(0 3.3 305u 10n 10n 15u 30u)`
   - **Canal 4 (`D4`, janela $400\text{ a }500\text{ }\mu\text{s}$):** Onda quadrada de $40\text{ kHz}$ ($T = 25\text{ }\mu\text{s}$) $\to$ `PULSE(0 3.3 5u 10n 10n 12.5u 25u)`
   - **Canal 5 (`D5`, janela $500\text{ a }600\text{ }\mu\text{s}$):** Onda quadrada de $50\text{ kHz}$ ($T = 20\text{ }\mu\text{s}$) $\to$ `PULSE(0 3.3 5u 10n 10n 10u 20u)`
   - **Canal 6 (`D6`, janela $600\text{ a }700\text{ }\mu\text{s}$):** Onda quadrada de $80\text{ kHz}$ ($T = 12,5\text{ }\mu\text{s}$) $\to$ `PULSE(0 3.3 2.5u 10n 10n 6.25u 12.5u)`
   - **Canal 7 (`D7`, janela $700\text{ a }800\text{ }\mu\text{s}$):** Onda quadrada de $100\text{ kHz}$ ($T = 10\text{ }\mu\text{s}$) $\to$ `PULSE(0 3.3 2.5u 10n 10n 5u 10u)`
5. **Filtro Passa-Baixas RC de Saída:**
   - Resistor série $R_f = 100\text{ }\Omega$ (entre os nós `MUX_RAW` e `MUX_OUT`).
   - Capacitor shunt $C_f = 10\text{ nF}$ (entre o nó `MUX_OUT` e `GND`).
6. **Diretiva de Simulação Transiente:** `.tran 0 800u 0 50n`.

---

### 3. O Que o Aluno Deve Entregar (Checklist de Avaliação)
Durante o tempo de prova, o competidor deverá produzir e salvar na pasta oficial de entrega:
1. **[Entrega 1 — Memorial de Cálculo e Folha de Respostas]:**
   - **Item 1.1:** Tabela-Verdade completa do Multiplexador 8:1 indicando os níveis lógicos (`0` e `1`) e níveis de tensão física ($0,0\text{ V}$ e $+3,3\text{ V}$).
   - **Item 1.2:** Expressão booleana canônica em Soma de Produtos (SOP), representação no Mapa de Karnaugh e conversão algébrica completa para portas `NAND2` utilizando os Teoremas de De Morgan.
   - **Item 1.3:** Diagrama e netlist do subcircuito interno da porta `NAND2` construído com os blocos nativos `AND` e `NOT`.
   - **Item 1.4:** Cálculo analítico da constante de tempo ($\tau$), tempo de subida de $10\%$ a $90\%$ ($t_r$), tensão em $t = 1\tau$ e frequência de corte de $-3\text{ dB}$ ($f_c$) do filtro passa-baixas RC, com unidades de engenharia SI obrigatórias.
2. **[Entrega 2 — Arquivos de Projeto e Simulação no LTspice]:**
   - Biblioteca `NAND2.lib` e símbolo `NAND2.asy` (ou implementação direta com portas básicas `Digital\and` e `Digital\inv`).
   - Esquemático `Task01.asc` com nós devidamente rotulados (`S2`, `S1`, `S0`, `D0`..`D7`, `MUX_RAW`, `MUX_OUT`).
   - Janela gráfica configurada (`Task01.plt`) exibindo a comparação sincronizada no mesmo instante de tempo entre o barramento de seleção, o sinal de entrada ativo e a saída filtrada `V(MUX_OUT)`.
   - Diretivas de medição automática (`.meas`) no *SPICE Error Log* comprovando níveis de tensão, constante de tempo $\tau$ e frequência de corte $f_c$ dentro da tolerância de $\pm 10\%$.

---
---

# PARTE B — Gabarito Oficial e Resposta Esperada do Aluno

## 1. Resposta Esperada — Item 1.1: Tabela-Verdade Completa sob 3,3V (2,5 Pontos)

O aluno deve apresentar as 8 combinações binárias de $S_2$ (MSB), $S_1$ e $S_0$ (LSB) relacionando o intervalo de tempo da simulação transiente, o mintermo ativo e a saída selecionada:

| Janela na Simulação ($\mu\text{s}$) | $S_2$ (MSB) | $S_1$ | $S_0$ (LSB) | Mintermo Ativo ($m_i$) | Canal Roteado para `MUX_RAW` | Excursão Esperada em `MUX_OUT` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$0\text{ a }100\text{ }\mu\text{s}$** | `0` ($0,0\text{ V}$) | `0` ($0,0\text{ V}$) | `0` ($0,0\text{ V}$) | $m_0 = \overline{S_2}\cdot\overline{S_1}\cdot\overline{S_0}$ | **$D_0$** (Pulso $60\text{ }\mu\text{s}$) | $0,00\text{ V} \to 3,30\text{ V}$ |
| **$100\text{ a }200\text{ }\mu\text{s}$** | `0` ($0,0\text{ V}$) | `0` ($0,0\text{ V}$) | `1` ($3,3\text{ V}$) | $m_1 = \overline{S_2}\cdot\overline{S_1}\cdot S_0$ | **$D_1$** ($20\text{ kHz}$) | $0,00\text{ V} \leftrightarrow 3,30\text{ V}$ |
| **$200\text{ a }300\text{ }\mu\text{s}$** | `0` ($0,0\text{ V}$) | `1` ($3,3\text{ V}$) | `0` ($0,0\text{ V}$) | $m_2 = \overline{S_2}\cdot S_1\cdot\overline{S_0}$ | **$D_2$** (Pulso $20\text{ }\mu\text{s}$) | $0,00\text{ V} \to 3,30\text{ V}$ |
| **$300\text{ a }400\text{ }\mu\text{s}$** | `0` ($0,0\text{ V}$) | `1` ($3,3\text{ V}$) | `1` ($3,3\text{ V}$) | $m_3 = \overline{S_2}\cdot S_1\cdot S_0$ | **$D_3$** ($33,3\text{ kHz}$) | $0,00\text{ V} \leftrightarrow 3,30\text{ V}$ |
| **$400\text{ a }500\text{ }\mu\text{s}$** | `1` ($3,3\text{ V}$) | `0` ($0,0\text{ V}$) | `0` ($0,0\text{ V}$) | $m_4 = S_2\cdot\overline{S_1}\cdot\overline{S_0}$ | **$D_4$** ($40\text{ kHz}$) | $0,00\text{ V} \leftrightarrow 3,30\text{ V}$ |
| **$500\text{ a }600\text{ }\mu\text{s}$** | `1` ($3,3\text{ V}$) | `0` ($0,0\text{ V}$) | `1` ($3,3\text{ V}$) | $m_5 = S_2\cdot\overline{S_1}\cdot S_0$ | **$D_5$** ($50\text{ kHz}$) | $0,00\text{ V} \leftrightarrow 3,30\text{ V}$ |
| **$600\text{ a }700\text{ }\mu\text{s}$** | `1` ($3,3\text{ V}$) | `1` ($3,3\text{ V}$) | `0` ($0,0\text{ V}$) | $m_6 = S_2\cdot S_1\cdot\overline{S_0}$ | **$D_6$** ($80\text{ kHz}$) | $0,00\text{ V} \leftrightarrow 3,29\text{ V}$ |
| **$700\text{ a }800\text{ }\mu\text{s}$** | `1` ($3,3\text{ V}$) | `1` ($3,3\text{ V}$) | `1` ($3,3\text{ V}$) | $m_7 = S_2\cdot S_1\cdot S_0$ | **$D_7$** ($100\text{ kHz}$) | $0,00\text{ V} \leftrightarrow 3,26\text{ V}$ |

---

## 2. Resposta Esperada — Item 1.2: Expressão SOP, Karnaugh e Conversão De Morgan para NAND2 (3,5 Pontos)

### 2.1. Expressão Canônica em Soma de Produtos (SOP)
$$\text{MUX\_RAW} = (\overline{S_2}\,\overline{S_1}\,\overline{S_0}\,D_0) + (\overline{S_2}\,\overline{S_1}\,S_0\,D_1) + (\overline{S_2}\,S_1\,\overline{S_0}\,D_2) + (\overline{S_2}\,S_1\,S_0\,D_3) + (S_2\,\overline{S_1}\,\overline{S_0}\,D_4) + (S_2\,\overline{S_1}\,S_0\,D_5) + (S_2\,S_1\,\overline{S_0}\,D_6) + (S_2\,S_1\,S_0\,D_7)$$

### 2.2. Mapa de Karnaugh (Entradas Introduzidas / Map-Entered Variables)
| $S_2 \backslash S_1 S_0$ | **00** | **01** | **11** | **10** |
| :---: | :---: | :---: | :---: | :---: |
| **0** ($\overline{S_2}$) | $D_0$ | $D_1$ | $D_3$ | $D_2$ |
| **1** ($S_2$) | $D_4$ | $D_5$ | $D_7$ | $D_6$ |

**Justificativa esperada do aluno:** Como os sinais dos 8 sensores ($D_0$ a $D_7$) são independentes e não correlacionados, os mintermos são mutuamente ortogonais; logo, não há redução de termos no Mapa de Karnaugh, mas pode-se fatorar os decodificadores parciais de seleção em árvore binária para implementação com portas de 2 entradas (`NAND2`).

### 2.3. Conversão Algébrica para Portas Universais `NAND2` (De Morgan)
1. **Inversores de Seleção ($3\text{ portas NAND2}$):**
   $$\overline{S_2} = \overline{S_2 \cdot S_2}, \quad \overline{S_1} = \overline{S_1 \cdot S_1}, \quad \overline{S_0} = \overline{S_0 \cdot S_0}$$
2. **Decodificação Superior $(S_2, S_1)$ ($8\text{ portas NAND2}$):**
   $$\text{SEL}_{00} = \overline{\overline{\overline{S_2}\cdot\overline{S_1}}}, \quad \text{SEL}_{01} = \overline{\overline{\overline{S_2}\cdot S_1}}, \quad \text{SEL}_{10} = \overline{\overline{S_2\cdot\overline{S_1}}}, \quad \text{SEL}_{11} = \overline{\overline{S_2\cdot S_1}}$$
3. **Gating dos 8 Canais ($D_0 \dots D_7$) com $S_0^*$ e $\text{SEL}_{xx}$ ($3\text{ portas por canal} = 24\text{ portas NAND2}$):**
   $$G_i = \overline{\overline{S_0^* \cdot D_i}}, \qquad \overline{T_i} = \overline{\text{SEL}_{xx} \cdot G_i} \quad (i = 0 \dots 7)$$
4. **Árvore de Soma De Morgan de 8 Termos ($13\text{ portas NAND2}$):**
   $$\begin{aligned}
   S_{01} &= \overline{\overline{T_0} \cdot \overline{T_1}} = T_0 + T_1, \quad S_{23} = \overline{\overline{T_2} \cdot \overline{T_3}} = T_2 + T_3, \quad S_{45} = \overline{\overline{T_4} \cdot \overline{T_5}} = T_4 + T_5, \quad S_{67} = \overline{\overline{T_6} \cdot \overline{T_7}} = T_6 + T_7 \\
   S_{0123} &= \overline{\overline{S_{01} \cdot S_{01}} \cdot \overline{S_{23} \cdot S_{23}}} = T_0 + T_1 + T_2 + T_3 \\
   S_{4567} &= \overline{\overline{S_{45} \cdot S_{45}} \cdot \overline{S_{67} \cdot S_{67}}} = T_4 + T_5 + T_6 + T_7 \\
   \text{MUX\_RAW} &= \overline{\overline{S_{0123} \cdot S_{0123}} \cdot \overline{S_{4567} \cdot S_{4567}}} = \sum_{i=0}^{7} T_i
   \end{aligned}$$
   *(Total: **48 portas `NAND2`** na arquitetura fatorada ou **56 portas `NAND2`** na arquitetura não fatorada).*

---

## 3. Resposta Esperada — Item 1.3: Subcircuito da Porta `NAND2` (`AND` + `NOT` nativos) (3,0 Pontos)

O aluno deve apresentar o esquemático interno ([NAND2_Interno_AND_NOT.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/NAND2_Interno_AND_NOT.asc)) ou o arquivo de biblioteca [NAND2.lib](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/NAND2.lib):

```spice
.subckt NAND2 A B Y params: VCC_DIG=3.3 TD_GATE=2n TR_GATE=1n TF_GATE=1n
A_AND A B 0 0 0 0 N_AND 0 AND Vhigh={VCC_DIG} Vlow=0 Ref={VCC_DIG/2} Td={TD_GATE} Trise={TR_GATE} Tfall={TF_GATE}
A_NOT N_AND 0 0 0 0 Y 0 0 BUF Vhigh={VCC_DIG} Vlow=0 Ref={VCC_DIG/2} Td={TD_GATE} Trise={TR_GATE} Tfall={TF_GATE}
.ends NAND2
```

---

## 4. Resposta Esperada — Item 1.4: Cálculos do Filtro Passa-Baixas RC (2,5 Pontos)

Com $R_f = 100\text{ }\Omega$ e $C_f = 10\text{ nF}$:
1. **Constante de Tempo ($\tau$):**
   $$\tau = R_f \cdot C_f = 100\text{ }\Omega \times 10 \times 10^{-9}\text{ F} = \mathbf{1,00\text{ }\mu\text{s}}$$
2. **Tensão na Saída em $t = 1\tau$ (63,21% do degrau de $3,30\text{ V}$):**
   $$V_{\text{MUX\_OUT}}(1\tau) = 3,30\text{ V} \times (1 - e^{-1}) = \mathbf{2,086\text{ V}}$$
3. **Tempo de Subida de $10\%$ ($0,33\text{ V}$) a $90\%$ ($2,97\text{ V}$):**
   $$t_r = \tau \cdot \ln(9) = 1,00\text{ }\mu\text{s} \times 2,19722 = \mathbf{2,197\text{ }\mu\text{s}} \approx \mathbf{2,20\text{ }\mu\text{s}}$$
4. **Frequência de Corte de $-3\text{ dB}$ ($f_c$):**
   $$f_c = \frac{1}{2 \cdot \pi \cdot R_f \cdot C_f} = \frac{1}{2 \cdot \pi \cdot 1,00 \times 10^{-6}\text{ s}} = \mathbf{159,15\text{ kHz}} \quad (\text{ou } \mathbf{159,2\text{ kHz}})$$

---

## 5. Resposta Esperada — Item 1.5: Quadro Comparativo Teórico vs. Simulação LTspice (`.meas`) (3,5 Pontos)

Estes são os valores exatos obtidos no *SPICE Error Log* (`Ctrl+L`) ao simular o arquivo [Task01.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task01.asc) no **LTspice 26.1.1**, servindo de referência direta para a correção do avaliador:

| Medição / Instante Avaliado | Diretiva `.meas` no LTspice | Valor Teórico Calculado | Valor Medido no LTspice 26 | Faixa Aceita ($\pm 10\%$) | Status |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Instante $t_1 = 50\text{ }\mu\text{s}$ (CH0: $D_0$ Alto)** | `V_IN_D0_50US` / `V_OUT_50US` | $3,300\text{ V}$ | **$3,3000\text{ V}$** | $2,97\text{ a }3,63\text{ V}$ | **APROVADO** |
| **Instante $t_2 = 120\text{ }\mu\text{s}$ (CH1: $D_1$ Alto)** | `V_IN_D1_120US` / `V_OUT_120US` | $3,300\text{ V}$ | **$3,3000\text{ V}$** | $2,97\text{ a }3,63\text{ V}$ | **APROVADO** |
| **Instante $t_3 = 220\text{ }\mu\text{s}$ (CH2: $D_2$ Baixo)** | `V_IN_D2_220US` / `V_OUT_220US` | $0,000\text{ V}$ | **$0,0000\text{ V}$** | $0,00\text{ a }0,33\text{ V}$ | **APROVADO** |
| **Instante $t_4 = 255\text{ }\mu\text{s}$ (CH2: Pulso $D_2$)** | `V_IN_D2_255US` / `V_OUT_255US` | $3,300\text{ V}$ | **$3,3000\text{ V}$** | $2,97\text{ a }3,63\text{ V}$ | **APROVADO** |
| **Atraso Lógico da Árvore `NAND2`** | `TD_LOGICO_NS` | $20,0\text{ ns}$ (5 níveis) | **$20,50\text{ ns}$** | $< 50,0\text{ ns}$ | **APROVADO** |
| **Tempo de Subida RC ($10\% \to 90\%$)** | `TRISE_10_90` | $2,197\text{ }\mu\text{s}$ | **$2,1956\text{ }\mu\text{s}$** | $1,98\text{ a }2,42\text{ }\mu\text{s}$ | **APROVADO** |
| **Constante de Tempo RC ($\tau$)** | `TAU_MEAS` / `TAU_RC_DIRETO` | $1,000\text{ }\mu\text{s}$ | **$0,9992\text{ }\mu\text{s}$** | $0,90\text{ a }1,10\text{ }\mu\text{s}$ | **APROVADO** |
| **Frequência de Corte RC ($f_c$)** | `FC_MEAS` | $159,15\text{ kHz}$ | **$159,27\text{ kHz}$** | $143,2\text{ a }175,1\text{ kHz}$ | **APROVADO** |
| **Excursão Pico-a-Pico em $20\text{ kHz}$ (CH1)** | `VPP_CH1_20KHZ` | $3,300\text{ V}_{pp}$ | **$3,3000\text{ V}_{pp}$** | $2,97\text{ a }3,63\text{ V}_{pp}$ | **APROVADO** |
| **Excursão Pico-a-Pico em $100\text{ kHz}$ (CH7)** | `VPP_CH7_100KHZ` | $3,256\text{ V}_{pp}$ ($5\tau$) | **$3,2560\text{ V}_{pp}$** | $2,93\text{ a }3,58\text{ V}_{pp}$ | **APROVADO** |
