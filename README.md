# Time Tracker

Controle de ponto pessoal: registre suas horas de trabalho pelo navegador ou pelo celular e acompanhe o seu saldo.

**Situação:** em planejamento. Ainda não há código.

## Tecnologias

| Parte | Tecnologia |
|---|---|
| API | C# com ASP.NET Core (.NET 10) |
| Banco | PostgreSQL |
| Web | React, TypeScript e Vite |
| App | Expo (React Native) e TypeScript |

## O que é preciso instalar

| Ferramenta | Versão | Para quê | Quando |
|---|---|---|---|
| Git | 2.30 ou mais nova | Baixar e versionar o código | Agora |
| .NET SDK | 10 | Compilar, rodar e testar a API | Agora |
| Docker com Compose | Compose v2 ou mais novo | Rodar o PostgreSQL | Agora |
| Node.js | 22 ou mais nova (LTS) | Rodar a web e o app | A partir da web |
| VS Code | Atual | Editar o código (opcional) | Agora |
| Android Studio | Atual | Testar o app no Android | Só na etapa do app |

O **PostgreSQL não precisa ser instalado**: ele roda em um contêiner do Docker.

## Como instalar

Os comandos abaixo são para **Ubuntu**. No Windows e no macOS, use os links de cada item.

### 1. Git

```bash
sudo apt update && sudo apt install -y git curl
```

Outros sistemas: [git-scm.com/downloads](https://git-scm.com/downloads)

### 2. .NET SDK 10

Baixe o instalador oficial da Microsoft:

```bash
curl -fsSL https://dot.net/v1/dotnet-install.sh -o /tmp/dotnet-install.sh
```

Instale na sua pasta de usuário (`~/.dotnet`), sem precisar de `sudo`:

```bash
bash /tmp/dotnet-install.sh --channel 10.0
```

Deixe o comando `dotnet` disponível no terminal:

```bash
echo 'export DOTNET_ROOT="$HOME/.dotnet"; export PATH="$PATH:$HOME/.dotnet:$HOME/.dotnet/tools"' >> ~/.bashrc
```

Feche e abra o terminal para a mudança valer.

Outros sistemas: [página de download do .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0)

### 3. Docker

Baixe o instalador oficial:

```bash
curl -fsSL https://get.docker.com -o /tmp/get-docker.sh
```

Instale o Docker e o Compose:

```bash
sudo sh /tmp/get-docker.sh
```

Permita usar o Docker sem `sudo`:

```bash
sudo usermod -aG docker "$USER"
```

Saia da sessão do sistema e entre de novo para a permissão valer. Atenção: quem está no grupo `docker` tem, na prática, poderes de administrador na máquina.

Outros sistemas: [Docker Desktop](https://docs.docker.com/desktop/)

### 4. Node.js

Instale o nvm, que gerencia as versões do Node:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
```

Feche e abra o terminal, e instale a versão LTS:

```bash
nvm install --lts
```

Outros sistemas: [nodejs.org](https://nodejs.org/en/download)

### 5. VS Code (opcional)

```bash
sudo snap install code --classic
```

Extensão para C#:

```bash
code --install-extension ms-dotnettools.csdevkit
```

Outros sistemas: [code.visualstudio.com](https://code.visualstudio.com/download)

### 6. Android Studio (só na etapa do app)

Siga o [guia oficial do Expo](https://docs.expo.dev/get-started/set-up-your-environment/), que cobre o Android Studio, o emulador e o uso de um celular de verdade.

## Conferir a instalação

```bash
git --version; dotnet --version; docker compose version; docker run --rm hello-world; node --version
```

O `dotnet` deve mostrar uma versão que começa com `10.`, e o Docker deve mostrar a mensagem "Hello from Docker!".

## Baixar o projeto

```bash
git clone https://github.com/filipecdev/time_tracker.git
```

Os comandos para rodar a API, a web e o app entram aqui quando cada parte for criada.

## Documentação

[Requisitos, regras, arquitetura e etapas](docs/controle-de-ponto.md)
