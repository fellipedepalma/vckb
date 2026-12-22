# VCKB: Vibe Coding Kanban

**Um kanban em arquivos para humanos e agentes de IA.** Cada tarefa é um arquivo Markdown com
frontmatter YAML. Você usa um board na web; seus agentes (Claude Code, Gemini CLI, Codex, Cursor,
qualquer um que leia arquivos ou rode um comando) usam o CLI `vckb`, a API REST ou editam os arquivos.

🇺🇸 [Read in English](README.md) (versão principal)

> [!WARNING]
> **🚧 Em desenvolvimento inicial.** O backend (formato de arquivos, store), o CLI `vckb` e a API
> REST estão prontos e testados. **A web UI está em construção.** Espere mudanças incompatíveis antes da 1.0.

<!-- TODO(ui): trocar por print/GIF do board quando a web UI existir -->
> 🖼️ _Print / GIF do board: chega junto com a web UI._

## Por que existe

Quando você faz vibe coding em vários projetos, "o que está feito e o que falta" acaba espalhado em
históricos de chat, comentários TODO e na memória de cada agente. O VCKB mantém **uma fonte da verdade
em Markdown puro** que qualquer agente lê e atualiza, que você revisa num board e versiona com git:

- **Sem banco de dados.** `boards/<projeto>/tasks/T-001-algum-titulo.md`. O `git diff` mostra exatamente o que um agente mudou.
- **Qualquer agente, sem plugin.** Se ele lê arquivo ou roda comando no shell, ele usa o VCKB.
- **Um protocolo, não só uma ferramenta.** O [AGENT-PROTOCOL.md](AGENT-PROTOCOL.md) traz um bloco pronto
  para colar no `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` dos seus projetos: o agente pega tarefas de
  `todo` por prioridade, move para `doing`, depois para `review` e **nunca para `done`**; aprovar é com você.
- **Tempo real.** O servidor observa os arquivos e avisa a UI, então edições feitas por agentes
  direto no disco aparecem na hora.

## Experimente com um comando

Depois do `npm ci`: `npm run demo` (Windows: dois cliques em `VCKB-demo.bat`, que instala as
dependências no primeiro uso). Ele compila o VCKB, sobe em http://127.0.0.1:8787 (ou na próxima
porta livre) com uma cópia do board de exemplo, mostra um token e abre o navegador; cole o token para
entrar. O token é descartável e local: criado para a demo, guardado em `.demo/token` e válido só para
esta demo em 127.0.0.1. Suas alterações ficam em `.demo/boards` entre execuções
(`npm run demo -- --reset` recomeça); o log é `.demo/server.log`. Feche a janela ou aperte Ctrl+C
para parar.

## Início rápido (local)

Requer Node.js **22.12+**.

```bash
git clone https://github.com/fellipedepalma/vckb.git
cd vckb
npm install
cp .env.example .env
# coloque um token longo e aleatório no .env (VCKB_TOKEN=...):
node -e "console.log(require('crypto').randomBytes(24).toString('hex'))"
npm run build
npm start                 # UI web em http://127.0.0.1:8787, API em /api
```

Abra http://127.0.0.1:8787 e cole o token uma vez; o navegador recebe um cookie de sessão de 7 dias.

Para desenvolver, `npm run dev` roda a API (com recarga automática) e a UI no Vite em
http://localhost:5173, que repassa `/api` para a API na mesma origem (sem precisar de CORS).

Instale o CLI globalmente (funciona sem o servidor rodando):

```bash
npm link
vckb projects
vckb list example
```

## Mantenha seus boards reais fora deste repositório

Só o `boards/example/` é versionado aqui. Para os seus projetos, o fluxo recomendado é:

1. Crie um **repositório git privado separado** para os boards, por exemplo `~/vckb-boards`.
2. Aponte o VCKB para ele no `.env`:
   ```bash
   VCKB_BOARDS_DIR=/home/voce/vckb-boards
   ```
   Caminhos relativos são resolvidos a partir da pasta de instalação do VCKB. O CLI lê o `.env` do
   próprio VCKB, então encontra os mesmos boards de qualquer projeto. `--dir <caminho>` sobrescreve
   por comando.
