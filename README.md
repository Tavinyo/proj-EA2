# Gerador de Sinal Caótico — Sistema de Rössler com Diodo

Projeto final desenvolvido para a disciplina de **Eletrônica Aplicada 2 (2026.2)** — Tema **11.2: Sistema de Rössler**.

O projeto consiste na modelagem, simulação no **LTspice** e implementação física em protoboard de um **computador analógico autônomo** baseado em amplificadores operacionais (**TL082**) capaz de gerar **caos determinístico** em tempo real, utilizando apenas a não linearidade exponencial natural de um único diodo (**1N4148**) no lugar de multiplicadores analógicos dedicados.

---

## 1. Fundamentação Matemática

Baseado no trabalho de *S. Larptwee e W. San-Um (ICICIP, 2013)*, o sistema de Rössler clássico é simplificado para um conjunto autônomo de três equações diferenciais ordinárias (EDOs) acopladas com apenas 6 termos:

$$
\begin{cases}
\dot{x} = -y - z \\
\dot{y} = x + ay \\
\dot{z} = -z + b\,e^{x}
\end{cases}
$$

Onde:
* **$x, y, z$** são as variáveis de estado, representadas fisicamente pelas tensões de saída ($V_x, V_y, V_z$) dos três integradores;
* **$a$** é o parâmetro de controle (ajustado pelo potenciômetro $R_a$), que governa a expansão da espiral no plano $x\text{-}y$ e a rota para o caos ($0 < a < 1$);
* **$b\,e^x$** é o termo não linear implementado pela curva exponencial corrente-tensão (equação de Shockley) de um diodo comum:

$$I_D = I_S\left(e^{\frac{V_D}{n V_T}} - 1\right)$$

### Como o caos surge no circuito
1. **Esticamento ($x\text{-}y$):** Os integradores $A_1$ e $A_2$ formam um oscilador com realimentação positiva controlada por $a$, fazendo a trajetória girar em uma espiral crescente.
2. **Dobra ($z$ + Diodo):** Enquanto $|V_x| > -0{,}5\text{ V}$, o diodo permanece bloqueado e $V_z \approx 0\text{ V}$. Ao ultrapassar o limiar de condução ($\sim 0{,}6\text{ V}$), o diodo dispara um pulso rápido em $z$, que retorna à entrada de $A_1$ e empurra a trajetória de volta para o centro da espiral.
3. **Atrator Caótico:** Esse ciclo contínuo de esticar e dobrar impede tanto a saturação nos trilhos de $\pm 9\text{ V}$ quanto a repetição periódica, gerando um sinal aperiódico, limitado e sensível às condições iniciais.

---

## 2. Adaptações de Engenharia para Bancada

Para viabilizar a montagem física em protoboard com componentes acessíveis mantendo a fidelidade matemática ao artigo original, foram aplicadas três adaptações:

* **Amplificadores Operacionais (3× `TL082`):** Substituição do CI quádruplo `TL084` por três CIs duplos `TL082` (DIP-8). O `TL082` preserva a entrada JFET de altíssima impedância ($10^{12}\ \Omega$), baixíssima corrente de polarização ($50\text{ pA}$) e *slew rate* de $13\text{ V}/\mu\text{s}$. O 6º amp-op ocioso (CI 3) é configurado como *buffer* aterrado para evitar ruído.
* **Escalonamento de Tempo e Impedância ($\tau = 100\ \mu\text{s}$):** Em vez de $R = 10\text{ k}\Omega$ e $C = 1\text{ nF}$ ($\tau = 10\ \mu\text{s}$, $f_0 \approx 15{,}9\text{ kHz}$), todos os integradores foram ajustados para $\tau = RC = 100\ \mu\text{s}$ ($f_0 \approx 1{,}59\text{ kHz}$), reduzindo efeitos de capacitâncias parasitas na protoboard:
  * **Integradores $X$ e $Z$:** $10\text{ k}\Omega \times 10\text{ nF} = 100\ \mu\text{s}$.
  * **Integrador $Y$:** $1\text{ k}\Omega \times 100\text{ nF} = 100\ \mu\text{s}$. Isso faz com que o parâmetro de controle seja $a = \frac{1\text{ k}\Omega}{R_a}$, permitindo varrer toda a rota para o caos usando um potenciômetro linear **`B10K`** em série com $1\text{ k}\Omega$ ($R_a \in [1\text{ k}\Omega,\ 11\text{ k}\Omega]$).
