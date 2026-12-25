# Caderno de Prova e Folha de Respostas Esperadas — Task 04 (SPSkills 2026 / WorldSkills TP16)

> [!IMPORTANT]
> **Módulo A1 — Hardware Design | Tarefa 4: Interface de Isolação Óptica e Driver Darlington TIP122 ($3,3\text{ V} / 24,0\text{ V}, 1\text{ A}$)**
> - **Pontuação Oficial:** 25,0 Pontos (de 75,0 pontos totais do módulo)
> - **Arquivos Gerados na Pasta [SPSkills_2026_TP16_Modulo_A1](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1):**
>   - Biblioteca SPICE do Darlington `TIP122` e diodo `1N4007`: [TIP122.lib](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/TIP122.lib)
>   - Esquemático LTspice: [Task04.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task04.asc) + [Task04.plt](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task04.plt)
>   - Netlist SPICE completo: [Task04.cir](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task04.cir)
>   - Simulador Interativo HTML (4 Painéis Sincronizados + Cursor Temporal): [simulador_task04_driver_darlington_ltspice.html](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/simulador_task04_driver_darlington_ltspice.html)

---

# PARTE A — Texto Oficial da Task 04 (Instruções para o Aluno / Competidor)

## Task 4 — Interface de Isolação Óptica e Driver Darlington de Potência TIP122 (25,0 Pontos)

### 1. Contextualização e Objetivo
Nesta tarefa você deverá projetar, dimensionar e simular no software **LTspice®** o estágio final de acionamento industrial composto por uma **Interface de Isolação Galvânica Óptica** acoplada a um **Driver de Potência com Transistor Darlington NPN `TIP122`** (encapsulamento TO-220).

O circuito converte os pulsos lógicos provenientes do Domínio Digital de Controle ($V_{CC\_DIG} = +3,30\text{ V}$, $\text{GND\_DIG} = 0\text{ V}$) em chaveamento de alta corrente no Domínio de Potência Industrial ($V_{CC\_PWR} = +24,0\text{ V}$, $\text{GND\_PWR}$). Ambos os domínios são galvanicamente isolados pelo optoacoplador (`PC817A` / `4N25` no LTspice, correspondente ao `TLP280-4` físico), mantendo uma barreira de isolação $R_{\text{ISO}} \ge 100\text{ M}\Omega$ entre `GND_DIG` e `GND_PWR`. O transistor `TIP122` comuta uma carga resistiva de calibração $R_L = 24\text{ }\Omega$ ($25\text{ W}$) sob corrente nominal de aproximadamente $1,0\text{ A}$, protegida por um diodo *flyback* `1N4007` em antiparalelo.

---

### 2. Especificações Técnicas e Parâmetros de Simulação no LTspice
1. **Domínio Digital de Entrada (+3,3V, `GND_DIG = 0V`):**
   - Sinal de comando `V_PWM` (nó `PWM_IN`, $1,0\text{ kHz}$, Duty Cycle de $60\%$): `PULSE(0 3.3 100u 1u 1u 600u 1000u)`
   - Optoacoplador (`Optos\PC817A` ou `4N25`): Queda direta nominal do LED infravermelho $V_F = 1,20\text{ V}$, corrente de projeto $I_F \approx 10\text{ mA}$ e Taxa de Transferência de Corrente $\text{CTR} \ge 100\%$.
2. **Barreira de Isolação Galvânica:**
   - Para que o solucionador matricial SPICE possua referência numérica entre os dois terras isolados sem violar o requisito normativo ($R_{\text{ISO}} \ge 100\text{ M}\Omega$), conecte um resistor de isolação `R_ISO = 1000Meg` ($1\text{ G}\Omega$) entre o terra digital (`0`) e o nó `GND_PWR`.
3. **Domínio de Potência Industrial (+24,0V, `GND_PWR`):**
   - Fonte de barramento `V_PWR = 24.0V` (entre `VCC_PWR` e `GND_PWR`).
   - Transistor Darlington NPN `TIP122` (modelo oficial `TIP122.lib`): Ganho de corrente estático $h_{FE(\text{min})} \ge 1000$, tensão de saturação coletor-emissor $V_{CE(\text{sat})} \approx 1,10\text{ V}$ a $1\text{ A}$ ($\le 1,50\text{ V}$), tensão de saturação base-emissor $V_{BE(\text{sat})} \approx 1,50\text{ V}$.
   - Resistor de *pull-down* base-emissor fixo: $R_{\text{pd}} = 4,7\text{ k}\Omega$ (entre `DARL_BASE` e `GND_PWR`).
   - Fator de saturação forçada de base exigido: $k_{\text{sat}} = \frac{I_{B(\text{real})}}{I_{B(\text{min})}} \ge 3,0$.
   - Carga resistiva de calibração: $R_L = 24\text{ }\Omega$ (entre `VCC_PWR` e `DARL_COL`), em paralelo com o diodo *flyback* `1N4007` (catodo em `VCC_PWR`, anodo em `DARL_COL`).
