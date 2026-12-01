# Otimização de Cobertura WLAN e Site Survey Residencial (Intelbras)

Projeto prático de redes sem fio focado em diagnóstico de radiofrequência (**Site Survey**), mitigação de interferência em **2.4 GHz**, ajuste de cobertura em **5 GHz** e validação empírica de sinal (**RSSI em dBm**) em um roteador **Intelbras**.

## Objetivo do Projeto

Resolver a degradação de sinal e instabilidade de conexão em pontos afastados de uma rede residencial, aplicando critérios técnicos de engenharia WLAN e registrando métricas reais de **Antes vs. Depois** para portfólio em Redes de Computadores e Suporte de Infraestrutura.

## Diagnóstico Inicial (Estado "Antes")

Durante o levantamento inicial com analisador Wi-Fi no ponto crítico da residência, foram identificados os seguintes gargalos:

* **Atenuação severa em 5 GHz:** O SSID `CERQUEIRA_5g` chegou a **-87 dBm**, faixa crítica sujeita a alta perda de pacotes, latência elevada e quedas devido à absorção do sinal por barreiras físicas.
* **Congestionamento no espectro 2.4 GHz:** Redes vizinhas ocupavam canais como `3`, `5`, `10` e `11`, gerando sobreposição e interferência adjacente no ambiente.
* **Necessidade de segregação de bandas:** Uso de **2.4 GHz** para maior alcance/penetração em áreas distantes e **5 GHz** para maior taxa de transferência em proximidade.

![Site Survey Inicial — Antes](evidencias/01-site-survey-antes.png)

## Arquitetura e Ajustes Aplicados

### 1. Camada WAN / Internet
* **Modo de operação:** Mantido em `Automático (DHCP)` (com `MTU 1500`, `Obter DNS automaticamente` ativo e `Clonar MAC` desativado), alinhado ao cenário em que o equipamento anterior entrega o endereçamento IP na rede.

![Configuração WAN / Internet no Roteador Intelbras](evidencias/03-config-internet-intelbras.png)

### 2. Banda 2.4 GHz (`CERQUEIRA`) — Foco em Alcance e Estabilidade
* **Canal principal:** Fixado em **Canal 1** (aproveitando menor ocupação direta em relação aos canais adjacentes identificados no levantamento).
* **Largura de banda:** Fixada em **20 MHz** para reduzir interferência entre canais vizinhos em ambiente denso.
* **Potência de transmissão:** Configurada em **Alto**.

### 3. Banda 5 GHz (`CERQUEIRA_5g`) — Foco em Desempenho Local
* **Canal principal:** Ajustado para **Canal 161** (faixa superior, com maior potência permitida na regulamentação local e menor saturação).
* **Largura de banda:** Configurada em `20/40/80 MHz`.
* **Potência de transmissão:** Configurada em **Alto**.
* **Recursos de RF:** **MU-MIMO** e **Beamforming** habilitados para otimizar o direcionamento do sinal e o atendimento a múltiplos dispositivos.

![Configuração Avançada da Rede 5 GHz no Roteador Intelbras](evidencias/02-config-5ghz-intelbras.png)

## Validação Prática: Comandos de Latência, DNS e Velocidade

Para complementar a leitura de **RSSI (dBm)** com desempenho real na camada de rede e aplicação, execute os testes abaixo no mesmo ponto distante **antes** e **depois** dos ajustes:

### 1. Teste de Latência e Perda de Pacotes (`ping`)
* **Gateway local / roteador (substitua `192.168.0.1` ou `10.0.0.1` pelo gateway exibido no `ipconfig`):**
  ```bash
  ping -n 30 192.168.0.1
