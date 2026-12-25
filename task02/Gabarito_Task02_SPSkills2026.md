# Gabarito Oficial e Memorial de Cálculo — Task 2 (SPSkills 2026 / WorldSkills TP16)

> [!IMPORTANT]
> **Módulo A1 — Hardware Design | Tarefa 2: Demultiplexador Digital 1:8 com Portas NAND2 (AND+NOT nativos) a 3.3V**
> - **Pontuação Oficial:** 15,0 Pontos (de 75,0 pontos totais do módulo)
> - **Tolerância Técnica:** $\pm 10\%$ entre valores calculados teoricamente e medidos em simulação.
> - **Arquivos Gerados na Pasta [SPSkills_2026_TP16_Modulo_A1](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1):**
>   - Esquemático LTspice com símbolos `NAND2.asy` (`NAND2.lib`): [Task02.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task02.asc) + [Task02.plt](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task02.plt)
>   - Esquemático LTspice explodido com portas básicas nativas (`Digital\and` + `Digital\inv`): [Task02_Portas_Basicas_AND_NOT.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task02_Portas_Basicas_AND_NOT.asc) + [Task02_Portas_Basicas_AND_NOT.plt](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task02_Portas_Basicas_AND_NOT.plt)
>   - Netlist SPICE completo: [Task02.cir](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task02.cir)
>   - Simulador Interativo HTML (4 Painéis Sincronizados + Cursor Temporal): [simulador_task02_demux1x8_ltspice.html](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/simulador_task02_demux1x8_ltspice.html)

---

## 1. Avaliação da Task 2 e Critérios de Correção (15,0 Pontos — CIS WorldSkills)

A **Task 2** avalia o projeto de um **Demultiplexador Digital 1:8** responsável por distribuir o sinal periódico mestre de temporização `DIN` ($100\text{ kHz}$, $0\text{ a }3,3\text{ V}$, $T = 10,0\text{ }\mu\text{s}$, $D = 50\%$) para um de 8 canais independentes de atuadores ($Y_0$ a $Y_7$), mantendo todas as 7 saídas não selecionadas rigorosamente em nível inativo baixo ($0,0\text{ V}$).

| Item | Critério de Avaliação Técnica (Rubrica Oficial sugerida) | Requisitos Obrigatórios para Nota Máxima | Pontos |
| :--- | :--- | :--- | :---: |
| **2.1** | **Tabela de Roteamento Lógico Completa (3.3V)** | Explicitar as 8 combinações de seleção ($S_2, S_1, S_0$), indicando qual saída ($Y_0 \dots Y_7$) recebe o trem de pulsos `DIN` ($0\text{ a }3,3\text{ V}$) e que todas as demais permanecem em $0\text{ V}$. | **3,5 pts** |
| **2.2** | **Equações Booleanas Individuais ($Y_0 \dots Y_7$) e Conversão NAND2** | Deduzir as 8 equações produto de 4 variáveis ($Y_i = m_i \cdot \text{DIN}$) e convertê-las em árvore lógica binária empregando exclusivamente portas **NAND de 2 entradas (NAND2)**. | **4,5 pts** |
| **2.3** | **Topologia Esquemática no LTspice (`NAND2.lib` / `AND`+`NOT`)** | Desenhar o esquemático com alimentação/níveis de $+3,3\text{ V}$, entrada `DIN` configurada a $100\text{ kHz}$ e nó `Y0` identificado também como `CH0_PWM`. | **3,5 pts** |
| **2.4** | **Simulação Transiente (`.tran`) e Comutação Dinâmica $Y_0 \to Y_1$ (`.meas`)** | Demonstrar visualmente e via diretivas `.meas` a reprodução fiel de `DIN` a $100\text{ kHz}$ em $Y_0$, a transferência sem glitches para $Y_1$ na borda de seleção e o isolamento em $0\text{ V}$ dos canais inativos. | **3,5 pts** |
| **Total** | **Pontuação Máxima da Task 2** | | **15,0 pts** |

