---
title: "Do Linux Mint a um servidor Debian sem interface gráfica"
date: 2026-12-01
draft: false
description: "Como transformei um notebook de 4 GB em servidor Debian mínimo, os problemas de SSH, rede, firewall e Docker que apareceram no caminho, e o que encontrei quando voltei a ele semanas depois."
# Tags: de 1 a 3, só estas: aws, docker, linux, homelab, dotnet, seguranca, portfolio
tags: ["linux", "homelab", "seguranca"]
# Capa (prévia no LinkedIn). Coloque o arquivo na pasta do post e tire o # da linha abaixo.
# imagem: capa.png
---

Desde criança eu gosto de mexer com servidor. Comecei com servidores de Minecraft com Bukkit, editando plugins e abrindo a porta no roteador para os meus amigos jogarem de casa. Hoje faço faculdade de Sistemas de Informação e quero trabalhar com back-end e infraestrutura, então resolvi levar isso mais a sério.

Em casa eu tinha um notebook antigo que já fazia papel de servidor. Era um Positivo com Celeron, 4 GB de RAM e um disco eMMC de 128 GB soldado na placa. Ele rodava o Linux Mint com interface gráfica, e eu desenvolvia nele o projeto da faculdade, uma API em .NET com PostgreSQL, acessando por SSH do meu computador com Windows.