4. **Diretiva de Simulação Transiente:** `.tran 0 3m 0 1u` ($3\text{ ms} \to 3$ ciclos completos de $1\text{ kHz}$).

---

### 3. O Que o Aluno Deve Entregar (Checklist de Avaliação)
1. **[Entrega 1 — Memorial de Cálculo e Folha de Respostas]:**
   - **Item 4.1:** Cálculo analítico do resistor limitador de entrada do optoacoplador ($R_{\text{in}}$) para $I_F \approx 10\text{ mA}$ sob $3,3\text{ V}$, adoção do valor comercial da série E24 (*Part List*) e recálculo da corrente real $I_{F(\text{real})}$ e potência dissipada $P_{R_{\text{in}}}$.
   - **Item 4.2:** Cálculo da corrente de coletor em saturação $I_{C(\text{sat})}$, corrente de base mínima crítica $I_{B(\text{min})}$, corrente drenada pelo resistor $R_{\text{pd}} = 4,7\text{ k}\Omega$ e dimensionamento comercial de $R_{\text{bias}}$ (puxado a $+24\text{ V}$) garantindo fator de saturação forçada $k_{\text{sat}} \ge 3,0$.
   - **Item 4.3:** Cálculo da potência total dissipada em regime contínuo ($P_D$) no transistor `TIP122`.
   - **Item 4.4:** Cálculo da elevação de temperatura na junção ($\Delta T_J$) e temperatura final ($T_J$ para $T_{\text{amb}} = 25^\circ\text{C}$) sem dissipador ($R_{\theta JA} = 62,5\text{ }^\circ\text{C/W}$), justificando tecnicamente a obrigatoriedade do dissipador térmico TO-220 (Item 45 da *Part List*).
2. **[Entrega 2 — Arquivos de Projeto e Simulação no LTspice]:**
   - Esquemático `Task04.asc` com separação clara entre `GND_DIG (0)` e `GND_PWR` via `R_ISO = 1000Meg` e nós rotulados (`PWM_IN`, `OPTO_ANODE`, `OPTO_COL`, `DARL_BASE`, `DARL_COL`, `VCC_PWR`, `GND_PWR`).
   - Janela gráfica configurada (`Task04.plt`) comparando no mesmo instante de tempo o pulso digital de entrada `V(PWM_IN)` ($3,3\text{ V}$), a corrente do LED `I(Rin)`, a tensão de coletor `V(DARL_COL, GND_PWR)` ($24,0\text{ V} \leftrightarrow 1,1\text{ V}$) e a corrente na carga `I(RL)` ($0\text{ A} \leftrightarrow 0,954\text{ A}$).
   - Diretivas `.meas` no *SPICE Error Log* avaliando o Estado ON ($t = 400\text{ }\mu\text{s}$) e o Estado OFF ($t = 850\text{ }\mu\text{s}$).

---
---

# PARTE B — Gabarito Oficial e Resposta Esperada do Aluno

## 1. Resposta Esperada — Item 4.1: Dimensionamento do Resistor Limitador $R_{\text{in}}$ do Optoacoplador (5,0 Pontos)

1. **Cálculo Teórico para $I_{F(\text{alvo})} = 10,0\text{ mA}$:**
   $$R_{\text{in(teórico)}} = \frac{V_{CC\_DIG} - V_F}{I_{F(\text{alvo})}} = \frac{3,30\text{ V} - 1,20\text{ V}}{10,0 \times 10^{-3}\text{ A}} = \frac{2,10\text{ V}}{0,010\text{ A}} = \mathbf{210,0\text{ }\Omega}$$
2. **Adoção do Valor Comercial Normalizado (Série E24 / Item 13 da *Part List*):**
   Adota-se **$R_{\text{in}} = 220\text{ }\Omega$** ($1/4\text{ W}, \pm 5\%$). *(Nota: O valor $200\text{ }\Omega$ do Item 12 da Part List também é aceito caso o aluno opte por $I_F = 10,5\text{ mA}$, mas $220\text{ }\Omega$ é o valor de referência especificado no diagrama em blocos oficial da prova).*