---

## 2. Gabarito Analítico e Memorial de Cálculo Completo

### Item 1 — Tabela de Roteamento Lógico Completa do Demultiplexador 1:8 ($V_{CC\_DIG} = 3,3\text{ V}$)

- **Entrada de Dados Mestre (`DIN`):** Onda quadrada periódica de $f = 100\text{ kHz}$ ($T = 10,0\text{ }\mu\text{s}$, $t_{\text{high}} = 5,0\text{ }\mu\text{s}$, $t_{\text{low}} = 5,0\text{ }\mu\text{s}$), excursão de $0,0\text{ V}$ a $+3,3\text{ V}$.
- **Barramento de Seleção:** 3 bits ($S_2$ MSB, $S_1$, $S_0$ LSB).
- **Saída Canal 0 ($Y_0$):** Conectada como sinal de acionamento `CH0_PWM` para a interface óptica de potência.

| Seleção Decimal ($i$) | $S_2$ (MSB) | $S_1$ | $S_0$ (LSB) | $Y_0$ (`CH0_PWM`) | $Y_1$ | $Y_2$ | $Y_3$ | $Y_4$ | $Y_5$ | $Y_6$ | $Y_7$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Canal 0** | `0` ($0\text{V}$) | `0` ($0\text{V}$) | `0` ($0\text{V}$) | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **Canal 1** | `0` ($0\text{V}$) | `0` ($0\text{V}$) | `1` ($3,3\text{V}$) | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **Canal 2** | `0` ($0\text{V}$) | `1` ($3,3\text{V}$) | `0` ($0\text{V}$) | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **Canal 3** | `0` ($0\text{V}$) | `1` ($3,3\text{V}$) | `1` ($3,3\text{V}$) | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **Canal 4** | `1` ($3,3\text{V}$) | `0` ($0\text{V}$) | `0` ($0\text{V}$) | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **Canal 5** | `1` ($3,3\text{V}$) | `0` ($0\text{V}$) | `1` ($3,3\text{V}$) | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **Canal 6** | `1` ($3,3\text{V}$) | `1` ($3,3\text{V}$) | `0` ($0\text{V}$) | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ |
| **Canal 7** | `1` ($3,3\text{V}$) | `1` ($3,3\text{V}$) | `1` ($3,3\text{V}$) | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** |

---

### Item 2 — Dedução das Equações Booleanas Individuais ($Y_0$ a $Y_7$) e Conversão para Portas NAND2

#### 2.1. Equações Booleanas Canônicas de cada Saída
Cada saída $Y_i$ é o produto lógico (`AND`) entre o mintermo de seleção $m_i$ de 3 bits e o sinal de entrada `DIN`:

$$\begin{aligned}
Y_0 &= \overline{S_2} \cdot \overline{S_1} \cdot \overline{S_0} \cdot \text{DIN} \quad (\text{Canal 0 / }\text{CH0\_PWM}) \\
Y_1 &= \overline{S_2} \cdot \overline{S_1} \cdot S_0 \cdot \text{DIN} \\
Y_2 &= \overline{S_2} \cdot S_1 \cdot \overline{S_0} \cdot \text{DIN} \\
Y_3 &= \overline{S_2} \cdot S_1 \cdot S_0 \cdot \text{DIN} \\
Y_4 &= S_2 \cdot \overline{S_1} \cdot \overline{S_0} \cdot \text{DIN} \\
Y_5 &= S_2 \cdot \overline{S_1} \cdot S_0 \cdot \text{DIN} \\
Y_6 &= S_2 \cdot S_1 \cdot \overline{S_0} \cdot \text{DIN} \\
Y_7 &= S_2 \cdot S_1 \cdot S_0 \cdot \text{DIN}
\end{aligned}$$

