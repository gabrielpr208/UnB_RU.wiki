# Sprint 1 — UnB RU

## 1. Integrantes e papéis

| Integrante       | Matrícula | Papel         |
|------------------|-----------|---------------|
| Antonio Coelho   | 241038100 | Desenvolvedor |
| Gabriel Pinto    | 241002331 | Scrum Master  |
| Lucas Mendes     | 241020750 | Product Owner |


## 2. Funcionalidades e regras de negócio

### 2.1. Cadastro de estudante

**História de usuário:** Como estudante, quero me cadastrar no sistema utilizando minha matrícula, para que eu possa criar minha conta de acesso ao Restaurante Universitário.

**Regras de negócio:**
- A matrícula deve conter exatamente 9 dígitos numéricos.
- Cada matrícula pode ser cadastrada apenas uma vez.
- Nome, e-mail e senha são obrigatórios.
- A senha deve conter no mínimo 6 caracteres e corresponder à confirmação.

**Cenários de aceitação:** Cadastro com dados válidos, matrícula inválida, matrícula duplicada e confirmação de senha incorreta.

**Arquivo de especificação:** `features/cadastro_estudante.feature`.

### 2.2. Recarga de saldo

**História de usuário:** Como estudante, quero adicionar créditos à minha conta via PIX ou cartão de crédito, para que eu tenha saldo suficiente para acessar os restaurantes.

**Regras de negócio:**
- O valor da recarga deve estar entre R$ 1,00 e R$ 1.000,00.
- Para pagamentos via PIX, o código gerado expira após 1 minuto.
- O saldo somente é atualizado após a confirmação do pagamento PIX dentro do prazo.
- Para pagamentos com cartão de crédito, o número deve conter 16 dígitos, a validade não pode estar vencida e o CVV deve conter 3 dígitos.
- Conforme os cenários especificados, a recarga por cartão com dados válidos é creditada imediatamente.

**Cenários de aceitação:**
- Geração de código PIX com valor válido.
- Confirmação de pagamento PIX dentro do prazo.
- Tentativa de confirmação de PIX expirado.
- Recarga por cartão com dados válidos.
- Tentativa de recarga com dados de cartão inválidos.
- Tentativa de recarga com valor fora dos limites permitidos.

**Arquivo de especificação:** `features/recarga_saldo.feature`.

### 2.3. Visualização de extrato

**História de usuário:** Como estudante, quero visualizar meu extrato de recargas e histórico de refeições, para ter controle sobre meus gastos e utilizações.

**Regras de negócio:**
- Apenas o estudante titular da conta pode consultar seu extrato.
- O extrato deve apresentar as recargas e os registros de refeições.
- Cada movimentação deve conter tipo, valor, data e hora.
- As movimentações devem ser exibidas em ordem cronológica decrescente, da mais recente para a mais antiga.
- Caso não existam movimentações, o sistema deve apresentar a mensagem "Sem movimentações por enquanto".
- Caso o usuário não esteja autenticado, ele deverá ser redirecionado à página de login.

**Cenários de aceitação:**
- Visualização de extrato com movimentações.
- Visualização de extrato vazio.
- Tentativa de consulta sem autenticação.

**Arquivo de especificação:** `features/extrato.feature`.

