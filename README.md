<p align="center">
  <a href="https://squarecloud.app/pt-br/bots/discord"><img alt="Bot de reaction role para Discord: Cargos por reação, no Discord" src="https://cdn.squarecloud.app/png/github/cover/bot-de-reaction-role.png" width="100%"></a>
</p>

# Bot de reaction role para Discord em Python

> **In English:** a Discord reaction role bot in Python (discord.py) that gives and removes roles when members react to a message. The README is in Portuguese because the project comes from a YouTube tutorial in Portuguese.

Bot de cargos por reação feito com [discord.py](https://discordpy.readthedocs.io/en/stable/): o membro reage a uma mensagem com um emoji e recebe o cargo; ao tirar a reação, perde o cargo. O código foi escrito passo a passo em um vídeo do canal da **Square Cloud** e está pronto para hospedar.

**[Assista ao vídeo](https://youtu.be/E3uPTbR4GFU)** · [Hospede o bot](#como-hospedar-na-square-cloud) · [Rode no seu computador](#rodando-no-seu-computador)

<table>
<tr>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/roles-dark.png"><img alt="Um emoji ligado a três cargos" src="https://cdn.squarecloud.app/png/github/tile/roles-light.png" width="100%"></picture><br><b>Reagiu, ganhou o cargo</b><br>Tirou a reação, perde o cargo.</td>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/terminal-dark.png"><img alt="Um comando no terminal" src="https://cdn.squarecloud.app/png/github/tile/terminal-light.png" width="100%"></picture><br><b>Tudo por comando</b><br>Quatro comandos de barra para configurar.</td>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/files-dark.png"><img alt="Uma árvore de arquivos" src="https://cdn.squarecloud.app/png/github/tile/files-light.png" width="100%"></picture><br><b>Sem banco de dados</b><br>As configurações ficam em um arquivo.</td>
</tr>
</table>

| Do que você precisa | |
| --- | --- |
| Memória | 256 MB de RAM |
| Plano | [Hobby](https://squarecloud.app/pt-br/pricing) ou superior |
| Linguagem | Python 3.10 ou mais recente, com discord.py 2.7 |
| Banco de dados | Nenhum: as configurações ficam no arquivo `reaction_roles.json` |

## Comandos

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/cargos-dark.png"><img alt="A mensagem, a reação e o cargo" src="https://cdn.squarecloud.app/png/github/band/cargos-light.png" width="100%"></picture></p>

| Comando | O que faz |
| --- | --- |
| `/rr create` | Cria uma mensagem de reaction role em um canal e mostra o ID dela |
| `/rr add` | Liga um emoji a um cargo em uma mensagem |
| `/rr remove` | Remove a ligação de um emoji com um cargo |
| `/rr list` | Lista os emojis e cargos configurados em uma mensagem |

Por padrão, só quem tem a permissão **Gerenciar cargos** vê os comandos.

## Como hospedar na Square Cloud

### 1. Crie sua conta e escolha um plano

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/account-dark.png"><img alt="A sua conta, o plano e o pagamento" src="https://cdn.squarecloud.app/png/github/band/account-light.png" width="100%"></picture></p>

1. Cadastre-se na [página de cadastro da Square Cloud](https://squarecloud.app/pt-br/signup) com o seu e-mail.
2. Escolha um plano. A hospedagem precisa de um plano ativo, e o envio do projeto pede um. Este bot usa só **256 MB de RAM**: o **plano Hobby** é suficiente e ainda sobra espaço para outros bots. Compare todos na [página de planos](https://squarecloud.app/pt-br/pricing).

### 2. Crie o bot no Discord

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/bot-dark.png"><img alt="O bot no Discord, o token e o convite" src="https://cdn.squarecloud.app/png/github/band/bot-light.png" width="100%"></picture></p>

1. No [Discord Developer Portal](https://discord.com/developers/applications), clique em **New Application** e dê um nome ao bot.
2. Na aba **Bot**, clique em **Reset Token** e copie o token. Guarde-o em segredo: ele controla o seu bot.
3. Na mesma aba, em **Privileged Gateway Intents**, ative **Presence Intent**, **Server Members Intent** e **Message Content Intent**.
4. Convide o bot para o seu servidor: em **OAuth2 > URL Generator**, marque `bot` e `applications.commands`, dê as permissões **Manage Roles**, **Send Messages**, **Embed Links**, **Add Reactions**, **Read Message History** e **Manage Messages** (usada para limpar a reação no `/rr remove`) e abra o link gerado.
5. No seu servidor, arraste o cargo do bot para **acima** dos cargos que ele vai entregar: o Discord só deixa um bot gerenciar cargos abaixo do dele.

### 3. Prepare o projeto

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/download-dark.png"><img alt="Do repositório para um arquivo zip" src="https://cdn.squarecloud.app/png/github/band/download-light.png" width="100%"></picture></p>

1. No topo desta página, clique em **Code > Download ZIP** e extraia o arquivo.
2. Abra a pasta extraída, selecione **todos os arquivos dentro dela** e compacte-os em um novo `.zip`. Compacte os arquivos, não a pasta: o `squarecloud.app` precisa ficar na raiz do zip.

### 4. Envie para a Square Cloud

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/upload-dark.png"><img alt="O zip sobe e a aplicação fica online" src="https://cdn.squarecloud.app/png/github/band/upload-light.png" width="100%"></picture></p>

1. Abra a [página de nova aplicação](https://squarecloud.app/pt-br/dashboard/new) e solte nela o `.zip` que você criou.
2. Em **Variáveis de ambiente**, adicione `TOKEN` com o token do bot (passo 2).
3. Clique em **Realizar o deploy**.

### 5. Teste o bot

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/test-dark.png"><img alt="O bot responde no Discord e os logs mostram" src="https://cdn.squarecloud.app/png/github/band/test-light.png" width="100%"></picture></p>

Use `/rr create` para criar a mensagem e `/rr add`, com o ID que o bot mostrou, para ligar um emoji a um cargo. Se o bot não responder, abra a aplicação no [dashboard da Square Cloud](https://squarecloud.app/pt-br/dashboard) e confira os logs. O [guia de bots do Discord](https://docs.squarecloud.app/pt-br/tutorials/bots/discord) tem mais detalhes, e [esta página](https://docs.squarecloud.app/pt-br/platform/troubleshooting/discord-bot-errors) explica os erros mais comuns.

## Rodando no seu computador

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/local-dark.png"><img alt="O terminal, as variáveis e o bot no Discord" src="https://cdn.squarecloud.app/png/github/band/local-light.png" width="100%"></picture></p>

1. Instale as dependências: `pip install -r requirements.txt`
2. Copie o arquivo `.env.example` para `.env` e preencha o `TOKEN`. O `.env` fica fora do Git: nunca publique o seu token.
3. Rode o bot: `python main.py`

## Ajuda e contribuição

- Dúvidas sobre hospedagem: [suporte da Square Cloud](https://squarecloud.app/pt-br/support) ou a [comunidade no Discord](https://discord.gg/squarecloudofc).
- Um problema neste projeto: abra uma issue ou um pull request neste repositório.
- Uma falha de segurança: avise em particular, como explica a [política de divulgação de vulnerabilidades](https://squarecloud.app/pt-br/legal/disclosure).

Mais projetos prontos para hospedar: [Square Cloud Education](https://github.com/squarecloud-education).

## Licença

MIT, veja [LICENSE](LICENSE).

<p align="center">
  <a href="https://squarecloud.app/pt-br/signup"><img alt="Square Cloud: hospedagem em nuvem all-in-one. Aplicações, bancos de dados, armazenamento, rede e IA em um só lugar" src="https://cdn.squarecloud.app/png/github/cover/footer-pt.png" width="100%"></a>
</p>