Funcionava, mas a interface gráfica gastava memória que ninguém usava e, quando fui conferir, a versão do Mint (LMDE 6) estava sem atualizações de segurança desde janeiro. Em outubro, resolvi reinstalar do zero com Debian 13, sem interface gráfica, fazendo tudo pelo terminal. A documentação completa, com as configurações, está no [repositório do homelab no GitHub](https://github.com/luizz-costa/homelab).

## O que conferi antes de apagar

O código já estava no GitHub e os dados do banco eram fictícios, então o que eu precisava saber era se um `git clone` limpo tinha tudo para o projeto rodar. Conferi se havia commit que não tinha subido, se migrations e `docker-compose.yml` estavam no repositório e se as configurações locais estavam documentadas. Só faltava um modelo do `.env`: os valores eu podia recriar, mas os nomes das variáveis não estavam escritos em lugar nenhum. Criei um `.env.example`:

```bash
sed -E 's/=.*/=troque-aqui/' .env > .env.example
```

## Instalação

Baixei a imagem netinst do Debian 13 e, antes de gravar no pendrive, conferi a assinatura e o hash. A assinatura mostra que a lista de hashes foi publicada pelo Debian, e o hash mostra que a ISO que eu baixei é a mesma da lista. Se só um dos dois for conferido, não dá para ter certeza de que a imagem não foi alterada no caminho.

Na instalação, marquei só "SSH server" e "standard system utilities", sem ambiente gráfico, e deixei o root sem senha. Assim o usuário ganha `sudo` e toda ação administrativa fica registrada no nome de alguém. Uma coisa que me pegou: no instalador, a eMMC apareceu como `mmcblk1`, e no sistema instalado voltou a ser `mmcblk0`. Os nomes em `/dev` dependem da ordem em que o kernel encontra os dispositivos, então escolhi o disco pelo tamanho, não pelo nome.

## SSH só por chave

Logo depois da instalação, o SSH aceita login por senha. Foi a primeira coisa que mudei. Eu já tinha uma chave ED25519 no Windows, só que sem passphrase, então coloquei uma (`ssh-keygen -p`) e copiei a parte pública para o servidor.

A configuração ficou num arquivo separado, porque o arquivo principal do SSH pertence ao pacote e pode ser trocado numa atualização:

```bash
# /etc/ssh/sshd_config.d/10-homelab.conf
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

Testei numa segunda janela antes de fechar a sessão aberta, para não ficar trancado para fora. Forçando o login por senha, a resposta foi `Permission denied (publickey)`.

Também ativei as atualizações automáticas de segurança (`unattended-upgrades`), mas deixei o reinício automático desligado. Como o servidor depende do Wi-Fi para voltar, preferi não arriscar um reboot sozinho de madrugada. Essa decisão teve um efeito colateral que só percebi depois.

## O IP que mudava e o IPv6 público

Depois de um reboot, o SSH parou de conectar. O servidor estava ligado, mas o roteador tinha dado outro IP para ele. Em cinco dias foram quatro endereços diferentes, e uma das trocas aconteceu sem reboot nenhum.

O certo seria reservar um IP no roteador, mas o roteador é da operadora e a conta que eu tenho não deixa fazer isso. Também não dava para fixar o IP no próprio servidor, porque a faixa de DHCP ocupa a rede inteira e poderia dar conflito com outro aparelho. A saída foi o mDNS: instalei o `avahi-daemon`, o servidor passou a anunciar o próprio nome, e o Windows encontra ele como `homelab.local`, qualquer que seja o IP.

Quando comecei a conectar pelo nome, reparei que o SSH estava indo por IPv6, e com um endereço global da operadora. O IPv4 da minha casa fica atrás do roteador, mas um IPv6 global pode ser alcançado da internet se nada bloquear. Por isso configurei o cliente para usar só IPv4 (`AddressFamily inet`) e montei o firewall cobrindo os dois.

## Firewall com nftables

Usei o nftables direto, sem o `ufw`. A política é bloquear tudo o que entra e liberar só o necessário (o IPv6 não funciona sem ICMPv6, por isso ele fica liberado). Um trecho, com `<rede-local>` no lugar da faixa da minha rede:

```nft
table inet homelab {
    chain input {
        type filter hook input priority filter; policy drop;
        ct state established,related accept
        iif "lo" accept
        ip protocol icmp accept
        meta l4proto ipv6-icmp accept
        ip saddr <rede-local> udp dport 5353 accept
        ip saddr <rede-local> tcp dport 22 accept
        counter comment "descartados"
    }
}
```

Como eu ia instalar o Docker depois, criei uma tabela própria e tirei o `flush ruleset` que vem no arquivo padrão do Debian, porque ele apaga todas as regras do kernel a cada recarga, inclusive as que o Docker cria. Também ajustei o serviço para, ao parar, remover só a minha tabela.

Para aplicar sem correr o risco de perder o acesso, agendei o desfazimento antes:

```bash
sudo systemd-run --on-active=5min --unit=firewall-rollback /usr/sbin/nft delete table inet homelab
sudo nft -f /etc/nftables.conf
# testei o SSH em outra janela e deu certo:
sudo systemctl stop firewall-rollback.timer
```

Se a regra me trancasse para fora, em cinco minutos ela seria apagada sozinha.

## O ping que subia e descia

Testando a conexão, o ping dentro de casa variava de um jeito estranho: 2, 17, 39, 61, 82 ms, e voltava para 2. Subia uns 20 ms a cada pacote e recomeçava. Pesquisando, descobri que é o comportamento da economia de energia do Wi-Fi: a placa dorme e só acorda a cada 100 ms, mais ou menos, para buscar os pacotes que ficaram esperando.

Medi com 20 pings, desliguei só a economia de energia (`iw dev wlp2s0 set power_save off`) e medi de novo:

| | Economia ligada | Economia desligada |
| --- | --- | --- |
| Mínimo | 2 ms | 1 ms |
| Máximo | 109 ms | 2 ms |
| Média | 53 ms | 1 ms |

Depois deixei a configuração permanente com uma linha `post-up` na interface de rede.

## Cuidando da eMMC

A eMMC não pode ser trocada e aguenta um número limitado de gravações, então tentei reduzir o que é escrito nela. Coloquei o zram, que é um swap comprimido na própria memória, com prioridade maior que o swap em disco. Limitei os logs do sistema a 200 MB e confirmei que o TRIM semanal já estava ativo. A saúde do chip dá para ler com o `mmc-utils`, e ele estava na faixa de 0 a 10% de desgaste.

No zram eu tive um problema. Troquei o algoritmo para `zstd`, reiniciei o serviço, ele terminou "com sucesso" e continuou em `lz4`. O log tinha alguns erros e eu fui olhar o último, que dizia `Device or resource busy`. O que importava era o primeiro: o serviço não tinha conseguido parar o módulo, e o resto era consequência disso. Um reboot recriou o zram do zero e o `zstd` funcionou.

## Docker, e o banco aberto na rede

Instalei o Docker do repositório oficial, conferindo a chave, e decidi não colocar meu usuário no grupo `docker`. Quem está nesse grupo controla o Docker, e quem controla o Docker consegue virar root sem senha. Usando `sudo docker`, a senha continua sendo uma barreira.

Também configurei o Docker para abrir as portas dos contêineres só em `127.0.0.1` e testei com um contêiner simples, usando `docker run`. Funcionou, e eu achei que estava resolvido.

Dias depois, clonei o projeto e subi tudo seguindo só a documentação dele, para ver se ela estava completa. Funcionou, mas, quando conferi as portas, o `ss` mostrou isto:

```
0.0.0.0:5432
[::]:5432
```

O banco estava aberto para a rede inteira. A configuração que eu tinha feito só vale para a rede padrão do Docker, e o Compose cria uma rede própria para cada projeto, que não herda essa configuração. Meu teste não pegou isso porque usei `docker run`, não o Compose. A correção foi colocar o IP no próprio arquivo do projeto:

```yaml
ports:
  - "127.0.0.1:5432:5432"
```

Mandei a correção para o repositório, então valeu para todo o grupo, que tinha o mesmo problema sem saber. Para abrir a API ou o banco no Windows, uso um túnel SSH, que o VS Code com Remote-SSH cria sozinho.

## Antes e depois

| | Linux Mint (antes) | Debian 13 mínimo (depois) |
| --- | --- | --- |
| RAM em uso logo após ligar | ~840 MiB + 306 MiB em swap | 356 MiB, swap sem uso |
| Disco ocupado | 48 GB | 1,2 GB |
| Tempo de inicialização do sistema | 18,4 s | 5,5 s |

Hoje, com a API e o banco rodando em contêineres, o servidor usa cerca de 580 MiB. O que mais pesa é o VS Code conectado por SSH, uns 700 MB, então fecho a janela remota quando termino.

## Dois meses depois

No fim de outubro, passei a desenvolver o projeto no meu computador com Windows para terminar mais rápido, e o servidor ficou ligado sem eu mexer nele. Quando voltei, em dezembro, rodei uma verificação e comparei o que encontrei com a minha própria documentação.

A parte automática tinha funcionado: 60 dias ligado sem interrupção, atualizações de segurança todas as manhãs, mais de 76 mil pacotes descartados pelo firewall e a API e o banco no ar, só em `127.0.0.1`.

Mas três coisas estavam diferentes do que eu tinha escrito.

A primeira foi a mais séria: meu usuário estava no grupo `docker`, exatamente o que eu tinha decidido não fazer. Procurei no `journalctl` e achei o comando, com data e pasta: em 12 de outubro, no dia em que coloquei a API em contêiner, rodei `usermod -aG docker` para não precisar digitar `sudo` a cada comando, e não anotei em lugar nenhum. Além de dar acesso de root sem senha, isso deixava sem efeito outra regra que eu tinha: não liberar `sudo` para ferramentas que rodam na minha sessão, como as extensões do VS Code. Pelo Docker, elas chegariam a root do mesmo jeito.

A segunda foi um reboot pendente. As atualizações automáticas tinham instalado um kernel novo, mas, como eu desliguei o reinício automático, o servidor continuava no kernel antigo. Esse era o efeito colateral daquela decisão: ela só funciona se eu reiniciar na mão, e eu não tinha reiniciado.

A terceira foram 15 pacotes atrasados, entre eles o Docker, o Compose e o .NET. Eles vêm de repositórios de terceiros, que as atualizações automáticas não atualizam. A rotina mensal estava na documentação, mas eu não tinha feito.

Tirei o usuário do grupo (`sudo gpasswd -d`), atualizei os pacotes e reiniciei. Depois conferi que o kernel novo estava ativo, que o firewall, o Wi-Fi e o zram voltaram com a configuração certa e que os contêineres subiram sozinhos, ainda só em `127.0.0.1`. Também transformei a verificação num script, o `checkup`, que agora fica no servidor e no repositório:

![Saída do script de check-up depois da manutenção](checkup.png "O check-up depois da manutenção: usuário fora do grupo docker, nada pendente e contêineres só em 127.0.0.1.")

## O que ficou para mim

O que mais me ensinou nesse projeto foram os erros, mais do que a instalação em si. O banco aberto na rede aconteceu porque eu testei um cenário parecido com o real, e não o real. O zram demorou a funcionar porque eu li o último erro do log, e não o primeiro. E o grupo `docker` mostrou que não basta tomar a decisão certa uma vez: se eu mudo alguma coisa "só para agilizar" e não registro, a documentação deixa de valer sem ninguém perceber.

Também passei a desconfiar de configuração que eu não medi. No caso do Wi-Fi, só tive certeza de que melhorou porque medi antes e depois, mudando uma coisa só.

Os próximos passos no servidor são monitoramento com Prometheus e Grafana e publicar alguma coisa com HTTPS. Quando fizer, escrevo aqui.
