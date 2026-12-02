# Simple Bot Music Discord

Bot de música para Discord desenvolvido em Python, permitindo reproduzir músicas em canais de voz a partir de links ou pesquisas por nome, com gerenciamento de fila e comandos de controle.

## 🎵 Sobre o projeto

O **Simple Bot Music Discord** é uma aplicação desenvolvida com Python e a biblioteca discord.py, utilizando yt-dlp para obter informações e fontes de áudio de músicas.

O bot permite que os usuários solicitem músicas diretamente pelo chat do Discord, organizando as reproduções em uma fila e oferecendo comandos para controlar a execução.

## ✨ Funcionalidades

- Reprodução de músicas por nome ou URL.
- Pesquisa de músicas no YouTube.
- Conexão automática ao canal de voz do usuário.
- Sistema de fila de reprodução.
- Reprodução automática da próxima música.
- Comando para pular músicas.
- Comando para pausar a reprodução.
- Comando para retomar a reprodução.
- Comando para interromper a reprodução e limpar a fila.
- Exibição da fila de músicas.
- Gerenciamento independente de filas por servidor.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem de programação |
| discord.py | Integração com a API do Discord |
| yt-dlp | Pesquisa e extração de informações de áudio |
| FFmpeg | Processamento e reprodução de áudio |
| python-dotenv | Gerenciamento de variáveis de ambiente |
| asyncio | Programação assíncrona |

## 🎮 Comandos disponíveis

| Comando | Descrição |
|---|---|
| `!play <música ou URL>` | Pesquisa e reproduz uma música |
| `!skip` | Pula a música atual |
| `!pause` | Pausa a reprodução |
| `!resume` | Retoma a reprodução |
| `!queue` | Exibe a fila de músicas |
| `!stop` | Interrompe a reprodução, limpa a fila e desconecta o bot |

## ⚙️ Instalação e configuração

### Pré-requisitos

- Python 3.8 ou superior.
- Conta no Discord.
- Aplicação de bot criada no Discord Developer Portal.
- FFmpeg instalado e configurado.

### 1. Clone o repositório

```bash
git clone https://github.com/cleanthob/simple-bot-music-discord.git
```

### 2. Entre na pasta do projeto

```bash
cd simple-bot-music-discord
```

### 3. Instale as dependências

```bash
pip install discord.py yt-dlp python-dotenv PyNaCl
```

### 4. Configure o token do Discord

Crie um arquivo `.env` na raiz do projeto:

```env
DISCORD_TOKEN=seu_token_aqui
```

Substitua `seu_token_aqui` pelo token do seu bot.

### 5. Configure o FFmpeg

Instale o FFmpeg e configure seu caminho no arquivo `main.py`, na variável `FFMPEG_OPTIONS`.

Exemplo para Windows:

```python
"executable": r"C:\ffmpeg\bin\ffmpeg.exe"
```

Certifique-se de que o caminho corresponde ao local de instalação do FFmpeg em seu computador.

### 6. Execute o bot

```bash
python main.py
```

Após a inicialização, o bot estará disponível no Discord para receber comandos.

## 📂 Estrutura do projeto

```text
simple-bot-music-discord/
├── main.py
└── .env
```

| Arquivo | Descrição |
|---|---|
| `main.py` | Implementação principal do bot |
| `.env` | Armazenamento do token de autenticação |

## 🎯 Objetivo

O projeto foi desenvolvido para praticar integração com APIs, programação assíncrona, manipulação de filas, automação e processamento de áudio utilizando Python.

Também demonstra a aplicação de estruturas de dados e controle de tarefas assíncronas em uma aplicação integrada ao Discord.

---

**Desenvolvido por Cleantho Beltrão**

[GitHub](https://github.com/cleanthob) · [LinkedIn](https://www.linkedin.com/in/cleantho-beltrao/)