* **Elemento Não Linear (`1N4148` + $660\ \Omega$):** Uso do diodo de sinal `1N4148` em série com dois resistores de $330\ \Omega$ ($660\ \Omega \approx 700\ \Omega$ do artigo). Como a barreira de silício do diodo trava em $\sim 0{,}6\text{ V}$, a amplitude das ondas permanece naturalmente contida em torno de $\pm 0{,}8\text{ V}$ (longe da saturação do `TL082` em $\pm 7{,}5\text{ V}$).

---

## 3. Lista de Materiais (BOM)

| Componente | Especificação | Quantidade | Função no Circuito |
| :--- | :--- | :---: | :--- |
| **CI Amplificador Operacional** | `TL082` (DIP-8) | 3 | 3 integradores ($A_1, A_2, A_3$), 2 inversores ($A_4, A_5$) e 1 buffer |
| **Diodo de Sinal** | `1N4148` | 1 | Não linearidade exponencial ($b\,e^x$) |
| **Potenciômetro Linear** | `B10K` ($10\text{ k}\Omega$) | 1 | Ajuste fino do parâmetro $a$ (rota para o caos) |
| **Resistores (1/4 W)** | $10\text{ k}\Omega$ | 5 | Integrador $X$, Inversor $-X$ e descarga $R_{z3}$ |
| **Resistores (1/4 W)** | $1\text{ k}\Omega$ | 4 | Integrador $Y$, Inversor $-Y$ e proteção do `B10K` |
| **Resistores (1/4 W)** | $330\ \Omega$ | 2 | Em série ($660\ \Omega$) no ramo do diodo |
| **Capacitores Cerâmicos** | $10\text{ nF}$ (`103`) | 2 | Integradores $X$ ($C_1$) e $Z$ ($C_3$) |
| **Capacitores Cerâmicos** | $100\text{ nF}$ (`104`) | 3 | Integrador $Y$ ($C_2$) e 2× desacoplamento ($\pm 9\text{ V}$) |
| **Fonte Simétrica** | $\pm 9\text{ V}$ (limite $50\text{ mA}$) | 1 | Alimentação dos `TL082` (consumo total $\approx 11\text{ mA}$) |

---

## 4. Esquemático do Circuito

O esquemático completo desenvolvido e validado no LTspice (`simulacao/rossler.asc`) está apresentado abaixo:

![Esquemático no LTspice](imagens/esquematico.png)

---

## 5. Resultados: Simulação (LTspice) vs. Bancada (Osciloscópio)

### 5.1. Formas de Onda no Domínio do Tempo
Abaixo observam-se as tensões $V(x)$, $V(y)$ e $V(z)$ para $R_a = 2{,}5\text{ k}\Omega$. Nota-se claramente o comportamento físico do diodo: enquanto $V(x)$ não cruza $-0{,}6\text{ V}$, $V(z)$ permanece próximo de $0\text{ V}$; a cada pico negativo de $V(x)$, o diodo dispara um pulso em $V(z)$ que reinicia a espiral de forma aperiódica.

| Visão Geral | Detalhe dos Pulsos do Diodo ($V(x)$, $V(y)$, $V(z)$) |
| :---: | :---: |
| ![Ondas no tempo - visão geral](imagens/tempo_xyz.png) | ![Ondas no tempo - zoom](imagens/tempo_xyz_zoom.png) |

### 5.2. Rota para o Caos por Duplicação de Período (Modo XY)

Variando o potenciômetro $R_a$ (reduzindo sua resistência para aumentar o parâmetro $a = 1\text{ k}\Omega / R_a$), o sistema atravessa a cascata clássica de duplicação de período até atingir o caos:

| Regime | $R_a$ / Parâmetro $a$ | Simulação (LTspice – Modo XY) | Experimento (Osciloscópio – Modo XY) |
| :--- | :--- | :---: | :---: |
| **Período 1** *(Elipse)* | $R_a = 6{,}0\text{ k}\Omega$ ($a \approx 0{,}17$) | ![Período 1](imagens/xy_periodo1.png) | *Em breve (bancada)* |
| **Período 2** *(Bifurcação)* | $R_a = 5{,}0\text{ k}\Omega$ ($a = 0{,}20$) | ![Período 2](imagens/xy_periodo2.png) | *Em breve (bancada)* |
| **Caos Tipo 1** *(Entrada)* | $R_a = 3{,}5\text{ k}\Omega$ ($a \approx 0{,}29$) | ![Caos 1](imagens/xy_caos1.png) | *Em breve (bancada)* |
| **Caos Completo** *(Atrator)* | $R_a = 2{,}5\text{ k}\Omega$ ($a = 0{,}40$) | ![Caos 2](imagens/xy_caos2.png) | *Em breve (bancada)* |

### 5.3. Projeções do Atrator Caótico ($R_a = 2{,}5\text{ k}\Omega$)