#### 2.2. Conversão para Árvore Lógica Binária Exclusiva com Portas NAND de 2 Entradas ($\text{NAND2}$)
Usando a identidade universal de dupla negação $A \cdot B = \overline{\overline{A \cdot B}} = \text{NAND2}\big(\text{NAND2}(A,B),\, \text{NAND2}(A,B)\big)$, agrupamos os 4 fatores de cada equação em dois pares binários $(S_2^* \cdot S_1^*)$ e $(S_0^* \cdot \text{DIN})$:

1. **Estágio 1 — Inversores das Linhas de Seleção ($\mathbf{3\text{ portas NAND2}}$):**
   $$\overline{S_2} = \overline{S_2 \cdot S_2} = \text{NAND2}(S_2, S_2), \quad \overline{S_1} = \overline{S_1 \cdot S_1} = \text{NAND2}(S_1, S_1), \quad \overline{S_0} = \overline{S_0 \cdot S_0} = \text{NAND2}(S_0, S_0)$$

2. **Estágio 2 — Pré-Decodificação Superior de $(S_2, S_1)$ ($\mathbf{8\text{ portas NAND2}}$):**
   $$\begin{aligned}
   \text{SEL}_{00} &= \overline{S_2} \cdot \overline{S_1} = \overline{\overline{\overline{S_2} \cdot \overline{S_1}}} = \text{NAND2}\big(\text{NAND2}(\overline{S_2}, \overline{S_1}),\, \text{NAND2}(\overline{S_2}, \overline{S_1})\big) \\
   \text{SEL}_{01} &= \overline{S_2} \cdot S_1 = \overline{\overline{\overline{S_2} \cdot S_1}} = \text{NAND2}\big(\text{NAND2}(\overline{S_2}, S_1),\, \text{NAND2}(\overline{S_2}, S_1)\big) \\
   \text{SEL}_{10} &= S_2 \cdot \overline{S_1} = \overline{\overline{S_2 \cdot \overline{S_1}}} = \text{NAND2}\big(\text{NAND2}(S_2, \overline{S_1}),\, \text{NAND2}(S_2, \overline{S_1})\big) \\
   \text{SEL}_{11} &= S_2 \cdot S_1 = \overline{\overline{S_2 \cdot S_1}} = \text{NAND2}\big(\text{NAND2}(S_2, S_1),\, \text{NAND2}(S_2, S_1)\big)
   \end{aligned}$$

3. **Estágio 3 — Modulação Par/Ímpar do Sinal Mestre `DIN` com $\overline{S_0}$ e $S_0$ ($\mathbf{4\text{ portas NAND2}}$):**
   $$\begin{aligned}
   \text{DIN\_S0N} &= \overline{S_0} \cdot \text{DIN} = \overline{\overline{\overline{S_0} \cdot \text{DIN}}} = \text{NAND2}\big(\text{NAND2}(\overline{S_0}, \text{DIN}),\, \text{NAND2}(\overline{S_0}, \text{DIN})\big) \quad (\text{Canais Pares: } Y_0, Y_2, Y_4, Y_6) \\
   \text{DIN\_S0}  &= S_0 \cdot \text{DIN} = \overline{\overline{S_0 \cdot \text{DIN}}} = \text{NAND2}\big(\text{NAND2}(S_0, \text{DIN}),\, \text{NAND2}(S_0, \text{DIN})\big) \quad (\text{Canais Ímpares: } Y_1, Y_3, Y_5, Y_7)
   \end{aligned}$$

