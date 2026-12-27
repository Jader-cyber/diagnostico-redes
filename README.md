# 🌐 Diagnóstico de Redes no Windows

> [!NOTE]
> **Sobre este repositório**<br>
> Laboratórios práticos de diagnóstico e análise de conectividade de rede realizados no Windows utilizando ferramentas nativas de linha de comando (`ipconfig`, `arp`, `ping`, `nslookup`, `tracert` e `ipconfig /flushdns`).

---

## 🔍 1. `ipconfig /all`
<img width="794" height="433" alt="ipconfig_all_bloco_do_Wi-Fi 2" src="https://github.com/user-attachments/assets/9676ad45-9740-466d-b270-afb731cfa11b" />

- **Adaptador:** `Intel(R) Centrino(R) Advanced-N 6205`
- **Endereçamento:** IPv4 `192.168.15.153` *(preferencial)* | Máscara `255.255.255.0` | DHCP habilitado (`Sim`)
- **Gateway / DHCP / DNS / WINS:** `192.168.15.1` *(com gateway e DNS IPv6 link-local também presentes na concessão)*
- **Concessão:** Obtida em `26/12/2026 às 20:17:15` — Expira em `27/12/2026 às 02:38:06`
- **Outros detalhes:** IAID DHCPv6 `228871729` | NetBIOS sobre TCP/IP habilitado

> [!TIP]
> **Privacidade e Segurança:** Endereços físicos (MAC), DUID e prefixos IPv6 foram mascarados na imagem para proteção dos dados da rede local.

---

## 📋 2. `arp -a`
<img width="454" height="194" alt="arp -a — interface 192 168 15 153" src="https://github.com/user-attachments/assets/c98fbe82-ceef-434d-ade6-c5655d6a6096" />

- **Gateway:** `192.168.15.1` *(tipo dinâmico — MAC oculto na versão final)*
- **Broadcast / Multicast *(todos estáticos)*:** `192.168.15.255`, `224.0.0.22`, `224.0.0.251`, `224.0.0.252`, `224.0.0.253`, `239.255.255.250`, `255.255.255.255`

---

## 📡 3. `ping 192.168.15.1` *(Gateway Local)*
<img width="510" height="254" alt="ping 192 168 15 1" src="https://github.com/user-attachments/assets/4c4a5ea5-3851-4368-8c8f-4fd680a9d3c7" />

- **Alvo:** Gateway local (`32 bytes`, `TTL=64`)
- **Tempos:** `2 ms`, `1 ms`, `2 ms`, `3 ms`
- **Estatísticas:** 4 enviados, 4 recebidos, **0% de perda** *(mín. `1 ms` | máx. `3 ms` | média `2 ms`)*

---

## 🌍 4. `ping 1.1.1.1` *(DNS Público IPv4)*
<img width="507" height="258" alt="ping 1 1 1 1" src="https://github.com/user-attachments/assets/853fa94f-2b04-4ebc-91cd-2a4b9fef1541" />

- **Alvo:** Resolver público IPv4 (`32 bytes`, `TTL=60`)
- **Tempos:** `7 ms`, `13 ms`, `15 ms`, `31 ms`
- **Estatísticas:** 4 enviados, 4 recebidos, **0% de perda** *(mín. `7 ms` | máx. `31 ms` | média `16 ms`)*

---

## 🔎 5. `nslookup google.com`
<img width="295" height="167" alt="nslookup google com" src="https://github.com/user-attachments/assets/ff1fa1b0-512b-4748-b682-3b2a7cc172e0" />

- **Servidor DNS:** `menuvivofibra.br` *(endereço link-local ocultado na versão final)*
- **Tipo de resposta:** Não autoritativa
- **Endereços retornados:**
  - **IPv6:** `2800:3f0:4001:814::200e`
  - **IPv4:** `172.217.172.142`

---

## 📶 6. `ping google.com` *(IPv6)*
<img width="586" height="255" alt="ping google com" src="https://github.com/user-attachments/assets/ddabe972-4a1c-476d-9d4e-5b3cb6afbace" />