No regime de caos completo, as três projeções ortogonais do espaço de estados evidenciam a geometria dobrada do atrator de Rössler e o disparo exponencial em $V(z)$ para valores negativos de $V(x)$:

| Plano XY ($`V(y) \times V(x)`$) | Plano XZ ($`V(z) \times V(x)`$) | Plano YZ ($`V(z) \times V(y)`$) |
| :---: | :---: | :---: |
| ![Plano XY](imagens/plano_XY.png) | ![Plano XZ](imagens/plano_XZ.png) | ![Plano YZ](imagens/plano_YZ.png) |

### 5.4. Análise Espectral (FFT)

O espectro de frequência contínuo de banda larga confirma que o sinal gerado não é uma senoide distorcida, mas sim um sinal caótico determinístico:

![FFT do sinal caótico](imagens/fft.png)

---

## 6. Montagem Física e Teste na Bancada

A implementação física do circuito foi realizada em protoboard utilizando os três CIs `TL082`, os resistores, os capacitores cerâmicos e o potenciômetro `B10K` conforme o esquemático validado.

> *Foto da montagem física em protoboard — em breve (registro da bancada).*
<!-- ![Montagem física em protoboard](imagens/bancada/protoboard.jpg) -->

### Procedimento de Teste

1. **Verificação antes de energizar:** Confirmar o chanfro dos 3 `TL082` na mesma direção, $+9\text{ V}$ no pino 8, $-9\text{ V}$ no pino 4 e a faixa preta (cátodo) do `1N4148` voltada para os resistores de $330\ \Omega$.
2. **Fonte de Bancada:** Ajustar saída simétrica para **`+9 V` / `GND` / `-9 V`** com limite de corrente entre **`30 mA` e `50 mA`**.
3. **Osciloscópio:**
   * Conectar as garras de referência no `GND`.
   * **Canal 1 (X):** Pino 1 do CI 1 ($V_x$).
   * **Canal 2 (Y):** Pino 1 do CI 2 ($V_y$).
   * Acoplamento **DC**, escala em **200 mV/div** ou **500 mV/div**, ativar **Modo XY** e girar o potenciômetro `B10K` lentamente.

---

## 7. Estrutura do Repositório

```text
.
├── README.md                # Documentação principal do projeto
├── simulacao/
│   ├── rossler.asc          # Esquemático visual no LTspice
│   └── rossler.cir          # Netlist SPICE em texto
├── docs/
│   ├── larptwee2013.pdf     # Artigo de referência (ICICIP 2013)
│   └── tl082-n.pdf          # Datasheet oficial do TL082 (Texas Instruments)
└── imagens/
    ├── esquematico.png      # Esquemático exportado do LTspice
    ├── tempo_xyz.png        # Ondas no tempo V(x), V(y), V(z) — visão geral
    ├── tempo_xyz_zoom.png   # Ondas no tempo — detalhe dos pulsos do diodo
    ├── xy_periodo1.png      # Retrato de fase XY (Ra = 6k)
    ├── xy_periodo2.png      # Retrato de fase XY (Ra = 5k)
    ├── xy_caos1.png         # Retrato de fase XY (Ra = 3.5k)
    ├── xy_caos2.png         # Retrato de fase XY (Ra = 2.5k)
    ├── plano_XY.png         # Projeção do atrator no plano XY (Ra = 2.5k)
    ├── plano_XZ.png         # Projeção do atrator no plano XZ (Ra = 2.5k)
    ├── plano_YZ.png         # Projeção do atrator no plano YZ (Ra = 2.5k)
    ├── fft.png              # Espectro de frequência (FFT)
    └── bancada/             # Fotos da protoboard e do osciloscópio
```

---

## 8. Referências

* **LARPTWEE, S.; SAN-UM, W.** *Implementation of Rössler Chaotic System through Inherent Exponential Nonlinearity of a Diode with Two-Channel Chaotic Synchronization Applications.* 4th International Conference on Intelligent Control and Information Processing (ICICIP), Beijing, China, pp. 787–791, 2013.
* **TEXAS INSTRUMENTS.** *TL082-N Wide Bandwidth Dual JFET Input Operational Amplifier — Datasheet (SNOSBW5C).* 2013.

---

## 9. Transparência e Uso de IA

Ferramentas de inteligência artificial (Google Gemini) foram utilizadas como apoio durante o desenvolvimento deste projeto — especificamente no auxílio à revisão teórica, adaptação dos valores de componentes para o escalonamento de tempo/impedância, geração inicial dos arquivos de simulação SPICE (`.cir` e `.asc`) e estruturação desta documentação. Toda a execução das simulações no LTspice, validação dos resultados, montagem física em protoboard e testes experimentais em bancada foram conduzidos pelo autor.