4. **Estágio 4 — Síntese Final das 8 Saídas Independentes $Y_0$ a $Y_7$ ($2\text{ portas por canal} \implies \mathbf{16\text{ portas NAND2}}$):**
   $$\begin{aligned}
   Y_0 = \text{CH0\_PWM} &= \overline{\overline{\text{SEL}_{00} \cdot \text{DIN\_S0N}}} = \text{NAND2}\big(\text{NAND2}(\text{SEL}_{00}, \text{DIN\_S0N}),\, \text{NAND2}(\text{SEL}_{00}, \text{DIN\_S0N})\big) \\
   Y_1 &= \overline{\overline{\text{SEL}_{00} \cdot \text{DIN\_S0}}}  = \text{NAND2}\big(\text{NAND2}(\text{SEL}_{00}, \text{DIN\_S0}),\, \text{NAND2}(\text{SEL}_{00}, \text{DIN\_S0})\big) \\
   Y_2 &= \overline{\overline{\text{SEL}_{01} \cdot \text{DIN\_S0N}}} = \text{NAND2}\big(\text{NAND2}(\text{SEL}_{01}, \text{DIN\_S0N}),\, \text{NAND2}(\text{SEL}_{01}, \text{DIN\_S0N})\big) \\
   Y_3 &= \overline{\overline{\text{SEL}_{01} \cdot \text{DIN\_S0}}}  = \text{NAND2}\big(\text{NAND2}(\text{SEL}_{01}, \text{DIN\_S0}),\, \text{NAND2}(\text{SEL}_{01}, \text{DIN\_S0})\big) \\
   Y_4 &= \overline{\overline{\text{SEL}_{10} \cdot \text{DIN\_S0N}}} = \text{NAND2}\big(\text{NAND2}(\text{SEL}_{10}, \text{DIN\_S0N}),\, \text{NAND2}(\text{SEL}_{10}, \text{DIN\_S0N})\big) \\
   Y_5 &= \overline{\overline{\text{SEL}_{10} \cdot \text{DIN\_S0}}}  = \text{NAND2}\big(\text{NAND2}(\text{SEL}_{10}, \text{DIN\_S0}),\, \text{NAND2}(\text{SEL}_{10}, \text{DIN\_S0})\big) \\
   Y_6 &= \overline{\overline{\text{SEL}_{11} \cdot \text{DIN\_S0N}}} = \text{NAND2}\big(\text{NAND2}(\text{SEL}_{11}, \text{DIN\_S0N}),\, \text{NAND2}(\text{SEL}_{11}, \text{DIN\_S0N})\big) \\
   Y_7 &= \overline{\overline{\text{SEL}_{11} \cdot \text{DIN\_S0}}}  = \text{NAND2}\big(\text{NAND2}(\text{SEL}_{11}, \text{DIN\_S0}),\, \text{NAND2}(\text{SEL}_{11}, \text{DIN\_S0})\big)
   \end{aligned}$$

```mermaid
flowchart LR
    subgraph ST1["1. Inversores (3 NAND2)"]
        S2["S2 (MSB)"] --> INV2["S2' = NAND2(S2,S2)"]
        S1["S1"] --> INV1["S1' = NAND2(S1,S1)"]
        S0["S0 (LSB)"] --> INV0["S0' = NAND2(S0,S0)"]
    end
    subgraph ST2["2. Pré-Decodificação (12 NAND2)"]
        INV2 & INV1 --> SEL00["SEL_00 = S2'·S1' (2 NAND2)"]
        INV2 & S1 --> SEL01["SEL_01 = S2'·S1 (2 NAND2)"]
        S2 & INV1 --> SEL10["SEL_10 = S2·S1' (2 NAND2)"]
        S2 & S1 --> SEL11["SEL_11 = S2·S1 (2 NAND2)"]
        INV0 & DIN["DIN (100 kHz)"] --> DINS0N["DIN_S0N = S0'·DIN (2 NAND2)"]
        S0 & DIN --> DINS0["DIN_S0 = S0·DIN (2 NAND2)"]
    end
    subgraph ST3["3. Saídas Y0..Y7 (16 NAND2)"]
        SEL00 & DINS0N --> Y0["Y0 / CH0_PWM (2 NAND2)"]
        SEL00 & DINS0 --> Y1["Y1 (2 NAND2)"]
        SEL01 & DINS0N --> Y2["Y2 (2 NAND2)"]
        SEL01 & DINS0 --> Y3["Y3 (2 NAND2)"]
        SEL10 & DINS0N --> Y4["Y4 (2 NAND2)"]
        SEL10 & DINS0 --> Y5["Y5 (2 NAND2)"]
        SEL11 & DINS0N --> Y6["Y6 (2 NAND2)"]
        SEL11 & DINS0 --> Y7["Y7 (2 NAND2)"]
    end
```

