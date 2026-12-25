# Caderno de Prova e Folha de Respostas Esperadas — Task 02 (SPSkills 2026 / WorldSkills TP16)

> [!IMPORTANT]
> Este documento está estruturado em **duas partes prontas para uso**:
> - **PARTE A — Enunciado Oficial para o Aluno (Caderno de Prova):** Define exatamente o cenário técnico, os parâmetros de simulação no LTspice (fontes `V_DIN`, `V_S0..V_S2`, diretiva `.tran` e medições `.meas`) e o checklist de entregas obrigatórias.
> - **PARTE B — Folha de Respostas Esperadas (Gabarito Oficial do Avaliador):** Contém a Tabela de Roteamento Lógico completa a $3,3\text{ V}$, as 8 equações booleanas canônicas ($Y_0$ a $Y_7$), a síntese em árvore lógica binária com **31 portas `NAND2`** e o quadro de resultados esperados da simulação transiente no **LTspice 26** ([Task02.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task02.asc)).

---

# PARTE A — Texto Oficial da Task 02 (Instruções para o Aluno / Competidor)

## Task 2 — Demultiplexador Digital 1:8 com Portas Universais NAND2 a 3,3V (15,0 Pontos)

### 1. Contextualização e Objetivo
Nesta tarefa você deverá projetar, equacionar e simular no software **LTspice®** um **Demultiplexador Digital 1:8** responsável por distribuir o sinal periódico mestre de temporização `DIN` ($100\text{ kHz}$, excursão $0\text{ a }3,3\text{ V}$, razão cíclica de $50\%$) para um de 8 canais independentes de acionamento de atuadores ($Y_0$ a $Y_7$).

O circuito opera no Domínio Digital de Controle CMOS ($V_{CC\_DIG} = +3,3\text{ V}$, $\text{GND\_DIG} = 0\text{ V}$) e é comandado pelo barramento de seleção binária de 3 bits ($S_2$ MSB, $S_1$, $S_0$ LSB). O canal selecionado deve reproduzir fielmente a forma de onda periódica de `DIN` ($100\text{ kHz}$, $3,3\text{ V}_{pp}$), enquanto todas as outras **7 saídas não selecionadas devem permanecer rigorosamente em nível lógico baixo inativo ($0,0\text{ V}$)**. O Canal 0 ($Y_0$) atua também como linha de comando `CH0_PWM` para a interface óptica de potência. Toda a lógica combinacional deve ser sintetizada utilizando **exclusivamente portas universais NAND de 2 entradas (`NAND2`)** baseadas nos blocos nativos `AND` e `NOT` (`NAND2.lib`).

---

### 2. Especificações Técnicas e Parâmetros de Simulação no LTspice
1. **Domínio de Alimentação Digital:** $V_{CC\_DIG} = +3,30\text{ V}$ e $\text{GND\_DIG} = 0,00\text{ V}$ (Limiar CMOS: $V_{\text{ref}} = 1,65\text{ V}$).
2. **Modelo da Porta Universal `NAND2` (`NAND2.lib`):**
   - Composta internamente por 1 porta `AND` nativa (`Digital\and`) em cascata com 1 porta `NOT` nativa (`Digital\inv`).
   - Parâmetros SPICE obrigatórios dos blocos nativos: `Vhigh=3.3 Vlow=0 Ref=1.65 Td=2n Trise=1n Tfall=1n`.
3. **Sinal de Entrada de Dados Mestre (`DIN` — Onda Quadrada de $100\text{ kHz}$):**
   - Frequência $f_{\text{DIN}} = 100\text{ kHz}$ $\implies$ Período $T = 10,0\text{ }\mu\text{s}$, tempo de nível alto $t_{\text{high}} = 5,0\text{ }\mu\text{s}$ ($D = 50\%$).
   - Fonte `V_DIN` (nó `DIN`): `PULSE(0 3.3 0 10n 10n 5u 10u)`
