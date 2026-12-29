---
title: Docker - Executando o Primeiro Container
author: victoabreu
date: 2026-12-28 16:55:24 -0300
categories: [Docker]
tags: [devops, docker, container, app]
image:
  path: /assets/img/posts/docker-o-primeiro-container/docker_hello-world.png
  alt: Imagem meramente ilustrativa devido a direitos autorais
---

Diferente das máquinas virtuais, que demandam um certo cuidado como snapshots, backups e afins, contêineres são de natureza efêmera e portanto foram concebidos para serem criados e destruídos a qualquer momento, sem grandes impactos para o ecossistema como um todo. Isso porque você só precisa se preocupar em persistir os dados em outro lugar (chamado de volume) que não seja o próprio contêiner (área dinâmica e muito volátil). Mas calma, vamos por partes e com o básico primeiro.

> **LEMBRE-SE:** Caso esqueça de persistir os dados, todo o trabalho feito será perdido. Arquivos, configurações, etc. Ou seja, instruções e comandos executados por fora da imagem padrão escolhida serão "esquecidos" pelo(s) próximo(s) container(s) a ser(em) criado(s).
{: .prompt-warning }

## Instalando o Docker

Para instalar o docker, escolha o seu sistema operacional:

### macOS

Visite a página [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)

Clique em "Download Docker Desktop".

Abra e arraste para "Applications".

Inicie o docker clicando no novo ícone.

Verifique a instalação executando:

```bash
docker --version
```

### Windows

Visite a página [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)

Clique em "Download Docker Desktop".

Abra e "NEXT, NEXT, NEXT, FINISH".

Inicie o docker clicando no novo ícone.

Verifique a instalação executando no terminal, prompt ou powershell:

```bash
docker --version
```

### Linux

Visite a página [Install Docker Engine](https://docs.docker.com/engine/install/ubuntu/)

Baixe o script oficial.

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
```

Rode com poderes de ROOT.

```bash
sudo sh get-docker.sh
```

Assim como anteriormente, ao final teste com:

```bash
docker --version
```

