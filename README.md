# Beyond Kills — League of Legends Worlds 2026

Uma análise exploratória dos indicadores de desempenho competitivo no Campeonato Mundial de League of Legends de 2026.

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1NJlrCKEDXzddTxNVzfbdHx4AUQJbYzVL?usp=sharing)

**Autor:** Guilherme Farias Alves  
**Disciplina:** Análise de Dados e Boas Práticas  
**Projeto:** MVP de pós-graduação  
**Versão:** 1.0 — 19/12/2026

## 1. Sobre o projeto

O desempenho competitivo em League of Legends envolve dimensões que vão além do número de abates. Economia, controle de objetivos, visão de mapa, responsabilidades individuais e estratégias de draft compõem diferentes perspectivas para a análise do jogo.

O projeto **Beyond Kills** investiga quais desses indicadores estão associados ao desempenho competitivo no Worlds 2026, utilizando estatística descritiva, análise exploratória de dados, visualizações e correlações de Pearson e Spearman.

A análise possui caráter exploratório, descritivo e comparativo. O desenvolvimento de modelos preditivos e a identificação de relações causais não fazem parte do escopo deste MVP.

## 2. Perguntas e hipóteses

| Hipótese | Descrição |
|---|---|
| H1 | Os indicadores de desempenho no mid/late game apresentam maior associação com a taxa de vitória das equipes do que os indicadores de early game. |
| H2 | Os indicadores de controle de objetivos apresentam associação positiva com a taxa de vitória das equipes. |
| H3 | As distribuições dos indicadores de desempenho individual apresentam diferenças entre as posições dos jogadores. |
| H4 | Uma maior presença dos campeões no draft não implica necessariamente uma maior taxa de vitória. |

## 3. Dados

