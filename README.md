# Otimização de Cobertura WLAN e Site Survey Residencial (Intelbras)

Projeto prático de redes sem fio focado em diagnóstico de radiofrequência (**Site Survey**), mitigação de interferência em **2.4 GHz**, ajuste de cobertura em **5 GHz** e validação empírica de sinal (**RSSI em dBm**) em um roteador **Intelbras**.

## Objetivo do Projeto

Resolver a degradação de sinal e instabilidade de conexão em pontos afastados de uma rede residencial, aplicando critérios técnicos de engenharia WLAN e registrando métricas reais de **Antes vs. Depois** para portfólio em Redes de Computadores e Suporte de Infraestrutura.

## Diagnóstico Inicial (Estado "Antes")

Durante o levantamento inicial com analisador Wi-Fi no ponto crítico da residência, foram identificados os seguintes gargalos:

* **Atenuação severa em 5 GHz:** O SSID `CERQUEIRA_5g` chegou a **-87 dBm**, faixa crítica sujeita a alta perda de pacotes, latência elevada e quedas devido à absorção do sinal por barreiras físicas.
* **Congestionamento no espectro 2.4 GHz:** Redes vizinhas ocupavam canais como `3`, `5`, `10` e `11`, gerando sobreposição e interferência adjacente no ambiente.
* **Necessidade de segregação de bandas:** Uso de **2.4 GHz** para maior alcance/penetração em áreas distantes e **5 GHz** para maior taxa de transferência em proximidade.

## Arquitetura e Ajustes Aplicados

### 1. Camada WAN / Internet
* **Modo de operação:** Mantido em `Automático (DHCP)` (com `MTU 1500`, `Obter DNS automaticamente` ativo e `Clonar MAC` desativado), alinhado ao cenário em que o equipamento anterior entrega o endereçamento IP na rede.

### 2. Banda 2.4 GHz (`CERQUEIRA`) — Foco em Alcance e Estabilidade
* **Canal principal:** Fixado em **Canal 1** (aproveitando menor ocupação direta em relação aos canais adjacentes identificados no levantamento).
* **Largura de banda:** Fixada em **20 MHz** para reduzir interferência entre canais vizinhos em ambiente denso.
* **Potência de transmissão:** Configurada em **Alto**.

### 3. Banda 5 GHz (`CERQUEIRA_5g`) — Foco em Desempenho Local
* **Canal principal:** Ajustado para **Canal 161** (faixa superior, com maior potência permitida na regulamentação local e menor saturação).
* **Largura de banda:** Configurada em `20/40/80 MHz`.
* **Potência de transmissão:** Configurada em **Alto**.
* **Recursos de RF:** **MU-MIMO** e **Beamforming** habilitados para otimizar o direcionamento do sinal e o atendimento a múltiplos dispositivos.

## Resultados e Comparativo (Antes vs. Depois)

| Métrica / Parâmetro | Antes (Baseline) | Depois (Pós-Ajuste) | Observação Técnica |
| :--- | :--- | :--- | :--- |
| **RSSI (`CERQUEIRA_5g` - 5 GHz)** | `-87 dBm` | `-82 dBm` | Ganho de `+5 dBm`; ainda limitado por paredes no ponto distante |
| **RSSI (`CERQUEIRA` - 2.4 GHz)** | Não priorizada / crítica | `-68 dBm` | Nível funcional para navegação e estabilidade em área distante |
| **Canal 2.4 GHz** | Automático / Vizinhos em `3, 5, 10, 11` | `Canal 1` (fixo) | Redução de conflito espectral na banda de maior alcance |
| **Largura de banda 2.4 GHz** | Automático (`20/40 MHz`) | `20 MHz` (fixo) | Menor sobreposição espectral em ambiente residencial |
| **Canal 5 GHz e Recursos** | Canal atual `36` | Canal `161`, `MU-MIMO` e `Beamforming` ativos | Melhor eficiência de rádio em áreas próximas |
| **Download / Upload** | `[A preencher]` | `[A preencher]` | Validar com teste de velocidade no mesmo ponto |
| **Latência / Perda de pacotes** | `[A preencher]` | `[A preencher]` | Validar com `ping` contínuo no mesmo ponto |

## Conclusões Técnicas e Próximos Passos

1. **2.4 GHz vs. 5 GHz na prática:** O ajuste na banda **2.4 GHz** elevou o sinal no ponto distante para **-68 dBm**, tornando a conexão utilizável onde a rede **5 GHz** ainda sofre forte atenuação (**-82 dBm**).
2. **Limites físicos de RF:** Quando há múltiplas paredes ou barreiras estruturais, apenas o ajuste de potência e canal tem teto físico; para levar alta velocidade de **5 GHz** a cômodos distantes, a evolução natural é adicionar um ponto de acesso cabeado ou nó **Mesh** (`inMesh`).
3. **Validação complementar:** Registrar medições de throughput (`Mbps`), latência (`ms`) e perda de pacotes nos mesmos pontos antes e depois da mudança, além de anexar as capturas de tela na pasta `/evidencias`.

## Estrutura Sugerida do Repositório

```text
roteador-intelbras-wlan-tuning/
├── README.md
├── evidencias/
│   ├── 01-site-survey-antes.png
│   ├── 02-config-5ghz-intelbras.png
│   ├── 03-config-internet-intelbras.png
│   └── 04-site-survey-depois.png
└── notas-testes.md
