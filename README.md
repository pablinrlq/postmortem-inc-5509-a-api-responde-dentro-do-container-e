<div align="center">

# 🧯 INC-5509 · A API responde dentro do container e some pela porta publicada

<sub>Post mortem sem culpados · Descomplicando o Docker · Plantão de Produção</sub>

![Descomplicando o Docker](https://img.shields.io/badge/Descomplicando_o_Docker-Plant%C3%A3o_de_Produ%C3%A7%C3%A3o-2496ED?style=flat-square&logo=docker&logoColor=white) ![revisão](https://img.shields.io/badge/revis%C3%A3o-aprovado-2ea44f?style=flat-square) ![MTTR](https://img.shields.io/badge/MTTR-0_min_39_s-0969da?style=flat-square) ![formato](https://img.shields.io/badge/formato-sem_culpados-8250df?style=flat-square)

</div>

> [!NOTE]
> Exercício de **Plantão de Produção** do treinamento *Descomplicando o Docker* (LINUXtips / plataforma MESA).
> **Cenário fictício de treinamento**: nenhum sistema, empresa ou cliente real foi afetado.

| 🧾 Ficha | |
|---|---|
| **Resultado da revisão** | ✅ Aprovado na revisão da plataforma |
| **MTTR (medido pela plataforma)** | ⏱️ 0 min 39 s |
| **Formato** | post mortem sem culpados, 8 seções |

## 📌 Resumo

A partir das 08:45 UTC, após a mudança CHG-7409, a API de pedidos respondia dentro do container mas não pela porta publicada 18081 no host (connection reset). O processo nc foi configurado para escutar só em `127.0.0.1` dentro do container, inacessível para o tráfego encaminhado pelo Docker. Corrigido em menos de 1 minuto no lab fazendo o serviço escutar em `0.0.0.0`, mantendo `-p 18081:8080`, rede bridge padrão e volume somente leitura.

## 💥 Impacto

Todos os clientes externos que acessam a API pela porta publicada 18081 ficaram sem resposta (100% das requisições pelo host falharam com connection reset) desde 08:45 UTC até a correção. Dentro do container o serviço seguia saudável, o que mascarava o problema em checagens internas. Não houve perda de dados; o volume `/www` continuou montado como somente leitura.

## 🔎 Detecção

O sintoma foi detectado por quem consome a API pela porta publicada: curl em `127.0.0.1:18081/health` retornava connection reset, enquanto o healthcheck executado dentro do container respondia normalmente. O chamado chegou ao plantão às 08:48 UTC, 3 minutos após a primeira falha. Não havia verificação de saúde feita de fora do container, pelo caminho que o cliente usa.

## ⏱️ Linha do tempo

### 🧑‍🚒 Atendimento

- **15:21:48** · 🚨 Assumi o incidente
- **15:21:57** · Listei `/opt/incidente`, li os scripts, as evidências e o verificador. Mostrou que o contrato exige resposta `pedidos disponiveis` em `127.0.0.1:18081` no host, sem network host e com `/www` somente leitura.

  <details>
  <summary>💻 comandos</summary>

  ```bash
  $ cd /opt/incidente && ls -la
  $ for f in *.sh *.py Dockerfile *.log
  $ do [ -f "$f" ] && echo "=== $f" && cat "$f"
  $ done 2>/dev/null
  $ echo === VERIF
  $ cat /lab-files/verificar.sh
  ```

  </details>

- **15:22:04** · Li `deploy.sh`, subi o serviço e comparei os caminhos de rede: wget em `127.0.0.1:8080` dentro do container respondeu `pedidos disponiveis`, mas curl na porta publicada 18081 deu connection reset; netstat dentro do container mostrou LISTEN apenas em `127.0.0.1:8080`, ou seja, o serviço não escutava na eth0 que recebe o tráfego publicado.

  <details>
  <summary>💻 comandos</summary>

  ```bash
  $ cat deploy.sh
  $ sh deploy.sh
  $ sleep 2
  $ docker exec pm15-bind wget -qO- http://127.0.0.1:8080/health
  $ echo
  $ curl -sS --max-time 3 http://127.0.0.1:18081/health
  $ echo
  $ docker exec pm15-bind netstat -tln 2>/dev/null || docker exec pm15-bind ss -tln
  ```

  </details>

- **15:22:16** · Troquei o bind do nc para `0.0.0.0` em `deploy.sh` e rodei o verificador: imprimiu ok com `EXIT=0` e o curl na porta 18081 retornou `pedidos disponiveis`.

  <details>
  <summary>💻 comandos</summary>

  ```bash
  $ [ -L deploy.sh ] && cp --remove-destination "$(readlink -f deploy.sh)" deploy.sh
  $ sed -i 's/-s 127.0.0.1 -p 8080/-s 0.0.0.0 -p 8080/' deploy.sh && grep -n 'nc -lk' deploy.sh && bash /lab-files/verificar.sh /opt/incidente
  $ echo EXIT=$?
  $ curl -sS http://127.0.0.1:18081/health
  ```

  </details>

- **15:22:29** · ✅ **Conserto confirmado pelo servidor**

## 🧬 Causa raiz

A mudança CHG-7409 alterou o comando do container em `deploy.sh` para `nc -lk -s 127.0.0.1 -p 8080`, fazendo o serviço escutar apenas na interface loopback do namespace de rede do container. O mapeamento `-p 18081:8080` do Docker encaminha o tráfego do host via NAT para o IP do container na interface eth0 da rede bridge, não para o loopback dele. Como nada escutava em `eth0:8080`, a conexão era recusada/resetada. O loopback de cada container é isolado, então testar `127.0.0.1` dentro do container não prova que a porta publicada funciona.

## 🛠️ Resolução

Alterei `deploy.sh` para iniciar o serviço com `nc -lk -s 0.0.0.0 -p 8080`, escutando em todas as interfaces do container, inclusive eth0. Mantive a imagem, o mapeamento `-p 18081:8080`, a rede bridge padrão (sem network host) e o volume www montado como :ro. Validei com `bash /lab-files/verificar.sh /opt/incidente`, que sobe o container, faz curl em `127.0.0.1:18081/health` recebendo `pedidos disponiveis` e confere no `docker inspect` a rede, a porta e o volume `RW=false`; imprimiu ok e o servidor confirmou o conserto.

## ⚖️ O que ajudou e o que atrapalhou

> [!TIP]
> **O que ajudou**
>
> Comparar os dois caminhos de rede, wget em `127.0.0.1:8080` dentro do container (funcionou) contra curl na porta publicada 18081 do host (connection reset), e o `netstat -tln` dentro do container mostrando LISTEN só em `127.0.0.1:8080`, o que apontou direto a causa.

> [!WARNING]
> **O que atrapalhou**
>
> O healthcheck interno continuava verde, dando a impressão de que o serviço estava saudável, e o endereço de bind ficava escondido no comando do container em vez de uma variável de configuração explícita.

## ✅ Ações para não repetir

| # | Ação |
|:-:|---|
| 1 | Padronizar que serviços em container escutem em `0.0.0.0` e expor o endereço de bind como variável de configuração revisada. |
| 2 | Adicionar ao pipeline um teste de fumaça que acessa a porta publicada a partir do host, não só de dentro do container. |
| 3 | Incluir no checklist de revisão de mudanças de deploy a verificação do endereço de escuta. |
| 4 | Monitorar a disponibilidade externa da API pela porta publicada, com alerta. |

---

<div align="center">

<sub>📚 Exercício do treinamento <i>Descomplicando o Docker</i> (LINUXtips / plataforma MESA) · cenário fictício · formato sem culpados</sub>

</div>
