# Sprint 2 — UnB RU

## 1. Integrantes e papéis

| Integrante       | Matrícula | Papel         |
|------------------|-----------|---------------|
| Antonio Coelho   | 241038100 | Desenvolvedor |
| Gabriel Pinto    | 241002331 | Scrum Master  |
| Lucas Mendes     | 241020750 | Product Owner |


## 2. Objetivo da Sprint

A Sprint 2 tem como objetivo **implementar** as funcionalidades especificadas em BDD na Sprint 1 (e nas especificações adicionadas depois), com:

- os cenários do Cucumber (`features/*.feature`) passando;
- testes unitários e de requisição em RSpec (`spec/`);
- documentação nesta Wiki, com os responsáveis por cada funcionalidade;
- acompanhamento das tarefas no kanban do GitHub (Backlog, Doing, Done, Accepted);
- uma branch de versão, sem commits depois do Pull Request de entrega.

O modelo de dados que orienta a implementação está em [`docs/modelo_er.md`](https://github.com/gabrielpr208/UnB_RU/blob/sprint-2/docs/modelo_er.md).


## 3. Situação das funcionalidades

| # | Funcionalidade | Especificação | Responsável | Pull Request | Situação |
|---|---|---|---|---|---|
| 1 | Cadastro de estudante | `cadastro_estudante.feature` | Gabriel Pinto | [#40](https://github.com/gabrielpr208/UnB_RU/pull/40) | Integrada |
| — | Login do estudante | `login_estudante.feature` | Gabriel Pinto | [#41](https://github.com/gabrielpr208/UnB_RU/pull/41) | Integrada |
| 2 | Recarga de saldo | `recarga_saldo.feature` | Gabriel Pinto | [#42](https://github.com/gabrielpr208/UnB_RU/pull/42) | Integrada |
| 3 | Extrato e histórico de refeições | `extrato.feature` | Gabriel Pinto | [#43](https://github.com/gabrielpr208/UnB_RU/pull/43) | Integrada |
| 4 | Autenticação do funcionário | `autenticacao_funcionario.feature` | Gabriel Pinto | [#44](https://github.com/gabrielpr208/UnB_RU/pull/44) | Integrada |
| 5 | Configuração de ponto de acesso | `configuracao_ponto_acesso.feature` | Gabriel Pinto | [#48](https://github.com/gabrielpr208/UnB_RU/pull/48) | Integrada |
| 6 | Validação de entrada | `validacao_entrada.feature` | Lucas Mendes | [#53](https://github.com/gabrielpr208/UnB_RU/pull/53) | Integrada |
| 7 | Histórico da catraca | `historico_catraca.feature` | Lucas Mendes | [#56](https://github.com/gabrielpr208/UnB_RU/pull/56) | Integrada |
| 8.1 | Gerência de restaurantes | `gerencia_restaurantes.feature` | Antonio Coelho | [#46](https://github.com/gabrielpr208/UnB_RU/pull/46) | Integrada |
| 8.2 | Gerência de catracas | `gerencia_catracas.feature` | Antonio Coelho | [#49](https://github.com/gabrielpr208/UnB_RU/pull/49) | Integrada |
| 9 | Relatório global de acessos | `relatorio_global.feature` | Antonio Coelho | [#54](https://github.com/gabrielpr208/UnB_RU/pull/54) | Integrada |
| 10 | Cardápio da refeição atual | `cardapio_refeicao_atual.feature` | Antonio Coelho | [#45](https://github.com/gabrielpr208/UnB_RU/pull/45) | Integrada |
| 11 | PDF do histórico do estudante | `pdf_historico_estudante.feature` | Antonio Coelho | [#50](https://github.com/gabrielpr208/UnB_RU/pull/50) | Integrada |
| 12 | PDF do relatório de operação | `pdf_relatorio.feature` | Antonio Coelho | [#55](https://github.com/gabrielpr208/UnB_RU/pull/55) | Integrada |

Também foram integrados: a correção de conflitos de merge ([#47](https://github.com/gabrielpr208/UnB_RU/pull/47), Gabriel Pinto), a correção do comentário da rota do cardápio ([#51](https://github.com/gabrielpr208/UnB_RU/pull/51), Antonio Coelho) e um teste adicional da regra de nome único de restaurante ([#52](https://github.com/gabrielpr208/UnB_RU/pull/52), Antonio Coelho). O modelo ER definitivo foi elaborado por Lucas Mendes.

**Dependências entre as funcionalidades:** 8.1 → 8.2 → 5 → 6 → 7, 9 → 12. A 11 depende apenas da 3.


## 4. Funcionalidades implementadas

### 4.1. Cadastro e login do estudante (1)

**História de usuário:** Como estudante, quero me cadastrar com minha matrícula e entrar com matrícula e senha, para consultar meu saldo e adicionar créditos.

**Regras de negócio:** matrícula com exatamente 9 dígitos e única; nome, e-mail e senha obrigatórios; senha com no mínimo 6 caracteres e igual à confirmação; login recusado com mensagem genérica, sem indicar qual campo está errado; páginas do estudante acessíveis só a quem está logado.

**Implementação:** `Usuario` guarda nome, e-mail e senha (com `has_secure_password`), e `Estudante` especializa o usuário com matrícula e saldo. O formulário de cadastro é o model `CadastroEstudante`. O login usa sessões gravadas no banco (`Sessao`) e o concern `Autenticacao`, compartilhado por todos os controllers.

**Responsável:** Gabriel Pinto · **PRs:** [#40](https://github.com/gabrielpr208/UnB_RU/pull/40), [#41](https://github.com/gabrielpr208/UnB_RU/pull/41)

### 4.2. Recarga de saldo (2)

**História de usuário:** Como estudante, quero adicionar créditos via PIX ou cartão de crédito, para ter saldo para acessar os restaurantes.

**Regras de negócio:** valor entre R$ 1,00 e R$ 1.000,00; o código PIX expira em 1 minuto e o saldo só entra ao confirmar dentro do prazo; no cartão, número com 16 dígitos, validade não vencida e CVV com 3 dígitos, com crédito imediato.

**Implementação:** model `Recarga` (método, status pendente/confirmada/expirada, código PIX e prazo), `CodigoPix` (código e QR Code fictícios) e `PagamentoCartao` (validação dos dados do cartão). Controller `RecargasController`.

**Responsável:** Gabriel Pinto · **PR:** [#42](https://github.com/gabrielpr208/UnB_RU/pull/42)

### 4.3. Extrato e histórico de refeições (3)

**História de usuário:** Como estudante, quero visualizar meu extrato de recargas e o histórico de refeições, para ter controle sobre meus gastos.

**Regras de negócio:** só o extrato do estudante logado; tipo, valor, data e hora de cada movimentação, da mais recente para a mais antiga; recargas só depois de confirmadas; filtros combináveis por tipo, período e faixa de valor.

**Implementação:** model `Extrato` (junta recargas confirmadas e acessos e aplica os filtros), `Movimentacao` (uma linha do extrato) e `Acesso` (refeição paga com o saldo). Controller `ExtratosController`.

**Responsável:** Gabriel Pinto · **PR:** [#43](https://github.com/gabrielpr208/UnB_RU/pull/43)

### 4.4. Autenticação do funcionário (4)

**História de usuário:** Como funcionário do restaurante, quero fazer login na Aplicação de Controle, para operar o sistema de forma segura.

**Regras de negócio:** só funcionários acessam a Aplicação de Controle; login com SIAPE e senha; mensagem de erro genérica; estudantes não têm acesso.

**Implementação:** model `Funcionario` (SIAPE de 7 dígitos e o indicador `administrador`), área `/controle` com o `Controle::BaseController`, que restringe o acesso a funcionários, e `Controle::SessoesController` para o login.

**Responsável:** Gabriel Pinto · **PR:** [#44](https://github.com/gabrielpr208/UnB_RU/pull/44)

### 4.5. Configuração de ponto de acesso (5)

**História de usuário:** Como funcionário, logo após o login, quero selecionar o restaurante e a catraca em que vou operar, para que o sistema aplique as regras e registre os acessos corretamente.

**Regras de negócio:** o ponto de acesso é identificado pelo restaurante e pelo número da catraca (2 dígitos); restaurante e catraca precisam existir; configuração inválida mantém o funcionário na tela de seleção.

**Implementação:** model `PontoAcesso` (funcionário, catraca, início e fim; um ponto em aberto por funcionário e por catraca) e o formulário `ConfiguracaoPontoAcesso`. Controller `Controle::PontosAcessoController`.

**Responsável:** Gabriel Pinto · **PR:** [#48](https://github.com/gabrielpr208/UnB_RU/pull/48)

### 4.6. Gerência de restaurantes (8.1)

**História de usuário:** Como administrador, quero cadastrar, editar e remover restaurantes, para que os funcionários possam selecioná-los na Aplicação de Controle.

**Regras de negócio:** nome e campus obrigatórios; nome entre 3 e 50 caracteres e único (sem diferenciar maiúsculas de minúsculas e ignorando espaços sobrando); campus entre Darcy Ribeiro, Gama, Ceilândia e Planaltina; restaurante com catracas não pode ser removido.

**Implementação:**
- Model `Restaurante`, com as validações e o método `remover`, que recusa a remoção quando há catracas. No banco, o nome tem índice único e o campus tem uma *check constraint*.
- `Controle::RestaurantesController` em `/controle/restaurantes` (listar, cadastrar, editar e remover).
- Acesso restrito a administradores pelo `somente_administradores`, no `Controle::BaseController`; um funcionário comum volta para o início com "Acesso permitido apenas para administradores".
- Aba "Restaurantes", visível só para administradores.

**Testes:** `spec/models/restaurante_spec.rb`, `spec/requests/controle/restaurantes_spec.rb` e `features/step_definitions/gerencia_restaurantes_steps.rb`.

**Responsável:** Antonio Coelho · **PRs:** [#46](https://github.com/gabrielpr208/UnB_RU/pull/46), [#52](https://github.com/gabrielpr208/UnB_RU/pull/52)

### 4.7. Gerência de catracas (8.2)

**História de usuário:** Como administrador, quero cadastrar, editar e remover as catracas físicas de cada restaurante, para que os funcionários possam selecioná-las na Aplicação de Controle.

**Regras de negócio:** toda catraca pertence a um restaurante; identificador obrigatório, com 2 dígitos numéricos e único dentro do restaurante; catraca em uso (selecionada por um funcionário) não pode ser removida.

**Implementação:**
- Model `Catraca`, com as validações; `em_uso?` (há ponto de acesso em aberto nela) e `remover`, que recusa a remoção de catraca em uso.
- `Controle::CatracasController` em `/controle/catracas`, só para administradores.
- A lista mostra a situação de cada catraca: "Livre" ou "Em uso" com o nome do funcionário.
- O cenário "a catraca deve estar disponível para seleção" é verificado configurando de fato o ponto de acesso, pela tela da funcionalidade 5.

**Testes:** `spec/models/catraca_spec.rb`, `spec/requests/controle/catracas_spec.rb` e `features/step_definitions/gerencia_catracas_steps.rb`.

**Responsável:** Antonio Coelho · **PR:** [#49](https://github.com/gabrielpr208/UnB_RU/pull/49)

### 4.8. Cardápio da refeição atual (10)

**História de usuário:** Como estudante, quero ver o cardápio da refeição que está sendo servida agora, com as opções padrão, ovolactovegetariana e vegetariana estrita, para saber o que será servido antes de ir ao restaurante.

**Regras de negócio:** horários de café da manhã (07:00–09:00), almoço (11:00–14:30) e jantar (17:00–19:30), com início e fim inclusivos; fora do horário, o sistema informa a próxima refeição; opções não cadastradas aparecem como indisponíveis; sem cardápio cadastrado, o sistema informa que ele ainda não foi divulgado.

**Implementação:**
- Models `Cardapio` (uma refeição em uma data) e `ItemCardapio` (prato de cada variante).
- `HorarioDeRefeicao`: horários das refeições e cálculo da refeição atual e da próxima.
- `CardapiosController#show` em `/cardapio` e aba "Cardápio" no Portal do Estudante.
- O `db/seeds.rb` cadastra os cardápios dos próximos 7 dias a partir de `cardapio.json`.

**Testes:** `spec/models/cardapio_spec.rb`, `spec/models/item_cardapio_spec.rb`, `spec/models/horario_de_refeicao_spec.rb`, `spec/requests/cardapios_spec.rb` e `features/step_definitions/cardapio_refeicao_atual_steps.rb`.

**Responsável:** Antonio Coelho · **PRs:** [#45](https://github.com/gabrielpr208/UnB_RU/pull/45), [#51](https://github.com/gabrielpr208/UnB_RU/pull/51)

### 4.9. PDF do histórico do estudante (11)

**História de usuário:** Como estudante, quero exportar meu extrato e histórico de refeições em PDF, para controlar melhor minhas finanças.

**Regras de negócio:** o PDF é sempre o do estudante logado; exibe as movimentações no mesmo formato do extrato; sem movimentações, o sistema informa e o PDF não é gerado.

**Implementação:**
- Gems `prawn` e `prawn-table` geram o PDF; `pdf-reader`, só nos testes, lê o texto do documento.
- `DocumentoPdf`: base reutilizável para os PDFs (cabeçalho, tabela, rodapé com data de geração e numeração de páginas). A funcionalidade 12 pode herdar dela.
- `ExtratoPdf`: dados do estudante, movimentações, resumo e os filtros aplicados.
- `ExtratosController#pdf` em `/extrato/pdf` e o botão "Exportar PDF" na tela do extrato, que leva junto os filtros aplicados.

**Testes:** `spec/requests/extrato_pdf_spec.rb` e `features/step_definitions/pdf_historico_estudante_steps.rb`.

**Responsável:** Antonio Coelho · **PR:** [#50](https://github.com/gabrielpr208/UnB_RU/pull/50)


### 4.10. Validação de entrada (6)

**História de usuário:** Como estudante, quero passar pela catraca apresentando minha identificação, para que minha entrada seja liberada e a refeição debitada do meu saldo.

**Regras de negócio:** a identificação deve ser a matrícula de um estudante cadastrado; o saldo deve ser maior ou igual ao preço da refeição; o débito só acontece quando a catraca é liberada; só as entradas liberadas são registradas no histórico da catraca.

**Implementação:**
- Model `PrecoRefeicao`: preço de cada refeição. O preço cobrado é o da refeição em andamento, pelos horários do `HorarioDeRefeicao`.
- `ValidacaoEntrada`: confere a matrícula e o saldo, debita o saldo e registra o acesso numa transação.
- Cada `Acesso` passa a guardar a catraca em que aconteceu.
- Tela "Operar catraca" (`Controle::EntradasController`, em `/controle/entrada`), que exige um ponto de acesso configurado e mostra se a catraca foi liberada ou continua bloqueada.

**Responsável:** Lucas Mendes · **PR:** [#53](https://github.com/gabrielpr208/UnB_RU/pull/53)

### 4.11. Histórico da catraca (7)

**História de usuário:** Como funcionário, quero ver o histórico dos acessos registrados apenas na catraca que estou gerenciando, para fazer auditorias e conferências locais.

**Regras de negócio:** o histórico é só da catraca do ponto de acesso atual; mostra a identificação do estudante, a data e a hora; do acesso mais recente para o mais antigo.

**Implementação:** `Controle::HistoricosController` em `/controle/historico`, com a aba "Histórico". Sem catraca configurada, o funcionário é levado à configuração do ponto de acesso.

**Responsável:** Lucas Mendes · **PR:** [#56](https://github.com/gabrielpr208/UnB_RU/pull/56)

### 4.12. Relatório global de acessos (9)

**História de usuário:** Como administrador, quero ver o histórico completo dos acessos, podendo filtrar e agrupar por restaurante e por catraca, para ter uma visão gerencial da operação.

**Regras de negócio:** do acesso mais recente para o mais antigo; o filtro por catraca exige um restaurante selecionado e mostra só as catracas dele; o agrupamento mostra o total de cada restaurante ou catraca; filtros sem resultados mostram uma mensagem informativa.

**Implementação:**
- Model `RelatorioAcessos`: filtros, ordenação e totais agrupados.
- `Controle::RelatoriosController` em `/controle/relatorio`, só para administradores, com a aba "Relatório".
- O filtro de catraca se atualiza ao trocar o restaurante. Sem JavaScript, basta clicar em "Filtrar".

**Testes:** `spec/models/relatorio_acessos_spec.rb`, `spec/requests/controle/relatorios_spec.rb` e `features/step_definitions/relatorio_global_steps.rb`.

**Responsável:** Antonio Coelho · **PR:** [#54](https://github.com/gabrielpr208/UnB_RU/pull/54)

### 4.13. PDF do relatório de operação (12)

**História de usuário:** Como administrador geral, quero exportar o Relatório Global de Operação, para fins de auditoria interna.

**Regras de negócio:** só administradores podem gerar o relatório; para cada acesso, exibe estudante, restaurante, catraca, data e hora, do mais recente para o mais antigo; exibe o total de cada restaurante, inclusive os sem acessos, e o total geral.

**Implementação:**
- `RelatorioPdf`: herda o `DocumentoPdf` da funcionalidade 11. Traz os totais por restaurante, com o total geral, e todos os acessos.
- Botão "Exportar relatório global (PDF)" na tela do relatório (`/controle/relatorio/pdf`). O relatório é sempre global e ignora os filtros da tela.
- Um funcionário que não é administrador recebe "Acesso restrito a administrador geral".

**Testes:** `spec/requests/controle/relatorio_pdf_spec.rb` e `features/step_definitions/pdf_relatorio_steps.rb`.

**Responsável:** Antonio Coelho · **PR:** [#55](https://github.com/gabrielpr208/UnB_RU/pull/55)

## 5. Testes

Os testes são executados com:

```bash
bundle exec rspec
bundle exec cucumber
```

Situação da branch `sprint-2` em 15/11/2026:

| Suíte | Resultado |
|---|---|
| RSpec | 634 exemplos, 0 falhas |
| Cucumber | 136 cenários, todos passando (790 passos) |


## 6. Organização do trabalho

### 6.1. Branches e Pull Requests

- Cada funcionalidade é desenvolvida em uma branch própria (`feat/...`; correções em `fix/...`; testes em `test/...`), criada a partir da `sprint-2`.
- As contribuições entram na `sprint-2` por Pull Request. A `sprint-1` já foi entregue e não recebe commits.
- Os commits seguem o padrão Conventional Commits em português (`feat:`, `fix:`, `test:`, `docs:`).

### 6.2. Kanban

As tarefas são acompanhadas no quadro do GitHub Projects, com as colunas:

| Coluna | Significado |
|---|---|
| Backlog | Funcionalidade especificada, ainda não iniciada |
| Doing | Em desenvolvimento ou com Pull Request aberto |
| Done | Pull Request integrado à `sprint-2` |
| Accepted | Funcionalidade conferida por um integrante |

Cada funcionalidade tem duas issues: uma de implementação e uma de testes.

### 6.3. Entrega

Ao final da Sprint, é criada uma branch de versão a partir da `sprint-2`, sem commits depois do Pull Request de entrega.


## 7. Uso de Inteligência Artificial

Conforme exigido pela disciplina, declaramos o uso de IA generativa no desenvolvimento.

- **Ferramenta:** Claude, da Anthropic, usado pelo Claude Code.
- **Em que parte:** apoio na implementação das funcionalidades e dos testes (RSpec e Cucumber), nas descrições dos Pull Requests e na redação desta Wiki.
- **Estratégia:** a IA parte dos cenários BDD e do modelo ER definidos pelo grupo e segue as convenções do projeto. Todo código gerado passa pelos testes e pela revisão de um integrante antes de entrar na `sprint-2`.

Os integrantes revisaram e são capazes de explicar o código gerado.


## 8. Pendências

| Atividade | Situação |
|---|---|
| Atualização do kanban | Pendente |
| Branch de versão da Sprint 2 | Pendente |