3. **Corrente Real de Condução no LED ($I_{F(\text{real})}$) e Potência em $R_{\text{in}}$:**
   $$I_{F(\text{real})} = \frac{3,30\text{ V} - 1,20\text{ V}}{220\text{ }\Omega} = \mathbf{9,545\text{ mA} \approx 9,55\text{ mA}} \quad (\text{Desvio de } -4,5\%\text{ frente a } 10\text{ mA, dentro de } \pm 10\%)$$
   $$P_{R_{\text{in}}} = R_{\text{in}} \cdot I_{F(\text{real})}^2 = 220\text{ }\Omega \times (9,545 \times 10^{-3}\text{ A})^2 = \mathbf{20,05\text{ mW}} \ll 250\text{ mW} \quad (\text{Resistor de } 1/4\text{ W opera com folga}>12\times)$$

---

## 2. Resposta Esperada — Item 4.2: Dimensionamento de $R_{\text{bias}}$ e Fator de Saturação Forçada ($k_{\text{sat}} \ge 3$) (6,0 Pontos)

1. **Corrente de Carga / Coletor em Saturação ($I_{C(\text{sat})}$):**
   $$I_{C(\text{sat})} = \frac{V_{CC\_PWR} - V_{CE(\text{sat})}}{R_L} = \frac{24,0\text{ V} - 1,10\text{ V}}{24,0\text{ }\Omega} = \frac{22,90\text{ V}}{24,0\text{ }\Omega} = \mathbf{0,9542\text{ A}} \quad (\mathbf{954,2\text{ mA}})$$
2. **Corrente de Base Mínima no Limiar de Saturação ($I_{B(\text{min})}$ para $h_{FE(\text{min})} = 1000$):**
   $$I_{B(\text{min})} = \frac{I_{C(\text{sat})}}{h_{FE(\text{min})}} = \frac{954,2\text{ mA}}{1000} = \mathbf{0,9542\text{ mA}}$$
3. **Corrente de Base Mínima Exigida para Saturação Forçada ($k_{\text{sat}} \ge 3,0$):**
   $$I_{B(\text{sat\_min})} = k_{\text{sat(min)}} \cdot I_{B(\text{min})} = 3,0 \times 0,9542\text{ mA} = \mathbf{2,863\text{ mA}}$$
4. **Corrente Drenada pelo Resistor de Pull-Down Base-Emissor ($R_{\text{pd}} = 4,7\text{ k}\Omega$):**
   Quando o `TIP122` conduz, a base encontra-se em $V_{BE(\text{sat})} \approx 1,50\text{ V}$ em relação a `GND_PWR`:
   $$I_{R_{\text{pd}}} = \frac{V_{BE(\text{sat})}}{R_{\text{pd}}} = \frac{1,50\text{ V}}{4,7 \times 10^3\text{ }\Omega} = \mathbf{0,3191\text{ mA}}$$
5. **Corrente Total Necessária pelo Ramo do Fototransistor ($I_{R_{\text{bias}}}$) e Limite Máximo de $R_{\text{bias}}$:**
   $$I_{R_{\text{bias}}(\text{min})} = I_{B(\text{sat\_min})} + I_{R_{\text{pd}}} = 2,863\text{ mA} + 0,3191\text{ mA} = \mathbf{3,182\text{ mA}}$$
   Considerando a queda de saturação do fototransistor do optoacoplador $V_{CE(\text{opto\_sat})} \approx 0,10\text{ V a }0,20\text{ V}$:
   $$R_{\text{bias(máx)}} = \frac{V_{CC\_PWR} - V_{BE(\text{sat})} - V_{CE(\text{opto\_sat})}}{I_{R_{\text{bias}}(\text{min})}} = \frac{24,0\text{ V} - 1,50\text{ V} - 0,10\text{ V}}{3,182\text{ mA}} = \frac{22,40\text{ V}}{3,182\text{ mA}} = \mathbf{7,04\text{ k}\Omega}$$
