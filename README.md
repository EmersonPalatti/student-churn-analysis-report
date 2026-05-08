# Relatório Profissional

Projeto de análise estatística em Python voltado à investigação de fatores associados ao cancelamento de alunos. A análise está concentrada em um notebook Jupyter e utiliza uma base tabular (`dataset_alunos.csv`) para exploração dos dados, visualizações e testes inferenciais.

## Estrutura do projeto

```text
.
|-- dataset_alunos.csv
|-- Modelo_de_relatorio_editavel.docx
|-- notebook.ipynb
|-- pyproject.toml
|-- requirements.txt
|-- uv.lock
`-- README.md
```

## Principais arquivos

- `notebook.ipynb`: notebook principal com carregamento dos dados, estatísticas descritivas, gráficos e testes inferenciais.
- `dataset_alunos.csv`: base de dados utilizada na análise.
- `Modelo_de_relatorio_editavel.docx`: modelo editável para elaboração do relatório final.
- `pyproject.toml` e `uv.lock`: configuração do ambiente com `uv`.
- `requirements.txt`: lista de dependências para instalação com `pip`.

## Análises realizadas

O notebook contempla:

- carregamento e inspeção inicial da base de alunos;
- análise descritiva das variáveis;
- visualizações com `matplotlib` e `seaborn`;
- ANOVA de Welch;
- teste post-hoc Games-Howell;
- teste t de Welch;
- anotação estatística em gráficos com `statannotations`.

## Requisitos

O projeto foi configurado para Python `3.14`, conforme o arquivo `.python-version` e o campo `requires-python` do `pyproject.toml`.

As principais bibliotecas utilizadas são:

- `jupyter`
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `pingouin`
- `statannotations`

## Como preparar o ambiente

Com `uv`:

```bash
uv sync
```

Com `pip`:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Em Linux ou macOS, a ativação do ambiente virtual com `pip` costuma ser:

```bash
source .venv/bin/activate
```

## Como executar

Abra o notebook:

```bash
jupyter notebook notebook.ipynb
```

Em seguida, execute as células em ordem para reproduzir o carregamento dos dados, as análises descritivas, os testes estatísticos e os gráficos.

## Observações

- Mantenha `dataset_alunos.csv` no diretório raiz do projeto, pois o notebook lê esse arquivo diretamente.
- Arquivos gerados durante análises, relatórios exportados e saídas temporárias devem ser salvos em diretórios como `outputs/`, `reports/` ou `relatorios/`, que já estão ignorados pelo Git.