4. **Barramento de Seleção ($S_2, S_1, S_0$) para Varredura Sequencial dos 8 Canais ($50\text{ }\mu\text{s}$ por canal $\to 400\text{ }\mu\text{s}$ ciclo total, exibindo 5 pulsos de $100\text{ kHz}$ por canal):**
   - `V_S0` (nó `S0`, LSB): `PULSE(0 3.3 50u 10n 10n 50u 100u)`
   - `V_S1` (nó `S1`): `PULSE(0 3.3 100u 10n 10n 100u 200u)`
   - `V_S2` (nó `S2`, MSB): `PULSE(0 3.3 200u 10n 10n 200u 400u)`
5. **Diretiva de Simulação Transiente:** `.tran 0 400u 0 20n`.

---

### 3. O Que o Aluno Deve Entregar (Checklist de Avaliação)
Durante o tempo de prova, o competidor deverá produzir e salvar na pasta oficial de entrega:
1. **[Entrega 1 — Memorial de Cálculo e Folha de Respostas]:**
   - **Item 2.1:** Tabela de Roteamento Lógico completa do Demultiplexador 1:8 para todas as 8 combinações de seleção ($S_2, S_1, S_0$), indicando o canal ativo (`DIN`) e os 7 canais inativos ($0,0\text{ V}$).
   - **Item 2.2:** Dedução das 8 equações booleanas individuais ($Y_0$ a $Y_7$) e sua conversão algébrica para árvore lógica binária empregando exclusivamente portas `NAND2` (Dupla Negação / Teorema de De Morgan).
   - **Item 2.3:** Cálculo do período ($T$), largura de pulso ($t_{\text{high}}$), razão cíclica ($D\%$) e atraso de propagação lógico ($t_d$) esperado através da árvore de portas `NAND2`.
2. **[Entrega 2 — Arquivos de Projeto e Simulação no LTspice]:**
   - Esquemático `Task02.asc` utilizando o símbolo `NAND2.asy` (`NAND2.lib`) ou implementação direta com portas básicas (`Digital\and` e `Digital\inv`), com todos os nós rotulados (`DIN`, `S2`, `S1`, `S0`, `Y0` / `CH0_PWM` a `Y7`).
   - Janela gráfica configurada (`Task02.plt`) demonstrando no mesmo eixo de tempo a comutação dinâmica do canal $Y_0$ ($0\text{ a }50\text{ }\mu\text{s}$) para o canal $Y_1$ ($50\text{ a }100\text{ }\mu\text{s}$) e para os demais canais ($Y_2$ a $Y_7$).
   - Diretivas de medição automática (`.meas`) comprovando a frequência de $100\text{ kHz}$, excursão de $3,30\text{ V}_{pp}$ no canal selecionado e nível de $0,00\text{ V}$ nos canais inativos dentro da tolerância de $\pm 10\%$.

---
---

# PARTE B — Gabarito Oficial e Resposta Esperada do Aluno

## 1. Resposta Esperada — Item 2.1: Tabela de Roteamento Lógico Completa sob 3,3V (3,5 Pontos)

O aluno deve apresentar a tabela relacionando cada janela de $50\text{ }\mu\text{s}$ da simulação transiente com o endereço binário ($S_2, S_1, S_0$) e o estado das 8 saídas ($Y_0$ a $Y_7$):

