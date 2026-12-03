# Rotik Panel Agents

Painel fullstack para acompanhar agentes de IA por cliente, registrar execuções e impedir consumo acima
da cota mensal contratada.

**Produção:** [Frontend na Vercel](https://rotik-panel-agents.vercel.app) | [Documentação da API](https://rotik-agents-api-wendel211.onrender.com/docs) | [Healthcheck da API](https://rotik-agents-api-wendel211.onrender.com/health)

**Modelo de dados:** [diagrama público no dbdiagram.io](https://dbdiagram.io/d/modeloER-6a56e578067336e1de76f9d3)

**Stack:** React, TypeScript, Vite, TanStack Query, Node.js, Express, PostgreSQL, Vitest, Docker,
GitHub Actions, Vercel e Render.

## Visão do produto

O problema central não é apenas mostrar números. A Rotik precisa saber quando uma conta está perto do
limite, impedir que a cota seja ultrapassada e dar contexto suficiente para o time de CS agir sem
depender de planilhas ou de uma investigação manual em logs.

O MVP entrega:

- autenticação simplificada com JWT e isolamento por cliente;
- listagem de agentes com consumo mensal, limite e estado operacional;
- cadastro de agentes;
- simulação em lote com quantidade de execuções e projeção da cota antes do envio;
- bloqueio atômico na API e prevenção no painel quando o lote ultrapassa a cota disponível;
- limite de agentes por plano, com aviso em diálogo e proteção sob cadastros concorrentes;
- histórico paginado, incluindo tentativas bloqueadas;
- estados de loading, erro, vazio e feedback de atualização;
- interface responsiva, acessível e integrada à API real.

Contas públicas de demonstração:

| Conta | E-mail | Senha | Plano | Cota mensal | Limite de agentes | Objetivo da demonstração |
|---|---|---|---|---:|---:|---|
| Acme Atendimento | `cs@acme.dev` | `senha123` | Growth | 5.000 execuções, começando em 4.100 | 5 | Conta próxima do limite, ideal para validar alerta, projeção e bloqueio. As 900 execuções restantes cabem em um único lote, então o bloqueio pode ser demonstrado ao vivo. |
| Globex Suporte | `cs@globex.dev` | `senha123` | Pro | 25.000 execuções, começando em 3.500 | 10 | Conta com margem de uso e maior capacidade, ideal para comparar o comportamento entre planos. |

As contas pertencem a tenants diferentes e nunca compartilham agentes, histórico ou consumo. A Acme usa o
plano Growth, com cota e capacidade menores; a Globex usa o plano Pro, com dez vezes mais execuções mensais
e o dobro de agentes. A cota mensal é medida em execuções, como define o briefing.

Ao clicar em **Simular lote**, o operador informa diretamente quantas execuções serão consumidas. A projeção
mostra o saldo atual, o consumo resultante e quantas execuções restarão. O painel não envia lotes acima do
saldo, enquanto a API mantém a mesma validação como garantia de segurança e concorrência. Ao tentar
cadastrar além da capacidade, um diálogo explica o limite do plano e as opções disponíveis.

Essas credenciais existem somente para avaliação do desafio e não representam uma estratégia de
autenticação para produção.

## Discovery

### Perguntas e suposições

O briefing deixa decisões importantes em aberto. Estas são as perguntas que eu faria e as suposições
adotadas para conseguir avançar com segurança.

| Pergunta | Suposição adotada | Consequência |
|---|---|---|
| O limite pertence ao cliente ou a cada agente? | A cota é compartilhada por todos os agentes do cliente. | O bloqueio precisa serializar o consumo na linha do cliente, não na linha do agente. |
| O usuário do MVP é o CS da Rotik ou o cliente final? | A autenticação representa um cliente. | O isolamento entre tenants fica demonstrável, mas uma visão interna de CS com busca entre contas fica fora do MVP. |
| A API executa o agente de IA? | Não. Ela registra uma execução já solicitada por outro serviço. | O projeto controla consumo e auditoria sem inventar integração com um provedor de IA. |
| O que conta como execução? | Toda chamada aceita consome uma unidade, independentemente do agente. | A simulação pode enviar um lote para acelerar o teste, mas a cota avança pela quantidade de chamadas. Tokens e duração ficam registrados como métricas. |
| Uma execução que termina com erro consome cota? | Sim. Depois que a chamada é aceita, ela consome uma unidade mesmo que o processamento termine com erro. | O consumo representa o uso da operação, enquanto o status preserva o resultado para diagnóstico. Rejeições anteriores à execução, como agente pausado, não consomem cota. |
| Como foram definidos os limites de agentes dos planos? | Os nomes Growth e Pro e a diferenciação de capacidade foram baseados na [página pública de planos da Rotik](https://rotik.io/). Para a demonstração, foi adotada a regra Growth com 5 agentes e Pro com 10. | A regra aproxima o cenário do produto real e permite testar capacidade e concorrência. Ela continua isolada no plano para poder acompanhar futuras alterações comerciais sem mudar a lógica de cadastro. |
| O período mensal segue mês calendário ou ciclo de cobrança? | Mês calendário em UTC. | O contador pode ser reiniciado de forma preguiçosa sem depender de cron. Um produto real precisaria confirmar fuso e ciclo contratual. |
| O bloqueio é rígido ou permite excedente pago? | O bloqueio é rígido ao atingir o limite. | A tentativa excedente recebe `429`, não incrementa consumo e permanece no histórico como bloqueada. |
| Agente pausado pode registrar execução? | Não. | A API rejeita a operação antes de consumir cota. |

### Conceitos de negócio

| Conceito | Responsabilidade |
|---|---|
| Plano | Define nome, quantidade máxima de agentes cadastrados e limite mensal de execuções. |
| Cliente | Tenant autenticado, plano contratado e contador consolidado da competência atual. |
| Agente | Automação pertencente a um único cliente, com estado ativo ou pausado. |
| Execução | Fato auditável aceito ou bloqueado, vinculado ao cliente e ao agente. |
| Competência | Mês ao qual o contador consolidado se refere. |

### Escopo e limites do MVP

Entram no MVP a regra de cota, o isolamento por cliente, o cadastro de agente, o histórico e a interface
operacional. Ficam fora OAuth, refresh token, recuperação de senha, cobrança por excedente, alteração de
plano, notificações por e-mail ou Slack, execução real de modelos e um papel administrativo capaz de
alternar entre clientes.

Esses cortes são intencionais. Eles preservam o problema principal e evitam que integrações não
especificadas escondam a qualidade da regra transacional.

### Riscos e ambiguidades ainda abertas

Algumas decisões precisam ser confirmadas antes de transformar o MVP em produto:

- ciclo de cobrança, fuso horário e política de tolerância podem mudar o momento correto do bloqueio;
- um painel interno de CS exige autorização administrativa, trilha de auditoria e busca entre tenants;
- agentes pausados, falhas do provedor e reprocessamentos podem ter regras de faturamento diferentes;
- o contador consolidado pode divergir dos fatos caso uma manutenção manual seja feita fora da API;
- alertas precisam de canal, destinatário, deduplicação e política de reenvio;
- o banco gratuito da demonstração expira e não possui a durabilidade esperada para dados reais.

Eu não tentei resolver essas ambiguidades inventando regras. O sistema deixa as decisões localizadas e
documenta onde a confirmação de produto altera o comportamento.

## Arquitetura e decisões técnicas

### Registro das decisões

As escolhas abaixo não foram feitas apenas por familiaridade com a stack. Cada uma responde a um risco do
desafio e assume um custo conhecido.

**Monorepo com backend monolítico modular.** O domínio ainda é pequeno e muda de forma coordenada entre
API, banco e interface, então um repositório só reduz atrito de versionamento enquanto os módulos internos
preservam as responsabilidades. A alternativa seria separar autenticação, agentes e consumo em serviços
próprios. O custo é que os módulos compartilham processo e deploy da API: se passarem a crescer em ritmos
ou exigências operacionais diferentes, podem ser extraídos depois.

**PostgreSQL como fonte de verdade da cota.** O bloqueio depende de transação, lock e atualização
condicional, e a mesma operação precisa decidir o saldo, atualizar contadores e preservar auditoria.
Manter o contador em memória ou em um Redis separado do histórico quebraria essa unidade. O banco recebe
mais escrita e exige atenção a índices e contenção, mas a regra financeira central não fica sujeita a
consistência eventual.

**Contador consolidado no cliente.** O painel consulta consumo com custo constante, independentemente do
tamanho do histórico, em vez de recalcular com `COUNT(*)` ou `SUM()` a cada leitura. Em troca existe dado
derivado, que pode divergir se alguém escrever no banco por fora da API. Por isso a escrita fica
concentrada na transação e a divergência é acompanhada nas métricas de produção.

**SQL explícito com `pg` na operação de consumo.** O trecho mais crítico permanece visível: condição de
saldo, lock, atualização e auditoria podem ser revisados diretamente, em vez de depender do comportamento
implícito de um ORM. O preço é mais SQL manual e mapeamento de linhas, e o ganho é não esconder
concorrência e atomicidade atrás de abstração.

**Tenant obtido exclusivamente do JWT.** O cliente autenticado não consegue escolher outro tenant alterando
body, query ou parâmetros, porque a autorização nasce de uma identidade já verificada, e não de um
`clienteId` enviado pelo frontend e conferido depois. A consequência é que uma futura visão administrativa
precisará de fluxo próprio, com papel, escopo e auditoria, em vez de reaproveitar as rotas do cliente.

**Lote com consumo integral ou bloqueio integral.** Uma simulação representa uma única intenção, e aceitar
apenas parte dela produziria resultado diferente do solicitado, além de dificultar explicar consumo e
repetição. A alternativa era consumir até o saldo acabar e rejeitar o restante. Aqui o usuário precisa
reduzir o lote e reenviar, mas nunca recebe sucesso parcial silencioso.

**Paginação keyset no histórico.** O histórico cresce continuamente e precisa manter tempo de resposta
estável, inclusive durante novas inserções, o que a paginação por `OFFSET` não sustenta. O cursor é menos
flexível para saltar até uma página arbitrária, comportamento que o fluxo operacional não exige.

**React SPA com TanStack Query.** O produto é um painel autenticado, sem requisito de SEO ou renderização
pública. O TanStack Query separa estado remoto de estado visual e centraliza cache, invalidação e retries,
em vez de transformar o Context em um cache artesanal. O primeiro carregamento passa a depender do
JavaScript e da API, e em troca o deploy estático continua simples.

JWT sem refresh token e sem OAuth foi uma simplificação consciente permitida pelo desafio. Para o MVP, uma
sessão curta limitada por expiração é suficiente para demonstrar autenticação e isolamento. Em produção,
eu adicionaria rotação de refresh token, revogação, recuperação de conta e integração com o provedor de
identidade adotado pela Rotik.

### Modelo de dados

O PostgreSQL foi escolhido porque a regra central exige consistência transacional. Uma execução aceita
precisa incrementar o contador e criar o fato de auditoria como uma única operação.

O modelo permanece normalizado para plano, cliente, agente e execução. A exceção deliberada é
`clientes.execucoes_mes_atual`, um contador consolidado que torna a leitura do painel constante, sem
executar `COUNT(*)` sobre um histórico que cresce continuamente.

Ao registrar uma execução ou lote, a API:

1. identifica o cliente exclusivamente pelo JWT validado;
2. verifica se o agente pertence ao mesmo cliente e está ativo;
3. atualiza o contador somente quando existe saldo para o lote inteiro;
4. grava a execução aceita e a quantidade representada na mesma transação;
5. grava a tentativa bloqueada sem consumo parcial quando o lote ultrapassa o saldo.

O update condicional e o lock da linha eliminam a corrida entre requisições concorrentes. As chaves
estrangeiras compostas reforçam no banco que uma execução não pode misturar cliente e agente de tenants
diferentes.

Índices relevantes:

- agentes por `cliente_id` e data de criação;
- execuções por `agente_id`, data e identificador para paginação keyset;
- execuções bloqueadas por cliente para investigação operacional;
- nomes de plano únicos sem diferença entre maiúsculas e minúsculas.

### Backend

A API usa Express, TypeScript estrito, `pg` e Zod. O uso de SQL explícito deixa a transação de cota
visível e evita esconder o trecho mais importante atrás de abstrações de ORM.

| Método | Rota | Função |
|---|---|---|
| `GET` | `/health` | Verifica processo e conexão com PostgreSQL. |
| `POST` | `/auth/login` | Retorna JWT e dados do cliente. |
| `GET` | `/agents` | Lista agentes e consumo consolidado da conta. |
| `POST` | `/agents` | Cadastra um agente no cliente autenticado. |
| `POST` | `/agents/:id/executions` | Registra ou bloqueia atomicamente um lote de 1 a 1.000 execuções. |
| `GET` | `/agents/:id/executions` | Lista histórico com paginação por cursor. |

O `clienteId` nunca é aceito pelo body, query string ou parâmetro de rota. Ele é escrito no request
somente depois da verificação do JWT. Assim, um cliente não consegue consultar outro apenas trocando um
identificador enviado pelo navegador.

Erros seguem o mesmo contrato JSON, usam status HTTP coerentes e não devolvem stack trace ou detalhes
do banco. Entradas são validadas antes de chegar aos services. O login compara bcrypt com um hash falso
mesmo quando o e-mail não existe, reduzindo diferença de tempo que poderia revelar contas cadastradas.

### Frontend

O frontend usa React, TanStack Query e Context apenas onde o estado realmente é global.

- sessão e tema ficam em contexto;
- dados remotos, cache, revalidação e mutations ficam no TanStack Query;
- formulários e abertura de diálogos permanecem locais aos componentes;
- formulários e entradas do usuário são validados com Zod antes do envio;
- histórico usa paginação em vez de carregar toda a tabela;
- loading, erro e lista vazia têm estados próprios;
- a atualização manual mantém os dados anteriores, mostra progresso e confirma o sucesso.

A interface funciona em mobile e desktop, possui labels, foco visível, HTML semântico e contraste
adequado nos temas claro e escuro. Cor não é o único indicador de estado. Os cards também usam texto,
selos e borda completa para diferenciar ativo, pausado e bloqueado.

## Como executar localmente

Pré-requisitos: Node.js 22 ou superior, Docker Desktop e as portas 5432, 3333 e 5173 disponíveis.

Na raiz do repositório, prepare os arquivos locais:

```powershell
Copy-Item .env.example .env
Copy-Item backend\.env.example backend\.env
Copy-Item frontend\.env.example frontend\.env
```

Suba o PostgreSQL:

```powershell
docker compose up -d
docker compose ps
```

Inicie a API em um segundo terminal, ainda a partir da raiz:

```powershell
npm --prefix backend ci
npm --prefix backend run dev
```

Inicie o frontend em um terceiro terminal:

```powershell
npm --prefix frontend ci
npm --prefix frontend run dev
```

Abra `http://localhost:5173`. A API estará em `http://localhost:3333`.

A documentação interativa Swagger fica em `http://localhost:3333/docs`. Para testar rotas protegidas,
faça login pela própria página, copie o `token`, clique em **Authorize** e informe somente o JWT. O
contrato OpenAPI em JSON também está disponível em `http://localhost:3333/docs.json`.

Se você já estiver dentro da pasta `backend`, execute `npm ci` e `npm run dev`, sem o prefixo. Usar
`npm --prefix backend` de dentro dela procura incorretamente por `backend/backend/package.json`.

Para validar a infraestrutura local:

```powershell
Invoke-RestMethod http://localhost:3333/health
```

Se a porta 3333 estiver ocupada, existe outra instância da API em execução. Isso deve ser resolvido no
processo ou na configuração da porta, não iniciando servidores duplicados.

## Qualidade, testes e evidências de debug

Vitest, Testing Library e Supertest cobrem componentes, autenticação, validação, autorização, histórico,
quota e integração HTTP. O backend usa PostgreSQL 16 real no teste de concorrência.

| Projeto | Testes | Statements | Branches | Functions | Lines |
|---|---:|---:|---:|---:|---:|
| Backend | 15 | 98,19% | 94,44% | 95,65% | 98,12% |
| Frontend | 30 | 97,01% | 91,49% | 98,49% | 98,19% |

Para executar a mesma base de validação local:

```powershell
docker compose up -d

npm --prefix backend ci
npm --prefix backend run lint
npm --prefix backend run typecheck
npm --prefix backend run build
npm --prefix backend run test:coverage

npm --prefix frontend ci
npm --prefix frontend run lint
npm --prefix frontend run typecheck
npm --prefix frontend run build
npm --prefix frontend run test:coverage
```

Variáveis principais:

| Variável | Serviço | Finalidade |
|---|---|---|
| `DATABASE_URL` | API | conexão com PostgreSQL |
| `DATABASE_SSL` | API | política de TLS do ambiente |
| `JWT_SECRET` | API | assinatura dos tokens |
| `JWT_EXPIRES_IN` | API | duração da sessão |
| `CORS_ORIGIN` | API | origens autorizadas |
| `LOG_LEVEL` | API | verbosidade dos logs |
| `VITE_API_URL` | Frontend | URL da API incorporada no build |
| `ALLOW_DEMO_SEED` | Banco | autorização explícita para dados de demonstração |

## Licença e uso

Projeto criado exclusivamente. As contas e dados publicados são fictícios.
