# Sprint 3 — UnB RU

## 1. Integrantes

| Integrante | Matrícula |
|---|---|
| Antonio Barros Coelho | 241038100 |
| Gabriel Pinto Rodrigues | 241002331 |
| Lucas Mendes de Albuquerque Barreto Fonseca | 241020750 |


## 2. Objetivo da Sprint

A Sprint 3 tem como foco a **refatoração e a documentação do código**, seguindo o capítulo 9 do livro. O código deve atender a:

| # | Critério | Meta |
|---|---|---|
| 1 | Complexidade ciclomática | < 10 por método |
| 2 | ABC Score | < 20 por método (valores próximos de 20 também devem ser revistos) |
| 3 | Cobertura dos testes (RSpec) | > 90% em cada controller e model do grupo |
| 4 | Happy Path e Sad Path | em todas as features do Cucumber e nos testes RSpec |
| 5 | Documentação com RDoc | todo método com descrição, argumentos, retorno e efeitos colaterais |

Além disso, foram implementados o **cadastro de funcionários** e a **gestão de funcionários** pelo administrador.


## 3. Resultado geral

Comparação entre a versão entregue na Sprint 2 (tag `sprint2`) e a versão final da Sprint 3 (branch `sprint-3`, já com a refatoração do PR [#71](https://github.com/gabrielpr208/UnB_RU/pull/71)):

| Métrica | Antes (Sprint 2) | Depois (Sprint 3) | Meta |
|---|---:|---:|---|
| **Complexidade ciclomática** | | | |
| Maior complexidade de um método | 8 | 7 | < 10 ✅ |
| Métodos com complexidade ≥ 6 | 5 | 1 | — |
| Complexidade média por método | 2,01 | 1,88 | — |
| **ABC Score / Flog (RubyCritic)** | | | |
| Maior nota Flog de um método | 51,1 | 17,5 | < 20 ✅ |
| Métodos com Flog ≥ 20 | 13 | 0 | 0 ✅ |
| Métodos com Flog entre 17 e 20 | 5 | 3 | — |
| Flog médio por método | 7,5 | 6,1 | — |
| Métodos com o alerta *HighComplexity* | 6 | 0 | 0 ✅ |
| **RubyCritic (geral)** | | | |
| Nota geral | 90,20 | 89,92 | — |
| Módulos com nota A / B / C | 33 / 10 / 6 | 36 / 9 / 7 | — |
| Módulos sem comentário (*IrresponsibleModule*) | 27 | 0 | 0 ✅ |
| Métodos com muitas instruções (*TooManyStatements*) | 12 | 4 | — |
| **Testes e documentação** | | | |
| Cobertura total (SimpleCov) | 99,49% | 99,63% | > 90% ✅ |
| Exemplos do RSpec | 634 | 736 | — |
| Cenários do Cucumber | 136 | 156 | todos passando ✅ |
| Métodos documentados (RDoc) | — | 244 de 244 (100%) | 100% ✅ |

**Sobre as ferramentas:**
- O **RubyCritic** avalia a complexidade dos métodos com o **Flog**, uma variação do ABC Score que dá pesos diferentes às atribuições, desvios e condições. As notas de Flog desta página são as que o RubyCritic usa.
- Para a **complexidade ciclomática**, o grupo optou pelo cop `Metrics/CyclomaticComplexity` do **RuboCop**, que já faz parte do projeto e calcula a mesma métrica do Saikuro (a complexidade de McCabe). O Saikuro não foi usado porque não funciona nas versões atuais do Ruby: ele depende do tokenizador `RubyToken` do `irb`, que foi removido, e falha ao carregar (`uninitialized constant TokenCounter::RubyToken`).
- A queda pequena na nota geral do RubyCritic vem dos módulos novos (cadastro e gestão de funcionários) e de trechos de código parecidos entre as telas de administração (*DuplicateCode*: 14 → 18). Não há método acima dos limites.


## 4. Refatorações

Todas as refatorações aplicaram **Extrair Método** (*Extract Method*): trechos de métodos longos ou com muitas condições viraram métodos menores, com nomes que descrevem o que fazem. O comportamento não mudou; os testes do RSpec e do Cucumber continuaram passando.

| Método | Arquivo | PR | Complexidade (antes → depois) | Flog (antes → depois) | O que foi feito |
|---|---|---|---:|---:|---|
| `descricao_dos_filtros` | `app/pdfs/extrato_pdf.rb` | [#61](https://github.com/gabrielpr208/UnB_RU/pull/61) | 6 → 2 | 51,1 → 10,1 | Extraídos `descricao_do_periodo` e `descricao_da_faixa_de_valor` |
| `rodape` | `app/pdfs/documento_pdf.rb` | [#61](https://github.com/gabrielpr208/UnB_RU/pull/61) | 2 → 2 | 48,2 → 4,4 | Extraídos `data_de_geracao`, `numeracao_das_paginas` e `topo_do_rodape` |
| `gerar` | `app/models/codigo_pix.rb` | [#62](https://github.com/gabrielpr208/UnB_RU/pull/62) | 1 → 1 | 47,7 → 10,9 | Extraído `campos`, que monta os pares do código PIX |
| `conteudo` | `app/pdfs/extrato_pdf.rb` | [#61](https://github.com/gabrielpr208/UnB_RU/pull/61) | 1 → 1 | 30,3 → 3,0 | Extraídos `dados_do_estudante`, `tabela_de_movimentacoes` e `resumo` |
| `processar` | `app/models/validacao_entrada.rb` | [#63](https://github.com/gabrielpr208/UnB_RU/pull/63) | 4 → 4 | 28,1 → 7,9 | Extraídos `cobrar` e `liberar` |
| `validar_faixa_de_valor` | `app/models/extrato.rb` | [#63](https://github.com/gabrielpr208/UnB_RU/pull/63) | 8 → 4 | 24,0 → 13,3 | Extraído `validar_valor_numerico` |
| `validar_cartao` | `app/models/pagamento_cartao.rb` | [#62](https://github.com/gabrielpr208/UnB_RU/pull/62) | 7 → 4 | 21,0 → 11,3 | Extraído `validar_preenchimento` |
| `cabecalho` | `app/pdfs/documento_pdf.rb` | [#61](https://github.com/gabrielpr208/UnB_RU/pull/61) | 1 → 1 | 22,5 → 12,2 | Extraído `linha_divisoria` |
| `validar_validade` | `app/models/pagamento_cartao.rb` | [#60](https://github.com/gabrielpr208/UnB_RU/pull/60), [#62](https://github.com/gabrielpr208/UnB_RU/pull/62) | 8 → 3 | 27,7 → 9,7 | Extraídos `ano_completo` e `fim_da_validade` |
| `validar_valor` | `app/models/recarga.rb` | [#62](https://github.com/gabrielpr208/UnB_RU/pull/62) | 5 → 2 | 24,3 → 3,7 | Extraído `erro_do_valor` |
| `conteudo` | `app/pdfs/relatorio_pdf.rb` | [#61](https://github.com/gabrielpr208/UnB_RU/pull/61) | 4 → 1 | 22,3 → 2,0 | Extraídos `tabela_de_totais` e `tabela_de_acessos` |
| `validar_catraca` | `app/models/configuracao_ponto_acesso.rb` | [#63](https://github.com/gabrielpr208/UnB_RU/pull/63) | 5 → 2 | 20,2 → 3,7 | Extraído `erro_da_catraca` |
| `pdf` | `app/controllers/extratos_controller.rb` | [#63](https://github.com/gabrielpr208/UnB_RU/pull/63) | 3 → 3 | 20,2 → 11,5 | Extraídos `voltar_ao_extrato` e `nome_do_pdf` |
| `create` | `app/controllers/sessoes_controller.rb` | [#71](https://github.com/gabrielpr208/UnB_RU/pull/71) | 2 → 2 | 18,1 → 9,8 | Extraídos `recusar_login` e `Autenticacao#concluir_login` |
| `create` | `app/controllers/controle/sessoes_controller.rb` | [#71](https://github.com/gabrielpr208/UnB_RU/pull/71) | 2 → 2 | 18,1 → 9,8 | Extraídos `recusar_login` e `Autenticacao#concluir_login` |
| `totais` | `app/models/relatorio_acessos.rb` | [#71](https://github.com/gabrielpr208/UnB_RU/pull/71) | 4 → 3 | 18,0 → 5,8 | Extraídos `totais_por_catraca` e `contar_por` |

Também em [#63](https://github.com/gabrielpr208/UnB_RU/pull/63), o código que criava o usuário no cadastro de estudante foi movido para o concern `CadastroDeUsuario` (`app/models/concerns/cadastro_de_usuario.rb`), compartilhado com o novo cadastro de funcionário, o que evita duplicação entre os dois formulários. Da mesma forma, em [#71](https://github.com/gabrielpr208/UnB_RU/pull/71), o trecho idêntico do login de estudante e do login de funcionário (abrir a sessão e redirecionar) passou para `Autenticacao#concluir_login`.

### 4.1. Métodos próximos dos limites

A especificação pede atenção também aos métodos com valores próximos de 20. Os três com Flog acima de 18 foram refatorados em [#71](https://github.com/gabrielpr208/UnB_RU/pull/71) (ver a tabela acima). Na versão final, estes são os que mais se aproximam do limite:

| Método | Arquivo | Flog | Complexidade |
|---|---|---:|---:|
| `iniciar_sessao_para` | `app/controllers/concerns/autenticacao.rb` | 17,5 | 2 |
| `data_de_geracao` | `app/pdfs/documento_pdf.rb` | 17,4 | 1 |
| `tabela` | `app/pdfs/documento_pdf.rb` | 17,1 | 2 |

Os três estão abaixo de 20 e são curtos (de 3 a 8 linhas): a nota vem principalmente das opções passadas às bibliotecas (o cookie da sessão e o Prawn, no PDF). Ficam como candidatos a uma próxima rodada de refatoração.


## 5. Cobertura dos testes (SimpleCov)

Cobertura de linhas de cada controller e model implementado pelo grupo, antes e depois da Sprint 3:

| Arquivo | Antes | Depois |
|---|---:|---:|
| `app/controllers/application_controller.rb` | 100% | 100% |
| `app/controllers/cadastros_controller.rb` | 100% | 100% |
| `app/controllers/cardapios_controller.rb` | 100% | 100% |
| `app/controllers/concerns/autenticacao.rb` | 100% | 100% |
| `app/controllers/controle/base_controller.rb` | 100% | 100% |
| `app/controllers/controle/catracas_controller.rb` | 100% | 100% |
| `app/controllers/controle/entradas_controller.rb` | 100% | 100% |
| `app/controllers/controle/funcionarios_controller.rb` | — | 100% |
| `app/controllers/controle/historicos_controller.rb` | 100% | 100% |
| `app/controllers/controle/inicio_controller.rb` | 100% | 100% |
| `app/controllers/controle/pontos_acesso_controller.rb` | 100% | 100% |
| `app/controllers/controle/relatorios_controller.rb` | 100% | 100% |
| `app/controllers/controle/restaurantes_controller.rb` | 100% | 100% |
| `app/controllers/controle/sessoes_controller.rb` | 95,8% | 96,0% |
| `app/controllers/extratos_controller.rb` | 100% | 100% |
| `app/controllers/inicio_controller.rb` | 100% | 100% |
| `app/controllers/recargas_controller.rb` | 100% | 100% |
| `app/controllers/sessoes_controller.rb` | 95,0% | 95,2% |
| `app/models/acesso.rb` | 100% | 100% |
| `app/models/cadastro_estudante.rb` | 100% | 100% |
| `app/models/cadastro_funcionario.rb` | — | 100% |
| `app/models/cardapio.rb` | 100% | 100% |
| `app/models/catraca.rb` | 100% | 100% |
| `app/models/codigo_pix.rb` | 100% | 100% |
| `app/models/concerns/cadastro_de_usuario.rb` | — | 100% |
| `app/models/concerns/especializacao_de_usuario.rb` | 100% | 100% |
| `app/models/configuracao_ponto_acesso.rb` | 100% | 100% |
| `app/models/current.rb` | 100% | 100% |
| `app/models/estudante.rb` | 100% | 100% |
| `app/models/extrato.rb` | 100% | 100% |
| `app/models/funcionario.rb` | 100% | 100% |
| `app/models/horario_de_refeicao.rb` | 100% | 100% |
| `app/models/item_cardapio.rb` | 100% | 100% |
| `app/models/movimentacao.rb` | 100% | 100% |
| `app/models/pagamento_cartao.rb` | 100% | 100% |
| `app/models/ponto_acesso.rb` | 100% | 100% |
| `app/models/preco_refeicao.rb` | 100% | 100% |
| `app/models/recarga.rb` | 100% | 100% |
| `app/models/relatorio_acessos.rb` | 100% | 100% |
| `app/models/restaurante.rb` | 100% | 100% |
| `app/models/sessao.rb` | 100% | 100% |
| `app/models/usuario.rb` | 100% | 100% |
| `app/models/validacao_entrada.rb` | 100% | 100% |
| `app/models/valor_monetario.rb` | 100% | 100% |
| `app/pdfs/documento_pdf.rb` | 95,1% | 97,0% |
| `app/pdfs/extrato_pdf.rb` | 100% | 100% |
| `app/pdfs/relatorio_pdf.rb` | 100% | 100% |
| **Total** | **99,49%** | **99,63%** |

Todos os arquivos estão acima de 90%. A cobertura de "antes" foi medida rodando o SimpleCov sobre o código da tag `sprint2`, já que a gema só foi adicionada nesta Sprint.


## 6. Happy Path, Sad Path e documentação

**Testes:** todas as 16 features do Cucumber têm cenários felizes e tristes, inclusive as novas `cadastro_funcionario.feature` e `gerencia_funcionarios.feature`. Na versão final, o RSpec roda 736 exemplos sem falhas e o Cucumber, 156 cenários, todos passando.

**RDoc:** os 244 métodos de `app/` estão documentados (`rdoc -C` informa 100%). Cada método segue o mesmo formato:

```ruby
# Remove o restaurante, a não ser que ele tenha catracas.
#
# Argumentos:: nenhum.
# Retorno::
#   - o próprio restaurante, quando a remoção dá certo;
#   - +false+ quando o restaurante tem catracas cadastradas.
# Efeitos colaterais::
#   apaga o restaurante do banco. Na recusa, nada é apagado e o motivo fica em <tt>errors[:base]</tt>.
def remover
```

As opções da documentação ficam em `.rdoc_options` (título "RU UnB", saída em `doc/`) e os arquivos documentados, em `.document` (`app/**/*.rb`).

### 6.1. Alterações nas features

A especificação pede que as features já definidas não sejam alteradas. Nesta Sprint, quatro arquivos `.feature` mudaram. Os cenários continuam cobrindo os mesmos comportamentos, e os motivos estão abaixo:

| Feature | Alteração | PR | Motivo |
|---|---|---|---|
| `cardapio_refeicao_atual.feature` | Horários das refeições passaram a ser 06:00–10:59 (café da manhã), 11:00–16:59 (almoço) e 17:00–22:00 (jantar) | [#67](https://github.com/gabrielpr208/UnB_RU/pull/67) | Ajuste da regra de negócio dos horários, feito junto no model `HorarioDeRefeicao` para que a feature continue descrevendo o comportamento do sistema |
| `cardapio_refeicao_atual.feature` | Exemplos de "fora do horário" reduzidos de 6 para 2 | [#67](https://github.com/gabrielpr208/UnB_RU/pull/67) | Com os novos horários, não há mais intervalo entre as refeições; continuam os casos antes da primeira refeição (05:59) e depois da última (22:01), que mantêm o caminho triste do cenário |
| `extrato.feature` e `pdf_historico_estudante.feature` | Cenário de extrato vazio passou de "(feliz)" para "(triste)" | [#69](https://github.com/gabrielpr208/UnB_RU/pull/69) | Correção de rótulo: o estudante sem movimentações não obtém o extrato esperado, o que é um caminho triste. Os passos não mudaram |
| `login_estudante.feature` | Tag `@issue-1` | [#69](https://github.com/gabrielpr208/UnB_RU/pull/69) | Identificação da issue, como nas demais features. Nenhum cenário mudou |

As refatorações da Sprint 3 (seção 4) não alteraram nenhuma feature: todos os cenários continuaram passando antes e depois de cada uma.


## 7. Como reproduzir as análises

```bash
# Cobertura (SimpleCov): gera coverage/index.html
bundle exec rspec

# Documentação (RDoc): gera doc/index.html; com -C, mostra só a cobertura da documentação
bundle exec rdoc
bundle exec rdoc -C

# RubyCritic (Flog, Reek e Flay): gera tmp/rubycritic/overview.html
gem install rubycritic
rubycritic app

# Nota Flog de cada método, da maior para a menor
flog -a -m app

# Complexidade ciclomática de cada método (RuboCop, no lugar do Saikuro)
bundle exec rubocop --only Metrics/CyclomaticComplexity app
```

O último comando só lista os métodos acima do limite configurado no RuboCop. Para ver todos, use uma configuração com `Metrics/CyclomaticComplexity: { Max: 0 }`.


## 8. Funcionalidades novas

| Funcionalidade | Especificação | Pull Request |
|---|---|---|
| Cadastro de funcionário pelo administrador | `cadastro_funcionario.feature` | [#58](https://github.com/gabrielpr208/UnB_RU/pull/58) |
| Edição e remoção de funcionários | `gerencia_funcionarios.feature` | [#59](https://github.com/gabrielpr208/UnB_RU/pull/59) |

Os horários das refeições também foram ajustados no `HorarioDeRefeicao` ([#67](https://github.com/gabrielpr208/UnB_RU/pull/67)), e o Cucumber passou a fazer parte do CI local (`config/ci.rb`).


## 9. Uso de Inteligência Artificial

- **Ferramenta:** Claude, da Anthropic, usado pelo Claude Code.
- **Em que parte:** apoio na medição das métricas (RubyCritic, Flog, SimpleCov, RDoc e RuboCop) e na redação desta página da Wiki.
- **Estratégia:** os números foram obtidos rodando as ferramentas sobre o código da tag `sprint2` e da branch `sprint-3`, e o texto foi revisado pelo grupo antes da publicação.