**Pull Request:** [PR #3 — Visualização de extrato](https://github.com/gabrielpr208/UnB_RU/pull/3).

### 2.4. Autenticação de funcionário

**História de usuário:** Como funcionário do restaurante, quero fazer login na aplicação de controle, para autenticar minha sessão e operar o sistema de forma segura.

**Regras de negócio:**
- Apenas funcionários podem acessar a aplicação de controle.
- A autenticação deve ser realizada utilizando SIAPE e senha.
- Credenciais incorretas devem impedir o acesso ao sistema.
- A mensagem de erro deve ser genérica, sem indicar se o SIAPE ou a senha está incorreto.
- Estudantes não podem acessar a aplicação de controle destinada aos funcionários.

**Cenários de aceitação:**
- Login realizado com credenciais válidas.
- Tentativa de login com SIAPE ou senha incorretos.
- Tentativa de login com campos vazios.
- Tentativa de login com SIAPE em formato inválido.
- Tentativa de acesso à aplicação de controle por um estudante.

**Arquivo de especificação:** `features/autenticacao_funcionario.feature`.

**Pull Request:** [PR #4 — Autenticação de funcionário](https://github.com/gabrielpr208/UnB_RU/pull/4).


### 2.5. Configuração de ponto de acesso

**História de usuário:** Como funcionário do restaurante, quero selecionar o ponto de acesso em que vou operar após realizar o login, para que o sistema aplique as regras e registre os logs corretamente.

**Regras de negócio:**
- O ponto de acesso corresponde à catraca de um restaurante em que o funcionário está operando.
- A identificação do ponto de acesso deve considerar a unidade operacional (campus) e o número da catraca.
- O número da catraca deve conter exatamente 2 dígitos.
- A unidade operacional informada deve existir no sistema.
- A catraca selecionada deve existir na unidade operacional.
- Uma configuração inválida deve impedir o acesso à aplicação de controle, mantendo o funcionário na tela de seleção do ponto de acesso.

**Cenários de aceitação:**
- Configuração bem-sucedida de um ponto de acesso existente.
- Tentativa de configuração com número de catraca inválido.
- Tentativa de configuração com catraca inexistente.
- Tentativa de configuração com unidade operacional inexistente.
- Tentativa de configuração com campos obrigatórios vazios.

**Arquivo de especificação:** `features/configuracao_ponto_acesso.feature`.

**Pull Request:** [PR #5 — Configuração de ponto de acesso](https://github.com/gabrielpr208/UnB_RU/pull/5).


### 2.6. Validação de entrada

**História de usuário:** Como estudante, quero passar pela catraca apresentando minha identificação, para que minha entrada seja liberada e o valor da refeição seja debitado do meu saldo.

**Regras de negócio:**
- A identificação apresentada deve corresponder à matrícula de um estudante cadastrado.
- O estudante deve possuir saldo maior ou igual ao valor da refeição para ter a entrada autorizada.
- Quando a entrada for autorizada, a catraca deverá ser liberada.
- O valor da refeição somente deverá ser debitado quando a catraca for liberada.
- Caso o saldo seja insuficiente, a entrada deverá ser recusada e o saldo permanecerá inalterado.
- Identificações inválidas ou não cadastradas deverão impedir a liberação da catraca.

**Cenários de aceitação:**
- Entrada autorizada com identificação válida e saldo suficiente.
- Entrada recusada por saldo insuficiente.
- Tentativa de entrada com matrícula de tamanho inválido.
- Tentativa de entrada com caracteres não numéricos.
- Tentativa de entrada com identificação vazia.
- Tentativa de entrada com matrícula não cadastrada.

**Arquivo de especificação:** `features/validacao_entrada.feature`.

**Pull Request:** [PR #6 — Validação de entrada](https://github.com/gabrielpr208/UnB_RU/pull/6).



## 3. Distribuição de responsabilidades

### 3.1. Organização da equipe

A equipe da Sprint 1 é composta por três integrantes. Considerando a quantidade de histórias de usuário e atividades previstas, cada integrante poderá assumir mais de uma responsabilidade ao longo do desenvolvimento.

Os papéis de organização foram definidos da seguinte forma:

- **Scrum Master:** Gabriel Pinto
- **Product Owner:** Lucas Mendes
- **Equipe de desenvolvimento:** todos os três integrantes

A divisão das atividades considera a disponibilidade dos integrantes e as necessidades da Sprint, podendo ser ajustada durante sua execução.

### 3.2. Distribuição das funcionalidades

A tabela apresenta uma proposta inicial de divisão das histórias de usuário entre os integrantes.

| Funcionalidade | Responsável proposto |
|---|---|
| Cadastro de estudante | Gabriel Pinto |
| Recarga de saldo | Lucas Mendes |
| Visualização de extrato | Antonio |
| Autenticação de funcionário | Gabriel Pinto |
| Configuração de ponto de acesso | Lucas Mendes |
| Validaçãoção de entrada | Antonio |

**Observação:** a distribuição acima é provisória e deverá ser confirmada conforme as atividades efetivamente assumidas por cada integrante.

### 3.3. Responsabilidades adicionais

| Atividade | Responsável proposto |
|---|---|
| Configuração e organização do repositório | Gabriel Pinto |
| Acompanhamento das histórias de usuário | Lucas Mendes |
| Documentação da Sprint 1 na Wiki | Antonio |
| Revisão dos cenários BDD | Todos os integrantes |
| Organização dos Pull Requests | Todos os integrantes |
| Criação da release e preparação da entrega | Gabriel Pinto, com apoio da equipe |

### 3.4. Processo de revisão

O grupo utiliza branches específicas para organizar o desenvolvimento das funcionalidades, seguindo a convenção `feat/nome_da_funcionalidade`.

As contribuições são submetidas por meio de Pull Requests direcionados à branch `sprint-1`.

A equipe pretende adotar a **revisão cruzada**, na qual um integrante analisa as alterações propostas por outro antes da integração.

O objetivo é identificar inconsistências, melhorar a qualidade das especificações e compartilhar o conhecimento sobre o projeto.

A responsabilidade pela revisão poderá variar conforme a disponibilidade dos integrantes e a natureza da atividade.


## 4. Organização do Git e GitHub

### 4.1. Estrutura de branches

O desenvolvimento do projeto é organizado por meio de branches, permitindo que os integrantes trabalhem em funcionalidades diferentes sem interferir diretamente nas alterações dos colegas.

As principais branches são:

- **`main`:** branch principal do repositório, utilizada como referência para o projeto.
- **`sprint-1`:** branch destinada à integração das contribuições referentes à primeira Sprint.
- **`feat/nome_da_funcionalidade`:** branches individuais utilizadas para desenvolver e especificar cada funcionalidade.

Exemplos de branches utilizadas:

- `feat/cenario_cadastro_estudante`
- `feat/cenario_recarga_saldo`
- `feat/cenario_extrato`
- `feat/cenario_autenticacao_funcionario`
- `feat/cenario_configuracao_ponto_acesso`
- `feat/cenario_validacao_entrada`

### 4.2. Fluxo de desenvolvimento

O fluxo de trabalho proposto para a equipe segue as etapas:

1. Selecionar uma história de usuário ou atividade da Sprint.
2. Criar uma branch específica a partir da `sprint-1`.
3. Realizar as alterações necessárias e registrar os commits.
4. Enviar a branch para o repositório remoto.
5. Abrir um Pull Request direcionado à `sprint-1`.
6. Solicitar a revisão de outro integrante da equipe.
7. Realizar eventuais correções identificadas na revisão.
8. Integrar as alterações à `sprint-1` após aprovação.

Ao final da Sprint, a equipe deverá preparar a release correspondente e abrir o Pull Request de entrega para o repositório original, conforme as orientações da disciplina.

### 4.3. Padrão de commits

A equipe adotará a convenção **Conventional Commits**, com mensagens curtas e descritivas que identifiquem o tipo de alteração realizada.

O formato utilizado será:

`tipo: descrição da alteração`

Principais tipos:

| Tipo | Finalidade |
|---|---|
| `feat` | Adição de uma funcionalidade ou comportamento |
| `fix` | Correção de um erro |
| `docs` | Alterações na documentação |
| `test` | Adição ou modificação de testes |
| `refactor` | Reorganização do código sem mudança de comportamento |
| `chore` | Tarefas de manutenção e configuração |

Exemplos:

- `feat: adiciona cenarios de cadastro de estudante`
- `test: adiciona cenarios de recarga de saldo`
- `docs: documenta organizacao da sprint 1`
- `fix: corrige validacao de matricula`
- `chore: configura ambiente cucumber`

### 4.4. Política de Pull Requests

Para facilitar o acompanhamento das contribuições, a equipe adotará as seguintes diretrizes:

- Cada Pull Request deverá tratar de uma funcionalidade ou atividade específica.
- O título deverá identificar claramente o objetivo da alteração.
- A descrição deverá resumir as modificações realizadas.
- Os PRs deverão ser direcionados à branch `sprint-1`.
- Sempre que possível, a revisão será realizada por um integrante diferente do autor.
- Alterações solicitadas durante a revisão deverão ser resolvidas antes do merge.
- Conflitos de integração deverão ser corrigidos antes da aprovação final.

### 4.5. Política de revisão

A equipe adotará a revisão cruzada como prática de colaboração e controle de qualidade.

Durante a revisão, os integrantes deverão observar:

- Correspondência entre os cenários BDD e a história de usuário.
- Existência de cenários positivos e negativos.
- Cobertura de casos-limite relevantes.
- Clareza e consistência da escrita em Gherkin.
- Organização dos arquivos e respeito às convenções do projeto.

A distribuição dos revisores será flexível, considerando a disponibilidade dos três integrantes.

### 4.6. Repositórios e entrega

**Repositório original:**
https://github.com/neatzzy/UnB_RU

**Fork da equipe:**
https://github.com/gabrielpr208/UnB_RU

As contribuições da Sprint 1 serão consolidadas na branch `sprint-1` do fork da equipe.

A entrega será organizada por meio de uma release identificada por tag e de um Pull Request para o repositório original, conforme os requisitos da atividade.


## 5. Pontuação das histórias de usuário

### 5.1. Método de estimativa

Para estimar o esforço relativo das histórias de usuário, a equipe propõe utilizar Story Points, seguindo a sequência de Fibonacci simplificada:

`1, 2, 3, 5, 8, 13`

As estimativas consideram a complexidade das funcionalidades, as regras de negócio envolvidas, as incertezas técnicas e o esforço necessário para sua especificação e desenvolvimento.

Os Story Points não representam diretamente horas de trabalho.

### 5.2. Estimativas das histórias de usuário

A tabela apresenta uma proposta inicial de pontuação, sujeita à validação dos integrantes.

| História de usuário | Story Points |
|---|---:|
| Cadastro de estudante | 3 |
| Recarga de saldo | 8 |
| Visualização de extrato | 3 |
| Autenticação de funcionário | 5 |
| Configuração de ponto de acesso | 5 |
| Validação de entrada | 5 |
| **Total estimado** | **29** |

### 5.3. Planejamento da capacidade

A equipe é composta por três integrantes, que compartilham as responsabilidades de especificação, revisão e documentação.

Como esta é a primeira Sprint, ainda não existe um histórico de velocidade que permita prever com precisão a quantidade de Story Points que o grupo consegue concluir em cada ciclo.

Inicialmente, as estimativas serão utilizadas para orientar a distribuição das atividades e identificar histórias que exigem maior atenção.

### 5.4. Acompanhamento da velocidade

A velocidade será calculada ao final da Sprint, considerando apenas as histórias que atenderem aos critérios de conclusão definidos pela equipe.

A fórmula utilizada será:

**Velocidade = soma dos Story Points das histórias concluídas na Sprint**

Histórias parcialmente concluídas não serão contabilizadas na velocidade realizada.

O resultado poderá servir de referência para o planejamento das próximas Sprints.


## 6. Resumo das atividades da Sprint

### 6.1. Objetivo da Sprint

A primeira Sprint do projeto UnB RU tem como objetivo organizar o ambiente de desenvolvimento, definir o fluxo de colaboração da equipe e especificar os critérios de aceitação das histórias de usuário por meio de cenários BDD escritos em Gherkin.

Além das especificações, a Sprint contempla a documentação do processo de trabalho, a organização das contribuições no GitHub e a preparação dos artefatos exigidos para a entrega.

### 6.2. Atividades realizadas

Até o momento, foram identificadas as seguintes atividades no repositório:

- Criação e organização do fork da equipe.
- Criação da branch `sprint-1`.
- Preparação da estrutura inicial do projeto Ruby on Rails.
- Organização de branches individuais para as histórias de usuário.
- Elaboração dos cenários BDD de cadastro de estudante.
- Elaboração dos cenários BDD de recarga de saldo.
- Integração das especificações de cadastro e recarga à branch `sprint-1`.
- Definição dos papéis de Scrum Master e Product Owner.

### 6.3. Acompanhamento das atividades

A tabela abaixo apresenta uma referência inicial para acompanhar as entregas da Sprint.

| Atividade | Situação |
|---|---|
| Organização do repositório | Realizada |
| Estrutura inicial do projeto Rails | Realizada |
| Cenários de cadastro de estudante | Integrados |
| Cenários de recarga de saldo | Integrados |
| Cenários de visualização de extrato | Em revisão |
| Cenários de autenticação de funcionário | Em revisão |
| Cenários de configuração de ponto de acesso | Em revisão |
| Cenários de validação de entrada | Em revisão |
| Documentação da Sprint na Wiki | Em elaboração |
| Definição das estimativas em Story Points | Pendente de validação |
| Criação da release e tag | Pendente |
| Pull Request de entrega ao repositório original | Pendente |

**Observação:** as situações acima representam o estado identificado durante a elaboração da documentação e devem ser atualizadas conforme o andamento do projeto.

### 6.4. Critérios de conclusão

Para considerar uma especificação BDD concluída nesta Sprint, a equipe deverá verificar:

- Correspondência dos cenários com a história de usuário.
- Existência de cenários positivos e negativos.
- Cobertura de casos-limite relevantes.
- Clareza na escrita dos passos em Gherkin.
- Revisão das alterações por outro integrante, conforme a política definida.
- Integração do arquivo à branch `sprint-1`.

A conclusão da especificação não significa necessariamente que a funcionalidade já tenha sido implementada.

### 6.5. Próximas atividades

As próximas atividades previstas são:

1. Finalizar e revisar os cenários BDD restantes.
2. Confirmar a distribuição das responsabilidades.
3. Validar as estimativas de Story Points.
4. Revisar e concluir a documentação da Wiki.
5. Preparar a tag e a release da Sprint.
6. Abrir o Pull Request de entrega para o repositório original.
7. Desenvolver o relatório do modelo entidade-relacionamento, conforme as orientações da segunda etapa da entrega.

### 6.6. Considerações finais

A Sprint 1 estabelece a base organizacional e técnica para a continuidade do projeto UnB RU.

A utilização de branches individuais, Pull Requests, especificações BDD e documentação colaborativa busca facilitar a integração das contribuições e o acompanhamento das histórias de usuário.

O andamento das atividades será atualizado conforme as entregas forem revisadas e integradas.
