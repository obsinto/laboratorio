---
status: em-progresso
---

# Do Fundamento à Produção

> Um roadmap definitivo para se tornar um bom engenheiro de software

---

## Índice

- [📌 Antes de Começar](#-antes-de-começar)
- [🧭 Como Ler Este Roadmap Sem Se Afogar](#-como-ler-este-roadmap-sem-se-afogar)
- [🏁 Primeiros 30 Dias](#-primeiros-30-dias)
- [🎥 Material em Vídeo — Cursos de Referência](#-material-em-vídeo--cursos-de-referência)
- [🧠 Como Usar Este Roadmap](#-como-usar-este-roadmap)
- [🔨 O Repositório de Laboratório](#-o-repositório-de-laboratório)
- [🗺️ Visão Geral das Fases](#️-visão-geral-das-fases)
- [🏁 Marcos de Progresso](#-marcos-de-progresso)
- [🔧 Fase 1 — Fundamentos de Backend e Arquitetura](#-fase-1--fundamentos-de-backend-e-arquitetura)
- [🏗️ Fase 2 — Arquitetura e Sistemas Distribuídos](#️-fase-2--arquitetura-e-sistemas-distribuídos)
- [🚀 Fase 3 — Produção e Operação](#-fase-3--produção-e-operação)
- [🎯 Fase 4 — Especializações Condicionais](#-fase-4--especializações-condicionais)
- [🧩 Fase 5 — Habilidades Transversais](#-fase-5--habilidades-transversais)
- [🧱 Fundamentos Complementares](#-fundamentos-complementares)
- [📋 Trilha de Estudo — Progresso](#-trilha-de-estudo--progresso)
- [📚 Biblioteca de Apoio](#-biblioteca-de-apoio)
- [⚠️ O Que Evitar](#️-o-que-evitar)
- [✅ Conclusão](#-conclusão)

---

## 📌 Antes de Começar

Este roadmap não é uma lista de tecnologias para marcar como concluídas. É uma sequência lógica de formação onde **a ordem importa**.

O erro mais comum de quem evolui rápido é estudar tópicos avançados cedo demais:

- Kubernetes sem dominar deploy
- CQRS sem dominar modelagem
- IA sem dominar sistemas
- Mensageria sem entender concorrência
- Arquitetura distribuída sem entender banco relacional

O resultado é sempre o mesmo: **aparência de senioridade com lacunas perigosas na base**.

**A proposta aqui é diferente:**

- Fundamentos antes de abstrações
- Arquitetura antes de complexidade distribuída
- Operação antes de hype
- Especialização apenas quando houver contexto real

> **Para quem usa PHP/Laravel**
> Horizon, Eloquent, Cache, Queues, Events e Policies resolvem muito no dia a dia. O objetivo deste roadmap é descer um nível — entender o Redis por baixo do `Cache`, o SQL gerado pelo ORM, o que acontece quando uma job falha sem retry configurado.
> **Framework ajuda. Não substitui entendimento de sistema.**

---

## 🧭 Como Ler Este Roadmap Sem Se Afogar

Este documento é grande. Essa é uma escolha consciente — ele cobre formação de vários anos, não de um mês. Mas isso cria um risco: você abrir, rolar, ver a densidade e fechar.

**Leia esta seção antes de qualquer outra.** Ela muda como tudo funciona.

### Regra 1 — Não estude tudo de uma vez

O roadmap tem 9 seções só na Fase 1. Isso **não significa** que você deve abrir todas ao mesmo tempo. Significa que, ao longo dos próximos meses ou anos, você passará por cada uma delas.

**Na prática:**
- Uma seção por bloco de 2 a 4 semanas
- Uma camada por vez (conceito → construir → quebrar)
- Um capítulo por vez dos livros, não o livro inteiro

### Regra 2 — Siga as etiquetas de prioridade

Dentro de cada fase, nem todo tópico tem a mesma urgência. Use as etiquetas:

| Etiqueta | Significado | Quando estudar |
|---|---|---|
| 🎯 **Base imediata** | Precisa dominar para ser contratado como backend pleno | Primeiros meses |
| 🧱 **Base estrutural** | Precisa dominar para operar sistemas em produção | Ao longo do primeiro ano |
| 🔬 **Base profunda** | Precisa dominar para diagnosticar problemas não-triviais | Quando já tiver as duas anteriores |

Nenhuma é "menos importante" — são **camadas de maturidade** que se acumulam. Mas a ordem em que você ataca importa.

### Regra 3 — O objetivo não é dominar 9 frentes ao mesmo tempo

Quem termina esse roadmap em 6 meses está mentindo para si mesmo. Quem termina em 2-4 anos fez de verdade.

A única maneira de quebrar o progresso é tentar estudar tudo em paralelo. Não faça isso.

### Regra 4 — Use o laboratório desde o primeiro dia

O conhecimento sem o laboratório evapora em dias. O laboratório é onde 80% do aprendizado real acontece. Se você pular o laboratório "para adiantar leitura", você está andando para trás sem saber.

### Regra 5 — Volte quando sentir lacuna

Esse roadmap não é linear no tempo. É linear em profundidade. Se em algum momento você sentir que "está passando por cima" de um tópico, pare e volte. Lacuna descoberta cedo custa dias. Descoberta tarde custa meses.

### Ordem sugerida dentro da Fase 1

Se você não souber por onde começar, siga esta ordem:

```
1º trimestre:  1.1 Banco → 1.2 APIs → 1.5 Testes         [Marco 1]
2º trimestre:  1.3 Cache → 1.4 Filas → 1.7 Segurança
3º trimestre:  1.6 Observabilidade → 1.8 Rede → 1.9 SO   [Marco 2]
```

**Fase 5 (Transversais)** corre em paralelo desde o primeiro dia. Git, ADRs, comunicação técnica não têm "hora certa" — você pratica enquanto faz tudo o resto.

---

## 🏁 Primeiros 30 Dias

Se você abrir este roadmap e não souber exatamente o que fazer hoje, comece aqui. Esta trilha não substitui a Fase 1; ela só transforma o início em uma sequência pequena o bastante para executar.

### Semana 1 — Banco antes de framework

- [ ] Criar o repositório de laboratório
- [ ] Modelar um domínio simples: usuários, pedidos, pagamentos ou agenda
- [ ] Escrever queries SQL sem ORM: `JOIN`, `GROUP BY`, filtros e paginação
- [ ] Rodar `EXPLAIN` em pelo menos 5 queries
- [ ] Documentar no Obsidian o que cada plano de execução mostrou

### Semana 2 — API com contrato claro

- [ ] Criar uma API pequena para o domínio da semana 1
- [ ] Usar verbos HTTP e status codes corretos
- [ ] Padronizar erro com código, mensagem e contexto
- [ ] Implementar validação no servidor
- [ ] Escrever documentação mínima com exemplos de request e response

### Semana 3 — Testes que protegem mudança

- [ ] Escrever testes de integração para os endpoints principais
- [ ] Testar caminho feliz e pelo menos 3 caminhos de erro
- [ ] Testar autorização/ownership para evitar IDOR
- [ ] Identificar um teste frágil e refatorar
- [ ] Rodar a suíte do início ao fim antes de cada commit relevante

### Semana 4 — Operação mínima

- [ ] Adicionar logs estruturados com `request_id`
- [ ] Propagar `request_id` para uma job ou operação assíncrona simples
- [ ] Criar um endpoint com query lenta proposital e diagnosticar
- [ ] Escrever um pequeno runbook: "API lenta, o que olhar primeiro?"
- [ ] Fazer uma retrospectiva dos 30 dias: o que sabe explicar, construir e quebrar

> **Resultado esperado dos primeiros 30 dias**
> Você não "terminou backend". Você criou base real: banco, API, teste e diagnóstico mínimo. A partir daqui, continue pela ordem sugerida da Fase 1.

---

## 🎥 Material em Vídeo — Cursos de Referência

Quatro cursos do Hussein Nasser acompanham todo o roadmap como material em vídeo. Sempre que aparecer uma referência abreviada na tabela de fontes, é um desses:

| Abreviação | Curso |
|---|---|
| **[HN-DB]** | Fundamentals of Database Engineering |
| **[HN-NET]** | Fundamentals of Network Engineering |
| **[HN-BE]** | Fundamentals of Backend Engineering |
| **[HN-OS]** | Fundamentals of Operating Systems |

**Princípio de uso:**

- Os **livros** continuam como fonte principal de profundidade teórica
- Os **cursos** são reforço em vídeo, intuição visual e ponte com problemas reais de produção
- Para alguns tópicos específicos (HTTP/2, QUIC, Wireshark, CPU caches), o **vídeo é a fonte primária** e o livro é opcional

---

## 🧠 Como Usar Este Roadmap

Cada tópico deve ser estudado em **três camadas**. Sem as três, o conhecimento fica incompleto.

| Camada | Pergunta Central |
|---|---|
| **1. Conceito** | O que é isso, por que existe e quais problemas resolve? |
| **2. Ferramenta** | Como aparece no meu stack, framework ou ambiente real? |
| **3. Produção** | O que quebra? Como diagnostico? Como recupero? Qual trade-off estou aceitando? |

> **O gap mais comum**
> A maioria das pessoas para na camada 2. A diferença entre pleno e sênior está em dominar a camada 3.

---

### O que significa cada camada na prática

Exemplo completo com **Cache** para entender o fluxo real.

#### Camada 1 — Entender

**O que você faz:** lê, assiste, anota com suas palavras.
**Quanto tempo:** 1 a 2 dias no máximo.

```md
## Cache

### O que é?
Armazenamento temporário de resultado caro para evitar reprocessamento.

### Por que existe?
Banco de dados é lento comparado à memória.
Certas consultas são feitas milhares de vezes por minuto com o mesmo resultado.

### Que problema resolve?
- Latência alta em consultas repetidas
- Sobrecarga desnecessária no banco
```

> **Sinal de que terminou a camada 1**
> Consegue explicar para alguém sem abrir nenhuma aba.

#### Camada 2 — Construir

**O que você faz:** abre o laboratório e implementa de verdade.
**Quanto tempo:** 2 a 4 dias dependendo do tópico.

```php
$users = Cache::remember('users.all', 3600, function () {
    return User::all();
});

Cache::forget('users.all');
```

**Perguntas enquanto constrói:**

- Como eu sei que o cache foi usado e não o banco?
- Como eu vejo o que está guardado no Redis agora?
- O que acontece se eu mudar o dado no banco sem invalidar?

> **Sinal de que terminou a camada 2**
> Implementou, viu funcionando, consegue modificar sem consultar documentação.

#### Camada 3 — Quebrar

**O que você faz:** força os cenários de falha no laboratório.
**Quanto tempo:** 2 a 3 dias. É a camada mais demorada e mais valiosa.

**Simulação 1 — Redis cai:**

```bash
docker stop redis
# Faz uma requisição. O que acontece? Erro 500? Fallback? Sistema trava?
```

**Simulação 2 — Cache stampede:**

```php
Cache::forget('users.all');
// Dispara N requisições ao mesmo tempo.
// Quantas foram ao banco simultaneamente?
```

**Simulação 3 — Dado desatualizado:**

```php
// Cria usuário → cacheia lista → atualiza no banco SEM invalidar
// Consulta: dado errado? Por quanto tempo ficaria errado em produção?
```

**Documenta no Obsidian:**

```md
## Cache — Camada 3

### O que quebra?
- Redis cai sem persistência: cache some inteiro
- TTL expira sob pico: várias requisições vão ao banco (stampede)
- Invalidação errada: usuário vê dado desatualizado

### Como diagnostico?
- `redis-cli monitor` para ver comandos em tempo real
- Laravel Telescope: aba Cache mostra hit/miss
- `DB::listen()` para ver se consultas chegam no banco quando não deveriam

### Como recupero?
- Redis caiu: fallback automático para o banco
- Stampede: lock para que só uma requisição recalcule
- Dado errado: invalidação por evento quando modelo é atualizado

### Qual trade-off estou aceitando?
- Usuário pode ver dado com até 1h de atraso
- Aceitável para listagem geral
- Inaceitável para saldo financeiro
```

> **Sinal de que terminou a camada 3**
> Apareceu problema real no trabalho sobre aquele tópico. Você soube exatamente o que olhar, o que perguntar e o que fazer. Não precisou pesquisar do zero.

---

### Ciclo de estudos na semana

| Dia | O que faz |
|---|---|
| Segunda | Camada 1 — lê e anota com suas palavras |
| Terça | Camada 2 — implementa no laboratório |
| Quarta | Camada 2 — aprofunda, testa variações |
| Quinta | Camada 3 — força falhas e simula problemas |
| Sexta | Camada 3 — documenta o que aprendeu no Obsidian |

### Onde cada camada te coloca na carreira

```
Camada 1 = saber explicar numa entrevista
Camada 2 = saber usar no projeto
Camada 3 = saber o que fazer quando der errado em produção

Júnior   → domina a camada 1
Pleno    → domina a camada 2
Sênior   → domina a camada 3
```

---

## 🔨 O Repositório de Laboratório

### Por que isso é indispensável

Estudar sem construir é acumular teoria que some em semanas.

O laboratório é o lugar onde você transforma leitura em memória muscular. É onde você descobre que o Redis se comporta diferente do que a documentação sugere. É onde você quebra coisas sem medo. É onde o aprendizado de verdade acontece.

> **O laboratório não precisa ser bonito**
> Não precisa de arquitetura elegante, nem README bem escrito, nem impressionar ninguém. Precisa funcionar e ser o lugar onde você experimenta sem medo de errar.

---

### Como criar o laboratório

```bash
mkdir laboratorio
cd laboratorio
git init
```

**Estrutura sugerida:**

```
/laboratorio
  /banco
    /queries          <- experimentos de SQL, JOINs, CTEs
    /indices          <- testes de índice e EXPLAIN
    /transacoes       <- race conditions, locks, deadlocks
    /concorrencia     <- SELECT FOR UPDATE, optimistic locking
    /outbox           <- outbox pattern
    /performance      <- benchmarks e análise de plano

  /cache
    /estrategias      <- cache-aside, write-through, read-through
    /invalidacao      <- TTL, invalidação por evento, cache tags
    /redis            <- estruturas de dados, pub/sub, persistência
    /falhas           <- Redis caindo, stampede, dado desatualizado

  /filas
    /basico           <- jobs simples, retry, DLQ
    /idempotencia     <- jobs duplicadas, deduplicação
    /falhas           <- worker morrendo, job presa, poison message
    /kafka            <- partições, consumer groups, offset
    /rabbitmq         <- exchanges, bindings, DLQ

  /apis
    /autenticacao     <- JWT, OAuth2, refresh tokens
    /autorizacao      <- RBAC, policies, ownership
    /contratos        <- versionamento, paginação, erros padronizados

  /testes
    /piramide         <- unitário, integração, e2e na prática
    /doubles          <- mock, stub, fake, spy
    /mutacao          <- testes de mutação

  /observabilidade
    /logs             <- logs estruturados, correlation ID
    /metricas         <- RED, USE na prática
    /tracing          <- OpenTelemetry básico

  /seguranca
    /owasp            <- SQL injection, XSS, IDOR na prática
    /secrets          <- variáveis de ambiente, vault
    /hashing          <- bcrypt, Argon2

  /rede
    /dns              <- resolução, TTL, dig/nslookup
    /tls              <- handshake, certificados, mTLS
    /http             <- headers, keep-alive, proxies
    /servers          <- servidores TCP/UDP em JS e C
    /wireshark        <- captura e análise de tráfego
    /docker           <- networking de containers

  /os
    /processos        <- fork, threads, context switch
    /io               <- blocking vs non-blocking, epoll
    /memoria          <- virtual memory, OOM, leaks
    /sinais           <- SIGTERM, graceful shutdown
    /syscalls         <- strace, custo de system calls

  /infra
    /docker           <- Dockerfiles, multi-stage, compose
    /terraform        <- providers, state, módulos básicos
    /deploy           <- blue/green, canary, feature flags, CI/CD
    /backup           <- backup e restore do banco
    /resiliencia      <- circuit breaker, retry, timeout
    /loadtest         <- k6, wrk, stress test
```

---

### Como usar o laboratório no dia a dia

**Regra 1 — Um diretório por tópico.** Quando começar a estudar cache, vá para `/laboratorio/cache`. Não mistura com projeto real, não mistura com outros tópicos.

**Regra 2 — Commita tudo, mesmo o que não funciona.**

```bash
git commit -m "feat: implementa cache-aside com Redis"
git commit -m "experiment: testa stampede com expiração simultânea"
git commit -m "fix: adiciona lock para evitar stampede"
```

**Regra 3 — Documenta o que descobriu.** O laboratório produz código. O Obsidian guarda o conhecimento.

**Regra 4 — Simule produção sempre que possível.**

```yaml
# docker-compose.yml no laboratório
services:
  app:
    build: .
    depends_on: [redis, postgres]
  redis:
    image: redis:alpine
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: laboratorio
      POSTGRES_PASSWORD: secret
```

---

### O que o laboratório faz pela sua carreira

| Sem laboratório | Com laboratório |
|---|---|
| Estuda teoria, esquece em dias | Experimenta, lembra por meses |
| Descobre problemas em produção | Descobre problemas no laboratório |
| Depende de projeto da empresa para praticar | Pratica independente de onde trabalha |
| Conhecimento fica na camada 2 | Conhecimento chega na camada 3 |
| Portfólio vazio | Repositório com histórico real de aprendizado |

> **O laboratório é também portfólio**
> Um repositório com experimentos reais de banco, cache, filas, falhas e observabilidade conta muito mais do que um projeto CRUD bem formatado. Mostra que você pensa em sistema, não só em código.

---

## 🗺️ Visão Geral das Fases

| Fase | Foco | Quando fazer |
|---|---|---|
| **1 — Fundamentos** | Banco, APIs, Cache, Filas, Testes, Segurança, Rede, SO | Começo absoluto |
| **2 — Arquitetura** | Sistemas distribuídos, DDD, Mensageria, Resiliência | Após sólido na Fase 1 |
| **3 — Produção** | SLOs, Observabilidade, Deploy, Infra, Performance | Em paralelo com Fase 2 |
| **4 — Especialização** | IA, IoT, CQRS/ES | Apenas quando o contexto pedir |
| **5 — Transversais** | Git, Comunicação, Review, Mentalidade | **Desde o dia 1** |

---

## 🏁 Marcos de Progresso

Os marcos não são títulos. São pontos de verificação honesta: você pode parar aqui, olhar para trás e afirmar com segurança o que é capaz de fazer.

### 🥉 Marco 1 — Contribuidor Confiável

**Depois de:** 1.1 Banco + 1.2 APIs + 1.5 Testes

Você está em condição de contribuir bem em times de nível pleno.

**O que você consegue fazer:**

- Escrever queries SQL com JOIN, filtros e agrupamento sem precisar de ORM
- Identificar quando o Eloquent está gerando SQL ineficiente com `->toSql()` e Telescope
- Projetar endpoints REST com verbos corretos, status codes semânticos e payload consistente
- Implementar autenticação com JWT e autorização com policies
- Escrever testes unitários e de integração que falham pelo motivo certo
- Usar test doubles com critério — mock onde faz sentido, fake onde não faz

**Pergunta-teste:** Se o seu time recebesse um bug reportado por usuário, você consegue rastrear o problema do endpoint até a query SQL, identificar a causa e propor correção com teste cobrindo o caso?

### 🥈 Marco 2 — Engenheiro de Sistema

**Depois de:** Fase 1 completa (1.1 a 1.9)

Você deixou de pensar só em código e passou a pensar em sistema.

**O que você consegue fazer:**

- Implementar cache com estratégia correta e saber o que acontece quando o Redis cai
- Projetar jobs idempotentes que sobrevivem a retry sem efeito colateral
- Propagar correlation ID em toda requisição para reconstruir um fluxo em logs
- Detectar e corrigir os vetores de OWASP mais comuns antes de ir para produção
- Gerir secrets com variáveis de ambiente e nunca em código
- Explicar o que acontece entre uma requisição HTTP sair do cliente e chegar no servidor (DNS, TCP, TLS, load balancer)
- Explicar o que o SO faz quando seu processo PHP chama `fopen`, `fwrite` ou abre um socket

**Pergunta-teste:** Se o Redis do seu ambiente caísse às 3h da manhã, você saberia exatamente o que acontece com cada parte do sistema — cache, filas, sessões — e teria um plano de resposta antes de escalar para o time?

### 🥇 Marco 3 — Engenheiro de Arquitetura

**Depois de:** Fase 2 completa

Você toma decisões de design com trade-offs explícitos e consegue justificar cada uma.

**O que você consegue fazer:**

- Distinguir quando usar comunicação síncrona ou assíncrona e explicar o custo de cada
- Desenhar fluxos tolerantes a falha e duplicidade com sagas e outbox pattern
- Modelar bounded contexts com DDD Distilled aplicado
- Implementar circuit breaker e retry com backoff sem causar retry storm
- Escrever ADRs que registram contexto, alternativas e consequências
- Identificar quando a complexidade de CQRS/Event Sourcing se justifica e quando é exagero

**Pergunta-teste:** Se o seu time precisasse integrar dois sistemas sem acoplamento temporal, você conseguiria propor a arquitetura, documentar as alternativas consideradas e conduzir a discussão técnica sem precisar consultar nada?

### 🏆 Marco 4 — Engenheiro de Produção

**Depois de:** Fase 3 completa

Você opera sistemas reais com método — não com improviso.

**O que você consegue fazer:**

- Definir SLIs e SLOs realistas para um serviço e usar o error budget como ferramenta
- Ligar um erro de usuário a evento, job, query e dependência externa via distributed tracing
- Conduzir um post-mortem blameless com análise de causa raiz até nível sistêmico
- Criar pipeline CI/CD completo: commit → testes → build → deploy sem intervenção manual
- Executar migração zero-downtime em tabela com milhões de registros
- Testar rollback de verdade e documentar o processo
- Executar restore de backup em ambiente isolado e medir RPO/RTO real

**Pergunta-teste:** Se um incidente acontecesse agora no seu sistema principal, você teria runbook, conseguiria diagnosticar pela telemetria, comunicaria stakeholders com clareza e faria post-mortem sem apontar culpado?

> **Uma nota sobre os marcos**
> Eles não são lineares no tempo — são lineares em profundidade. Não adianta chegar ao Marco 4 com o Marco 1 mal resolvido. Se em algum momento sentir que está "passando por cima", volte. Lacuna na base custa mais caro quanto mais tarde é descoberta.

---

## 🔧 Fase 1 — Fundamentos de Backend e Arquitetura

> **Esta é a camada mais importante de toda a formação.**
> Se ela estiver fraca, todo o resto vira improviso sofisticado.

### Etiquetas de prioridade nesta fase

- 🎯 **Base imediata** — primeiros meses de estudo
- 🧱 **Base estrutural** — ao longo do primeiro ano
- 🔬 **Base profunda** — quando já tiver as duas anteriores

---

## 1.1 Banco de Dados Relacional 🎯

Todo engenheiro backend forte precisa entender banco relacional de verdade. Não apenas "usar ORM".

### 📚 O que estudar

#### 1.1.1 Modelagem de dados 🎯

- [ ] Entidades, relacionamentos e cardinalidade
- [ ] Integridade referencial
- [ ] Normalização (1FN a 3FN)
- [ ] Trade-offs de desnormalização consciente

#### 1.1.2 SQL de verdade 🎯

- [ ] JOINs complexos
- [ ] Subqueries
- [ ] CTEs (incluindo recursivas)
- [ ] Window functions
- [ ] UNION e UNION ALL
- [ ] Agrupamentos e `HAVING`
- [ ] Cursors — quando e por que usar

#### 1.1.3 Otimização e planos de execução 🧱

- [ ] `EXPLAIN` e `EXPLAIN ANALYZE`
- [ ] Custo estimado vs custo real
- [ ] Sequential scan vs index scan vs bitmap scan
- [ ] Quando o planner ignora índice (e por quê)

#### 1.1.4 Índices 🧱

- [ ] B-tree, hash, parcial, composto, cobertura
- [ ] Seletividade e cardinalidade
- [ ] Ordem das colunas em índice composto
- [ ] Custo de escrita vs ganho de leitura
- [ ] Quando **não** indexar

#### 1.1.5 Transações e concorrência 🧱

- [ ] ACID na prática
- [ ] Níveis de isolamento (`READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`)
- [ ] Phantom reads, non-repeatable reads, dirty reads
- [ ] Race conditions e atualização perdida
- [ ] Optimistic locking (versioning)
- [ ] Pessimistic locking (`SELECT ... FOR UPDATE`)

### 🎯 O que dominar na prática

- [ ] **Ler query lenta** — rodar `EXPLAIN ANALYZE` e formular hipótese antes de culpar infraestrutura
- [ ] **Diagnosticar ORM ruim** — inspecionar SQL, identificar N+1, joins desnecessários e filtros mal indexados
- [ ] **Decidir sobre índices** — entender quando ajuda leitura e quando só encarece escrita
- [ ] **Proteger concorrência real** — impedir overbooking, saldo inconsistente e atualização perdida com transação + locking
- [ ] **Separar camadas de problema** — distinguir problema de modelagem de problema de infraestrutura

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Query lenta mesmo com pouco volume
- [ ] Índice criado mas ignorado pelo planner
- [ ] Tempo de resposta que degrada linearmente com crescimento da tabela
- [ ] Paginação com `OFFSET` quebrando em tabela grande
- [ ] N+1 escondido pelo ORM
- [ ] Deadlock intermitente
- [ ] Transação longa segurando locks e travando o sistema
- [ ] Registro duplicado por race condition
- [ ] Estoque, saldo ou agenda quebrando sob concorrência
- [ ] Gargalo que parece de CPU, mas é modelagem ruim

### ⚠️ Armadilhas comuns

- [ ] Criar índice em toda coluna "por garantia"
- [ ] Usar `SERIALIZABLE` como default por medo de race condition
- [ ] Confiar em `updated_at` para controle de concorrência sem versioning
- [ ] Paginar com `OFFSET` grande em vez de keyset pagination
- [ ] Normalizar a 3FN sem medir custo de JOIN em leitura quente
- [ ] Usar `SELECT *` anulando índice de cobertura
- [ ] Transação abrindo conexão e esperando I/O externo (HTTP, fila) dentro dela
- [ ] Confiar em unique constraint da aplicação em vez de constraint do banco

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Modelagem | Projeto de Banco de Dados — Heuser | Cap. 1–5 | — |
| SQL de verdade | SQL Cookbook — Molinaro | Cap. 1–6, 9, 11 | — |
| Cursors | — | — | [HN-DB] Database Cursors |
| Planos de execução | SQL Performance Explained — Winand | Cap. 1–3 | [HN-DB] Database Indexing |
| Índices | SQL Performance Explained — Winand | Cap. 1, 5, 7 | [HN-DB] Indexing + B-Trees in Production |
| Transações | DDIA — Kleppmann | Cap. 7 | [HN-DB] ACID Properties |
| Concorrência | DDIA — Kleppmann | Cap. 7 | [HN-DB] Concurrency Control (Optimistic, Pessimistic) |
| Database System Designs | — | — | [HN-DB] Database System Designs |

### 🧪 No laboratório

```txt
/laboratorio/banco/modelagem
  - modelar 3 domínios reais (e-commerce, agenda, financeiro)
  - transformar MER em esquema relacional
  - justificar normalização e desnormalização de cada escolha

/laboratorio/banco/queries
  - escrever JOINs complexos do zero
  - resolver consultas com subquery correlacionada e CTE
  - usar window functions em relatórios (ranking, running total)
  - usar cursor para processar resultado grande sem carregar tudo na memória

/laboratorio/banco/indices
  - popular tabela com 1M+ registros
  - comparar query com e sem índice
  - testar índice simples vs composto vs cobertura
  - observar mudança de plano com EXPLAIN ANALYZE

/laboratorio/banco/transacoes
  - reproduzir non-repeatable read e phantom read
  - entender por que PostgreSQL não permite dirty read na prática
  - comparar dirty read em banco que suporte o comportamento, se quiser observar o fenômeno
  - testar cada nível de isolamento
  - simular deadlock entre duas sessões

/laboratorio/banco/concorrencia
  - implementar optimistic locking com coluna de versão
  - implementar pessimistic locking com SELECT FOR UPDATE
  - evitar double booking em cenário de reserva
  - evitar saldo negativo em cenário de saque concorrente
```

### ✅ Critério de saída

Você concluiu **1.1** quando consegue, sem consultar material:

1. Pegar uma query lenta real, ler o `EXPLAIN ANALYZE`, explicar o plano e propor correção
2. Modelar um domínio novo do zero justificando cada decisão de normalização
3. Explicar os 4 níveis de isolamento com exemplo prático de quando usar cada um
4. Implementar optimistic e pessimistic locking em código, sabendo escolher entre eles
5. Olhar para SQL gerado por ORM e identificar N+1, filtro mal indexado e join desnecessário
6. Defender, em discussão técnica, por que um problema é de modelagem e não de infraestrutura

> **Laravel**
> Eloquent é uma **camada de conveniência, não de conhecimento**. Se você não sabe ler o SQL que ele gera, você não está programando — está torcendo.
> Use `->toSql()`, `DB::listen()`, Telescope e Debugbar para **ver** o que sai. Todo dia.

---

## 1.2 Design de APIs 🎯

Uma boa API não é apenas um endpoint que responde JSON. Ela precisa ser compreensível, consistente, segura e evolutiva.

### 📚 O que estudar

#### 1.2.1 REST 🎯

- [ ] Recursos e representações
- [ ] Verbos HTTP corretos e idempotência
- [ ] Status codes semânticos
- [ ] Versionamento de API
- [ ] HATEOAS básico — opcional, para entender REST estrito

#### 1.2.2 Contrato de API 🎯

- [ ] Estrutura de payload consistente
- [ ] Paginação (cursor-based vs offset)
- [ ] Ordenação e filtros
- [ ] Erros padronizados com código, mensagem e contexto

#### 1.2.3 Autenticação e autorização 🎯

- [ ] Sessões vs tokens
- [ ] JWT — estrutura, assinatura, expiração
- [ ] OAuth2 — fluxos, escopos, refresh tokens
- [ ] RBAC, ABAC, policies, ownership rules

#### 1.2.4 Segurança de API 🧱

- [ ] Rate limiting
- [ ] CORS
- [ ] Validação rigorosa de input
- [ ] Sanitização de output
- [ ] OWASP API Security Top 10

#### 1.2.5 Documentação 🧱

- [ ] OpenAPI/Swagger
- [ ] Exemplos reais de request e response
- [ ] Contrato explícito para consumidores

### 🎯 O que dominar na prática

- [ ] Diferenciar autenticação de autorização na prática
- [ ] Projetar endpoints previsíveis e sem surpresas
- [ ] Evitar quebra de contrato ao evoluir uma API
- [ ] Tratar erros de forma útil para o cliente e para observabilidade
- [ ] Construir APIs seguras por padrão, não por camada adicional

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Cliente recebe 200 com erro dentro do body
- [ ] Endpoint que faz coisas diferentes dependendo do payload
- [ ] Token JWT sem expiração ou sem rotação
- [ ] Endpoint que aceita qualquer input sem validação
- [ ] Resposta de erro que expõe stack trace ou detalhe interno
- [ ] API que quebra consumidores ao adicionar campo obrigatório
- [ ] Endpoint GET que tem efeito colateral
- [ ] Autorização feita só na camada de rota, sem verificar ownership

### ⚠️ Armadilhas comuns

- [ ] Usar POST para tudo porque "é mais simples"
- [ ] Retornar 200 para erros de negócio sem código de erro claro
- [ ] Não versionar a API e quebrar consumidores silenciosamente
- [ ] Confundir autenticação com autorização
- [ ] Não validar input no servidor por confiar na validação do frontend
- [ ] Expor IDs sequenciais que permitem IDOR

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| REST e design | REST API Design Rulebook — Masse | Cap. 1–4 | — |
| OAuth2 | OAuth 2 in Action — Richer & Sanso | Cap. 1–6 | — |
| JWT | RFC 7519 + jwt.io | Especificação completa | — |
| Segurança de API | OWASP API Security Top 10 | Lista completa | — |
| Documentação | Especificação OpenAPI 3.0 | openapi.org | — |

### 🧪 No laboratório

```txt
/laboratorio/apis/autenticacao
  - implementa JWT do zero apenas como exercício didático (em produção, usar biblioteca madura)
  - adiciona refresh token com rotação
  - testa expiração e rejeição de token inválido

/laboratorio/apis/autorizacao
  - implementa RBAC com roles e permissions
  - implementa ownership rule (usuário só acessa próprio recurso)
  - testa IDOR propositalmente e corrige

/laboratorio/apis/contratos
  - versiona uma API (v1 para v2) sem quebrar consumidor v1
  - documenta com OpenAPI e valida contrato
  - testa paginação cursor-based vs offset em tabela grande
```

### ✅ Critério de saída

Você concluiu **1.2** quando consegue, sem consultar material:

1. Projetar um conjunto de endpoints REST para um domínio novo com verbos, status codes e payload corretos
2. Implementar JWT com expiração, refresh e rotação de token
3. Construir uma camada de autorização que verifica ownership, não só autenticação
4. Versionar uma API sem quebrar consumidores existentes
5. Identificar pelo menos 5 vulnerabilidades do OWASP API Top 10 em código real

> **Laravel**
> Form Requests com validação explícita são mais seguros que validar no controller. Policies aplicadas via `authorize()` são mais seguras que `if` espalhado no código. O framework oferece as ferramentas — a decisão de usá-las corretamente é sua.

---

## 1.3 Cache 🧱

Cache não é um turbo mágico. É uma troca: menos latência e menos carga em troca de complexidade, invalidação e risco de inconsistência.

### 📚 O que estudar

#### 1.3.1 Estratégias de cache 🧱

- [ ] Cache-aside (lazy loading)
- [ ] Read-through
- [ ] Write-through
- [ ] Write-behind (write-back)

#### 1.3.2 TTL e invalidação 🧱

- [ ] Expiração por tempo (TTL)
- [ ] Invalidação por evento
- [ ] Cache tags e invalidação seletiva
- [ ] Cache warming

#### 1.3.3 Cache distribuído 🔬

- [ ] Concorrência e race conditions no cache
- [ ] Cache stampede e como prevenir
- [ ] Consistency lag entre cache e banco
- [ ] Particionamento de cache

#### 1.3.4 Redis além do básico 🔬

- [ ] Sorted sets, hashes, lists, sets
- [ ] Pub/sub
- [ ] Lua scripts
- [ ] Persistência: RDB vs AOF
- [ ] Eviction policies

### 🎯 O que dominar na prática

- [ ] Saber quando **não** usar cache
- [ ] Evitar cachear dados sensíveis incorretamente
- [ ] Entender o impacto de chave mal desenhada
- [ ] Lidar com invalidação como problema de domínio, não de conveniência
- [ ] Diagnosticar cache hit/miss com ferramentas reais

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Cache miss em cascata derrubando o banco (stampede)
- [ ] Dado desatualizado servido por horas após atualização
- [ ] Chave de cache colidente entre tenants ou usuários
- [ ] Redis consumindo memória sem eviction policy definida
- [ ] Worker e web servindo versões diferentes do mesmo dado
- [ ] Cache invalidado com `flush()` inteiro em vez de seletivamente

### ⚠️ Armadilhas comuns

- [ ] Cachear resultado de query sem pensar na invalidação
- [ ] Usar TTL longo em dado que muda com frequência
- [ ] Não proteger contra stampede com lock
- [ ] Cachear dado sensível sem criptografia
- [ ] Não monitorar hit rate — cache inútil que só consome memória
- [ ] Invalidar `Cache::flush()` em produção para "resolver rápido"

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Estratégias e consistência | DDIA — Kleppmann | Cap. 5 (parcial) | — |
| Redis internals | Redis in Action — Carlson | Cap. 1–3, 4, 6 | — |
| Cache distribuído | DDIA — Kleppmann | Cap. 9 | — |

### 🧪 No laboratório

```txt
/laboratorio/cache/estrategias
  - implementa cache-aside do zero sem helper do framework
  - implementa write-through e compara comportamento
  - mede diferença de latência com e sem cache

/laboratorio/cache/invalidacao
  - invalida por TTL e observa o que acontece no banco
  - invalida por evento com model observer no Laravel
  - implementa cache tags e invalida grupo de chaves

/laboratorio/cache/falhas
  - para o Redis com docker stop e observa comportamento da app
  - força stampede removendo cache e disparando requisições simultâneas
  - implementa lock para prevenir stampede e valida

/laboratorio/cache/redis
  - usa sorted set para ranking em tempo real
  - implementa pub/sub entre dois processos
  - compara RDB vs AOF reiniciando Redis após dados escritos
```

### ✅ Critério de saída

Você concluiu **1.3** quando consegue, sem consultar material:

1. Escolher a estratégia de cache correta para um cenário dado e justificar
2. Implementar invalidação por evento quando um modelo é atualizado
3. Prevenir cache stampede com lock no laboratório
4. Diagnosticar cache hit/miss com `redis-cli monitor` e Laravel Telescope
5. Explicar o que acontece com o sistema quando o Redis reinicia sem persistência

> **Laravel**
> Não basta usar `Cache::remember()`. Entenda o que acontece quando o dado muda, quando o Redis reinicia, quando o cache expira sob pico e quando duas requisições competem para recalcular o mesmo valor.
>
> **Horizon:** entenda o que ocorre quando um worker morre no meio de uma job, quando o Redis perde persistência e quando `timeout`, `retry_after` e `tries` entram em conflito.

---

## 1.4 Filas e Processamento Assíncrono 🧱

Filas existem para desacoplar, absorver carga, isolar falhas e permitir processamento fora do caminho crítico da requisição.

### 📚 O que estudar

#### 1.4.1 Por que filas existem 🧱

- [ ] Throughput e absorção de pico
- [ ] Isolamento de falha
- [ ] Desacoplamento entre produtor e consumidor
- [ ] Processamento fora do caminho crítico

#### 1.4.2 Modelos de entrega 🧱

- [ ] At-most-once (pode perder)
- [ ] At-least-once (pode duplicar)
- [ ] Exactly-once (tentativa — custo alto)

#### 1.4.3 Retry e backoff 🧱

- [ ] Retentativas automáticas
- [ ] Backoff exponencial
- [ ] Jitter para evitar retry storm
- [ ] Limite de tentativas

#### 1.4.4 Dead letter queues 🧱

- [ ] Quando e por que usar
- [ ] Como inspecionar mensagens mortas
- [ ] Estratégias de remediação

#### 1.4.5 Idempotência 🧱

- [ ] Jobs duplicadas — o que acontece?
- [ ] Deduplicação por chave
- [ ] Efeitos colaterais e como evitá-los

#### 1.4.6 Timeout e visibilidade 🔬

- [ ] Workers que morrem no meio da job
- [ ] Jobs presas (visibility timeout)
- [ ] Poison messages

### 🎯 O que dominar na prática

- [ ] Projetar jobs idempotentes por padrão
- [ ] Distinguir falha transitória de falha permanente
- [ ] Evitar reprocessamento destrutivo
- [ ] Saber quando o problema pede fila e quando pede tarefa síncrona bem feita
- [ ] Monitorar filas com profundidade, latência e taxa de erro

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Job que falha silenciosamente sem DLQ configurada
- [ ] Worker que morre e job fica presa invisível
- [ ] Job que dispara email duas vezes por falta de idempotência
- [ ] Fila crescendo sem consumidor ativo — ninguém percebe
- [ ] Retry infinito consumindo recursos por job com erro permanente
- [ ] Job que abre transação longa dentro de trabalho assíncrono

### ⚠️ Armadilhas comuns

- [ ] Não configurar `tries` e `retry_after` — job retenta para sempre
- [ ] Não configurar DLQ — jobs falhas somem silenciosamente
- [ ] Job não idempotente que cobra cliente duas vezes
- [ ] Processar dentro de transação de banco no worker sem timeout
- [ ] Não monitorar profundidade da fila — descobre problema pelo usuário
- [ ] Usar `sync` driver em produção por "facilidade"

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Modelos de entrega e idempotência | DDIA — Kleppmann | Cap. 11 | — |
| Redis como broker | Redis in Action — Carlson | Cap. 6 | — |

### 🧪 No laboratório

```txt
/laboratorio/filas/basico
  - job simples com retry configurado
  - configura DLQ e força job a falhar até ir para lá
  - inspeciona DLQ e reprocessa manualmente

/laboratorio/filas/idempotencia
  - job que envia email: dispara duas vezes, valida que email sai uma vez
  - implementa deduplicação por chave única
  - testa com Redis e banco como mecanismo de deduplicação

/laboratorio/filas/falhas
  - mata o worker com kill -9 no meio de uma job
  - observa o que acontece com a mensagem
  - configura visibility timeout e valida comportamento
```

### ✅ Critério de saída

Você concluiu **1.4** quando consegue, sem consultar material:

1. Projetar uma job idempotente que pode ser executada duas vezes sem efeito duplicado
2. Configurar retry, backoff, DLQ e timeout corretamente no Laravel
3. Diagnosticar uma fila parada — worker morto, job presa, DLQ cheia
4. Explicar a diferença entre at-most-once e at-least-once com exemplo prático
5. Saber quando usar fila e quando a tarefa síncrona é a resposta certa

---

## 1.5 Testes 🎯

Testes não servem para aumentar cobertura. Servem para **reduzir risco de mudança**.

### 📚 O que estudar

#### 1.5.1 Pirâmide de testes 🎯

- [ ] Unitário — o que pertence aqui, o que não pertence
- [ ] Integração — banco, cache, fila no teste real
- [ ] Contrato — garantir que produtor e consumidor concordam
- [ ] End-to-end — quando vale o custo

#### 1.5.2 Test doubles 🎯

- [ ] Mock — substitui dependência e verifica interação
- [ ] Stub — retorna valor fixo
- [ ] Fake — implementação simplificada real
- [ ] Spy — observa chamadas sem substituir comportamento

#### 1.5.3 Testes de contrato 🧱

- [ ] Consumer-driven contracts (Pact)
- [ ] Garantir integração sem subir todos os serviços

#### 1.5.4 Testes de mutação 🔬

- [ ] O que é mutation testing
- [ ] Por que cobertura de linha não é suficiente
- [ ] Infection (PHP) na prática

#### 1.5.5 Estratégia de testes 🧱

- [ ] O que vale testar — comportamento, não implementação
- [ ] Custo de manutenção da suíte
- [ ] Quando deletar teste

### 🎯 O que dominar na prática

- [ ] Escrever testes que falhem pelo motivo certo
- [ ] Evitar excesso de mock que isola o teste da realidade
- [ ] Testar comportamento importante, não implementação acidental
- [ ] Manter a suíte útil sem torná-la lenta e frágil
- [ ] Usar Pest com expressividade — não só PHPUnit com sintaxe diferente

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Teste que passa mesmo com bug — mutation score baixo
- [ ] Teste frágil que quebra por mudança interna sem mudança de comportamento
- [ ] Suite lenta porque testa via HTTP quando poderia testar unitário
- [ ] Mock em excesso — teste que não testa nada real
- [ ] Teste que só funciona em ordem específica

### ⚠️ Armadilhas comuns

- [ ] Perseguir 100% de cobertura sem medir qualidade dos testes
- [ ] Mockar tudo — teste passa, produção quebra
- [ ] Não testar o caminho de erro — só happy path
- [ ] Testes E2E para tudo — suite lenta que ninguém roda
- [ ] Testar implementação interna — teste quebra em refatoração sem bug

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Estratégia e anatomia | Unit Testing — Khorikov | Cap. 1–4 | — |
| Test doubles | Unit Testing — Khorikov | Cap. 5–8 | — |
| TDD e integração | Growing Object-Oriented Software — Freeman & Pryce | Cap. 1–4 | — |
| Mutation testing | Documentação Infection PHP | infection.github.io | — |

### 🧪 No laboratório

```txt
/laboratorio/testes/piramide
  - implementa a mesma feature com teste unitário, integração e e2e
  - compara velocidade, manutenção e confiança de cada nível

/laboratorio/testes/doubles
  - implementa mesmo cenário com mock, stub e fake
  - identifica onde cada um ajuda e onde prejudica
  - usa Mockery e compara com fake manual

/laboratorio/testes/mutacao
  - roda Infection em suite existente
  - analisa mutantes que sobreviveram
  - escreve testes que matam os mutantes relevantes
```

### ✅ Critério de saída

Você concluiu **1.5** quando consegue, sem consultar material:

1. Escolher o nível correto da pirâmide para cada cenário e justificar
2. Implementar fake de repositório sem mockar — e explicar por que é melhor
3. Rodar Infection e interpretar o relatório de mutation score
4. Identificar em um PR quando mock excessivo está isolando o teste da realidade
5. Escrever teste que falha pelo motivo certo — não por coincidência

---

## 1.6 Observabilidade — Fundamentos 🧱

Todo sistema em produção precisa ser observável. Sem isso, você só descobre que algo quebrou quando o usuário avisa.

> **⚖️ Escalonamento interno desta seção**
>
> Nem todo item aqui tem a mesma urgência. Se você está começando, ataque nessa ordem:
>
> **🎯 Obrigatório desde o primeiro projeto:**
> - Logs estruturados em JSON com campos obrigatórios
> - Correlation IDs propagados entre requisição, job e log
> - O que não logar (senhas, tokens, PII)
>
> **🧱 Obrigatório antes de colocar qualquer sistema em produção:**
> - Métricas RED em endpoints
> - Métricas USE em workers
> - Alertas por sintoma, não por causa
>
> **🔬 Profundidade gradual — pode amadurecer ao longo do tempo:**
> - Distributed tracing completo com OpenTelemetry
> - Jaeger, spans, propagação de contexto entre serviços

### 📚 O que estudar

#### 1.6.1 Os três pilares 🎯

- [ ] Logs — o que aconteceu
- [ ] Métricas — como está o sistema agora
- [ ] Traces — como foi o caminho de uma requisição

#### 1.6.2 Logs estruturados 🎯

- [ ] JSON como formato padrão
- [ ] Níveis de severidade (DEBUG, INFO, WARNING, ERROR, CRITICAL)
- [ ] Campos obrigatórios: `request_id`, `trace_id`, `user_id`, `tenant_id`
- [ ] O que não logar (senha, token, dado pessoal)

#### 1.6.3 Métricas básicas 🧱

- [ ] RED: Rate, Errors, Duration
- [ ] USE: Utilization, Saturation, Errors
- [ ] Diferença entre métrica de sintoma e métrica de causa

#### 1.6.4 Correlation IDs 🎯

- [ ] Propagar contexto entre requisição, job, banco e dependência externa
- [ ] Gerar e repassar `X-Request-Id` em toda chamada
- [ ] Incluir em todos os logs do ciclo de vida

#### 1.6.5 Tracing básico 🔬

- [ ] O que é um span e um trace
- [ ] Caminho de uma requisição de ponta a ponta
- [ ] Onde instrumentar primeiro

### 🎯 O que dominar na prática

- [ ] Conseguir reconstruir um incidente apenas por dados de observabilidade
- [ ] Produzir logs úteis sem vazar informação sensível
- [ ] Saber o que medir por serviço
- [ ] Diferenciar sintoma de causa
- [ ] Usar Laravel Telescope + logs estruturados juntos

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Log sem `request_id` — impossível rastrear requisição específica
- [ ] Log com senha ou token no campo de contexto
- [ ] Erro 500 sem stack trace estruturado
- [ ] Alerta disparando mas ninguém sabe o que fazer — falta runbook
- [ ] Métrica de CPU alta mas sem saber qual request causa

### ⚠️ Armadilhas comuns

- [ ] Logar string concatenada em vez de JSON com campos
- [ ] Não propagar correlation ID entre jobs e requisições
- [ ] Alertar em causa (CPU > 80%) em vez de sintoma (latência p99 > 2s)
- [ ] Logar dados sensíveis no campo `context` por conveniência
- [ ] Não versionar dashboards — mudança quebra alerta silenciosamente

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Observabilidade como disciplina | Observability Engineering — Majors et al. | Cap. 1–4 | — |
| Logs e métricas | The Art of Monitoring — Turnbull | Cap. 4–6 | — |
| RED e USE | SRE Book — Google | Cap. 6 | — |
| Tracing básico | Documentação OpenTelemetry | opentelemetry.io/docs/instrumentation/php | — |

### 🧪 No laboratório

```txt
/laboratorio/observabilidade/logs
  - configura Monolog para saída JSON com campos obrigatórios
  - propaga X-Request-Id do middleware até o log da job
  - valida que nenhum dado sensível aparece no log

/laboratorio/observabilidade/metricas
  - implementa RED num endpoint simples
  - implementa USE num worker
  - diferencia métrica de sintoma de métrica de causa

/laboratorio/observabilidade/tracing
  - sobe Jaeger no Docker
  - instrumenta app Laravel com OpenTelemetry
  - vê trace completo: requisição → banco → cache → job
```

### ✅ Critério de saída

Você concluiu **1.6** quando consegue, sem consultar material:

1. Dado um `request_id`, rastrear tudo que aconteceu — requisição, banco, cache, job — só pelos logs
2. Configurar logs estruturados em JSON com campos obrigatórios no Laravel
3. Definir métricas RED para um endpoint e USE para um worker
4. Explicar a diferença entre alertar em sintoma vs causa com exemplo concreto
5. Propagar correlation ID entre middleware, job e log de forma automática

---

## 1.7 Segurança 🧱

Segurança não é um módulo isolado. É uma disciplina transversal que começa no design e continua em produção.

### 📚 O que estudar

#### 1.7.1 OWASP Top 10 🎯

- [ ] SQL Injection
- [ ] XSS (Cross-Site Scripting)
- [ ] CSRF (Cross-Site Request Forgery)
- [ ] IDOR (Insecure Direct Object Reference)
- [ ] Broken Access Control
- [ ] SSRF (Server-Side Request Forgery)
- [ ] Mass Assignment
- [ ] Security Misconfiguration

#### 1.7.2 Gestão de secrets 🎯

- [ ] Variáveis de ambiente
- [ ] Vaults (HashiCorp Vault, AWS Secrets Manager)
- [ ] Rotação de credenciais
- [ ] O que nunca vai em código ou log

#### 1.7.3 Hashing de senhas 🎯

- [ ] bcrypt e custo computacional
- [ ] Argon2 — quando preferir
- [ ] Por que MD5 e SHA1 são insuficientes para senha

#### 1.7.4 TLS e comunicação segura 🧱

- [ ] Certificados e cadeia de confiança
- [ ] Handshake TLS
- [ ] mTLS para comunicação interna entre serviços

#### 1.7.5 Segurança em banco de dados 🧱

- [ ] Princípio do menor privilégio para usuários de banco
- [ ] Criptografia em repouso e em trânsito
- [ ] Auditoria e logs de acesso

#### 1.7.6 Princípio do menor privilégio 🧱

- [ ] Usuários de banco com permissão mínima
- [ ] Serviços sem acesso a recursos que não precisam
- [ ] Infraestrutura com IAM restritivo

### 🎯 O que dominar na prática

- [ ] Proteger rotas por política real, não só por "está autenticado"
- [ ] Saber onde o framework ajuda e onde ele não te salva
- [ ] Tratar secret como secret — nunca em código, nunca em log
- [ ] Reduzir superfície de ataque desde o design
- [ ] Reproduzir e corrigir vulnerabilidades no laboratório

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Rota protegida por autenticação mas sem verificação de ownership (IDOR)
- [ ] Credencial de banco no `.env` commitado no repositório
- [ ] API que aceita mass assignment sem `$fillable` definido
- [ ] Resposta de erro que expõe nome de tabela ou coluna
- [ ] Token sem expiração ou sem revogação possível
- [ ] Log com senha em texto claro no campo `data`

### ⚠️ Armadilhas comuns

- [ ] Confiar só no middleware de autenticação sem policy de autorização
- [ ] Usar `$guarded = []` por conveniência — tudo vira fillable
- [ ] Commitar `.env` com credenciais reais "só por um momento"
- [ ] Não renovar secrets após rotação de chave
- [ ] Usar MD5 para hash de senha por ser "mais rápido"

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| OWASP Top 10 | owasp.org | Lista completa | — |
| Segurança web aprofundada | The Web Application Hacker's Handbook | Cap. 2–6 | — |
| Criptografia aplicada | Serious Cryptography — Aumasson | Cap. 1–4, 11 | — |
| Hashing de senhas | Documentação PHP password_hash | php.net/password-hash | — |
| Database security | — | — | [HN-DB] Database Security |
| Homomorphic Encryption (nicho avançado) | — | — | [HN-DB] Homomorphic Encryption |

### 🧪 No laboratório

```txt
/laboratorio/seguranca/owasp
  - reproduz SQL injection e corrige com prepared statements
  - reproduz XSS armazenado e corrige com escaping
  - reproduz IDOR (acessar recurso de outro usuário) e corrige com policy
  - reproduz mass assignment e corrige com $fillable

/laboratorio/seguranca/secrets
  - configura variáveis de ambiente com docker-compose
  - testa acesso a secret via HashiCorp Vault local
  - valida que nenhum secret aparece em log ou resposta de API

/laboratorio/seguranca/hashing
  - compara tempo de bcrypt com custo 10 vs 14
  - compara com MD5 e mede diferença de custo
  - implementa fluxo completo de reset de senha com hash
```

### ✅ Critério de saída

Você concluiu **1.7** quando consegue, sem consultar material:

1. Reproduzir e corrigir SQL injection, XSS e IDOR no laboratório
2. Explicar a diferença entre autenticação e autorização com exemplo de falha real
3. Configurar bcrypt com custo adequado e explicar por que MD5 é insuficiente
4. Identificar em um PR ao menos 3 vulnerabilidades de segurança antes do merge
5. Garantir que nenhum secret está em código, log ou variável de resposta

> **Laravel**
> Mass assignment é um vetor clássico. Entenda como `$fillable` e `$guarded` funcionam e por que usar Form Requests com validação explícita é mais seguro. Framework ajuda, não corrige decisão ruim de design.

---

## 1.8 Rede e Protocolo 🔬

Todo engenheiro backend chega num incidente onde o problema está na rede. Entender o que acontece entre o cliente e o servidor não é conhecimento avançado — é base.

### 📚 O que estudar

#### 1.8.1 Modelo e fundamentos 🧱

- [ ] OSI Model e onde a aplicação encaixa
- [ ] Building blocks do TCP/IP
- [ ] Roteamento — como um pacote chega até o destino

#### 1.8.2 DNS 🧱

- [ ] Resolução recursiva e autoritativa
- [ ] TTL e propagação
- [ ] Tipos de registro: A, CNAME, MX, TXT, NS
- [ ] Ferramentas: dig, nslookup

#### 1.8.3 TCP e UDP 🧱

- [ ] Three-way handshake
- [ ] Keep-alive e connection reuse
- [ ] Fluxo, controle de congestão, window scaling
- [ ] UDP — quando faz sentido
- [ ] Como escolher entre TCP e UDP no backend

#### 1.8.4 HTTP em todas as versões 🧱

- [ ] HTTP/1.1 — headers importantes, keep-alive, proxies
- [ ] HTTP/2 — multiplexing, HPACK e por que server push foi abandonado na prática
- [ ] HTTP/3 sobre QUIC — head-of-line blocking resolvido

#### 1.8.5 TLS e HTTPS 🧱

- [ ] Handshake TLS 1.2 e TLS 1.3
- [ ] QUIC e 0-RTT — ganhos e riscos
- [ ] Certificados e cadeia de confiança
- [ ] Onde TLS termina (e onde a requisição viaja descriptografada)
- [ ] mTLS para comunicação interna

#### 1.8.6 Load balancers 🔬

- [ ] O que acontece entre o DNS e o processo da aplicação
- [ ] Health checks
- [ ] Sticky sessions e trade-offs
- [ ] Layer 4 vs Layer 7

#### 1.8.7 Diagnóstico de rede 🔬

- [ ] `curl -v` para ver handshake, headers e resposta completa
- [ ] `dig` para inspecionar DNS
- [ ] `traceroute` para rastrear caminho de rede
- [ ] Wireshark — inspeção de tráfego em detalhe
- [ ] tcpdump — captura em servidor sem GUI
- [ ] Timeout de conexão vs timeout de leitura

### 🎯 O que dominar na prática

- [ ] Saber o que acontece entre uma requisição HTTP sair do cliente e chegar no processo PHP
- [ ] Distinguir timeout de conexão de timeout de leitura
- [ ] Usar curl, dig, tcpdump e Wireshark para diagnosticar sem depender de ferramentas externas
- [ ] Entender onde TLS termina e onde a requisição viaja descriptografada
- [ ] Escolher entre TCP e UDP com argumento técnico
- [ ] Identificar quando HTTP/2 ou HTTP/3 traz ganho real e quando é irrelevante

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Deploy feito mas usuário ainda vê versão antiga — TTL de DNS alto
- [ ] Timeout em chamada externa sem saber se é conexão ou leitura
- [ ] Certificado expirado descoberto pelo usuário, não pelo monitoramento
- [ ] Requisição chega com IP de load balancer em vez do IP real do cliente
- [ ] Sticky session quebrando após reinício do servidor
- [ ] Latência alta causada por handshake TLS repetido (sem keep-alive)

### ⚠️ Armadilhas comuns

- [ ] Não configurar timeout em chamadas HTTP externas — processo trava
- [ ] Confundir TTL de DNS com TTL de cache HTTP
- [ ] Não monitorar expiração de certificado TLS
- [ ] Não configurar `X-Forwarded-For` — perder IP real do cliente nos logs
- [ ] Usar HTTP em comunicação interna achando que "é rede privada"
- [ ] Ignorar HTTP/2 em API com muitas chamadas pequenas por request

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| OSI e TCP/IP | — | — | [HN-NET] OSI Model + TCP/IP building blocks ⭐ |
| IP, TCP, UDP — referência acessível | Redes de Computadores — Kurose & Ross (Top-Down) | Cap. 1, 2, 3 | [HN-NET] IP + TCP + UDP ⭐ |
| IP, TCP, UDP — referência completa | Redes de Computadores — Tanenbaum 6ª ed. | Cap. 1, 3, 4, 6 | — |
| DNS | DNS and BIND — Albitz & Liu | Cap. 1–4 | [HN-NET] How DNS works |
| Roteamento | — | — | [HN-NET] How Routing Works |
| Performance impact TCP/IP | — | — | [HN-NET] Performance impact of TCP/IP ⭐ |
| Protocolo certo para o backend | — | — | [HN-NET] Protocol selection + Better TCP/UDP Backends |
| HTTP/1.1 | HTTP: The Definitive Guide — Gourley | Cap. 1–4, 7, 14 | [HN-BE] HTTP/1.1 |
| HTTP/2 e HTTP/3 | — | — | [HN-BE] HTTP/2 + HTTP/3 ⭐ |
| TLS 1.2 e 1.3 | Serious Cryptography — Aumasson | Cap. 11 | [HN-BE] TLS 1.2 + TLS 1.3 ⭐ |
| QUIC e 0-RTT | — | — | [HN-BE] QUIC 0RTT ⭐ |
| Captura e análise de tráfego | Análise de Pacotes na Prática — Sanders | Cap. 1–4, 7 | [HN-NET] Wireshark ⭐ |
| tcpdump | — | — | [HN-NET] TCPDUMP ⭐ |
| Networking com Docker | — | — | [HN-NET] Networking with Docker |

⭐ = vídeo é fonte primária

### 🧪 No laboratório

```txt
/laboratorio/rede/dns
  - usa dig para inspecionar registros A, CNAME, MX, TXT de domínios reais
  - simula resolução com TTL baixo e observa propagação
  - rastreia cadeia de resolução recursiva

/laboratorio/rede/tls
  - sobe servidor Nginx com certificado self-signed
  - inspeciona handshake com openssl s_client
  - valida cadeia de confiança e data de expiração
  - compara handshake TLS 1.2 vs TLS 1.3 com Wireshark

/laboratorio/rede/http
  - usa curl -v para ver handshake TCP, headers e corpo completo
  - testa keep-alive e conexão persistente
  - configura proxy reverso Nginx e observa headers adicionados
  - testa HTTP/2 multiplexing e compara com HTTP/1.1

/laboratorio/rede/servers
  - implementa servidor TCP em Node.js seguindo [HN-NET]
  - implementa servidor TCP em C seguindo [HN-NET]
  - implementa servidor UDP simples e compara com TCP

/laboratorio/rede/wireshark
  - captura handshake TCP com tcpdump
  - analisa pacotes no Wireshark
  - identifica retransmissão, slow start, window scaling

/laboratorio/rede/docker
  - sobe 3 containers em redes diferentes
  - testa comunicação entre bridges
  - configura rede customizada e observa com inspect
```

### ✅ Critério de saída

Você concluiu **1.8** quando consegue, sem consultar material:

1. Usar `dig` para diagnosticar problema de DNS e explicar o resultado
2. Usar `curl -v` para rastrear handshake, headers e tempo de resposta
3. Explicar o caminho completo de uma requisição HTTPS desde o DNS até o processo PHP
4. Distinguir timeout de conexão de timeout de leitura e saber o que cada um indica
5. Identificar onde TLS termina no seu stack e onde a comunicação viaja sem criptografia
6. Justificar escolha entre HTTP/1.1, HTTP/2 e HTTP/3 para um cenário específico
7. Capturar tráfego com tcpdump e analisar com Wireshark

---

## 1.9 Sistema Operacional e Runtime 🔬

Todo backend roda em cima de um SO. Entender o que acontece no kernel quando seu código faz I/O, cria uma thread ou abre um socket é a diferença entre otimizar no escuro e otimizar com consciência.

### 📚 O que estudar

#### 1.9.1 Fundamentos do SO 🧱

- [ ] Papel do kernel
- [ ] User space vs kernel space
- [ ] System calls e seu custo
- [ ] Como a aplicação roda dentro do SO

#### 1.9.2 CPU e execução 🔬

- [ ] Arquitetura de CPU e caches (L1, L2, L3)
- [ ] Como o CPU executa processos
- [ ] Context switch — custo e quando acontece
- [ ] Escalonamento de processos

#### 1.9.3 Processos e threads 🧱

- [ ] Processo vs thread — isolamento, custo, compartilhamento de memória
- [ ] Fork, exec
- [ ] PHP-FPM por processo, Node.js single-thread + event loop
- [ ] Por que PHP tradicional não é "async" como Node

#### 1.9.4 Memória virtual 🔬

- [ ] Paginação e endereçamento virtual
- [ ] Stack vs heap
- [ ] OOM killer no Linux — quando e por que mata seu processo
- [ ] Memory leaks em processos de longa duração

#### 1.9.5 I/O e async 🔬

- [ ] Blocking I/O vs non-blocking I/O
- [ ] `select`, `poll`, `epoll` (Linux)
- [ ] Async I/O no Linux
- [ ] Socket programming — a API do SO para rede

#### 1.9.6 Storage e file system 🔬

- [ ] Como o file system gerencia arquivos
- [ ] Buffering, flushing, fsync
- [ ] Impacto de I/O de disco em performance de backend

#### 1.9.7 Sinais e ciclo de vida 🧱

- [ ] `SIGTERM` vs `SIGKILL` — graceful shutdown
- [ ] Zombie processes
- [ ] PID 1 em containers — por que importa

### 🎯 O que dominar na prática

- [ ] Explicar o que PHP-FPM faz diferente de um servidor Node
- [ ] Entender por que `max_children` do FPM é um limite real
- [ ] Diagnosticar processo consumindo memória com `top`, `htop`, `ps`
- [ ] Fazer graceful shutdown de worker ao receber `SIGTERM`
- [ ] Entender o que acontece quando o kernel mata seu processo
- [ ] Rastrear system calls com `strace` e entender o custo delas
- [ ] Escrever aplicação mais eficiente sabendo como o SO funciona

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Worker morrendo e perdendo job no meio do processamento
- [ ] OOM kill silencioso sem log no processo
- [ ] PHP-FPM esgotando `max_children` e nova requisição travando
- [ ] Container reiniciando em loop por não tratar `SIGTERM`
- [ ] Zombie processes acumulando em container sem init adequado
- [ ] Aplicação lenta por excesso de system calls pequenas

### ⚠️ Armadilhas comuns

- [ ] Fazer trabalho pesado em processo web em vez de worker
- [ ] Ignorar `SIGTERM` e ser morto com `SIGKILL` no meio da operação
- [ ] Rodar daemon PHP sem gerenciar memória (leak acumulando)
- [ ] Usar `exit()` em worker sem finalizar conexões abertas
- [ ] Rodar container como PID 1 sem `tini` ou `dumb-init`
- [ ] Fazer `fsync` em cada operação de log e destruir performance

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Como o SO funciona | — | — | [HN-OS] How OS works ⭐ |
| Aplicação rodando dentro do SO | — | — | [HN-OS] Applications within the OS ⭐ |
| Custo de system calls | — | — | [HN-OS] Cost of system calls ⭐ |
| Papel do kernel | — | — | [HN-OS] Role of the kernel ⭐ |
| CPU Architecture e caches | — | — | [HN-OS] CPU Architecture and Caches ⭐ |
| Execução de processos no CPU | — | — | [HN-OS] CPU executes processes ⭐ |
| Virtual memory | — | — | [HN-OS] Virtual Memory ⭐ |
| Socket programming | — | — | [HN-OS] Socket Programming ⭐ |
| Storage e file system | — | — | [HN-OS] Storage and File System ⭐ |
| Threads e processos | — | — | [HN-BE] Thread, Process, async IO in linux |
| Como o Linux funciona — leitura prática | Como o Linux Funciona — Brian Ward | Cap. 1–5, 8, 10 | — |
| Aprofundamento teórico (opcional) | OSTEP — Arpaci-Dusseau (grátis) | Partes I e II | — |
| Aprofundamento teórico avançado (opcional) | Sistemas Operacionais Modernos — Tanenbaum | Cap. 1–4 | — |

⭐ = vídeo é fonte primária

> **OSTEP é gratuito:** ostep.org — use como complemento teórico quando quiser aprofundar além do vídeo.

### 🧪 No laboratório

```txt
/laboratorio/os/processos
  - script que faz fork e observa PIDs
  - mede tempo de criação de processo vs thread
  - simula zombie process e observa com ps

/laboratorio/os/io
  - cliente TCP que usa blocking I/O
  - cliente TCP que usa epoll/select
  - compara throughput em 1000 conexões

/laboratorio/os/memoria
  - script PHP com memory leak proposital
  - observa crescimento com top e /proc/<pid>/status
  - dispara OOM killer e verifica log do kernel (dmesg)

/laboratorio/os/sinais
  - worker Laravel que trata SIGTERM corretamente
  - mata com SIGKILL e observa job perdida
  - adiciona graceful shutdown e valida

/laboratorio/os/syscalls
  - roda app Laravel simples com strace
  - identifica syscalls mais frequentes
  - compara com e sem OPcache ativado

/laboratorio/os/socket
  - implementa servidor TCP usando socket() direto (sem framework)
  - comparação: blocking accept loop vs epoll
```

### ✅ Critério de saída

Você concluiu **1.9** quando consegue, sem consultar material:

1. Explicar o que é um context switch e por que ele é caro
2. Diferenciar PHP-FPM de um servidor Node em termos de concorrência
3. Implementar graceful shutdown em worker que trata `SIGTERM`
4. Diagnosticar processo consumindo memória com ferramentas Linux
5. Explicar o caminho de uma system call do código até o kernel e de volta
6. Medir impacto de cache de CPU em performance de código hot loop
7. Escrever um servidor TCP básico usando socket programming

---

## 🏗️ Fase 2 — Arquitetura e Sistemas Distribuídos

> Aqui você deixa de pensar apenas em código e passa a pensar em sistema. Os trade-offs ficam mais caros e as decisões erradas custam mais tempo para corrigir.

---

## 2.1 Leituras Fundamentais

Estas leituras não devem ser consumidas rapidamente. São referências para absorver aos poucos e conectar com prática real.

| Livro | Autor | Quando ler | Observação |
|---|---|---|---|
| **Designing Data-Intensive Applications** | Kleppmann | Começar na Fase 1, ler conforme o mapa abaixo | Não leia do início ao fim — use o mapa |
| **Domain-Driven Design Distilled** | Vernon | Fase 2, seção 2.6 | Cap. 1–8 (todos) |
| **Implementing Domain-Driven Design** | Vernon | Fase 2, seção 2.6 — após o Distilled | Cap. 1–5, 7 — versão aprofundada |
| **Domain-Driven Design in PHP** | Buenosvinos et al. | Fase 2, seção 2.6 — em paralelo com Vernon | Cap. 1–4, 6, 8 — ponte direta para a stack PHP |
| **Refactoring** | Fowler | Fase 2, seção 2.6 | Cap. 1–6 |
| **Clean Code** | Martin | Fase 2, seção 2.6 — com senso crítico | Cap. 1–10 (não virar dogma) |

### Mapa de leitura do DDIA por fase e seção

| Quando ler | Capítulo DDIA | Conteúdo |
|---|---|---|
| Fase 1 — 1.1 Banco | **Cap. 7** | Transactions: ACID, isolation levels, serializability |
| Fase 1 — 1.3 Cache | **Cap. 5** (parcial) | Replication lag como consistency lag |
| Fase 2 — 2.2 Integração | **Cap. 11** | Stream processing, message brokers, at-least-once |
| Fase 2 — 2.2 Integração | **Cap. 12** (parcial) | Derived data, integration entre sistemas |
| Fase 2 — 2.3 Consistência | **Cap. 8** | The trouble with distributed systems |
| Fase 2 — 2.3 Consistência | **Cap. 9** | Consistency and consensus |
| Fase 2 — 2.4 Escalabilidade | **Cap. 5** | Replication completo |
| Fase 2 — 2.4 Escalabilidade | **Cap. 6** | Partitioning completo |
| Fase 2 — 2.4 Escalabilidade | **Cap. 1–2** | Reliability + data models |
| Fase 3 — 3.7 Performance | **Cap. 3** | Storage engines, B-trees vs LSM-trees |

> **Como usar o DDIA**
> Leia o capítulo correspondente quando chegar na seção do roadmap. Após ter quebrado coisas no laboratório, cada capítulo faz muito mais sentido do que se lido linearmente do zero.

---

## 2.2 Integração e Comunicação entre Sistemas

Quando sistemas crescem, integração deixa de ser detalhe e passa a ser arquitetura.

### 📚 O que estudar

- [ ] **Backend communication design patterns** — request/response, pub/sub, push, polling, long polling, server-sent events
- [ ] **Síncrono vs assíncrono** — quando chamar diretamente e quando publicar evento
- [ ] **REST, gRPC, GraphQL, mensageria** — diferenças, trade-offs e casos de uso
- [ ] **WebSockets e WebRTC** — comunicação bidirecional, casos de uso reais
- [ ] **Comandos, eventos e consultas** — commands vs events vs notifications
- [ ] **Acoplamento temporal** — o custo invisível de dependências síncronas em cadeia
- [ ] **Contratos entre serviços** — compatibilidade retroativa, versionamento de schema
- [ ] **Message brokers** — Kafka (partições, offset, consumer groups, retenção), RabbitMQ (exchanges, bindings, ack)

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Communication design patterns | — | — | [HN-BE] Backend communication design patterns ⭐ |
| Protocolos de comunicação backend | — | — | [HN-BE] Communication protocols ⭐ |
| gRPC, WebRTC, WebSockets | — | — | [HN-BE] gRPC + WebRTC + WebSockets ⭐ |
| Message brokers e streams | DDIA — Kleppmann | Cap. 11 | — |
| Kafka em profundidade | Kafka: The Definitive Guide — Shapira | Cap. 1–6 | — |
| Padrões de integração | Enterprise Integration Patterns — Hohpe & Woolf | Cap. 1–3 | — |
| Event-driven architecture | Building Event-Driven Microservices — Bellemare | Cap. 1–5 | — |

⭐ = vídeo é fonte primária

### 🎯 O que dominar na prática

- [ ] Evitar acoplamento excessivo entre serviços
- [ ] Distinguir integração simples de coreografia caótica
- [ ] Manter contratos evolutivos sem quebra silenciosa
- [ ] Saber que "assíncrono" não significa "mais simples"
- [ ] Escolher entre REST, gRPC, WebSocket e mensageria com argumento

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Serviço A cai e derruba B, C e D em cascata por chamadas síncronas encadeadas
- [ ] Evento publicado como se fosse comando e produtor esperando resposta indireta
- [ ] Consumidor quebra quando produtor adiciona campo obrigatório
- [ ] Mensagens chegam fora de ordem porque a chave de particionamento foi mal escolhida
- [ ] Evento sem correlation ID, impossível rastrear fluxo distribuído
- [ ] RabbitMQ acumulando mensagens `unacked` por consumidor travado
- [ ] Kafka rebalanceando sem parar por heartbeat ou processamento mal configurado

### ⚠️ Armadilhas comuns

- [ ] Adotar Kafka "porque escala" sem entender partições, retenção e consumer groups
- [ ] Usar evento para tudo e criar pub/sub caótico
- [ ] Confundir command com event
- [ ] Não versionar contrato assíncrono
- [ ] Criar microserviço para problema que era boundary ruim dentro do monolito
- [ ] Usar WebSocket onde SSE ou polling resolveria com menos custo

### 🧪 No laboratório

```txt
/laboratorio/filas/kafka
  - sobe Kafka no Docker
  - produz e consome mensagens com consumer group
  - testa retenção, offset e reprocessamento

/laboratorio/filas/rabbitmq
  - exchanges: direct, topic, fanout
  - bindings e routing keys
  - DLQ na prática

/laboratorio/apis/grpc
  - implementa serviço gRPC simples
  - compara latência e tamanho de payload vs REST

/laboratorio/apis/websocket
  - implementa chat básico com WebSocket
  - testa reconnect e broadcasting
```

### ✅ Critério de saída

Você concluiu **2.2** quando consegue, sem consultar material:

1. Escolher REST, gRPC, WebSocket, SSE ou mensageria com trade-off explícito
2. Distinguir command, event e query em um domínio novo
3. Desenhar fluxo com Kafka definindo partição, chave e consumer group
4. Desenhar fluxo com RabbitMQ definindo exchange, routing key, ack e DLQ
5. Evoluir schema de evento sem quebrar consumidor antigo
6. Identificar acoplamento temporal em arquitetura existente

---

## 2.3 Consistência e Confiabilidade

Um dos maiores saltos de maturidade. A maioria dos engenheiros evita este tema até ser forçada por incidente.

### 📚 O que estudar

- [ ] **CAP e PACELC** — o que esses teoremas realmente dizem e o que não dizem
- [ ] **Consistência eventual** — onde ela aparece e como conviver com ela
- [ ] **Idempotência** — idempotency keys, deduplicação, design de endpoints e jobs idempotentes
- [ ] **Sagas** — orquestração vs coreografia, transações compensatórias
- [ ] **Outbox pattern** — evitar inconsistência entre banco e broker na mesma operação

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| CAP, consistência e consenso | DDIA — Kleppmann | Cap. 8 + Cap. 9 | — |
| Sagas | Microservices Patterns — Richardson | Cap. 4 | — |
| Outbox pattern | Microservices Patterns — Richardson | Cap. 3 | — |

### 🎯 O que dominar na prática

- [ ] Aceitar que sistemas distribuídos nem sempre serão instantaneamente consistentes
- [ ] Desenhar fluxos tolerantes a repetição
- [ ] Resolver conflito sem quebrar experiência do usuário
- [ ] Evitar processos críticos sem compensação clara

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Evento publicado mas transação de banco revertida
- [ ] Transação commitada mas broker caiu antes do publish
- [ ] Retry de pagamento cobrando duas vezes
- [ ] Job duplicada enviando email duas vezes
- [ ] Usuário escreve e lê dado antigo por causa de réplica com lag
- [ ] Saga travada sem timeout nem compensação
- [ ] Dashboard mostra divergência entre pedidos e pagamentos

### ⚠️ Armadilhas comuns

- [ ] Envolver `Http::post()` ou publish no broker dentro de transação achando que ficou atômico
- [ ] Tratar idempotency key como detalhe posterior
- [ ] Implementar saga sem estado, timeout e compensação
- [ ] Chamar at-least-once com consumidor idempotente de "exactly-once" sem explicar a nuance
- [ ] Achar que consistência eventual converge sozinha sem retry, reconciliation ou compensação

### 🧪 No laboratório

```txt
/laboratorio/banco/outbox
  - implementa outbox pattern do zero com Laravel
  - garante que evento só é publicado após commit no banco

/laboratorio/filas/idempotencia
  - processa o mesmo evento duas vezes
  - valida que efeito colateral acontece uma vez só
```

### ✅ Critério de saída

Você concluiu **2.3** quando consegue, sem consultar material:

1. Explicar CAP sem cair na simplificação de "escolha 2 de 3"
2. Implementar outbox com worker de publicação e deduplicação no consumidor
3. Projetar endpoint idempotente com `Idempotency-Key`
4. Desenhar uma saga com compensação e timeout
5. Identificar risco de evento fantasma, evento perdido ou dupla execução em código real

---

## 2.4 Escalabilidade e Particionamento

Escalar não é só adicionar máquina. É entender onde está o gargalo e qual custo cada estratégia traz.

### 📚 O que estudar

- [ ] **Escala vertical vs horizontal** — stateless services, sessão distribuída
- [ ] **Read replicas** — separar carga de leitura e escrita
- [ ] **Sharding** — por hash, range e directory; hot partitions
- [ ] **Balanceamento de carga** — algoritmos, sticky sessions, health checks
- [ ] **Rate limiting** — token bucket, leaky bucket, sliding window

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Replicação | DDIA — Kleppmann | Cap. 5 | [HN-DB] Database Replication ⭐ |
| Particionamento | DDIA — Kleppmann | Cap. 6 | [HN-DB] Database Partitioning ⭐ |
| Sharding | DDIA — Kleppmann | Cap. 6 | [HN-DB] Database Sharding ⭐ |
| Fundamentos | DDIA — Kleppmann | Cap. 1 | — |
| Rate limiting | System Design Interview — Xu | Cap. 4 | — |
| Casos de design | Alex Xu vol. 1 + 2 | Capítulos escolhidos | — |

⭐ = vídeo é fonte primária

### 🎯 O que dominar na prática

- [ ] Identificar gargalo real antes de escalar
- [ ] Entender quando o banco é o limite
- [ ] Reconhecer particionamento ruim antes que vire problema crônico
- [ ] Saber quando replicar, quando cachear e quando redesenhar

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Escalou aplicação horizontalmente e o banco ficou pior por excesso de conexão
- [ ] Usuário escreve e não vê o próprio dado por leitura em réplica atrasada
- [ ] Uma partição recebe quase todo o tráfego enquanto outras ficam ociosas
- [ ] Rate limit funciona em uma instância, mas falha no conjunto
- [ ] Load balancer manda tráfego para instância sem saúde real
- [ ] `COUNT(*)` em tabela grande vira gargalo operacional

### ⚠️ Armadilhas comuns

- [ ] Escalar horizontalmente sem medir se vertical resolveria com menos complexidade
- [ ] Adicionar read replica sem tratar read-your-writes
- [ ] Particionar cedo demais
- [ ] Escolher chave de sharding por conveniência e não por padrão de acesso
- [ ] Usar sticky session como arquitetura permanente
- [ ] Implementar rate limit em memória local com múltiplas instâncias

### 🧪 No laboratório

```txt
/laboratorio/banco/replicacao
  - sobe Postgres com primary e replica
  - mede replication lag sob carga
  - implementa roteamento de read/write
  - testa sticky read após escrita

/laboratorio/banco/sharding
  - particiona dados por hash e por range
  - simula hot partition
  - executa query scatter-gather e mede custo

/laboratorio/rate-limit/distribuido
  - implementa token bucket em Redis com Lua
  - compara com rate limit local em múltiplas instâncias
```

### ✅ Critério de saída

Você concluiu **2.4** quando consegue, sem consultar material:

1. Diagnosticar gargalo real antes de propor escala
2. Tornar serviço stateless removendo sessão em memória
3. Configurar read replica e explicar lag
4. Escolher chave de particionamento com argumento técnico
5. Implementar rate limiting distribuído
6. Dimensionar connection pool considerando limite do banco

---

## 2.5 Resiliência

Sistemas reais falham. Projetar para falha é parte do trabalho, não caso especial.

### 📚 O que estudar

- [ ] **Circuit breaker** — evitar cascata de falha
- [ ] **Bulkhead** — isolar falha de uma dependência das demais
- [ ] **Retry com backoff exponencial e jitter** — evitar retry storm
- [ ] **Timeouts** — em toda chamada externa, sem exceção
- [ ] **Fail fast** — falhar rápido é melhor que travar lento
- [ ] **Graceful degradation** — degradar com dignidade em vez de falhar em cascata

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Padrões de resiliência | Release It! — Nygard | Cap. 4 + Cap. 5 | — |
| Falhas em distribuídos | DDIA — Kleppmann | Cap. 8 | — |

### 🎯 O que dominar na prática

- [ ] Impedir que uma dependência derrube o sistema inteiro
- [ ] Evitar retry descontrolado que amplifica o problema
- [ ] Proteger recursos finitos (threads, conexões, memória)
- [ ] Testar cenários de falha, não só o happy path

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Cascata de falha entre serviços
- [ ] Retry storm aumentando tráfego quando dependência está degradada
- [ ] Timeout default longo segurando recurso por tempo demais
- [ ] Pool compartilhado fazendo dependência doente contaminar dependência saudável
- [ ] Usuário recebe erro total quando poderia receber resposta degradada
- [ ] Sistema "resiliente" sem métrica de circuit breaker, fallback ou timeout

### ⚠️ Armadilhas comuns

- [ ] Retry sem backoff e sem jitter
- [ ] Retry em erro 4xx
- [ ] Circuit breaker global em vez de por dependência
- [ ] Timeout alto para "dar tempo" e acabar travando o sistema
- [ ] Fallback genérico que esconde falha importante
- [ ] Achar que Kubernetes ou service mesh traz resiliência sozinho

### 🧪 No laboratório

```txt
/laboratorio/infra/resiliencia
  - implementa circuit breaker manualmente (sem biblioteca)
  - simula dependência instável com random failures
  - testa retry storm propositalmente e corrige com jitter
  - implementa bulkhead com connection pool separado
```

### ✅ Critério de saída

Você concluiu **2.5** quando consegue, sem consultar material:

1. Implementar circuit breaker com estados Closed, Open e Half-Open
2. Configurar retry com backoff, jitter e limite
3. Definir timeout de conexão e leitura para chamada externa
4. Isolar dependências com bulkhead
5. Projetar graceful degradation para endpoint real
6. Executar teste de falha controlada e documentar resultado

---

## 2.6 Design de Código e Documentação Técnica

Engenheiro forte não é só quem resolve bug difícil. É quem mantém o sistema compreensível ao longo do tempo.

### 📚 O que estudar

- [ ] **SOLID** — aplicado na prática, não decorado
- [ ] **Code smells** — long method, feature envy, shotgun surgery, god class
- [ ] **Baixo acoplamento e alta coesão**
- [ ] **Refatoração contínua**
- [ ] **ADRs** — documentar decisões com contexto, alternativas e consequências
- [ ] **RFCs internas** — propor mudanças significativas
- [ ] **Revisão de código** — o que revisar, como dar feedback construtivo

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Refatoração | Refactoring — Fowler | Cap. 1–3, 6–12 | — |
| Design de código | Clean Code — Martin | Cap. 1–10 (senso crítico) | — |
| DDD — introdução e modelagem | Domain-Driven Design Distilled — Vernon | Cap. 1–8 | — |
| DDD — aprofundamento | Implementing Domain-Driven Design — Vernon | Cap. 1–5, 7 | — |
| DDD — aplicado em PHP/Laravel | Domain-Driven Design in PHP — Buenosvinos et al. | Cap. 1–4, 6, 8 | — |
| Padrões de projeto em PHP | PHP 8 Objects, Patterns, and Practice — Zandstra | Cap. 4–9 | — |
| ADRs | Formato MADR | adr.github.io | — |

> **Alternativa mais visual para padrões de projeto:** Mergulho nos Padrões de Projeto (Refactoring Guru) — mais acessível que o Zandstra, bom ponto de entrada antes de aprofundar.

### 🎯 O que dominar na prática

- [ ] Reduzir complexidade ao longo do tempo, não aumentá-la
- [ ] Escrever código que outro engenheiro consiga evoluir
- [ ] Justificar decisões arquiteturais com contexto e consequências
- [ ] Separar opinião de problema real em code review

> Engenheiro sênior não convence pelo volume de opinião, mas pela clareza de raciocínio e pela qualidade das decisões registradas.

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Toda mudança simples exige alterar muitos arquivos
- [ ] Time evita mexer em parte do sistema porque ninguém entende
- [ ] Classe grande demais acumulando responsabilidades
- [ ] Teste quebra em refatoração sem mudança de comportamento
- [ ] Decisão arquitetural importante sem registro
- [ ] Review vira briga de estilo e não discussão de risco

### ⚠️ Armadilhas comuns

- [ ] Aplicar SOLID à força criando abstração sem cliente real
- [ ] Usar Clean Architecture em CRUD simples sem justificativa
- [ ] Refatorar sem rede de testes
- [ ] Criar repository que só repassa para ORM
- [ ] Escrever ADR para tudo e gerar ruído
- [ ] Não escrever ADR para decisão cara

### 🧪 No laboratório

```txt
/laboratorio/design/refactoring
  - pega código legado próprio ou público
  - identifica 5 code smells
  - aplica refatorações em commits pequenos
  - mantém testes passando a cada commit

/laboratorio/design/adrs
  - escreve ADR para escolha de Redis, estratégia de cache e outbox
  - registra contexto, alternativas e consequências

/laboratorio/design/ddd
  - modela bounded contexts de um domínio real
  - identifica ubiquitous language
  - distingue entity de value object
```

### ✅ Critério de saída

Você concluiu **2.6** quando consegue, sem consultar material:

1. Identificar code smells e propor refatoração adequada
2. Modelar bounded contexts e explicar limites
3. Escrever ADR útil para leitura daqui a 2 anos
4. Conduzir code review separando opinião de problema real
5. Defender quando Clean Architecture ajuda e quando é excesso

---

## 🚀 Fase 3 — Produção e Operação

> Construir é uma parte. Operar bem é outra. É aqui que boa parte da diferença de senioridade aparece.

> **📣 Produção não é exclusividade de big tech**
>
> "Operar em produção" não significa trabalhar em empresa com SRE dedicado. Produção começa no momento em que **um usuário real depende do sistema**. Isso inclui:
>
> - App de pequeno porte com 50 usuários ativos
> - SaaS inicial com 3 clientes pagantes
> - API interna usada por outra equipe
> - Sistema monolítico rodando em VPS
>
> Os conceitos desta fase valem para todos esses cenários. A diferença é de **escala**, não de **princípio**. Um monolito bem operado em uma VPS é mais maduro que um microserviço bagunçado em Kubernetes.

## 3.1 SLI, SLO e SLA

Sem critérios claros, "está bom" é opinião.

### 📚 O que estudar

- [ ] **SLI** — o que medir: disponibilidade, latência, taxa de erro, throughput
- [ ] **SLO** — definir metas realistas por serviço
- [ ] **Error budget** — usar como ferramenta de priorização
- [ ] **SLA** — compromisso externo, implicações comerciais

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| SLI, SLO, SLA | SRE Book — Google | Cap. 4 | sre.google/sre-book (grátis) |
| Implementação de SLOs | The Site Reliability Workbook — Google | Cap. 2 | — |

### 🎯 O que dominar na prática

- [ ] Medir o que realmente importa para o usuário
- [ ] Evitar metas arbitrárias sem base em dados
- [ ] Usar error budget como ferramenta de priorização
- [ ] Definir SLO por jornada crítica, não por vaidade técnica
- [ ] Separar disponibilidade técnica de experiência percebida pelo usuário

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Dashboard mostra "tudo verde", mas usuários reclamam de lentidão
- [ ] SLA comercial prometido sem SLO interno sustentando a promessa
- [ ] Métrica de disponibilidade ignora erro parcial ou resposta degradada
- [ ] Time discute prioridade de estabilidade sem error budget
- [ ] SLO definido sem base histórica, só por número bonito

### ⚠️ Armadilhas comuns

- [ ] Medir uptime do servidor em vez de sucesso da jornada do usuário
- [ ] Criar SLO impossível e transformar todo deploy em violação
- [ ] Criar SLO frouxo demais que não protege experiência real
- [ ] Misturar SLA externo com SLO interno e confundir engenharia com contrato
- [ ] Ignorar latência p95/p99 e olhar só média

### 🧪 No laboratório

```txt
/laboratorio/operacao/slo
  - define uma jornada crítica: criar pedido, pagar, consultar status
  - escolhe SLIs: taxa de sucesso, latência p95, taxa de erro
  - cria SLO realista com base em medições do laboratório
  - calcula error budget mensal
  - simula degradação e observa consumo do error budget
```

### ✅ Critério de saída

Você concluiu **3.1** quando consegue, sem consultar material:

1. Definir SLI, SLO e SLA sem confundir os três
2. Escolher SLIs para uma jornada crítica real
3. Calcular error budget e explicar como ele muda prioridade técnica
4. Identificar quando um dashboard está medindo saúde técnica, mas não experiência do usuário
5. Defender SLO realista com dados, não com opinião

---

## 3.2 Observabilidade Avançada

### 📚 O que estudar

- [ ] **OpenTelemetry** — instrumentação, propagação de contexto, exporters
- [ ] **Distributed tracing** — ligar requisição, job, banco e dependência externa em um trace único
- [ ] **Dashboards** — RED e USE por serviço
- [ ] **Alertas por sintoma** — alertar no que o usuário sente
- [ ] **Profiling** — identificar gargalos de CPU e memória em produção
- [ ] **Análise de latência** — percentis p95/p99, não só média

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Observabilidade avançada | Observability Engineering — Majors et al. | Cap. 5–10 | — |
| Alertas e dashboards | SRE Book — Google | Cap. 6 | — |
| Latência e percentis | Brendan Gregg | brendangregg.com | — |

### 🧪 No laboratório

```txt
/laboratorio/observabilidade/tracing
  - sobe Jaeger no Docker
  - instrumenta app Laravel com OpenTelemetry PHP SDK
  - vê trace completo: requisição → banco → cache → job
  - propaga trace_id para chamada HTTP externa e job assíncrona
  - cria dashboard RED por endpoint e USE por worker
  - adiciona alerta de latência p99 e taxa de erro
```

### 🎯 O que dominar na prática

- [ ] Instrumentar fluxo completo com OpenTelemetry
- [ ] Usar traces para encontrar onde a latência realmente está
- [ ] Criar dashboard que responda perguntas operacionais, não só mostre gráficos
- [ ] Alertar por sintoma percebido pelo usuário
- [ ] Investigar p95/p99 sem se esconder atrás da média

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Trace quebrado porque job ou chamada externa perde contexto
- [ ] Dashboard com 40 gráficos e nenhuma pergunta clara
- [ ] Alerta dispara toda hora e o time começa a ignorar
- [ ] Média de latência aceitável enquanto p99 está destruindo usuários reais
- [ ] Erro aparece no log, mas não há vínculo com request, usuário ou tenant

### ⚠️ Armadilhas comuns

- [ ] Instrumentar tudo de uma vez e gerar ruído impossível de usar
- [ ] Coletar trace sem amostragem e explodir custo
- [ ] Alertar em CPU ou memória sem conectar com impacto ao usuário
- [ ] Usar APM como substituto de entendimento do sistema
- [ ] Não padronizar nomes de spans, métricas e atributos

### ✅ Critério de saída

Você concluiu **3.2** quando consegue, sem consultar material:

1. Rastrear uma requisição passando por HTTP, banco, cache e job em um único trace
2. Criar dashboard RED para endpoint e USE para worker
3. Explicar onde a latência p99 está sendo consumida em um fluxo real
4. Configurar alerta por sintoma com ação clara associada
5. Identificar dado sensível em telemetria antes que vire vazamento

---

## 3.3 Gestão de Incidentes

### 📚 O que estudar

- [ ] **Runbooks** — documentação operacional para cenários previsíveis
- [ ] **Playbooks** — guias de resposta para classes de incidente
- [ ] **Post-mortem blameless** — análise sem busca por culpado
- [ ] **5 Whys** — técnica de análise até o nível sistêmico
- [ ] **Escalation path** — quando e como escalar
- [ ] **Comunicação durante incidente** — atualizar com clareza e frequência calibrada

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Resposta a incidentes | SRE Book — Google | Cap. 11, 12, 14 | — |
| Post-mortem blameless | SRE Book — Google | Cap. 15 | — |
| Troubleshooting e toil | The Site Reliability Workbook | Cap. 6, 7 | — |

### 🎯 O que dominar na prática

- [ ] Responder com calma e método, não com improviso
- [ ] Registrar o que foi feito e por quê durante o incidente
- [ ] Aprender com falha em vez de só apagar incêndio
- [ ] Melhorar processo e arquitetura depois do incidente
- [ ] Comunicar estado, impacto e próxima atualização sem ruído
- [ ] Transformar post-mortem em ações rastreáveis

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Incidente resolvido, mas ninguém sabe exatamente o que aconteceu
- [ ] Várias pessoas executando comandos sem coordenação
- [ ] Canal de incidente vira debate longo em vez de linha do tempo objetiva
- [ ] Post-mortem procura culpado em vez de falha sistêmica
- [ ] Ação corretiva fica genérica: "melhorar monitoramento"

### ⚠️ Armadilhas comuns

- [ ] Começar correção antes de declarar impacto e escopo
- [ ] Não nomear incident commander em incidente relevante
- [ ] Apagar evidência operacional durante mitigação
- [ ] Fazer post-mortem sem timeline precisa
- [ ] Criar 20 ações pós-incidente e não concluir nenhuma

### 🧪 No laboratório

```txt
/laboratorio/operacao/incidentes
  - simula incidente: banco lento, Redis fora, fila parada
  - abre timeline com horário, hipótese, ação e resultado
  - escreve atualização curta para stakeholder fictício
  - executa mitigação e registra decisão
  - escreve post-mortem blameless com ações pequenas e verificáveis
```

### ✅ Critério de saída

Você concluiu **3.3** quando consegue, sem consultar material:

1. Conduzir resposta a incidente com papéis claros
2. Manter timeline objetiva de hipótese, ação e resultado
3. Comunicar impacto e próxima atualização sem excesso técnico
4. Escrever post-mortem blameless com causa sistêmica
5. Transformar aprendizado em ação rastreável e pequena o bastante para ser concluída

---

## 3.4 Infraestrutura como Código e Ambientes

### 📚 O que estudar

- [ ] **Terraform** — providers, state, módulos, workspaces
- [ ] **Docker** — multi-stage builds, otimização de imagem, segurança, volumes, rede
- [ ] **Ambientes reproduzíveis** — dev, staging e produção consistentes
- [ ] **Segregação de ambientes** — secrets e configs separados
- [ ] **Gestão de configuração** — 12-factor app

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Docker | Docker Deep Dive — Poulton | Cap. 1–10 | — |
| Containers na prática | Containers com Docker — Do desenvolvimento à produção | Completo | — |
| Networking de containers | — | — | [HN-NET] Networking with Docker |
| Terraform | Terraform: Up & Running — Brikman | Cap. 1–5 | — |
| 12-factor app | 12factor.net | Todos os 12 fatores | — |

### 🧪 No laboratório

```txt
/laboratorio/infra/docker
  - Dockerfile multi-stage para app Laravel
  - non-root user, read-only filesystem
  - compose com app + postgres + redis

/laboratorio/infra/terraform
  - cria infra local com provider Docker via Terraform
  - versiona state e testa destroy/apply
  - altera recurso e observa plano antes de aplicar
  - simula drift manual e detecta com terraform plan
```

> **Sobre Kubernetes**
> Vale estudar, mas não como obrigação inicial. Primeiro domine bem containerização, deploy, observabilidade, health checks, rollback e operação básica de produção. Depois disso, Kubernetes passa a fazer muito mais sentido.

### 🎯 O que dominar na prática

- [ ] Criar ambiente reproduzível com Docker e variáveis explícitas
- [ ] Manter configuração fora da imagem e secrets fora do repositório
- [ ] Ler um plano de Terraform antes de aplicar
- [ ] Separar dev, staging e produção sem depender de convenção oral
- [ ] Detectar drift entre infraestrutura declarada e real

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] "Na minha máquina funciona" porque ambiente local não reproduz dependências
- [ ] Configuração de produção documentada só na cabeça de alguém
- [ ] Secret copiado em arquivo, log ou imagem Docker
- [ ] Terraform plan quer recriar recurso crítico sem o time entender por quê
- [ ] Staging diferente demais de produção para validar qualquer coisa

### ⚠️ Armadilhas comuns

- [ ] Colocar configuração dentro da imagem Docker
- [ ] Usar `latest` em imagem de produção
- [ ] Ignorar state do Terraform ou versioná-lo sem backend adequado
- [ ] Aplicar Terraform sem revisar plano
- [ ] Rodar container como root sem necessidade

### ✅ Critério de saída

Você concluiu **3.4** quando consegue, sem consultar material:

1. Criar Dockerfile multi-stage para app Laravel com usuário não-root
2. Subir ambiente local reproduzível com app, Postgres e Redis
3. Criar e alterar recurso via Terraform entendendo o plano
4. Explicar onde ficam configs e secrets em cada ambiente
5. Detectar drift e decidir se corrige o código ou a infraestrutura real

---

## 3.5 Deploy, Rollback e Gestão de Mudança

### 📚 O que estudar

- [ ] **Blue/green** — troca de ambiente inteiro com reversão imediata
- [ ] **Canary** — exposição progressiva com observabilidade acoplada
- [ ] **Rolling update** — atualização gradual com health check
- [ ] **Feature flags** — desacoplar deploy de release, kill switch
- [ ] **Expand/contract para banco** — migrações retrocompatíveis em fases
- [ ] **Zero-downtime migrations** — `ADD COLUMN` em tabelas grandes
- [ ] **Rollback seguro** — reversão automática via health check
- [ ] **CI/CD** — pipeline do commit ao servidor

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Deploy e CD | Continuous Delivery — Humble & Farley | Cap. 8, 10 | — |
| Feature flags | Feature Toggles — Pete Hodgson | martinfowler.com/articles/feature-toggles | — |
| Zero-downtime migrations | Evolutionary Database Design — Fowler & Sadalage | martinfowler.com/articles/evodb | — |
| CI/CD | Documentação GitHub Actions | docs.github.com/en/actions | — |

### 🧪 No laboratório

```txt
/laboratorio/infra/deploy
  - simula blue/green deployment com Docker Compose
  - implementa feature flag com Laravel Pennant
  - escreve migration expand/contract e executa em tabela com dados
  - cria pipeline GitHub Actions: Pest → Larastan → build → deploy staging
  - simula deploy ruim e executa rollback documentado
  - valida health check antes de enviar tráfego
```

> **Regra de ouro**
> Se você nunca testou o rollback, ele não existe de verdade.

### 🎯 O que dominar na prática

- [ ] Separar deploy de release com feature flag
- [ ] Fazer rollback sem depender de improviso
- [ ] Escrever migration compatível com versão antiga e nova da aplicação
- [ ] Usar health check como gate de tráfego
- [ ] Reduzir blast radius com canary ou blue/green

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Deploy exige janela manual e várias pessoas acompanhando comando
- [ ] Rollback falha porque migration destrutiva já foi aplicada
- [ ] Feature nova quebra todos os usuários porque deploy e release são a mesma coisa
- [ ] Health check responde 200 mesmo com dependência crítica indisponível
- [ ] Pipeline verde, mas ninguém sabe como verificar produção depois do deploy

### ⚠️ Armadilhas comuns

- [ ] Migration com `DROP COLUMN` no mesmo deploy que remove uso da coluna
- [ ] Rollback planejado só para código, não para dados
- [ ] Canary sem métrica de sucesso definida
- [ ] Feature flag sem plano de remoção
- [ ] Deploy manual que depende de memória e ordem exata de comandos

### ✅ Critério de saída

Você concluiu **3.5** quando consegue, sem consultar material:

1. Montar pipeline com teste, análise estática, build e deploy para staging
2. Executar blue/green ou canary em laboratório
3. Fazer migration expand/contract sem downtime
4. Testar rollback real e documentar o procedimento
5. Usar feature flag para desligar funcionalidade sem novo deploy

---

## 3.6 Backup, Restore e Continuidade

### 📚 O que estudar

- [ ] **RPO e RTO** — quanto dado pode ser perdido e quanto tempo o serviço pode ficar indisponível
- [ ] **Estratégias** — backups completos, incrementais e snapshots; política de retenção
- [ ] **Restore parcial e total**
- [ ] **Testes periódicos** — executar restore real em ambiente isolado
- [ ] **Documentação** — processo descrito com passos explícitos

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Backup e RPO/RTO | Database Reliability Engineering — Campbell & Majors | Cap. 9 | — |
| Integridade de dados | SRE Book — Google | Cap. 26 | — |

### 🧪 No laboratório

```txt
/laboratorio/infra/backup
  - faz backup completo do Postgres com pg_dump
  - apaga dados propositalmente
  - restaura com pg_restore e valida integridade
  - mede RPO e RTO reais do processo
  - documenta o procedimento passo a passo
  - testa restore parcial de uma tabela
  - valida checksum ou contagem de registros críticos
```

> **Regra de ouro**
> Se você nunca executou um restore do seu backup, você não tem backup. Você tem um arquivo.

### 🎯 O que dominar na prática

- [ ] Definir RPO e RTO por criticidade do sistema
- [ ] Executar restore completo e parcial
- [ ] Validar integridade depois do restore
- [ ] Documentar processo para outra pessoa executar
- [ ] Testar backup periodicamente, não só quando tudo dá errado

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Backup existe, mas ninguém sabe restaurar
- [ ] Restore demora mais que o tempo aceitável para o negócio
- [ ] Backup não inclui extensões, permissões ou objetos necessários
- [ ] Retenção curta demais para recuperar erro descoberto tarde
- [ ] Backup fica no mesmo ambiente que pode ser perdido no incidente

### ⚠️ Armadilhas comuns

- [ ] Confiar em snapshot sem testar restore
- [ ] Não criptografar backup com dado sensível
- [ ] Não testar restauração em ambiente isolado
- [ ] Documentar comando sem explicar pré-requisitos
- [ ] Medir backup, mas não medir restore

### ✅ Critério de saída

Você concluiu **3.6** quando consegue, sem consultar material:

1. Executar backup e restore completo de Postgres
2. Executar restore parcial quando apenas uma tabela ou conjunto de dados foi afetado
3. Medir RPO e RTO reais, não estimados
4. Validar integridade funcional depois do restore
5. Escrever runbook de restore que outra pessoa consiga seguir

---

## 3.7 Performance e Capacidade

Muitos problemas "de arquitetura" são, na verdade, problemas de query ruim, uso ineficiente de recurso ou gargalo mal diagnosticado.

### 📚 O que estudar

- [ ] **Profiling** — CPU, memória, I/O
- [ ] **Benchmark e load test** — medir comportamento real sob carga
- [ ] **Stress test** — encontrar o ponto de ruptura
- [ ] **Capacity planning** — projetar crescimento antes do gargalo
- [ ] **N+1** — detectar e resolver
- [ ] **Latency budgets** — quanto cada camada pode custar
- [ ] **Contenção de recursos** — locks, threads bloqueadas, connection pool
- [ ] **Storage engines** — InnoDB, RocksDB, LevelDB; diferenças e quando trocar. MyISAM apenas como contexto histórico
- [ ] **Impacto de rede na performance do backend**

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos | Vídeo |
|---|---|---|---|
| Storage engines | DDIA — Kleppmann | Cap. 3 | [HN-DB] Database Engines + Benefits of one engine over another ⭐ |
| DBMS vs engine vs embedded | — | — | [HN-DB] DBMS, Engine, Embedded difference ⭐ |
| Trocar engine no MySQL | — | — | [HN-DB] Switching Database Engines with MySQL |
| Impacto de TCP/IP em backend | — | — | [HN-NET] Performance impact of TCP/IP ⭐ |
| Requisições lentas — onde estão | — | — | [HN-NET] Where requests are slowed down ⭐ |
| Capacity planning | The Art of Capacity Planning — Allspaw | Cap. 1–4 | — |
| Profiling PHP | Documentação Blackfire / Xdebug | blackfire.io/docs | — |
| Latência e percentis | Systems Performance — Gregg | Cap. 2 | — |

⭐ = vídeo é fonte primária

### 🧪 No laboratório

```txt
/laboratorio/banco/performance
  - cria tabela com 1 milhão de registros
  - mede query sem índice, com índice, com índice errado
  - identifica N+1 com DB::listen() e corrige com eager loading
  - compara engines modernas quando possível; usa MyISAM apenas como estudo histórico, não como recomendação

/laboratorio/infra/loadtest
  - usa k6 para load test em endpoint Laravel
  - aumenta carga gradualmente e observa onde degrada
  - identifica gargalo: banco, PHP-FPM, Redis ou rede
  - mede p50, p95, p99 e taxa de erro
  - ajusta uma variável por vez e mede novamente
```

### 🎯 O que dominar na prática

- [ ] Medir antes de otimizar
- [ ] Separar benchmark, load test e stress test
- [ ] Encontrar ponto de saturação do sistema
- [ ] Identificar gargalo por evidência: query, CPU, memória, I/O, lock, rede ou pool
- [ ] Planejar capacidade com margem explícita

### 🚨 Sintomas que você deve aprender a reconhecer

- [ ] Latência p99 sobe muito antes da média
- [ ] Aumentar instâncias da aplicação piora o banco por excesso de conexões
- [ ] CPU baixa, mas usuários reclamam — gargalo pode ser lock, I/O ou dependência externa
- [ ] Query rápida isolada fica lenta sob concorrência
- [ ] Cache melhora média, mas não melhora cauda por stampede ou miss concentrado

### ⚠️ Armadilhas comuns

- [ ] Otimizar código antes de olhar query e plano de execução
- [ ] Testar carga sem massa de dados parecida com produção
- [ ] Rodar teste de performance sem definir hipótese
- [ ] Comparar resultados com ambiente diferente
- [ ] Melhorar throughput destruindo latência de cauda

### ✅ Critério de saída

Você concluiu **3.7** quando consegue, sem consultar material:

1. Rodar load test progressivo com k6 ou ferramenta equivalente
2. Identificar ponto de saturação e gargalo principal
3. Interpretar p50, p95 e p99 sem se esconder atrás da média
4. Corrigir N+1 e validar ganho por medição
5. Fazer uma recomendação de capacidade com números e margem explícita

> **Regra de ouro**
> Performance sem hipótese vira tentativa aleatória. Antes de mexer, escreva o que espera melhorar e qual métrica vai provar isso.

---

## 🎯 Fase 4 — Especializações Condicionais

> **Esta fase é condicional**
> Estas trilhas não são base universal. Elas fazem sentido quando o produto, o mercado ou a estratégia profissional realmente pedem. Estudar sem contexto real é desperdício de energia.

---

## 4.1 AI Engineering

_Faz sentido se seu contexto envolve IA como produto, automação, copilotos, busca semântica ou análise assistida._

### 📚 O que estudar

- [ ] **RAG** — embeddings, vector databases, chunking strategies, retrieval, reranking
- [ ] **LLM APIs** — prompting, function calling, tool use, streaming, gestão de contexto
- [ ] **Avaliação de modelos** — evals, métricas de qualidade, hallucination detection
- [ ] **Guardrails** — controle de output, filtros, detecção de abuso
- [ ] **Infraestrutura de IA** — latência de inferência, custo por token, cache de prompts
- [ ] **Observabilidade de IA** — rastrear prompt, resposta, custo e qualidade por request
- [ ] **Segurança em IA** — prompt injection, exfiltração via LLM, controle de contexto

### 🎯 O que dominar na prática

- [ ] Não tratar LLM como oráculo infalível
- [ ] Medir qualidade antes de colocar em produção
- [ ] Saber quando usar busca, regra, SQL ou IA
- [ ] Controlar custo e previsibilidade de inferência

---

## 4.2 IoT

_Faz sentido se você trabalha com dispositivos, sensores, telemetria, rastreamento ou edge._

### 📚 O que estudar

- [ ] **Protocolos** — MQTT, AMQP, CoAP: diferenças, overhead, casos de uso
- [ ] **Conectividade intermitente** — reconexão, duplicidade, sync eventual
- [ ] **Edge computing** — processamento local vs cloud
- [ ] **Time-series databases** — InfluxDB, TimescaleDB
- [ ] **Device identity e segurança** — autenticação de dispositivo, certificados por device
- [ ] **Pipeline de ingestão** — separar ingestão bruta de processamento

### 🎯 O que dominar na prática

- [ ] Projetar para rede ruim como padrão
- [ ] Lidar com reconexão e duplicidade de forma idempotente
- [ ] Proteger pipeline de dados desde o dispositivo até o storage

---

## 4.3 CQRS e Event Sourcing

_Faz sentido se o domínio realmente justificar a complexidade adicional._

### 📚 O que estudar

- [ ] **CQRS** — separar command e query model
- [ ] **Event Sourcing** — event log como fonte de verdade, projeções, snapshots
- [ ] **Versionamento de eventos**
- [ ] **Replay** — reconstruir projeção a partir do log
- [ ] **Consistência eventual**

### 📖 Fontes de estudo

| Tópico | Fonte Principal | Capítulos |
|---|---|---|
| CQRS e Event Sourcing | Implementing Domain-Driven Design — Vernon | Cap. 4, 8 |
| Versionamento | Versioning in an Event Sourced System — Greg Young | eventstore.com/blog |

### 🎯 O que dominar na prática

- [ ] Reconhecer quando o domínio realmente exige essa complexidade
- [ ] Aceitar o custo operacional e cognitivo antes de adotar
- [ ] Entender que a maioria dos sistemas não precisa disso

> **Atenção**
> Se o domínio não pede, é exagero. A maioria dos sistemas sofre quando adota CQRS/Event Sourcing sem necessidade real.

---

## 🧩 Fase 5 — Habilidades Transversais

> **Pratique desde o dia 1**
> Estas habilidades acompanham toda a carreira. São frequentemente o real diferenciador entre engenheiros com o mesmo conhecimento técnico.

---

## 5.1 Git Além do Básico

- [ ] **Rebase interativo** — squash, fixup, reordenação para histórico limpo
- [ ] **Git bisect** — encontrar o commit que introduziu um bug
- [ ] **Cherry-pick** — aplicar commit específico em outra branch
- [ ] **Estratégias de branching** — trunk-based vs gitflow
- [ ] **Conventional commits** — semântica para changelogs automatizados

**Resultado esperado:** usar Git como ferramenta de engenharia, não só de backup.

> **No laboratório**
> O próprio repositório de laboratório é o lugar para praticar. Commite com conventional commits desde o início. Pratique rebase antes de "finalizar" um experimento. Use `git bisect` quando introduzir um bug de propósito para encontrá-lo depois.

---

## 5.2 Comunicação Técnica

- [ ] **ADRs** — documentar decisões com contexto, alternativas e consequências
- [ ] **RFCs internas** — propor mudanças significativas
- [ ] **Pull Requests** — descrição de contexto, escopo, como testar, como reverter
- [ ] **Comunicação de incidentes** — clareza, frequência, sem ruído
- [ ] **Documentação de rollout** — o que muda, como verificar, como reverter

**Resultado esperado:** escrever para que outras pessoas decidam bem, não só para registrar o que foi feito.

> **No laboratório**
> Escreva uma ADR para cada decisão importante. Por que escolheu Redis em vez de Memcached? Por que essa estratégia de cache? Esse exercício prepara você para fazer o mesmo no trabalho.

---

## 5.3 Code Review

- [ ] **Revisão de design** — a solução resolve o problema certo da forma certa?
- [ ] **Revisão de segurança** — onde há superfície de ataque nova?
- [ ] **Revisão de performance** — N+1 escondido, lock desnecessário, alocação excessiva?
- [ ] **Revisão de contrato** — API, evento ou job ainda se comporta como o consumidor espera?
- [ ] **Feedback construtivo** — separar opinião de problema real, sugerir em vez de apontar

**Resultado esperado:** elevar a qualidade do time sem criar burocracia tóxica.

---

## 5.4 Mentalidade Operacional

Engenheiro maduro pensa no sistema vivo, não só no sistema sendo construído.

### O que internalizar

- Sistemas falham — dependências falham — abstrações têm custo
- Toda feature aumenta a superfície operacional
- Complexidade cobra manutenção indefinidamente
- Happy path não basta
- Operação começa no design, não depois do deploy

### O que muda na prática

- Você projeta com rollback em mente desde o início
- Registra mais contexto do que acha necessário
- Mede antes de assumir
- Pensa em suporte, diagnóstico e recuperação antes de colocar em produção

---

## 🧱 Fundamentos Complementares

Estas trilhas não substituem as fases principais. Elas reforçam capacidades que tornam o resto do roadmap mais efetivo.

---

## C.1 Algoritmos e Estruturas de Dados Essenciais

Você não precisa transformar sua vida em LeetCode infinito. Mas precisa entender estruturas e complexidade o bastante para raciocinar sobre custo, performance e limites.

### 📚 O que estudar

- [ ] Big-O: tempo, espaço e diferença entre custo constante, logarítmico, linear e quadrático
- [ ] Arrays, listas, stacks, queues e deques
- [ ] Hash maps e sets
- [ ] Árvores: árvore binária, B-tree e noção de índice
- [ ] Heaps e priority queues
- [ ] Grafos: BFS, DFS e caminhos básicos
- [ ] Ordenação e busca
- [ ] Recursão e programação dinâmica apenas no essencial

### 🎯 O que dominar na prática

- [ ] Escolher estrutura de dados pelo padrão de acesso, não por costume
- [ ] Reconhecer quando uma solução O(n²) vai quebrar com volume real
- [ ] Entender por que índice de banco, fila de prioridade e cache usam estruturas específicas
- [ ] Ler código com estruturas não triviais sem depender da IA para explicar tudo

### 🧪 No laboratório

```txt
/laboratorio/algoritmos
  - implementar hash map simples
  - comparar busca linear vs busca binária
  - implementar heap e usar como priority queue
  - modelar grafo simples e rodar BFS/DFS
  - medir tempo de execução com entradas pequenas e grandes
```

### ✅ Critério de saída

Você concluiu **C.1** quando consegue explicar, sem consultar material:

1. Por que hash map costuma ser O(1), mas pode degradar
2. Por que B-tree aparece em banco de dados
3. Quando uma lista, set, map, heap ou fila é a escolha correta
4. Por que Big-O não substitui medição, mas evita decisões ruins cedo

---

## C.2 Stack Principal — PHP e Laravel

Fundamento vem antes de framework, mas você precisa dominar pelo menos uma stack real em profundidade. Se sua stack for PHP/Laravel, estude o framework como ferramenta de engenharia, não como magia.

### 📚 O que estudar

- [ ] Lifecycle de uma requisição Laravel
- [ ] Service container, service providers e dependency injection
- [ ] Eloquent: relationships, scopes, eager loading, casts, observers
- [ ] Migrations, seeders e factories
- [ ] Form Requests, policies, gates e authorization
- [ ] Queues, events, listeners, jobs e Horizon
- [ ] Cache, Redis, rate limiting e locks
- [ ] Testing com Pest/PHPUnit
- [ ] Artisan, scheduler e comandos
- [ ] PHP-FPM, OPcache e noções de Octane

### 🎯 O que dominar na prática

- [ ] Saber quando usar recurso do Laravel e quando descer um nível
- [ ] Ler SQL gerado pelo Eloquent antes de otimizar no escuro
- [ ] Projetar boundaries limpos sem transformar Laravel em arquitetura acidental
- [ ] Testar comportamento de aplicação sem mockar tudo
- [ ] Operar queue worker e entender timeout, retry e falhas

### 🧪 No laboratório

```txt
/laboratorio/laravel
  - criar API com autenticação, policies e Form Requests
  - modelar relações Eloquent e detectar N+1
  - criar jobs idempotentes com retry e falha simulada
  - configurar cache com Redis e locks
  - escrever testes de feature, integração e unidade
  - instrumentar logs estruturados e request_id
```

### ✅ Critério de saída

Você concluiu **C.2** quando consegue:

1. Explicar o caminho de uma requisição Laravel até o controller e a resposta
2. Diagnosticar N+1, query lenta e excesso de eager loading
3. Configurar autenticação/autorização sem espalhar `if` inseguro
4. Criar job idempotente com retry controlado
5. Escrever testes úteis sem depender de implementação interna

---

## C.3 Inglês Técnico

Inglês técnico é multiplicador. Documentação, RFCs, issues, livros e discussões profundas ainda aparecem primeiro em inglês.

### 📚 O que estudar

- [ ] Ler documentação oficial sem traduzir palavra por palavra
- [ ] Ler RFCs e especificações com paciência
- [ ] Escrever issue, PR description e ADR simples em inglês
- [ ] Assistir aula técnica e resumir com suas palavras
- [ ] Construir vocabulário de sistemas: latency, throughput, consistency, durability, isolation, retry, timeout, fallback

### 🎯 O que dominar na prática

- [ ] Entender documentação técnica suficiente para implementar sem tutorial
- [ ] Pesquisar erro em inglês e avaliar resposta encontrada
- [ ] Escrever pergunta técnica clara
- [ ] Ler discussão de GitHub issue e extrair decisão

### 🧪 No laboratório

```txt
/laboratorio/ingles-tecnico
  - ler uma documentação oficial por semana
  - escrever resumo técnico curto em inglês
  - abrir uma issue fictícia descrevendo bug, ambiente e passos de reprodução
  - escrever uma ADR simples em inglês
```

---

## C.4 Produto, Negócio e Julgamento

Engenharia forte não é maximizar sofisticação técnica. É resolver problema real com risco aceitável, custo sustentável e clareza de trade-off.

### 📚 O que estudar

- [ ] Como transformar problema ambíguo em requisito testável
- [ ] Diferença entre necessidade do usuário e solução pedida
- [ ] Custo de complexidade ao longo do tempo
- [ ] Trade-off entre velocidade, qualidade, risco e manutenção
- [ ] Priorização técnica baseada em impacto
- [ ] Comunicação com pessoa não técnica

### 🎯 O que dominar na prática

- [ ] Perguntar "qual problema estamos tentando resolver?" antes de propor tecnologia
- [ ] Explicar risco técnico em linguagem de negócio
- [ ] Cortar escopo sem destruir valor
- [ ] Saber quando solução simples é melhor que solução elegante
- [ ] Registrar decisão com consequências aceitas

### 🧪 No laboratório

```txt
/laboratorio/produto
  - pegar uma feature fictícia e escrever problema, usuários afetados e critério de sucesso
  - propor 3 soluções com trade-offs
  - escolher uma e escrever ADR curta
  - definir como medir se resolveu o problema
```

---

## 📋 Trilha de Estudo — Progresso

### Fase 1 — Base Obrigatória

- [ ] 1.1 Banco relacional e SQL 🎯
- [ ] 1.2 Design de APIs 🎯
- [ ] 1.3 Cache 🧱
- [ ] 1.4 Filas e processamento assíncrono 🧱
- [ ] 1.5 Testes 🎯
- [ ] 1.6 Observabilidade básica 🧱
- [ ] 1.7 Segurança 🧱
- [ ] 1.8 Rede e protocolo 🔬
- [ ] 1.9 Sistema operacional e runtime 🔬

**→ 🥉 Marco 1** após: 1.1 + 1.2 + 1.5
**→ 🥈 Marco 2** após: Fase 1 completa (1.1 a 1.9)

### Fase 2 — Arquitetura

- [ ] 2.1 DDIA — ler conforme o mapa de capítulos, em paralelo
- [ ] 2.2 Integração síncrona e assíncrona
- [ ] 2.3 Consistência, idempotência, sagas, outbox
- [ ] 2.4 Escalabilidade e particionamento
- [ ] 2.5 Resiliência
- [ ] 2.6 Design de código, refatoração, DDD e documentação técnica

**→ 🥇 Marco 3** após: Fase 2 completa

### Fase 3 — Produção

- [ ] 3.1 SLI/SLO/SLA
- [ ] 3.2 Tracing e observabilidade avançada
- [ ] 3.3 Gestão de incidentes, runbooks e post-mortems
- [ ] 3.4 Docker e ambientes reproduzíveis
- [ ] 3.5 CI/CD, deploy, rollback e migrations seguras
- [ ] 3.6 Backup, restore e continuidade
- [ ] 3.7 Performance, carga e capacity planning

**→ 🏆 Marco 4** após: Fase 3 completa

### Fase 4 — Especialização

- [ ] 4.1 AI Engineering — se o mercado pedir
- [ ] 4.2 IoT — se o produto pedir
- [ ] 4.3 CQRS/Event Sourcing — se o domínio justificar

### Fase 5 — Sempre em Paralelo, Desde o Dia 1

- [ ] 5.1 Git avançado
- [ ] 5.2 Comunicação técnica (ADRs, RFCs, PRs)
- [ ] 5.3 Code review de qualidade
- [ ] 5.4 Mentalidade operacional

### Fundamentos Complementares

- [ ] C.1 Algoritmos e estruturas de dados essenciais
- [ ] C.2 Stack principal — PHP e Laravel
- [ ] C.3 Inglês técnico
- [ ] C.4 Produto, negócio e julgamento

---

## 📚 Biblioteca de Apoio

> Esta seção reúne livros que têm valor mas não se encaixam como fonte principal nas seções do roadmap — seja porque são de stack específica, porque são leituras de entrada, ou porque são de cultura e contexto. Não são obrigatórios na ordem do roadmap, mas são úteis no momento certo.

---

### Para aprofundar na stack PHP/Laravel

| Livro / Recurso | Quando usar |
|---|---|
| **Laravel: Up and Running — Stauffer** | Referência de stack. Útil quando quiser entender como o Laravel organiza internamente o que o roadmap enseia como fundamento. |
| **PHP 8 Objects, Patterns, and Practice — Zandstra** | Já referenciado na seção 2.6. Pode ser consultado desde a Fase 1 para padrões aplicados em PHP. |
| **PHP & MySQL: Desenvolvimento Web no Lado do Servidor** | Leitura de entrada. Útil para solidificar contexto antes da Fase 1. |
| **Laracasts — todos os cursos** | Use como reforço em vídeo para qualquer tópico da stack. Especialmente bom para Laravel internals, Livewire, testing com Pest e Horizon. |
| **Entendendo Algoritmos — Bhargava** | Leitura acessível de algoritmos e estruturas de dados sem LeetCode. Recomendada antes ou durante a Fase 1 para fortalecer raciocínio algorítmico. |
| **Estruturas de Dados e Algoritmos com JavaScript** | Referência secundária de estruturas de dados. Útil como consulta quando o contexto do roadmap tocar em estruturas específicas (B-tree, lista ligada, heap). |

---

### Leituras de cultura e contexto

| Livro | Por que ler |
|---|---|
| **O Projeto Fênix — Kim, Behr & Spafford** | Leitura obrigatória de mentalidade DevOps. Narrativa que torna tangível o que a Fase 3 e a Fase 5 descrevem como prática. Leia antes ou durante a Fase 3. |
| **Refactoring UI — Perfeito & Wathan** | Não é backend, mas ajuda a comunicar com designers e a entender interfaces que você vai expor via API. Leitura complementar, não prioritária. |
| **Controlando versões com Git** | Ponto de entrada para a seção 5.1. Se Git ainda é nebuloso, comece aqui antes de ir para rebase e bisect. |

---

## ⚠️ O Que Evitar

> **Erros que custam meses**

- Estudar arquitetura avançada sem dominar banco e concorrência
- Usar padrão sofisticado para problema simples
- Confundir ferramenta com fundamento
- Aprender só por vídeo curto sem praticar sobre problema real
- Usar framework como muleta para não entender o sistema por baixo
- Adotar mensageria, CQRS ou microserviços cedo demais
- Focar em hype antes de confiabilidade e operação
- Otimizar sem medir antes
- Deployar sem ter rollback testado
- Confiar em backup sem ter executado restore
- Estudar sem o laboratório — teoria sem prática some em dias
- Pular marcos — chegar ao Marco 4 com o Marco 1 mal resolvido
- Ler DDIA do início ao fim de uma vez — use o mapa de capítulos

---

## ✅ Conclusão

O objetivo deste roadmap não é formar alguém que conhece nomes difíceis. É formar alguém capaz de:

- Construir sistemas úteis e corretos
- Operar sistemas reais com método
- Diagnosticar problemas com dados, não com adivinhação
- Tomar decisões com trade-offs explícitos e registrados
- Reduzir risco técnico ao longo do tempo
- Comunicar arquitetura com clareza
- Evoluir produto sem gerar caos

---

**Primeiro aprenda a construir sistemas corretos.**
**Depois sistemas confiáveis.**
**Depois sistemas escaláveis.**
**E só então sistemas altamente sofisticados.**

---

> **Princípio central**
> Fundamento antes de abstração. Operação antes de hype. Especialização apenas quando o contexto justificar.