3. Faça commit do repositório de boards quando quiser: você ganha o histórico de cada mudança de
   status e de cada nota de agente.

## Use de verdade

Três passos, uma vez só (Windows; as pastas são exemplos):

1. **Config.** Guarde os boards numa pasta própria, fora deste repositório, e diga ao VCKB onde fica em
   `%USERPROFILE%\.vckb\config.json`: `{ "boardsDir": "C:/Users/voce/vckb-boards" }`.
   Ordem de precedência da pasta de boards, para o servidor e para o CLI: `--dir` > `VCKB_BOARDS_DIR` >
   `boardsDir` desse arquivo > `./boards` (o exemplo). `VCKB_CONFIG_DIR` muda a pasta `.vckb` (feito
   para testes).
2. **Iniciar.** Dê dois cliques em `VCKB-start.bat` (ou `npm run start:local`): ele faz o build, sobe em
   `127.0.0.1:8787` (a próxima porta livre se estiver ocupada), abre o navegador e mostra a URL e o
   token. O token é criado uma vez e fica em `%USERPROFILE%\.vckb\token`; o log e a cópia congelada
   do build ficam na mesma pasta. Não inicia se nenhuma pasta de boards estiver configurada.
   (`npm run demo` é a cópia descartável do board de exemplo e continua igual.)
3. **Agentes.** Cole o bloco do protocolo de `AGENT-PROTOCOL.md` no `AGENTS.md` de cada projeto, com o
   caminho absoluto dos boards e o slug do projeto preenchidos. Para usar o `vckb` em qualquer pasta
   sem mexer no `PATH`, crie um `vckb.cmd` que rode `node <este repositório>\bin\vckb.js %*` e chame-o
   pelo caminho absoluto.

## Docker

```bash
cp .env.example .env      # defina VCKB_TOKEN (e VCKB_BOARDS_DIR se os boards estiverem em outro lugar)
docker compose up --build
```

- O diretório `${VCKB_BOARDS_DIR:-./boards}` é montado em `/data` no container.
- Dentro do container o servidor escuta em `0.0.0.0` (obrigatório para a porta publicada funcionar).
  Quem decide a exposição é o mapeamento de porta: por padrão **`127.0.0.1:8787`**, só esta máquina.
- Para acessar de outros dispositivos, defina no `.env` o IP de **uma** interface privada:
  `VCKB_BIND_IP=<IP do Tailscale>` (`tailscale ip -4`) ou o IP da LAN. Nunca `0.0.0.0`: publica em
  todas as interfaces e as regras de iptables do Docker passam por cima de firewalls como o ufw.
- O container roda sem root (uid/gid 1000 por padrão), com sistema de arquivos só leitura, sem
  capabilities e com `no-new-privileges`. No Linux, o diretório de boards precisa pertencer a esse
  usuário: defina `VCKB_UID=$(id -u)` e `VCKB_GID=$(id -g)` no `.env` para usar o seu.

## Teclado

Cada card é uma parada de Tab. Para mover um card sem mouse: **Tab** até ele, **Espaço** pega o card,
**Esquerda/Direita** trocam a coluna (inclusive colunas vazias), **Cima/Baixo** trocam a posição,
**Espaço** solta e **Esc** cancela. Cada passo é anunciado para leitores de tela, e o foco continua
no card. **Enter** abre os detalhes do card (um clique ou um toque rápido também); lá dentro,
**Tab** e **Shift+Tab** ficam dentro do diálogo, **Esc** fecha (perguntando antes quando há
alterações não salvas) e o foco volta ao card.

## Markdown nas descrições

A descrição de uma tarefa (o campo Description do diálogo de detalhes) é Markdown. **Edit** é o texto
cru, que é o que fica salvo no arquivo; **Preview** apenas o mostra.

- Renderizado: parágrafos e quebras de linha, títulos (três tamanhos), ênfase, **negrito**, ~~tachado~~,
  código inline e em bloco (sem realce de sintaxe), citações, listas ordenadas e não ordenadas
  (inclusive itens `- [ ]`), linhas horizontais e tabelas. Blocos de código e tabelas largos rolam
  dentro do preview.