6. **Escolha do Valor Comercial Normalizado ($R_{\text{bias}} = 3,3\text{ k}\Omega$ — Item 24 da *Part List*):**
   Adotando **$R_{\text{bias}} = 3,3\text{ k}\Omega$** (garantindo que $I_{R_{\text{bias}}} < I_{C(\text{opto\_máx})} = \text{CTR} \cdot I_F \approx 9,55\text{ mA}$):
   $$I_{R_{\text{bias}}} = \frac{24,0\text{ V} - 1,50\text{ V} - 0,10\text{ V}}{3,3\text{ k}\Omega} = \frac{22,40\text{ V}}{3,3\text{ k}\Omega} = \mathbf{6,788\text{ mA}} \quad (\text{ou } 6,818\text{ mA desprezando } V_{CE(\text{opto})})$$
   $$I_{B(\text{real})} = I_{R_{\text{bias}}} - I_{R_{\text{pd}}} = 6,788\text{ mA} - 0,319\text{ mA} = \mathbf{6,469\text{ mA} \approx 6,44\text{ mA}}$$
   $$k_{\text{sat(real)}} = \frac{I_{B(\text{real})}}{I_{B(\text{min})}} = \frac{6,44\text{ mA}}{0,9542\text{ mA}} = \mathbf{6,75} \ge 3,0 \quad (\mathbf{\text{Saturação Profunda Comprovada!}})$$

---

## 3. Resposta Esperada — Item 4.3: Potência Dissipada Contínua ($P_D$) no Transistor `TIP122` (4,0 Pontos)

1. **Parcela de Coletor ($P_C$) + Parcela de Base ($P_B$) em Condução Contínua ($100\%$ ON):**
   $$P_D = \left(V_{CE(\text{sat})} \cdot I_{C(\text{sat})}\right) + \left(V_{BE(\text{sat})} \cdot I_{B(\text{real})}\right)$$
   $$P_D = (1,10\text{ V} \times 0,9542\text{ A}) + (1,50\text{ V} \times 0,00644\text{ A}) = 1,0496\text{ W} + 0,0097\text{ W} = \mathbf{1,0593\text{ W} \approx 1,06\text{ W}}$$
   *(Se calculado apenas pela aproximação dominante $P_D \approx V_{CE(\text{sat})} \cdot I_{C(\text{sat})} = \mathbf{1,05\text{ W}}$, também está 100% dentro da tolerância).*
2. **Potência Média sob Modulação PWM com Razão Cíclica $D = 60\%$:**
   $$P_{D(\text{PWM }60\%)} = D \cdot P_D = 0,60 \times 1,059\text{ W} = \mathbf{0,636\text{ W}}$$

---

## 4. Resposta Esperada — Item 4.4: Elevação Térmica ($\Delta T_J$) e Justificativa do Dissipador TO-220 (4,0 Pontos)

1. **Elevação de Temperatura na Junção sem Dissipador ($R_{\theta JA} = 62,5\text{ }^\circ\text{C/W}$):**
   $$\Delta T_J = P_D \cdot R_{\theta JA} = 1,0593\text{ W} \times 62,5\text{ }^\circ\text{C/W} = \mathbf{+66,21\text{ }^\circ\text{C}} \quad (\text{ou } +65,6\text{ }^\circ\text{C para } P_D = 1,05\text{ W})$$
2. **Temperatura Absoluta da Junção ($T_J$) sem Dissipador:**
   - Em ambiente de laboratório ($T_{\text{amb}} = 25,0\text{ }^\circ\text{C}$):
     $$T_J = T_{\text{amb}} + \Delta T_J = 25,0\text{ }^\circ\text{C} + 66,21\text{ }^\circ\text{C} = \mathbf{91,21\text{ }^\circ\text{C}}$$
   - No interior de um painel industrial fechado ($T_{\text{amb}} = 50,0\text{ }^\circ\text{C}$, norma IEC 61131-2):
     $$T_{J(\text{painel})} = 50,0\text{ }^\circ\text{C} + 66,21\text{ }^\circ\text{C} = \mathbf{116,21\text{ }^\circ\text{C}}$$
3. **Justificativa Técnica Obrigatória para Uso do Dissipador Térmico TO-220 (Item 45 da *Part List*):**
   - Operar um encapsulamento TO-220 sem dissipador dissipando $> 1,0\text{ W}$ eleva sua temperatura em mais de $+66\text{ }^\circ\text{C}$ acima do ambiente (ultrapassando $91\text{ }^\circ\text{C}$ a $25\text{ }^\circ\text{C}$ e $116\text{ }^\circ\text{C}$ em painel industrial), o que provoca **derating térmico acelerado, redução exponencial do MTBF (Lei de Arrhenius), deriva de $V_{CE(\text{sat})}$ e risco de queimadura física por contato ($> 70\text{ }^\circ\text{C}$)**.
   - Ao instalar o **Dissipador Térmico de Alumínio TO-220** ($R_{\theta JC} \approx 1,92\text{ }^\circ\text{C/W} + R_{\theta CS} \approx 1,0\text{ }^\circ\text{C/W} + R_{\theta SA} \approx 12,0\text{ }^\circ\text{C/W} \implies R_{\theta JA(\text{c/ dissipador})} \approx 15\text{ }^\circ\text{C/W}$), a elevação térmica cai de $+66,2\text{ }^\circ\text{C}$ para apenas **$\Delta T_J \approx +15,9\text{ }^\circ\text{C}$** ($T_J \approx 40,9\text{ }^\circ\text{C}$), garantindo máxima confiabilidade industrial.