- **Alvo:** `2800:3f0:4001:814::200e` (`32 bytes`, IPv6)
- **Tempos:** `8 ms`, `7 ms`, `32 ms`, `6 ms`
- **Estatísticas:** 4 enviados, 4 recebidos, **0% de perda** *(mín. `6 ms` | máx. `32 ms` | média `13 ms`)*

---

## 🎬 7. `ping netflix.com` *(IPv6)*
<img width="551" height="261" alt="ping netflix com" src="https://github.com/user-attachments/assets/e65fdcb8-903f-4f0d-8128-2347d98b1c78" />

- **Alvo:** `2a00:86c0:2042::1` (`32 bytes`, IPv6)
- **Tempos:** `4 ms`, `113 ms`, `6 ms`, `58 ms`
- **Estatísticas:** 4 enviados, 4 recebidos, **0% de perda** *(mín. `4 ms` | máx. `113 ms` | média `45 ms`)*

---

## 🛣️ 8. `tracert google.com`
<img width="585" height="277" alt="tracert google com" src="https://github.com/user-attachments/assets/674dfa89-4572-4259-8a0f-394094f91e9b" />

- **Destino:** `2800:3f0:4001:814::200e` *(máx. 30 saltos — concluído em 7)*

| Salto | Latência | Endereço / Observação |
| :---: | :--- | :--- |
| **1** | `12 / 41 / 21 ms` | *(Endereço mascarado na versão final)* |
| **2** | `* * *` | Esgotado o tempo limite do pedido |
| **3** | `8 / 9 / 12 ms` | `2001:12e0:500:c066:201:1:235:170` |
| **4** | `294 / 61 / 5 ms` | `2001:12e0:100:1025:a002:1026:a005:20` |
| **5** | `17 / 6 / 6 ms` | `2001:12e0:100:1016:a001:1025:a002:2c` |
| **6** | `64 / 8 / 7 ms` | `2001:4860:1:1::f36` |
| **7** | `177 / 46 / 7 ms` | `2800:3f0:4001:814::200e` *(Destino final)* |

> [!NOTE]
> **Por que o Salto 2 deu timeout (`* * *`)?**<br>
> Esse comportamento é normal e esperado: roteadores intermediários da operadora costumam filtrar pacotes ICMP por segurança, sem afetar a chegada até o destino final.

---

## 🧹 9. `ipconfig /flushdns`
<img width="401" height="241" alt="ipconfig_flushdns" src="https://github.com/user-attachments/assets/63edaa7d-9f6a-4c67-bcbd-59ff90e88f73" />


- **Ação:** Limpeza do cache local do DNS Resolver no Windows.
- **Resultado:** `Liberação do Cache do DNS Resolver bem-sucedida.`
- **Quando usar:** Resolver falhas pontuais de resolução após troca de DNS, propagação de domínio ou comportamento inconsistente entre sites.

---

## 📊 Conclusão Geral do Diagnóstico

> [!TIP]
> **Status da Rede: Saudável e Operacional (IPv4 e IPv6 ativos)**<br>
> A análise conjunta dos 9 testes confirma que a conectividade local, a resolução de nomes (DNS), a limpeza de cache e o roteamento externo estão funcionando sem perda de pacotes.

- **Camada Física e Configuração Local (`ipconfig` e `arp`):** O adaptador Wi-Fi obteve endereço IPv4 (`192.168.15.153`) e IPv6 automaticamente via DHCP, comunicando-se corretamente com o gateway padrão (`192.168.15.1`).
- **Conectividade Local e Externa (`ping`):** Todos os 4 testes (`192.168.15.1`, `1.1.1.1`, `google.com` e `netflix.com`) registraram **0% de perda de pacotes**. A latência interna média foi excelente (`2 ms`), enquanto destinos externos apresentaram oscilações pontuais de jitter típicas de conexão sem fio (máxima de `113 ms` no IPv6 da Netflix).
- **Resolução e Cache DNS (`nslookup` e `flushdns`):** O servidor DNS local (`menuvivofibra.br`) resolveu o domínio `google.com` para IPv4 e IPv6 (com preferência automática por **IPv6** nos testes seguintes), e a liberação do cache foi concluída sem erros.
- **Rota até o Destino (`tracert`):** O pacote alcançou os servidores do Google em apenas **7 saltos** via backbone IPv6, confirmando uma rota curta e funcional até o destino final.
