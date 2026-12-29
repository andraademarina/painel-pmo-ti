# Portfólio de Projetos de TI | Horas e Entregas

Painel executivo em **Power BI** para o PMO de uma diretoria de TI acompanhar o consumo de horas, o custo de mão de obra e o cumprimento de prazos de 10 projetos (sistemas, segurança, dados e infraestrutura).

![Painel](Painel_BI.png)

> Projeto de estudo feito a partir de um case prático, com dados fictícios, simulando o PMO de uma área de TI. Data de corte: 30/11/2026.

## O problema de negócio

Toda segunda-feira, o diretor de TI precisa saber:

1. Quais projetos estão consumindo mais horas do que o planejado?
2. Quais projetos vão estourar o orçamento de horas **antes** de terminar?
3. Quais entregas estão atrasadas, e de quem?

## Principais conclusões

- O portfólio consumiu **88,4%** das horas previstas com **82,3%** do prazo decorrido.
- **SOC 24x7** e **Migração do ERP** já usaram mais de 90% das horas com cerca de 70% do prazo: são os maiores riscos de estouro entre os projetos em andamento.
- **Rede Wi-Fi das filiais** (114,1%) e **App de vendas mobile** (102,8%) já passaram das horas previstas.
- **6 entregas** estão atrasadas, e **61,8%** das entregas concluídas saíram no prazo.

## Dados

| Fonte | Conteúdo | Volume |
|---|---|---|
| `Projeto1_TI_apontamentos.zip` | Horas apontadas, 1 arquivo CSV por mês (exportação de ferramenta de tarefas) | 8.670 linhas |
| `Projeto1_TI_dados.xlsx` → Projetos | Cadastro dos projetos, horas planejadas e orçamento | 10 projetos |
| `Projeto1_TI_dados.xlsx` → Equipe | Pessoas, área, e-mail e custo por hora | 15 pessoas |
| `Projeto1_TI_dados.xlsx` → Entregas | Marcos com data prevista e data real | 53 entregas |

## Tratamento no Power Query

- **Combinação de pasta:** os 11 CSVs mensais viram uma única tabela; um novo mês entra só colocando o arquivo na pasta.
- **Mês do arquivo:** extraído do nome do arquivo, sem digitação manual.
- **Tempo gasto em horas decimais:** o texto vinha em três formatos (`2h 30m`, `45m`, `3h`). Como a posição de cada parte não era garantida, usei colunas condicionais que identificam a unidade pela letra final antes de converter.
- **Datas e números com localidade Português (Brasil)**, para evitar que 05/01 vire 1º de maio.
- **Padronização de textos:** áreas escritas de jeitos diferentes, espaços sobrando e e-mails em maiúsculas.
- **Mesclagem pelo e-mail** para trazer o custo por hora: 8.670 de 8.670 linhas encontraram correspondência.
- **Status das entregas:** colunas condicionais encadeadas (Em aberto, Concluída no prazo, Concluída com atraso, Atrasada).

## Modelo de dados

Modelo estrela com duas dimensões (Projetos, Equipe) e duas tabelas de fatos (Apontamentos, Entregas), todas as relações de um para muitos com filtro em direção única.


## Medidas DAX

| Medida | Fórmula |
|---|---|
| Horas previstas | `SUM(Projetos[Horas planejadas])` |
| Horas realizadas | `SUM(Apontamentos[Horas Apontadas])` |
| % de consumo | `DIVIDE([Horas realizadas], [Horas previstas])` |
| Custo de mão de obra | `SUM(Apontamentos[Custo])` |
| Entregas atrasadas | `CALCULATE(COUNTROWS(Entregas), Entregas[Status de entrega] = "Atrasada")` |
| Entregas concluídas | `CALCULATE(COUNTROWS(Entregas), Entregas[Situação] <> "Em aberto")` |
| Entregas no prazo | `CALCULATE(COUNTROWS(Entregas), Entregas[Situação] = "Concluída no prazo")` |
| % no prazo | `DIVIDE([Entregas no prazo], [Entregas concluídas])` |
| Dias decorridos | `SUMX(Projetos, DATEDIFF(Projetos[Início], MIN(DATE(2026,11,30), Projetos[Término previsto]), DAY))` |
| Duração total | `SUMX(Projetos, DATEDIFF(Projetos[Início], Projetos[Término previsto], DAY))` |
| % do prazo decorrido | `DIVIDE([Dias decorridos], [Duração total])` |
| Desvio consumo x prazo | `[% de consumo] - [% do prazo decorrido]` |

**O indicador central** é o *Desvio consumo x prazo*: compara quanto das horas já foi usado com quanto do cronograma já passou. Um desvio acima de 10 pontos (🔴) indica que o projeto deve estourar as horas antes de terminar. É um alerta antecipado, e não um retrato do passado.

Num ambiente real, `DATE(2026,11,30)` seria substituído por `TODAY()`.

## Arquivos do repositório

| Arquivo | Conteúdo |
|---|---|
| `Projeto_TI.pbix` | Relatório do Power BI |
| `Projeto1_TI_dados.xlsx` | Cadastro de projetos, equipe e entregas |
| `Projeto1_TI_apontamentos.zip` | 11 arquivos CSV de horas apontadas |
| `fundo_painel_PMO_TI_1920x1080.png` | Imagem de fundo do layout |
| `tema_PMO_TI.json` | Tema de cores do Power BI |
| `Painel_BI.png` | Imagem do painel |

## Como abrir

1. Baixe o repositório (**Code → Download ZIP**) e descompacte `Projeto1_TI_apontamentos.zip`.
2. Abra `Projeto_TI.pbix` no Power BI Desktop.
3. Se pedir, aponte as fontes para os arquivos baixados em **Transformar dados → Configurações da fonte de dados**.

## Autora

**Marina Andrade Silva**, analista de planejamento e projetos.

[LinkedIn](https://www.linkedin.com/in/marinaaandrade/)