> [!TIP]
> **Contagem de Portas e Atraso de Propagação ($t_d$):**
> - **Árvore compartilhada:** $3 + 8 + 4 + 16 = \mathbf{31\text{ portas NAND2}}$ ($62$ blocos nativos `AND`+`NOT`).
> - **Ramos independentes sem compartilhamento:** $3 + (8 \times 6) = \mathbf{51\text{ portas NAND2}}$.
> - **Atraso de Propagação de `DIN` até $Y_i$:** O sinal `DIN` atravessa exatamente $4\text{ portas NAND2}$ ($8$ blocos elementares `AND`/`NOT` com $t_d = 2\text{ ns}$ cada), resultando em um atraso de propagação teórica de $\mathbf{16,0\text{ ns}}$ ($\ll 5\,000\text{ ns}$ de largura de pulso a $100\text{ kHz}$).

---

### Item 3 — Análise Transiente (`.tran`) e Comutação Dinâmica $Y_0 \to Y_1$ no LTspice

Para comprovar visualmente a distribuição de `DIN` ($100\text{ kHz}$, $T = 10\text{ }\mu\text{s}$) e a comutação dinâmica de $Y_0$ para $Y_1$ (e demais canais até $Y_7$):
- **Diretiva Transiente:** `.tran 0 400u 0 20n` ($50\text{ }\mu\text{s}$ por canal $\implies 5$ ciclos completos de $100\text{ kHz}$ exibidos em cada canal!).
- **Janela $0\text{ a }50\text{ }\mu\text{s}$ (`000` $\to$ Canal 0):** $Y_0$ (`CH0_PWM`) reproduz os 5 pulsos de $100\text{ kHz}$ ($3,30\text{ V}_{pp}$), enquanto $Y_1 \dots Y_7 = 0,00\text{ V}$.
- **Instante $t = 50,0\text{ }\mu\text{s}$ (Comutação Dinâmica $Y_0 \to Y_1$):** $S_0$ sobe de $0\text{ V}$ para $3,3\text{ V}$ (`000` $\to$ `001`). Imediatamente $Y_0$ estaciona em nível baixo inativo ($0,00\text{ V}$) e $Y_1$ passa a reproduzir os 5 pulsos seguintes de `DIN` ($50\text{ a }100\text{ }\mu\text{s}$).

| Parâmetro Medido via `.meas` no LTspice | Símbolo / Diretiva | Valor Nominal Calculado | Tolerância Aceita ($\pm 10\%$) |
| :--- | :---: | :---: | :---: |
| Frequência reproduzida no canal ativo ($Y_0$) | `FREQ_Y0` | **$100,00\text{ kHz}$** | $90,0\text{ a }110,0\text{ kHz}$ |
| Período reproduzido no canal ativo ($Y_0$) | `PER_Y0` | **$10,00\text{ }\mu\text{s}$** | $9,00\text{ a }11,00\text{ }\mu\text{s}$ |
| Largura de pulso ativo ($t_{\text{high}}$ em $Y_0$) | `TON_Y0` | **$5,00\text{ }\mu\text{s}$** | $4,50\text{ a }5,50\text{ }\mu\text{s}$ |
| Excursão de tensão no canal selecionado | `VPP_Y0_ATIVO` / `VPP_Y1_ATIVO` | **$3,30\text{ V}_{pp}$** | $2,97\text{ a }3,63\text{ V}_{pp}$ |
| Tensão nos 7 canais não selecionados | `VAVG_Y0_INATIV` / `VAVG_Y1_INATIV` | **$0,00\text{ V}$** | $0,00\text{ a }0,33\text{ V}$ |
| Atraso de propagação lógico ($\text{DIN} \to Y_0$) | `TD_DEMUX_NS` | **$16,0\text{ ns}$** | $< 50\text{ ns}$ |