- **HTML não é interpretado:** `<script>`, `<img onerror=...>`, `<b>` e similares aparecem como texto literal.
- **Links:** só links absolutos `http`, `https` e `mailto` são clicáveis (abrem em nova aba com
  `rel="noopener noreferrer nofollow"`). Qualquer outro (`javascript:`, `data:`, `file:`, relativo,
  `//host`...) aparece como texto.
- **Imagens nunca são carregadas:** `![alt](url)` aparece como o texto do alt seguido da URL em texto.
- Acima de 100.000 caracteres, ou texto que o renderizador não consiga processar, é mostrado como
  texto simples com um aviso.

## CLI

```
vckb projects
vckb list <projeto> [--status todo] [--label ui]
vckb show <projeto> T-001
vckb add <projeto> "título" [--priority high] [--label ui --label api] [--status todo] [--description "..."]
vckb move <projeto> T-001 doing
vckb done <projeto> T-001
vckb note <projeto> T-001 "texto"       # acrescenta em "## Agent notes"
vckb next <projeto>                     # tarefa de maior prioridade em "todo"
vckb doctor <projeto> [--fix]           # encontra (e corrige) problemas de edição à mão

Globais: --dir <caminho>   --json   -h/--help
```

O `vckb add` cria na primeira coluna (`backlog` por padrão).

