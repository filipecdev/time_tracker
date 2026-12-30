# Meu Controle de Ponto

Plataforma para uma pessoa registrar as próprias horas de trabalho, pelo navegador ou pelo celular, e acompanhar quanto trabalhou e qual é o seu saldo.

## 1. Escopo

**Faz parte:**
- Conta individual com login; cada usuário vê apenas os próprios dados.
- Registro de entrada e saída pela web e pelo app, com os dados sincronizados.
- Correção de registros, histórico, saldo de horas e exportação.

**Não faz parte:**
- Empresas, gestores, equipes e aprovações.
- Ponto oficial, obrigações trabalhistas e integração com folha de pagamento.
- Geolocalização, selfie e mecanismos antifraude: o usuário registra as horas para si mesmo.

### Convenção de idioma

| O quê | Idioma |
|---|---|
| Documentação | Português |
| Código: classes, métodos, variáveis, pastas e testes | Inglês |
| Banco: tabelas e campos | Inglês |
| API: rotas, parâmetros e campos do JSON | Inglês |
| Textos das telas e e-mails | Português |
| Nome do produto, nas telas e nas lojas | Português: **Meu Controle de Ponto** |
| Nome do projeto no código | Inglês: `TimeTracker` |

Os textos das telas ficam reunidos em um só lugar em cada cliente, para permitir outros idiomas depois.

### Termos

| Na documentação | No código |
|---|---|
| Período | `TimeEntry` |
| Entrada / saída | `ClockIn` / `ClockOut` |
| Meta | `WorkTarget` |
| Folga | `DayOff` |
| Saldo | `Balance` |

## 2. Requisitos funcionais

Prioridade: **M** = MVP, **D** = depois.

### Conta e autenticação

| ID | Requisito | Prior. |
|---|---|---|
| RF01 | Criar conta com nome, e-mail e senha | M |
| RF02 | Confirmar o e-mail | M |
| RF03 | Criar conta e entrar com o Google | M |
| RF04 | Entrar e sair da conta, na web e no app | M |
| RF05 | Continuar conectado entre usos | M |
| RF06 | Recuperar a senha por e-mail | M |
| RF07 | Excluir a conta e todos os dados | M |
| RF08 | Entrar com a Apple | D |
| RF09 | Desbloquear o app com biometria | D |

### Registro de ponto

| ID | Requisito | Prior. |
|---|---|---|
| RF10 | Registrar entrada e saída com um toque | M |
| RF11 | Mostrar se há um período em andamento e há quanto tempo | M |
| RF12 | Entrar por um dispositivo e sair por outro | M |
| RF13 | Lançar manualmente um período esquecido | M |
| RF14 | Editar e excluir períodos | M |
| RF15 | Adicionar uma observação ao período | M |
| RF16 | Registrar sem internet no app e sincronizar depois | D |
| RF17 | Lembrar o usuário de registrar entrada ou saída | D |

### Acompanhamento

| ID | Requisito | Prior. |
|---|---|---|
| RF18 | Definir a meta de horas de cada dia da semana | M |
| RF19 | Ver o total de horas por dia, semana e mês | M |
| RF20 | Ver o saldo acumulado | M |
| RF21 | Marcar um dia como folga, feriado ou férias | M |
| RF22 | Exportar um intervalo de datas em CSV | M |
| RF23 | Ver gráficos e exportar em PDF | D |
| RF24 | Separar horas por projeto | D |

## 3. Regras de negócio