- **Dataset:** [League of Legends Worlds 2026 — Kaggle](https://www.kaggle.com/datasets/stuker/league-of-legends-worlds-2026)
- **Autor do dataset:** Eduardo Stückrath (stuker)
- **Versão utilizada:** [Versão 4](https://www.kaggle.com/datasets/stuker/league-of-legends-worlds-2026/versions/4)
- **Fonte primária indicada na documentação:** Oracle's Elixir
- **Fontes complementares indicadas:** Liquipedia e GGEZ
- **Licença dos dados:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Cobertura:** 98 partidas, sendo 22 do Play-In e 76 do Main Stage, envolvendo 19 equipes.

### Bases utilizadas

| Arquivo | Unidade de observação | Registros | Colunas |
|---|---|---:|---:|
| `w_26_teams_combined.csv` | Equipe | 19 | 31 |
| `w_26_players_combined.csv` | Jogador, equipe e posição | 96 | 29 |
| `w_26_champions_combined_by_pos.csv` | Campeão e posição | 123 | 26 |
| `w_26_team_logos.csv` | Metadados da equipe | 19 | 4 |

Os dados são fornecidos de maneira consolidada pelo autor do dataset. Por esse motivo, as unidades de observação não correspondem a partidas individuais.

O dicionário completo das variáveis, incluindo seus tipos, unidades e significado, encontra-se na Seção 2.2 do notebook. A documentação original (`Data_Dictionary.md`, `README.md` e a licença) acompanha o dataset baixado pelo KaggleHub.

## 4. Metodologia

O desenvolvimento foi organizado conforme a estrutura do template acadêmico:

| Seção | Conteúdo |
|---|---|
| 1. Problema e perguntas | Contextualização, objetivos, hipóteses e delimitação do escopo. |
| 2. Fonte e significado dos dados | Proveniência, versão, licença, granularidade e dicionário das variáveis. |
| 3. Ambiente e carregamento | Dependências, obtenção versionada dos dados e preservação das bases originais. |
| 4. Análise exploratória | Diagnóstico estrutural, qualidade, estatísticas descritivas, distribuições e associações. |
| 5. Pré-processamento | Decisões de manutenção e transformação, comparação de alternativas e validações de integridade. |
| 6. Respostas e conclusão | Respostas às hipóteses, evidências, limitações e trabalhos futuros. |
| 7. Checklist de entrega | Rastreabilidade dos requisitos, referências bibliográficas e declaração de uso de IA. |

### Decisões de pré-processamento

**D1 — Tratamento das ausências estruturais**

Foram identificados 64 valores ausentes em 16 variáveis, concentrados em quatro campeões exclusivamente banidos. Em vez de imputar indicadores de desempenho inexistentes ou eliminar informações válidas de draft, foram construídas duas visões analíticas: draft e desempenho.

**D2 — Adequação da granularidade dos campeões**

Os 123 registros de campeão por posição foram consolidados em 107 campeões distintos, preservando as 980 seleções. A uniformidade dos indicadores globais de draft foi verificada antes da agregação.

O diagnóstico mostrou que 44 dos 119 registros com desempenho disponível apresentavam taxas de vitória incompatíveis com a hipótese de um único arredondamento final para duas casas decimais. Assim, a taxa de vitória consolidada foi estimada por média ponderada pelo número de partidas, sem pressupor a possibilidade de reconstruir contagens exatas de vitórias.

**D3 — Avaliação da exposição competitiva**

Foram comparados quatro critérios mínimos de partidas:

| Partidas mínimas | Campeões | Seleções preservadas | Desvio-padrão da taxa de vitória (p.p.) | Taxas de 0% ou 100% |
|---:|---:|---:|---:|---:|
| 1 | 103 | 100,00% | 28,91 | 27 |
| 5 | 63 | 91,22% | 16,28 | 0 |
| 10 | 39 | 74,08% | 14,06 | 0 |
| 15 | 30 | 62,24% | 13,96 | 0 |

A visão completa foi mantida como referência principal. O recorte de cinco partidas foi adotado como visão complementar por apresentar um equilíbrio entre cobertura das seleções e redução da dispersão observada.

As transformações são realizadas em DataFrames derivados, preservando os dados originais. Testes de integridade verificam a unicidade dos identificadores, a preservação das contagens e a consistência das visões resultantes.

## 5. Principais resultados

| Hipótese | Resultado | Evidência |
|---|---|---|
| H1 — Fases da partida | Evidências descritivas favoráveis | O `mid_late_rating` apresentou Pearson de 0,896 e Spearman de 0,843, superiores aos coeficientes do `early_game_rating` (0,511 e 0,534). |
| H2 — Controle de objetivos | Evidências predominantemente favoráveis | Sete dos oito indicadores apresentaram associações positivas em ambos os coeficientes. O controle de Barão obteve Pearson de 0,721 e Spearman de 0,645. |
| H3 — Desempenho por posição | Evidências descritivas favoráveis | ADC apresentou mediana de 672 de dano por minuto, contra 169 de Support. Support apresentou mediana de participação em abates de 76,90% e de 2,06 sentinelas posicionadas por minuto. |
| H4 — Presença no draft | Evidências descritivas favoráveis | Entre os 103 campeões com desempenho disponível, a presença global no draft apresentou Pearson de 0,14 e Spearman de 0,17 com a taxa de vitória estimada. |

A análise de sensibilidade da H4 mostrou que as associações permaneceram positivas e de baixa magnitude nos quatro critérios de exposição analisados.

Os resultados sugerem que a avaliação do desempenho competitivo deve considerar diferentes dimensões do jogo e o contexto de cada indicador, evitando interpretar métricas isoladas como medidas definitivas de qualidade.

## 6. Tecnologias e dependências

O notebook foi desenvolvido em Python no Google Colab. As versões registradas na versão revisada do notebook são:

| Tecnologia | Versão registrada | Finalidade |
|---|---|---|
| Python | 3.13.18 | Linguagem de programação |
| pandas | 2.2.3 | Manipulação e análise de dados |
| NumPy | 2.4.6 | Operações numéricas |
| Matplotlib | 3.10.0 | Visualização de dados |
| Seaborn | 0.13.2 | Visualização estatística |
| KaggleHub | 1.0.3 | Obtenção automatizada do dataset |

SciPy também é uma dependência utilizada indiretamente no cálculo da correlação de Spearman pelo pandas. A versão instalada pode ser consultada no ambiente de execução com `importlib.metadata.version("scipy")`.

## 7. Estrutura do repositório

```text
.
├── README.md
└── MVP_Análise_de_Dados_e_Boas_Práticas_Guilherme_Farias_Alves.ipynb
```

O notebook centraliza o carregamento dos dados, os procedimentos de análise, as visualizações, as interpretações, as validações e a documentação do projeto. Não é necessário versionar os arquivos CSV separadamente, pois são obtidos programaticamente da fonte pública.

## 8. Como reproduzir o projeto

### Execução no Google Colab (recomendada)

1. Abra o [notebook no Google Colab](https://colab.research.google.com/drive/1NJlrCKEDXzddTxNVzfbdHx4AUQJbYzVL?usp=sharing) ou importe o [arquivo do projeto](./MVP_An%C3%A1lise_de_Dados_e_Boas_Pr%C3%A1ticas_Guilherme_Farias_Alves.ipynb) deste repositório.
2. Inicie uma sessão nova de execução.
3. Execute as células na ordem apresentada, incluindo a instalação das dependências da Seção 3. Também é possível utilizar a opção **Ambiente de execução > Executar tudo**.
4. Aguarde a obtenção automática do dataset e o carregamento dos quatro arquivos consolidados.
5. Confira as saídas, visualizações, tabelas e validações de integridade.

### Obtenção dos dados

O projeto utiliza o identificador versionado do KaggleHub para manter o recorte original dos dados independente de atualizações posteriores:

```python
from pathlib import Path
import kagglehub

DATASET_HANDLE = "stuker/league-of-legends-worlds-2026"
DATASET_VERSION = 4

dataset_path = Path(
    kagglehub.dataset_download(
        f"{DATASET_HANDLE}/versions/{DATASET_VERSION}"
    )
)

data_path = dataset_path / "LoL Worlds 2026"
```

O dataset é público, e o notebook foi desenvolvido para que os dados sejam obtidos sem arquivos locais previamente disponibilizados pelo autor do projeto ou credenciais pessoais do aluno. É necessária conexão com a internet para instalar as bibliotecas e acessar a fonte, caso os arquivos ainda não estejam disponíveis no ambiente.

Não são utilizados procedimentos aleatórios relevantes, divisão de conjuntos de treinamento ou modelos preditivos. Logo, não há etapas de ajuste de parâmetros que exijam prevenção de vazamento entre treino e teste. O notebook explica a não aplicabilidade desses procedimentos.

## 9. Limitações e trabalhos futuros

### Limitações

- Os resultados estão restritos a uma edição do campeonato.
- A análise coletiva possui apenas 19 observações, com diferentes quantidades de partidas disputadas.
- Os dados agregados não permitem reconstruir a sequência temporal dos acontecimentos de cada partida.
- As fórmulas completas de alguns indicadores compostos não são disponibilizadas.
- A taxa de vitória consolidada dos campeões é uma estimativa ponderada; não representa necessariamente a taxa exata calculada a partir dos resultados de cada partida.
- As associações observadas não permitem estabelecer causalidade ou generalizar os resultados para outros campeonatos.
- O critério mínimo de exposição é exploratório e pode alterar a composição do conjunto analisado.

### Trabalhos futuros

- Ampliar a cobertura para outras temporadas e competições.
- Incorporar dados na granularidade de partida e informações contextuais de draft.
- Investigar a incerteza das estimativas e das associações observadas.
- Desenvolver indicadores de desempenho contextualizados por posição.
- Avaliar a viabilidade de modelos preditivos com validação temporal apropriada.
- Automatizar a obtenção e a atualização dos indicadores para análises recorrentes.

## 10. Referências e transparência

### Dados e documentação

- STÜCKRATH, Eduardo. [League of Legends Worlds 2026](https://www.kaggle.com/datasets/stuker/league-of-legends-worlds-2026). Kaggle, 2026. Versão 4.
- STÜCKRATH, Eduardo. *Data Dictionary*. Documentação integrante do dataset.
- [Oracle's Elixir](https://oracleselixir.com/) e [Liquipedia — League of Legends](https://liquipedia.net/leagueoflegends/): fontes indicadas na documentação original.
- [Creative Commons — CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Documentação técnica

[Python](https://docs.python.org/3/) · [pandas](https://pandas.pydata.org/docs/) · [NumPy](https://numpy.org/doc/) · [Matplotlib](https://matplotlib.org/stable/) · [Seaborn](https://seaborn.pydata.org/) · [SciPy](https://docs.scipy.org/doc/scipy/) · [KaggleHub](https://github.com/Kaggle/kagglehub) · [Google Colab](https://colab.research.google.com/)

### Declaração de utilização de inteligência artificial

O ChatGPT, da OpenAI, foi utilizado como ferramenta de apoio à estruturação, discussão metodológica, desenvolvimento e revisão de código, interpretação dos resultados e elaboração da documentação.

Os resultados quantitativos foram obtidos pela execução das análises sobre o dataset referenciado. A seleção das abordagens, a validação dos resultados e a responsabilidade pelo trabalho final permanecem com o autor.

---

Projeto acadêmico desenvolvido por **Guilherme Farias Alves** no contexto da disciplina Análise de Dados e Boas Práticas.
