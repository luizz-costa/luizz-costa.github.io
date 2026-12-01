---
title: "Homelab: servidor Linux num notebook de 4 GB"
description: Um notebook antigo transformado em servidor de laboratório com Debian 13 mínimo, SSH só por chave, firewall nftables e Docker, documentado com decisões, medições e problemas reais.
weight: 3
contexto: Projeto pessoal, 2026
stack: ["Debian 13", "Linux", "nftables", "SSH", "Docker", "Bash"]
repo: https://github.com/luizz-costa/homelab
imagem: /img/projetos/homelab-card.png
---

## O problema

Eu desenvolvia os projetos da faculdade num notebook antigo com Linux Mint, interface gráfica e acesso por SSH. Funcionava, mas era um computador de mesa fingindo ser servidor, e o sistema estava sem suporte de segurança havia meses. O hardware é modesto: 4 GB de RAM, disco eMMC soldado na placa e só Wi-Fi, num roteador da operadora que troca o IP sozinho.

## O que eu fiz

Reinstalei do zero como servidor de verdade, pelo terminal e sem painéis de administração:

- **Debian 13 mínimo**, sem interface gráfica, com a imagem de instalação verificada por assinatura e hash.
- **SSH só por chave**, sem senha e sem root, e acesso pelo nome `homelab.local` (mDNS), já que o IP muda.
- **Firewall nftables** com política de bloquear tudo na entrada, cobrindo IPv4 e IPv6, e aplicado com desfazimento automático para não perder o acesso.
- **Docker** do repositório oficial, com o usuário fora do grupo `docker` (que equivale a root) e toda porta publicada só em `127.0.0.1`, acessada por túnel SSH.
- **Cuidado com o disco**: swap comprimido na memória (zram), logs limitados e TRIM semanal.
- **Um script de check-up** em Bash, que confere o estado do servidor sem mudar nada.

| | Antes (Linux Mint com interface) | Depois (Debian 13 mínimo) |
| --- | --- | --- |
| RAM em uso logo após ligar | ~840 MiB + 306 MiB em swap | 356 MiB |
| Disco ocupado | 48 GB | 1,2 GB |
| Ping no Wi-Fi (média) | 53 ms | 1 ms |

## Problemas reais

O que mais ensinou foram os problemas. Dois exemplos:

- **O banco ficou exposto na rede.** Eu tinha configurado o Docker para abrir portas só localmente e testado com um contêiner simples. Com o Docker Compose, o banco apareceu aberto em todas as interfaces: a configuração não vale para a rede que o Compose cria. A correção foi declarar `127.0.0.1` no próprio arquivo do projeto. Lição: testar o cenário real, não um parecido.
- **O Wi-Fi tinha latência em "dente de serra".** O ping subia uns 20 ms a cada pacote e voltava. Era a economia de energia da placa. Medi antes, mudei só isso e medi depois: a média caiu de 53 ms para 1 ms.

## Auditoria

Depois de semanas sem usar o servidor, rodei o check-up e comparei com a documentação. Encontrei o usuário no grupo `docker` sem registro (o log do sistema mostrou quando e de onde), reboot pendente e atualizações de terceiros atrasadas. Corrigi, reiniciei e conferi que tudo voltou sozinho. A documentação também envelhece, e auditar é o que mantém ela verdadeira.

## Provas

**Estado do servidor**, pelo script de check-up: contêineres e portas só em `127.0.0.1`.

![Saída do script de check-up: contêineres e portas só em 127.0.0.1](/img/projetos/homelab-checkup.png)

**Firewall:** política `drop` na entrada; SSH e mDNS liberados só para a rede local.

![Regras do firewall nftables, com política drop na entrada](/img/projetos/homelab-firewall.png)

**Login por senha recusado**, forçando a autenticação por senha a partir do Windows.

![Login por senha recusado pelo SSH](/img/projetos/homelab-ssh-senha-recusada.png)

**Banco fechado para a rede:** o servidor responde ao ping, mas a porta do PostgreSQL não, nem por IPv4 nem por IPv6.

![Teste de conexão à porta do banco falhando a partir da rede](/img/projetos/homelab-banco-fechado-na-rede.png)

As decisões, as configurações e todos os problemas estão documentados no [repositório do projeto](https://github.com/luizz-costa/homelab).