- **RN01:** um **período** tem início e fim. Sem fim, ele está em andamento.
- **RN02:** cada usuário tem no máximo um período em andamento.
- **RN03:** o fim deve ser posterior ao início, e os períodos de um usuário não podem se sobrepor.
- **RN04:** a pausa é o intervalo entre dois períodos. Para almoçar, o usuário registra a saída e, na volta, uma nova entrada.
- **RN05:** um período que passa da meia-noite conta inteiro no dia em que começou, no fuso do usuário.
- **RN06:** saldo do dia = horas trabalhadas − meta do dia. Em dias de folga, a meta é zero.
- **RN07:** o saldo acumulado soma os dias desde a data inicial escolhida pelo usuário até ontem. O dia de hoje aparece separado, para o saldo não começar negativo toda manhã.
- **RN08:** um período aberto há mais de 16 horas gera um aviso de possível esquecimento. O sistema não o encerra sozinho.
- **RN09:** mudar a meta vale a partir da data informada e não altera o saldo anterior.
- **RN10:** o login do Google só é unido a uma conta existente de mesmo e-mail se o e-mail dessa conta já tiver sido confirmado.

**Exemplo:** com meta de 8h, os períodos 08:00–12:00 e 13:00–17:30 somam 8h30, e o saldo do dia é +0h30.

## 4. Requisitos não funcionais

- **Segurança:** HTTPS, senhas com hash, limite de tentativas de login e verificação do dono em toda consulta.
- **Datas:** gravadas em UTC e exibidas no fuso do usuário.
- **Usabilidade:** registrar o ponto exige um só toque depois de abrir o app.
- **Compatibilidade:** navegadores atuais, Android e iOS; web responsiva.
- **Backup:** diário, com restauração testada.

## 5. Arquitetura

```text
 Web (React)  ─┐
               ├── HTTPS / JSON ──► API (ASP.NET Core) ──► PostgreSQL
 App (Expo)   ─┘                          │
                                          ├──► Google (login)
                                          └──► Serviço de e-mail
```

As regras de negócio ficam na API, então web e app sempre mostram os mesmos totais.

| Parte | Tecnologia | Motivo |
|---|---|---|
| API | C# com ASP.NET Core (.NET 10) | Aproveita o estudo de C# e concentra as regras |
| Banco | PostgreSQL com Entity Framework Core | Gratuito e adequado a dados relacionais |
| Login | ASP.NET Core Identity e Google | Evita criar do zero senha, hash e recuperação |
| Web | React, TypeScript e Vite | Leve; o sistema fica atrás de login e dispensa SSR |
| App | Expo (React Native) e TypeScript | Um código para Android e iOS |
| Testes | xUnit e Vitest | Foco no cálculo de horas |

### Autenticação

- Token de acesso curto (15 min) e token de renovação (30 dias), trocado a cada uso.
- **Web:** token de renovação em cookie `HttpOnly`, `Secure` e `SameSite`.
- **App:** token de renovação no `expo-secure-store`.
- **Google:** o cliente recebe um token de identidade do Google; a API o valida e emite os próprios tokens.
- Sair da conta invalida o token de renovação atual; trocar a senha invalida todos.

## 6. Modelo de dados

Além das tabelas criadas pelo Identity, que já incluem logins externos:

| Tabela | Conteúdo | Campos principais |
|---|---|---|
| `profiles` | Dados do usuário | `user_id`, `name`, `time_zone`, `balance_start_date` |
| `time_entries` | Períodos | `id` (UUID), `user_id`, `started_at`, `ended_at` (opcional), `note`, `source` (`web`, `app` ou `manual`), `created_at`, `updated_at` |
| `work_targets` | Metas | `id`, `user_id`, `weekday`, `minutes`, `effective_from` |
| `days_off` | Folgas | `id`, `user_id`, `date`, `type` (`day_off`, `holiday` ou `vacation`), `description` |
| `refresh_tokens` | Tokens de renovação | `id`, `user_id`, `token_hash`, `expires_at`, `revoked_at` |

- Índice único em `time_entries(user_id)` onde `ended_at` é nulo: o próprio banco garante a RN02, mesmo com web e app registrando ao mesmo tempo.
- Índice em `time_entries(user_id, started_at)` para o histórico.
- Totais e saldo são calculados a partir dos períodos, sem gravação, para nunca ficarem desatualizados após uma edição.

## 7. API

