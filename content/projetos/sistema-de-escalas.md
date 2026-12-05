---
title: Gestão de Escalas
description: Sistema web, Data Warehouse e painéis de BI para as escalas da guarda de uma empresa do setor de defesa, que usava planilhas. Fui o responsável técnico, numa equipe de 6.
weight: 1
destaque: true
contexto: Projeto de extensão, PUC Minas, 2026
stack: ["C#", ".NET 8", "ASP.NET Core", "PostgreSQL", "Docker Compose", "Apache Hop", "Metabase", "Git"]
repo: ""
status: "Código privado, mostrado em entrevista"
imagem: /img/projetos/escalas-card.png
---

## O problema

A guarda de uma empresa parceira do setor de defesa montava as escalas de serviço à mão, em planilhas. Para saber quem trabalhava em cada dia, alguém conferia quanto tempo cada pessoa estava sem serviço, quem estava impedido e quem tinha trocado. E não havia como acompanhar faltas e efetivo ao longo dos meses.

O projeto foi feito numa disciplina de extensão da PUC Minas, por uma equipe de 6 estudantes, e eu fui o responsável técnico. A disciplina pedia uma solução de BI. Na entrevista, porém, o responsável pela escala contou que o maior problema era montar e corrigir a escala nas planilhas, principalmente nas mudanças de última hora, como atestados e missões. Um painel não resolvia isso, então propus construir também o sistema que monta a escala e usar os dados dele no Data Warehouse e nos painéis.

Isso também resolvia a qualidade dos dados. Na planilha, um impedimento era só uma célula pintada de amarelo, sem o motivo, e sem o motivo não dá para calcular as faltas. No sistema, cada impedimento e cada troca são registrados com o motivo, e os painéis leem dados que já entram padronizados. Uma regra valeu desde o início: só software livre, sem custo para a empresa.

## A solução

![Arquitetura da solução: sistema web, banco do sistema, ETL, Data Warehouse e portal com o Metabase](/img/projetos/escalas-arquitetura.png)

A escala passa a ser montada no sistema web. Todo mês, uma carga leva os dados para um Data Warehouse, e os painéis leem só dele, nunca do banco do sistema.

## O que eu fiz

**Sistema**

- Conduzi a entrevista de requisitos com o representante da empresa e validei com ele as regras e o modelo de dados.
- Desenvolvi a API em C# com .NET 8 e PostgreSQL e as telas do sistema. A API aplica as regras da escala: sugere primeiro quem está há mais tempo sem serviço e bloqueia quem dobraria o serviço, está impedido ou não pode servir naquele dia. Cada troca fica registrada com quem estava escalado e o motivo, e é desse histórico que saem as faltas nos painéis.
- Escrevi e executei um roteiro de 34 casos de teste.

**Ambiente e segurança**

- Coloquei o sistema em Docker Compose: a API, o banco e o Data Warehouse sobem com um comando. A imagem da API é multi-stage e roda sem privilégios de administrador, e as portas ficam abertas só para o próprio computador.
- Criei usuários de banco com o mínimo de permissão: o ETL só lê o sistema e só grava no Data Warehouse, e o Metabase só lê o Data Warehouse. Nenhuma senha fica no repositório.

**Dados**

- Revisei o modelo dimensional (esquema estrela, 2 fatos e 5 dimensões) a partir de um esboço inicial de uma colega.
- Escolhi o Apache Hop para o ETL e construí os pipelines das tabelas fato e o workflow da carga mensal. A carga pode ser repetida sem duplicar dados, e conferi os totais contra o banco do sistema.
- Agendei a carga para todo dia 1, às 03:00, com uma tabela que registra o resultado de cada execução.

**Carga mensal no Apache Hop:** se algum passo falha, ela registra o erro e para.

![Workflow da carga mensal no Apache Hop: registra o início, apaga o mês, carrega as dimensões e as fatos e registra o resultado; qualquer erro vai para o registro de erro](/img/projetos/escalas-carga-mensal.png)

**Tabela de controle:** dez cargas manuais e a primeira agendada, todas com sucesso.

![Tabela de controle das cargas: dez cargas manuais e a primeira carga agendada, todas com sucesso](/img/projetos/escalas-controle-carga.png)

**Painéis**

- Ajustei o portal de indicadores (filtro por período, visão por mês, trimestre, semestre e ano, alertas e ranking) e montei três gráficos do painel do Metabase, que fica dentro do portal.

![Portal de indicadores, com a data da última carga agendada. Dados fictícios](/img/projetos/escalas-portal-resumo.png)

## O kit de instalação

Parte da equipe nunca tinha usado Docker nem terminal. Para todos rodarem o projeto no próprio computador, criei um kit de arquivos `.bat` que funcionam com clique duplo:

- `1-iniciar` gera senhas aleatórias para o banco, só naquele computador, sobe os containers e cria os dados de demonstração;
- `2-abrir-hop` baixa o Java e o Apache Hop e configura as conexões lendo as senhas do arquivo `.env`;
- `4-carregar-dw` carrega todos os meses no Data Warehouse;
- `5-agendar-carga` cria a tarefa mensal no Agendador de Tarefas do Windows. Para servidor Linux, deixei um exemplo com `cron`.

O guia do kit tem, em cada passo, uma linha "Deu certo se...", para quem não sabe o que esperar da tela.

## Trabalho em equipe

Criei o repositório no GitHub e organizei o trabalho com uma branch para cada colega. Revisei e integrei por pull request o que eles fizeram: os pipelines das dimensões, o Metabase no Docker Compose e a primeira versão do portal, com login de demonstração. Também registrei mais de 80 decisões técnicas no repositório, com data e motivo, para o grupo saber por que cada escolha foi feita.

## Situação

Em dezembro de 2026, a empresa validou a versão final do sistema e dos painéis, por escrito e com um depoimento em vídeo. Segundo o representante, a solução substituiu um controle manual, descentralizado e sujeito a erros por uma solução centralizada e de rápida execução, e o projeto foi "extremamente satisfatório". A implantação no servidor da empresa está prevista. O repositório é privado, na organização da PUC Minas, e posso mostrá-lo numa entrevista. Os dados de todas as telas são fictícios.