`vckb list --json` retorna `{ "tasks": [...], "warnings": [...] }`; no modo texto os avisos vão para
o stderr. Veja [Arquivos editados à mão](#arquivos-editados-à-mão).

## API REST

Todos os endpoints exigem `Authorization: Bearer $VCKB_TOKEN` ou o cookie de sessão da UI web (veja
o [Modelo de segurança](#modelo-de-segurança)). JSON na entrada e na saída.
A tabela completa está no [README em inglês](README.md#rest-api). Resumo:

- `POST /api/session` (`{ token }` → cookie `vckb_session`; exige `X-VCKB-CSRF` e `Origin` do mesmo
  host; com rate limit), `GET /api/session`, `POST /api/session/logout`
- `GET/POST /api/projects`, `GET /api/projects/:slug`
- `GET/POST /api/projects/:slug/tasks` (filtros `?status=&label=`)
- `GET/PATCH/DELETE /api/projects/:slug/tasks/:id` (PATCH aceita `title, status, priority, labels, body, description, checklist, position, order`)
- `POST /api/projects/:slug/tasks/:id/notes` com `{ text }`
- `GET /api/projects/:slug/summary`: contagem por coluna, próximas tarefas de `todo` por prioridade e `warnings`
- `GET /api/events`: Server-Sent Events (`change` com `{ "project": "<slug>" }`)

Erros vêm como `{ "error": "mensagem" }` com status 400 (validação), 401 (autenticação), 403 (falha
na checagem de CSRF), 404 (não encontrado), 409 (conflito), 412 (`If-Match` falhou), 413 (corpo grande demais), 421 (`Host`
não permitido) ou 429 (tentativas demais; veja `Retry-After`). **409** também indica que o ID da tarefa
é usado por mais de um arquivo: `PATCH`, `DELETE` e `notes` nesse ID são recusados até você rodar
`vckb doctor <projeto> --fix` (a leitura continua funcionando e retorna o primeiro arquivo pelo nome).

**Concorrência otimista.** Toda tarefa tem um `etag` (hash do arquivo) nas listagens, e as respostas
de tarefa o trazem no header `ETag`. Devolva-o como `If-Match: "<etag>"` em `PATCH`, `DELETE` ou
`notes`: se o arquivo mudou no disco desde a leitura (um agente o editou, por exemplo), a resposta é
**412** e nada é gravado. Sem `If-Match`, a escrita segue normalmente (clientes tipo CLI).
Mover um card renumera os outros cards da coluna, o que muda os arquivos deles: o corpo da resposta
do `PATCH` traz `renumbered`, um mapa de ID da tarefa para o novo etag desses cards, para que um
cliente que move vários cards seguidos envie o `If-Match` certo em seguida.

`warnings` no `/summary` (e no `vckb list --json`) é uma lista de
`{ code, message, file?, files?, id?, column?, fields? }`, com `code` entre `invalid_file`,
`incomplete_frontmatter`, `provisional_id`, `duplicate_id`, `duplicate_order`, `unknown_status` e
`next_id_behind`. Lista vazia significa board sem problemas.

## Formato dos arquivos

```
boards/
  <slug-do-projeto>/
    board.json      { "name": "...", "description": "...", "columns": ["backlog","todo","doing","review","done"], "nextId": 1 }
    tasks/
      T-001-titulo-em-kebab.md
```

```markdown
---
id: T-001
title: Título curto
status: todo            # deve ser uma das colunas do board
priority: medium        # low | medium | high
labels: [backend, ui]
order: 10               # posição dentro da coluna
created: 2026-09-30
updated: 2026-09-30
---
Descrição livre em Markdown.

## Checklist
- [ ] item 1
- [x] item 2

## Agent notes
(agentes anotam decisões e o que foi feito aqui)
```

- IDs sequenciais por projeto, nunca reutilizados, alocados com lock entre processos. O próximo ID é
  `max(nextId, maior ID encontrado em tasks/) + 1`, então um `board.json` defasado se corrige sozinho.
- O lock é um diretório `.vckb.lock/` no projeto. Se um processo morre segurando o lock, ele é
  recuperado na hora quando o PID não existe mais (mesma máquina), ou após 10 s sem heartbeat
  (ex.: um processo num container que compartilha o volume). Só apague à mão se nada estiver rodando.
- Toda escrita é atômica (arquivo temporário + rename). Só o frontmatter e a seção alterada mudam;
  o resto do corpo é preservado byte a byte, assim como campos desconhecidos do frontmatter.
- O frontmatter precisa ser YAML. Outras linguagens de frontmatter (ex.: `---js`) são rejeitadas de propósito.
- Os títulos `## Checklist` e `## Agent notes` fazem parte do formato. `## Notas do agente` também é aceito
  para as notas; o título que a tarefa já tiver é sempre preservado.

### Formato dos arquivos e modelo de confiança

Os arquivos de tarefa são editados por agentes e chegam em clones e pull requests, então o VCKB
trata cada um como **entrada não confiável**. Ler um arquivo nunca executa nada e continua barato,
seja qual for o conteúdo:

| Aceito | Rejeitado (o arquivo aparece como ilegível, com um aviso; o resto do board funciona) |
|---|---|
| Frontmatter YAML entre uma primeira linha `---` (ou `---yaml`) e uma linha de fechamento exatamente `---` (espaços no fim são ok) | `---js`, `---javascript`, `---coffee`, `---json`: nenhum motor de frontmatter é executado |
| Um mapeamento de valores YAML simples: texto, números, booleanos, nulo, listas, mapas | Tags YAML além do básico (`!!js/function`, `!!python/...`, `!!binary`, `!tags` customizadas) |
| Texto UTF-8, com BOM e/ou CRLF (ambos são mantidos ao reescrever) | Âncoras e aliases (`&a`, `*a`) e chaves de merge `<<`: poucos deles se aninham em bilhões de valores. `*` ou `&` entre aspas num título é ok |
| Chaves sem repetição | Chaves repetidas, bloco que nunca fecha, linha `----` no lugar de `---`, NUL ou outros caracteres de controle, bytes que não são UTF-8 |
| Campos desconhecidos, mantidos como estão | Chaves `__proto__`, `constructor` e `prototype`, em qualquer nível: descartadas |

Limites: um arquivo de tarefa acima de **1 MiB** nem é aberto, o bloco de frontmatter tem no máximo
**64 KiB** e no máximo **20 níveis** de profundidade. Um corpo maior do que a API aceita (100.000
caracteres) só pode ser lido, não editado. A escrita é igualmente rigorosa: títulos e labels com
quebra de linha são recusados (`400`), o que é escrito volta exatamente igual, e uma descrição não
pode conter uma linha que seja um cabeçalho `## Checklist` ou `## Agent notes` (eles iniciam as
seções do próprio arquivo; `400`).

### Arquivos editados à mão

Agentes e pessoas podem criar ou editar os arquivos diretamente. O VCKB nunca deixa de listar o board
por causa disso: aplica valores padrão seguros e reporta cada problema como aviso (`warnings`):

| Problema | O que o VCKB faz |
|---|---|
| Sem `id` | Usa o prefixo `T-NNN` do nome do arquivo; senão, um ID provisório (o próximo livre), gravado na próxima escrita |
| Sem `title`, `priority`, `order`, `created`, `updated` | Título pelo nome do arquivo, `medium`, fim da coluna, data de modificação do arquivo |
| `status` fora das colunas (ou ausente) | Exibida na primeira coluna |
| Dois arquivos com o mesmo `id` | Os dois são listados; escritas por esse ID são recusadas até a correção |
| `order` repetida na coluna | Coluna renumerada (10, 20, 30…) na próxima vez que o servidor ou o CLI a reescrever |
| Arquivo ilegível (YAML inválido, sem frontmatter) | Ignorado e reportado; corrija à mão |

`vckb doctor <projeto>` lista esses problemas e o que mudaria, sem alterar nada.
`vckb doctor <projeto> --fix` grava os valores padrão, dá um ID novo aos duplicados (fica com o ID o
arquivo cujo nome bate com ele, ou então o mais antigo; o outro é renomeado), renumera as colunas
afetadas e ajusta o `nextId` para depois do maior ID.

## Protocolo para agentes

Copie o bloco do **[AGENT-PROTOCOL.md](AGENT-PROTOCOL.md)** (há versão em português no fim do arquivo)
para o `AGENTS.md` de cada projeto, substituindo `{{VCKB_BOARDS}}` e `{{PROJETO}}`. Em resumo:

1. Ler `<boards>/<projeto>/tasks/` antes de começar.
2. Pegar tarefas de `todo` por prioridade.
3. Mover para `doing` ao iniciar e para `review` ao terminar, **nunca para `done`**.
4. Marcar o checklist e registrar decisões em "Agent notes".
5. Criar em `backlog` o trabalho novo que descobrir.
6. Usar o CLI `vckb` ou editar os arquivos respeitando o formato.

## Modelo de segurança

O VCKB é uma **ferramenta local, de um único usuário**. Trate-o como um servidor de desenvolvimento, não como um SaaS.

- **Token.** Clientes tipo CLI mandam `Authorization: Bearer <VCKB_TOKEN>`, comparado em tempo
  constante. O servidor não sobe sem um token de pelo menos 16 caracteres.
- **Sessão da UI web.** O navegador troca o token uma vez (`POST /api/session`) por um cookie
  `vckb_session`: `HttpOnly`, `SameSite=Strict`, `Path=/api`, 7 dias, `Secure` em HTTPS. É um HMAC
  com chave derivada do `VCKB_TOKEN` por HKDF: scripts da página nunca têm o token, e trocar o
  `VCKB_TOKEN` desloga todos os navegadores.
- **CSRF.** Requisição que altera estado autenticada só pelo cookie precisa do header `X-VCKB-CSRF`
  e de um `Origin` cujo host seja igual ao `Host` da requisição (ou esteja em `VCKB_ALLOWED_ORIGINS`);
  senão, 403. Requisições com Bearer são isentas: o navegador nunca envia esse header sozinho.
- **Lista de hosts.** Requisições com `Host` diferente de `localhost`, `127.0.0.1`, `[::1]`, do
  endereço de bind ou de um nome em `VCKB_ALLOWED_HOSTS` recebem 421. Isso bloqueia DNS rebinding.
- **Rate limit.** Logins e tokens Bearer errados são limitados por endereço do cliente, com backoff
  exponencial (5 tentativas livres, depois 1 s, 2 s, 4 s… até 5 min; 429 com `Retry-After`).
- **Headers.** CSP restritiva (`default-src 'self'`, sem script ou estilo inline, `frame-ancestors
  'none'`), `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer` e `Cache-Control:
  no-store` na API.
- **Só loopback por padrão.** O servidor escuta em `127.0.0.1`; o Docker publica a porta em `127.0.0.1`, a menos que você defina `VCKB_BIND_IP`.
- **CORS desligado por padrão.** Libere origens específicas com `VCKB_CORS_ORIGINS`.
- **Validação de entrada.** Slugs e IDs validados com regex estrita e checagem do caminho resolvido
  (sem path traversal), limite de tamanho das requisições, frontmatter só YAML (nada é executado).
- **Acesso remoto.** Para acessar de outro dispositivo, use uma rede privada como o
  [Tailscale](https://tailscale.com/) ou outra VPN e inclua o nome/IP em `VCKB_ALLOWED_HOSTS`.
  Prefira HTTPS (ex.: `tailscale serve`, com `VCKB_TRUST_PROXY=true` para o cookie sair `Secure`).
  **Nunca exponha direto à internet**; se precisar, use um proxy reverso com TLS e autenticação adicional.
- **Os arquivos são entrada confiável.** Quem escreve no diretório de boards altera tarefas; isso é
  proposital. Proteja o diretório como protege seu código.

### Modelo de ameaça

| Ameaça | Mitigação | Não coberto |
|---|---|---|
| Outro site que você visita (CSRF) | Cookie `SameSite=Strict`, checagem de `X-VCKB-CSRF` + `Origin`, CORS desligado | |
| Outro dev server local em outra porta (mesmo "site" para cookies) | O `Origin` precisa bater com host **e porta** exatos | Ele ainda pode receber o cookie se você abri-lo em `localhost`; não rode servidores não confiáveis |
| DNS rebinding (evil.example resolvendo para 127.0.0.1) | Lista de hosts → 421 | |
| XSS na UI (ex.: pelo Markdown de uma tarefa) | Sem HTML cru, links `javascript:`/`data:` bloqueados, CSP restritiva; o token não fica acessível ao JS | Com a página aberta, um script injetado age como você |
| Adivinhar o token | Token longo e aleatório, comparação em tempo constante, backoff por cliente | Todos os clientes locais compartilham um endereço (127.0.0.1) |
| Clientes atrás de proxy reverso bloqueando uns aos outros | Padrão: vale o endereço do socket, então todos atrás do proxy dividem o mesmo contador (seguro, mas um atacante pode bloquear os outros). Com `VCKB_TRUST_PROXY=true`, o cliente é a entrada **mais à direita** do `X-Forwarded-For`, a que o seu proxy acrescentou; entradas forjadas pelo cliente mais à esquerda são ignoradas | Só um hop confiável é suportado. Nunca ative sem um proxy na frente: qualquer um escolheria o próprio contador |
| Escuta na rede | Loopback por padrão; Tailscale/WireGuard ou HTTPS para acesso remoto | HTTP puro numa LAN expõe o token e o cookie |
| Cookie roubado | Expira em 7 dias; troque o `VCKB_TOKEN` para revogar todas as sessões | O logout apaga o cookie do navegador, mas não revoga uma cópia |
| Processo malicioso na sua máquina | Fora do escopo: ele lê o diretório de boards e o `.env` diretamente | |

Achou uma vulnerabilidade? Veja o [SECURITY.md](SECURITY.md).

## Alternativas

Outras ferramentas do mesmo espaço que valem uma olhada:

- **[Vibe Kanban](https://github.com/BloopAI/vibe-kanban)**: segundo o README, você planeja com
  issues num board kanban e roda agentes de código (Claude Code, Gemini CLI, Codex e outros) em
  workspaces; inicia com `npx vibe-kanban`.
- **[Backlog.md](https://github.com/MrLesk/Backlog.md)**: segundo o README, um gerenciador de
  tarefas e visualizador Kanban nativo em Markdown para qualquer repositório Git, em que cada
  tarefa é um arquivo `.md` no repositório; tem CLI, um board web local (`backlog browser`) e
  funciona com assistentes de IA compatíveis com MCP ou CLI.

A proposta do VCKB: um único diretório de boards para **vários** projetos, fora dos repositórios
deles, mais um pequeno protocolo de copiar e colar que funciona com qualquer agente.

## Desenvolvimento

```bash
npm test            # vitest
npm run typecheck   # tsc --noEmit
npm run build
npm run test:e2e    # build + Playwright (na primeira vez: npx playwright install chromium)
```

Veja o [CONTRIBUTING.md](CONTRIBUTING.md) e o [AGENTS.md](AGENTS.md) (regras para agentes de IA que trabalham neste repositório).
As mudanças estão no [CHANGELOG.md](CHANGELOG.md) (em inglês).

## Licença

[MIT](LICENSE) © 2026 Fellipe
