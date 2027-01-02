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

> **LEMBRE-SE: Caso esqueça de persistir os dados, todo o trabalho feito será perdido. Arquivos, configurações, etc. Ou seja, instruções e comandos executados por fora da imagem padrão escolhida serão "esquecidos" pelo(s) próximo(s) container(s) a ser(em) criado(s) utilizando a mesma.**
{: .prompt-warning }

## Instalando o Docker

Para instalar o docker, escolha o seu sistema operacional:

### macOS

Visite a página [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)

Clique em <kbd>Download Docker Desktop</kbd>.

Abra e arraste para <kbd>Applications</kbd>.

Inicie o docker clicando no novo ícone.

Verifique a instalação executando:

```bash
docker --version
```

### Windows

Visite a página [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)

Clique em <kbd>Download Docker Desktop</kbd>.

Abra e <kbd>NEXT, NEXT, NEXT, FINISH</kbd>.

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

Rode com poderes de <kbd>ROOT</kbd>.

```bash
sudo sh get-docker.sh
```

Assim como anteriormente:

```bash
docker --version
```

## 3 Conceitos Básicos

### Container

Trata-se de um processo comum e local, pertencente a um dado computador, isolado dos demais processos e que possui:

- **Sistema de arquivos.** Pastas, diretórios, bibliotecas, binários, e afins. Estão todos aqui e visíveis apenas para este container em questão.
- **Rede.** Interfaces, hostname, etc.
- **Memória e CPU.** Quantidade e limite de uso. Além de seus respectivos processos, é claro.

### Imagem

Refere-se ao pacote que contém tudo o que um container necessita para iniciar. Ex: sistema operacional, arquivos, código-fonte, dependências, configurações.

Duas singularidades fazem de uma imagem bastante útil na hora de trabalhar:

- **Imutabilidade** → Depois de construída (build), não pode ser alterada. Além disso, pode ser usada por um ou mais containers, sem limitações ou restrições. Para mudar algo, é preciso gerar uma nova imagem.
- **Camadas** → Feita de camadas, cada uma constitui uma mudança no sistema de arquivos. Por exemplo, uma imagem do `Node.js` nada mais é do que uma base Debian somada a outras que adicionam o próprio node, suas depedências e código-fonte.

### Registro

**De onde vem tudo isso?** Esse é o papel do registro (registry). Um serviço para armarzenar imagens e compartilhá-las com qualquer pessoa. O padrão e mais famoso de todos é o [Docker Hub](https://hub.docker.com) (docker.io)

Palavras-chave, e muito importantes, são:

- **Registry.** É um serviço (background).
- **Repositório.** É uma coleção de imagens dentro do registro.
- **Tag.** É um nome para uma imagem específica.

## Exemplo 1: App HELLO

Aplicativo simples em modo texto. Sem sair do terminal e com apenas um único container.

### Hello-World

Execute e veja se funcionou:

```bash
docker run hello-world
```

A saída será essa:

```bash
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

Explicando ... O docker buscou por `hello-world` (imagem) localmente, no host em execução. Como não encontrou, ele "puxou" (download) do registro configurado. Nesse caso, o **Docker Hub**. Em seguida, criou um container baseado e simplesmente o executou. O mesmo exibiu a mensagem e "quitou" (saiu). Em outras palavras, encerrou sua missão.

> **Guarde bem essa lógica (workflow) pois será bastante recorrente a partir de agora.**
{: .prompt-tip }

## Exemplo 2: App TODO

Aplicativo mais elaborado com interface gráfica. Necessário validar abrindo o navegador.

### Lista de Tarefas

Execute para baixar a imagem primeiro:

```bash
docker build -t todo-app https://github.com/docker/getting-started-todo-app.git
```

Saída:

```bash
$ docker build -t todo-app https://github.com/docker/getting-started-todo-app.git
[+] Building 83.4s (26/26) FINISHED              docker:default
 => [internal] load git source https://github.com/docker/  6.2s
 => [internal] load metadata for docker.io/library/node:2  1.1s
 => [base 1/2] FROM docker.io/library/node:22@sha256:826  25.3s
 => [base 2/2] WORKDIR /usr/local/app                      0.2s
 => [client-build 1/1] RUN npm run build                   2.1s
 => [test 1/1] RUN npm run test                            0.6s
 => [final 6/6] COPY --from=client-build /usr/local/app/d  0.0s
 => => exporting manifest list sha256:4edbe5e0f1d3396d664  0.0s
 => => naming to docker.io/library/todo-app:latest         0.0s
 => => unpacking to docker.io/library/todo-app:latest      4.4s
```

Liste as imagens locais e/ou baixadas:

```bash
docker image ls
```

Saída:

```bash
$ docker image ls
IMAGE             ID             DISK USAGE   CONTENT SIZE   EXTRA
todo-app:latest   4edbe5e0f1d3       1.67GB          413MB
```