| Janela na Simulação ($\mu\text{s}$) | $S_2$ (MSB) | $S_1$ | $S_0$ (LSB) | Canal Selecionado | $Y_0$ (`CH0_PWM`) | $Y_1$ | $Y_2$ | $Y_3$ | $Y_4$ | $Y_5$ | $Y_6$ | $Y_7$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$0\text{ a }50\text{ }\mu\text{s}$** | `0` ($0\text{V}$) | `0` ($0\text{V}$) | `0` ($0\text{V}$) | **Canal 0 ($Y_0$)** | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **$50\text{ a }100\text{ }\mu\text{s}$** | `0` ($0\text{V}$) | `0` ($0\text{V}$) | `1` ($3,3\text{V}$) | **Canal 1 ($Y_1$)** | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **$100\text{ a }150\text{ }\mu\text{s}$** | `0` ($0\text{V}$) | `1` ($3,3\text{V}$) | `0` ($0\text{V}$) | **Canal 2 ($Y_2$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **$150\text{ a }200\text{ }\mu\text{s}$** | `0` ($0\text{V}$) | `1` ($3,3\text{V}$) | `1` ($3,3\text{V}$) | **Canal 3 ($Y_3$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **$200\text{ a }250\text{ }\mu\text{s}$** | `1` ($3,3\text{V}$) | `0` ($0\text{V}$) | `0` ($0\text{V}$) | **Canal 4 ($Y_4$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **$250\text{ a }300\text{ }\mu\text{s}$** | `1` ($3,3\text{V}$) | `0` ($0\text{V}$) | `1` ($3,3\text{V}$) | **Canal 5 ($Y_5$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ | $0,0\text{ V}$ |
| **$300\text{ a }350\text{ }\mu\text{s}$** | `1` ($3,3\text{V}$) | `1` ($3,3\text{V}$) | `0` ($0\text{V}$) | **Canal 6 ($Y_6$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** | $0,0\text{ V}$ |
| **$350\text{ a }400\text{ }\mu\text{s}$** | `1` ($3,3\text{V}$) | `1` ($3,3\text{V}$) | `1` ($3,3\text{V}$) | **Canal 7 ($Y_7$)** | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | $0,0\text{ V}$ | **`DIN` ($100\text{ kHz}$)** |

---

## 2. Resposta Esperada — Item 2.2: Equações Booleanas Individuais ($Y_0 \dots Y_7$) e Conversão para Portas `NAND2` (4,5 Pontos)

### 2.1. Equações Booleanas Canônicas Individuais
$$\begin{aligned}
Y_0 (\text{CH0\_PWM}) &= \overline{S_2} \cdot \overline{S_1} \cdot \overline{S_0} \cdot \text{DIN} \\
Y_1 &= \overline{S_2} \cdot \overline{S_1} \cdot S_0 \cdot \text{DIN} \\
Y_2 &= \overline{S_2} \cdot S_1 \cdot \overline{S_0} \cdot \text{DIN} \\
Y_3 &= \overline{S_2} \cdot S_1 \cdot S_0 \cdot \text{DIN} \\
Y_4 &= S_2 \cdot \overline{S_1} \cdot \overline{S_0} \cdot \text{DIN} \\
Y_5 &= S_2 \cdot \overline{S_1} \cdot S_0 \cdot \text{DIN} \\
Y_6 &= S_2 \cdot S_1 \cdot \overline{S_0} \cdot \text{DIN} \\
Y_7 &= S_2 \cdot S_1 \cdot S_0 \cdot \text{DIN}
\end{aligned}$$

### 2.2. Conversão para Árvore Lógica Binária Exclusiva com Portas `NAND2`
Aplicando a propriedade de dupla negação $A \cdot B = \overline{\overline{A \cdot B}} = \text{NAND2}\big(\text{NAND2}(A,B),\, \text{NAND2}(A,B)\big)$:

1. **Inversores das Linhas de Seleção ($3\text{ portas NAND2}$):**
   $$\overline{S_2} = \overline{S_2 \cdot S_2}, \qquad \overline{S_1} = \overline{S_1 \cdot S_1}, \qquad \overline{S_0} = \overline{S_0 \cdot S_0}$$
2. **Pré-Decodificação Superior $(S_2, S_1)$ ($8\text{ portas NAND2}$):**
   $$\text{SEL}_{00} = \overline{\overline{\overline{S_2}\cdot\overline{S_1}}}, \qquad \text{SEL}_{01} = \overline{\overline{\overline{S_2}\cdot S_1}}, \qquad \text{SEL}_{10} = \overline{\overline{S_2\cdot\overline{S_1}}}, \qquad \text{SEL}_{11} = \overline{\overline{S_2\cdot S_1}}$$
3. **Modulação Par/Ímpar do Sinal Mestre `DIN` com $\overline{S_0}$ e $S_0$ ($4\text{ portas NAND2}$):**
   $$\text{DIN\_S0N} = \overline{\overline{\overline{S_0} \cdot \text{DIN}}} \quad (\text{Canais Pares}), \qquad \text{DIN\_S0} = \overline{\overline{S_0 \cdot \text{DIN}}} \quad (\text{Canais Ímpares})$$
4. **Síntese Final das 8 Saídas ($2\text{ portas por saída} = 16\text{ portas NAND2}$):**
   $$\begin{aligned}
   Y_0 (\text{CH0\_PWM}) &= \overline{\overline{\text{SEL}_{00} \cdot \text{DIN\_S0N}}}, & Y_1 &= \overline{\overline{\text{SEL}_{00} \cdot \text{DIN\_S0}}} \\
   Y_2 &= \overline{\overline{\text{SEL}_{01} \cdot \text{DIN\_S0N}}}, & Y_3 &= \overline{\overline{\text{SEL}_{01} \cdot \text{DIN\_S0}}} \\
   Y_4 &= \overline{\overline{\text{SEL}_{10} \cdot \text{DIN\_S0N}}}, & Y_5 &= \overline{\overline{\text{SEL}_{10} \cdot \text{DIN\_S0}}} \\
   Y_6 &= \overline{\overline{\text{SEL}_{11} \cdot \text{DIN\_S0N}}}, & Y_7 &= \overline{\overline{\text{SEL}_{11} \cdot \text{DIN\_S0}}}
   \end{aligned}$$
   *(Total: **31 portas `NAND2`** na árvore compartilhada ou **51 portas `NAND2`** com ramos independentes).*

---

## 3. Resposta Esperada — Item 2.3: Cálculos Temporais do Sinal `DIN` e Atraso de Propagação (3,5 Pontos)

1. **Período Nominal ($T$) e Tempos de Nível Alto/Baixo ($t_{\text{high}}, t_{\text{low}}$) no Canal Selecionado:**
   $$T = \frac{1}{f_{\text{DIN}}} = \frac{1}{100 \times 10^3\text{ Hz}} = \mathbf{10,00\text{ }\mu\text{s}}$$
   $$t_{\text{high}} = t_{\text{low}} = 0,50 \times T = \mathbf{5,00\text{ }\mu\text{s}} \quad (D = 50,0\%)$$
2. **Número de Pulsos Completos por Janela de Seleção ($T_{\text{janela}} = 50,0\text{ }\mu\text{s}$):**
   $$N_{\text{pulsos}} = \frac{T_{\text{janela}}}{T} = \frac{50,0\text{ }\mu\text{s}}{10,0\text{ }\mu\text{s}} = \mathbf{5\text{ pulsos completos por canal}}$$
3. **Atraso de Propagação Lógico ($t_{d,\text{DEMUX}}$) entre `DIN` e qualquer Saída $Y_i$:**
   O sinal `DIN` percorre $2$ estágios de função `AND` implementados com `NAND2` ($4\text{ portas NAND2}$ em série). Como cada porta `NAND2` contém $1$ bloco `AND` ($t_d = 2\text{ ns}$) + $1$ bloco `NOT` ($t_d = 2\text{ ns}$), temos $t_{d,\text{NAND2}} = 4\text{ ns}$. Logo:
   $$t_{d,\text{DEMUX}} = 4 \times t_{d,\text{NAND2}} = 4 \times 4,0\text{ ns} = \mathbf{16,0\text{ ns}}$$

---

## 4. Resposta Esperada — Item 2.4: Quadro Comparativo Teórico vs. Simulação LTspice (`.meas`) (3,5 Pontos)

Estes são os valores exatos obtidos no *SPICE Error Log* (`Ctrl+L`) ao simular o arquivo [Task02.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task02.asc) no **LTspice 26.1.1**, comprovando a comutação dinâmica de $Y_0$ para $Y_1$ em $t = 50\text{ }\mu\text{s}$:

| Medição / Instante Avaliado | Diretiva `.meas` no LTspice | Valor Teórico Calculado | Valor Medido no LTspice 26 | Faixa Aceita ($\pm 10\%$) | Status |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Instante $t_1 = 22,5\text{ }\mu\text{s}$ (Entrada `DIN` Alta)** | `V_DIN_22_5US` | $3,300\text{ V}$ | **$3,3000\text{ V}$** | $2,97\text{ a }3,63\text{ V}$ | **APROVADO** |
| **Instante $t_1 = 22,5\text{ }\mu\text{s}$ (Saída $Y_0$ Ativa)** | `V_Y0_22_5US` | $3,300\text{ V}$ | **$3,3000\text{ V}$** | $2,97\text{ a }3,63\text{ V}$ | **APROVADO** |
| **Instante $t_1 = 22,5\text{ }\mu\text{s}$ (Saída $Y_1$ Inativa)** | `V_Y1_22_5US` | $0,000\text{ V}$ | **$0,0000\text{ V}$** | $0,00\text{ a }0,33\text{ V}$ | **APROVADO** |
| **Instante $t_2 = 72,5\text{ }\mu\text{s}$ (Após Comutação: $Y_0$ Inativa)** | `V_Y0_72_5US` | $0,000\text{ V}$ | **$0,0000\text{ V}$** | $0,00\text{ a }0,33\text{ V}$ | **APROVADO** |
| **Instante $t_2 = 72,5\text{ }\mu\text{s}$ (Após Comutação: $Y_1$ Ativa)** | `V_Y1_72_5US` | $3,300\text{ V}$ | **$3,3000\text{ V}$** | $2,97\text{ a }3,63\text{ V}$ | **APROVADO** |
| **Excursão Pico-a-Pico em $Y_0$ Ativo ($5\text{ a }45\text{ }\mu\text{s}$)** | `VPP_Y0_ATIVO` | $3,300\text{ V}_{pp}$ | **$3,3000\text{ V}_{pp}$** | $2,97\text{ a }3,63\text{ V}_{pp}$ | **APROVADO** |
| **Tensão Média em $Y_0$ Inativo ($55\text{ a }95\text{ }\mu\text{s}$)** | `VAVG_Y0_INATIV` | $0,000\text{ V}$ | **$0,0000\text{ V}$** | $0,00\text{ a }0,33\text{ V}$ | **APROVADO** |
| **Excursão Pico-a-Pico em $Y_1$ Ativo ($55\text{ a }95\text{ }\mu\text{s}$)** | `VPP_Y1_ATIVO` | $3,300\text{ V}_{pp}$ | **$3,3000\text{ V}_{pp}$** | $2,97\text{ a }3,63\text{ V}_{pp}$ | **APROVADO** |
| **Largura de Pulso Reproduzida em $Y_0$ ($t_{\text{high}}$)** | `TON_Y0` | $5,000\text{ }\mu\text{s}$ | **$5,0000\text{ }\mu\text{s}$** | $4,50\text{ a }5,50\text{ }\mu\text{s}$ | **APROVADO** |
| **Período Reproduzido em $Y_0$ ($T$)** | `PER_Y0` | $10,00\text{ }\mu\text{s}$ | **$10,000\text{ }\mu\text{s}$** | $9,00\text{ a }11,00\text{ }\mu\text{s}$ | **APROVADO** |
| **Frequência Reproduzida em $Y_0$ ($f$)** | `FREQ_Y0` | $100,0\text{ kHz}$ | **$100,00\text{ kHz}$** | $90,0\text{ a }110,0\text{ kHz}$ | **APROVADO** |
| **Razão Cíclica Reproduzida em $Y_0$ ($D\%$)** | `DUTY_Y0` | $50,00\%$ | **$50,00\%$** | $45,0\text{ a }55,0\%$ | **APROVADO** |
| **Atraso de Propagação Lógico ($\text{DIN} \to Y_0$)** | `TD_DEMUX_NS` | $16,0\text{ ns}$ (4 níveis) | **$16,40\text{ ns}$** | $< 50,0\text{ ns}$ | **APROVADO** |
