# Observatório de Escolas

[English](README.md) | **Português**

**Um projeto de ponta a ponta no Microsoft Fabric com dados públicos da educação brasileira: dos arquivos brutos do governo até um modelo semântico lido por um relatório, um agente de IA e um notebook de ML.**

Microsoft Fabric · Lakehouse (PySpark) · Warehouse (T-SQL) · modelo semântico Direct Lake · Power BI · Fabric data agent · Semantic Link

> 🚧 **Em construção.** O setup está pronto (Git integration, `main` protegida, workspace do Fabric ligado a este repositório) e o primeiro marco começou. O [roteiro](#roteiro) mostra o que já existe e o que vem a seguir. Este README descreve o desenho-alvo e é atualizado a cada marco.

## A pergunta

**Quais escolas entregam mais aprendizado do que o contexto socioeconômico delas prevê, e o que as distingue?**

É uma pergunta de "desvio positivo". Rankings brutos premiam sobretudo as escolas com alunos de maior renda; o sinal útil é a diferença entre o resultado da escola e o resultado que o contexto dela preveria. Essa diferença é o resíduo de uma regressão: a pergunta pede ML, e pede um modelo confiável antes que alguém leia o resíduo.

## Para quem

| Público | O que decide com isso |
|---|---|
| Gestor de secretaria estadual de educação | Onde intervir primeiro e com quais escolas aprender |
| Analista de política pública | Por que algumas escolas se destacam e se o que funciona ali pode ser replicado em outro contexto |

## Arquitetura

```mermaid
flowchart LR
  subgraph Fontes
    INEP[INEP: Censo Escolar,<br/>IDEB e INSE por escola]
    IBGE[IBGE: API de localidades]
  end
  subgraph Lakehouse
    Bronze[Bronze<br/>arquivos como vieram]
    Silver[Silver<br/>tabelas Delta tipadas]
  end
  subgraph Warehouse
    Gold[Gold<br/>star schema]
    QA[Testes de QA<br/>falham o pipeline]
  end
  Model[Modelo semântico<br/>Direct Lake, TMDL no Git]
  Report[Relatório]
  Agent[Fabric data agent]
  ML[Notebook com Semantic Link<br/>regressão]

  INEP --> Bronze --> Silver --> Gold
  IBGE --> Silver
  Gold --> QA
  Gold --> Model
  Model --> Report
  Model --> Agent
  Model --> ML
  ML -. resíduo .-> Gold
```

O centro é o modelo semântico: uma definição por métrica, toda medida descrita, RLS por UF. Relatório, agente e notebook de ML consomem o mesmo contrato, então um número significa a mesma coisa onde quer que apareça. O resíduo da regressão ("acima ou abaixo do esperado") volta para o gold e aparece no relatório como qualquer outra medida.

| Camada | Item | Convenção |
|---|---|---|
| Bronze | `lh_observatorio`, `Files/bronze/<fonte>/<edicao>/` | Imutável; cada carga registrada em log |
| Silver | Tabelas Delta `silver_*` | PySpark; carga idempotente com `replaceWhere` por edição |
| Gold | `wh_observatorio`, schemas `gold` e `qa` | Star schema carregado por `gold.sp_carga @edicao`; `qa.sp_testes` lança erro em falha crítica |
| Orquestração | `pl_bronze`, `pl_orquestracao` | Parametrizados por edição |
| Modelo | Modelo semântico Direct Lake | Toda medida descrita; RLS por UF; versionado em TMDL |
| Consumo | Relatório, data agent, notebook com Semantic Link | Títulos descritivos nos visuais, porque o agente os lê |

**Grão.** `gold.fato_ideb`: escola × etapa × edição. `gold.fato_escola_edicao`: escola × edição (infraestrutura, matrículas, nível socioeconômico). Dimensões: escola, município, etapa, edição.

## Roteiro

| | Marco | Pronto quando |
|---|---|---|
| ✅ | **Setup**: repositório, proteção de branch, workspace do Fabric sincronizado com a `dev` | Itens do workspace são commitados neste repositório |
| 🔄 | **1. Fundação**: bronze e silver da edição 2023 | Tabelas Delta tipadas, sem código INEP duplicado |
| ⬜ | **2. Gold e qualidade**: star schema, carga em T-SQL, testes de dados, pipeline orquestrado | Pipeline agendado que falha quando um teste crítico falha |
| ⬜ | **3. Modelo e relatório**: modelo Direct Lake, RLS, relatório, deployment pipeline dev → prod | Modelo em TMDL, relatório publicado |
| ⬜ | **4. Agente**: Fabric data agent, bateria de 20 perguntas antes e depois do Prep for AI | Taxa de acerto medida nas duas vezes, tipos de erro registrados |
| ⬜ | **5. ML**: regressão do IDEB sobre nível socioeconômico e infraestrutura, via Semantic Link | Página "acima do esperado" no relatório, que o agente também responde |

O marco 4 é a razão do projeto: a taxa de acerto do agente nas mesmas perguntas, antes e depois de o modelo semântico ser preparado para IA (descrições, sinônimos, instruções, verified answers). A aposta é que o gargalo da IA sobre dados é a qualidade do modelo, não o agente, e o marco mede isso.

## Decisões de desenho

- **Fatia vertical primeiro.** A edição 2023 vai da fonte ao relatório antes de 2021 e 2025 entrarem pelo pipeline. O Censo Escolar 2025 mudou de estrutura (os microdados foram divididos em tabelas), o que o torna um exercício real de schema drift.
- **Toda carga é idempotente.** A Git integration guarda a definição dos itens, nunca os dados; qualquer ambiente precisa ser reconstruído a partir da fonte rodando o pipeline de novo.
- **Testes param o pipeline.** Unicidade, nulos, integridade referencial e faixas de valores vão para uma tabela de resultados; uma falha crítica lança erro, e nada abaixo dela é atualizado.
- **O relatório é desenhado pensando no agente.** O data agent usa os metadados dos visuais para fundamentar respostas, então os títulos dos visuais são escritos como descrições, não como rótulos.
- **O portfólio público não depende de capacidade ligada.** O case aparece por este README, capturas de tela e uma cópia do relatório em modo Import, então continua no ar com a capacidade do Fabric pausada.

As decisões e seus motivos ficam em [`docs/decisoes.md`](docs/decisoes.md).

## Dados

Todas as fontes são públicas: [INEP](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos) (microdados do Censo Escolar, IDEB por escola, INSE por escola) e a [API de localidades do IBGE](https://servicodados.ibge.gov.br/api/docs/localidades). Nenhum dado pessoal é usado; o grão para na escola.

## Repositório

```
fabric/            itens do Fabric sincronizados pela Git integration (só definições, nunca dados)
docs/decisoes.md   escopo e registro de decisões técnicas
CLAUDE.md          regras do projeto, para pessoas e para o agente
```

**Fluxo de Git.** A `main` é protegida e só recebe um pull request ao fim de cada marco. A `dev` é a branch padrão, ligada ao workspace de desenvolvimento. O trabalho acontece em branches curtas `feat/*` e `docs/*`, com merge na `dev` por pull request e conventional commits.