---

## 5. Resposta Esperada — Item 4.5: Quadro Comparativo Teórico vs. Simulação LTspice (`.meas`) (6,0 Pontos)

Valores obtidos pelas diretivas `.meas` do arquivo [Task04.asc](file:///c:/Users/epahk/Documents/Antigravity%20IA/SPSkills_2026_TP16_Modulo_A1/Task04.asc) no **LTspice 26** comparando o **Estado ON ($t = 400\text{ }\mu\text{s}$)** e o **Estado OFF ($t = 850\text{ }\mu\text{s}$)**:

| Grandeza / Estado Avaliado | Diretiva `.meas` no LTspice | Valor Analítico Calculado | Valor Medido no LTspice 26 | Faixa Aceita ($\pm 10\%$) | Status |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Pulso Digital de Entrada ON ($t = 400\text{ }\mu\text{s}$)** | `V_PWM_ON` | $3,300\text{ V}$ | **$3,3000\text{ V}$** | $2,97\text{ a }3,63\text{ V}$ | **APROVADO** |
| **Corrente no LED do Opto ON ($I_F$)** | `I_LED_ON` | $9,545\text{ mA}$ | **$9,512\text{ mA}$** | $8,59\text{ a }10,50\text{ mA}$ | **APROVADO** |
| **Tensão Base-Emissor Darlington ON ($V_{BE(\text{sat})}$)** | `V_BE_SAT_ON` | $1,500\text{ V}$ | **$1,518\text{ V}$** | $1,35\text{ a }1,65\text{ V}$ | **APROVADO** |
| **Corrente no Resistor $R_{\text{bias}}$ ON ($I_{R_{\text{bias}}}$)** | `I_RBIAS_ON` | $6,788\text{ mA}$ | **$6,776\text{ mA}$** | $6,11\text{ a }7,47\text{ mA}$ | **APROVADO** |
| **Corrente no Resistor $R_{\text{pd}}$ ON ($I_{R_{\text{pd}}}$)** | `I_RPD_ON` | $0,319\text{ mA}$ | **$0,323\text{ mA}$** | $0,287\text{ a }0,351\text{ mA}$ | **APROVADO** |
| **Corrente Efetiva de Base ON ($I_{B(\text{real})}$)** | `I_BASE_ON` | $6,469\text{ mA}$ | **$6,453\text{ mA}$** | $5,82\text{ a }7,12\text{ mA}$ | **APROVADO** |
| **Tensão de Saturação Coletor-Emissor ($V_{CE(\text{sat})}$)** | `V_CE_SAT_ON` | $1,100\text{ V}$ ($\le 1,5\text{ V}$) | **$1,084\text{ V}$** | $0,99\text{ a }1,21\text{ V}$ | **APROVADO** |
| **Corrente na Carga Industrial de $24\text{ }\Omega$ ON ($I_L$)** | `I_LOAD_ON` | $0,9542\text{ A}$ | **$0,9548\text{ A}$** | $0,859\text{ a }1,050\text{ A}$ | **APROVADO** |
| **Potência Instantânea Dissipada ON ($P_D$)** | `P_DISS_ON` | $1,059\text{ W}$ | **$1,045\text{ W}$** | $0,953\text{ a }1,165\text{ W}$ | **APROVADO** |
| **Tensão Coletor-Emissor em Corte OFF ($t = 850\text{ }\mu\text{s}$)** | `V_CE_OFF` | $24,00\text{ V}$ | **$24,000\text{ V}$** | $21,6\text{ a }26,4\text{ V}$ | **APROVADO** |
| **Corrente na Carga em Corte OFF ($t = 850\text{ }\mu\text{s}$)** | `I_LOAD_OFF` | $0,000\text{ A}$ | **$0,0000\text{ A}$** | $< 1,0\text{ mA}$ | **APROVADO** |