| Método | Rota | Função |
|---|---|---|
| POST | `/auth/register` | Criar conta |
| POST | `/auth/confirm-email` | Confirmar o e-mail |
| POST | `/auth/login` | Entrar |
| POST | `/auth/google` | Criar conta ou entrar com o Google |
| POST | `/auth/refresh` | Renovar o acesso |
| POST | `/auth/logout` | Sair |
| POST | `/auth/forgot-password` | Pedir recuperação de senha |
| POST | `/auth/reset-password` | Definir nova senha |
| GET, PUT, DELETE | `/profile` | Ver, alterar ou excluir a conta |
| POST | `/time-entries/clock-in` | Registrar entrada |
| POST | `/time-entries/clock-out` | Registrar saída |
| GET | `/time-entries/current` | Consultar o período em andamento |
| GET, POST | `/time-entries` | Listar por data ou lançar manualmente |
| PUT, DELETE | `/time-entries/{id}` | Editar ou excluir |
| GET, PUT | `/work-targets` | Ver ou alterar as metas |
| GET, POST | `/days-off` | Listar ou criar folgas |
| DELETE | `/days-off/{id}` | Excluir uma folga |
| GET | `/summary?from=&to=` | Totais e saldo |
| GET | `/export.csv?from=&to=` | Exportar |

Uma segunda entrada com período aberto, ou um período sobreposto, retorna `409 Conflict`.

## 8. Telas

As mesmas na web e no app:

1. **Acesso:** login, cadastro, Google e recuperação de senha.
2. **Início:** botão de entrada/saída, tempo em andamento, períodos de hoje e saldo.
3. **Histórico:** lista por dia, com edição e lançamento manual.
4. **Resumo:** totais da semana e do mês, saldo e exportação.
5. **Configurações:** metas, folgas, fuso, data inicial do saldo e conta.

## 9. Estrutura do projeto

```text
time_tracker/
├── api/
│   ├── src/
│   │   ├── TimeTracker.Api/      # rotas, autenticação, configuração
│   │   ├── TimeTracker.Domain/   # entidades, regras e cálculo de horas
│   │   └── TimeTracker.Data/     # EF Core e migrations
│   └── tests/
│       ├── TimeTracker.Domain.Tests/
│       └── TimeTracker.Api.Tests/
├── web/                          # React + Vite
├── app/                          # Expo
├── docs/                         # documentação em português
├── docker-compose.yml            # PostgreSQL local
└── README.md
```

Os tipos TypeScript de `web/` e `app/` são gerados a partir do OpenAPI da API.

## 10. Etapas

| Etapa | Entrega | Pronta quando |
|---|---|---|
| 1. Base | API, banco e login | É possível criar conta e entrar, por senha ou Google |
| 2. Ponto | Entrada, saída, edição e regras testadas | As regras RN01 a RN05 passam nos testes |
| 3. Web | Telas de acesso, início e histórico | O ponto é usado no dia a dia pelo navegador |
| 4. Saldo | Metas, folgas, resumo e CSV | O saldo bate com um cálculo manual |
| 5. App | As mesmas telas no celular | Entrar pelo app e sair pela web funciona |
| 6. Publicação | Hospedagem, backup e app instalado | O sistema funciona fora da máquina local |
| 7. Extras | Offline, lembretes e gráficos | Conforme a necessidade |

### Testes indispensáveis

- Dia com vários períodos e pausa.
- Período que atravessa a meia-noite.
- Dia de folga trabalhado.
- Mudança de meta no meio do mês.
- Duas entradas simultâneas, uma pela web e outra pelo app.
- Tentativa de acessar o período de outro usuário.
- Login do Google com o e-mail de uma conta ainda não confirmada.

## 11. Decisões em aberto

1. **Offline:** está fora do MVP. Se o uso sem internet for frequente, entra na etapa 5.
2. **Distribuição do app:** instalar direto no Android é gratuito; publicar nas lojas exige conta paga de desenvolvedor. Publicar na App Store com login do Google também antecipa o RF08.
3. **Hospedagem e e-mail:** o serviço de e-mail é necessário na etapa 1; a hospedagem pode esperar a etapa 6.
