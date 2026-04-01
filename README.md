# Projeto: Infraestrutura de Rede Local (LAN) - Pátio de Manobras (Santos Brasil) 🏗️⚓

Este repositório contém a simulação de uma rede hierárquica de Camada 2 (Layer 2) desenvolvida no **Cisco Packet Tracer**. O projeto foca em alta disponibilidade, redundância física e segmentação de tráfego para um ambiente de terminal logístico.

## 📌 Escopo do Projeto
O objetivo foi criar uma "malha indestrutível" de comunicação entre o CPD Central e as Torres de Controle, garantindo que falhas de cabos ou de portas não interrompam a operação portuária.

### 🚀 Tecnologias e Protocolos Utilizados
* **EtherChannel (LACP - 802.3ad):** Agregação de links para aumento de largura de banda e failover automático.
* **VTP v2 (VLAN Trunking Protocol):** Sincronização automatizada da base de dados de VLANs.
* **STP (Spanning Tree Protocol):** Prevenção de loops em topologia Full Mesh e gestão de links redundantes.
* **VLAN Segmentation:** Divisão lógica de tráfego para segurança e performance.
* **Hardening:** Desativação de DTP (Dynamic Trunking Protocol) e isolamento de portas em VLAN Blackhole.

---

## 🏗️ Arquitetura da Rede

### 1. Topologia Hierárquica
* **Distribuição (Core):** 2x Switches Multicamada Cisco 3650.
* **Acesso (Torres):** 2x Switches Cisco 2960 (Torre Norte e Torre Sul).

### 2. Matriz de VLANs
| ID | Nome | Descrição |
| :--- | :--- | :--- |
| 100 | SISTEMA-GOS | Controle de guindastes e logística. |
| 200 | CFTV-PATIO | Monitoramento de segurança 4K. |
| 99 | NATIVE-MGMT | Gerenciamento e tráfego nativo. |
| 666 | BLACKHOLE | Segurança: Portas não utilizadas. |

---

## 🛠️ Implementação e Configuração

### EtherChannel & Redundância
Foram configurados Port-Channels entre todos os nós da rede. O **Spanning Tree** atua mantendo os links redundantes em estado de *Blocking* (laranja no simulador), prontos para assumir o tráfego caso o link principal (verde) caia.

### Governança VTP
* **Domain:** `SANTOS-BRASIL-LOG`
* **Password:** `stsb123`
* **Server:** SB-DIST-01 | **Clients:** Demais ativos.

---

## 🔍 Como Validar o Projeto
Ao abrir o arquivo `.pkt`, você pode validar a integridade da rede via CLI com os comandos:

```bash
# Verificar se os feixes de cabos estão ativos (Status SU)
show etherchannel summary

# Verificar a sincronização das VLANs
show vlan brief

# Verificar o estado das instâncias do Spanning Tree
show spanning-tree
