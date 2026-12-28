# Tennis Data Analysis

Repositório de estudos para analisar dados de partidas de tênis da ATP sobre o **Big 3**: Djokovic, Federer e Nadal.

## Perguntas

1. Qual dos três mais venceu partidas, e qual teve o melhor aproveitamento?
2. Qual dos três conquistou mais títulos no período? Quem tem mais títulos é também quem mais venceu partidas?
3. Como os três se comparam em partidas, vitórias, aproveitamento e títulos?
4. Em quais superfícies eles mais jogaram (top 3), e como cada um se saiu nelas?
5. Quem foi melhor em partidas de 3 sets e de 5 sets
6. Melhor temporada (ano com mais títulos e vitórias)

## Checklist
 
- [x] Definir o tema e as perguntas
- [x] Preparar o ambiente
- [x] Limpar os dados (`01_limpeza.ipynb`)
- [ ] Criar os gráficos


## Dados

- Arquivo: `atp_tennis.csv`
- Período: janeiro de 2000 a 1º de novembro de 2026 (a temporada de 2026 está incompleta)
- Fonte: Kaggle (https://www.kaggle.com/datasets/dissfya/atp-tennis-2000-2023daily-pull)

Na limpeza, ficam as partidas com pelo menos um dos três jogadores, e saem as colunas de odds, ranking, pontos e placar.

## Estrutura do projeto (Atual)

```
tennis-data-analysis/
├── data/
│   ├── raw/            # CSV original
│   └── processed/      # dados limpos
├── notebooks/
│   └── 01_limpeza.ipynb
│   
├── .gitignore
├── requirements.txt
└── README.md
```

## Como executar

Os notebooks devem ser executados na ordem da numeração.

### Localmente (Linux Mint)

```bash
# caso o módulo venv não esteja instalado
sudo apt install python3-venv

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

### Google Colab

Não é preciso criar o `.venv`. Abra o notebook no Colab, envie o CSV e ajuste o caminho do arquivo na célula de leitura.

## Ferramentas

Python, pandas, Jupyter.

## Conclusões

_A preencher após a análise._

## Limitações

- Os totais valem apenas para o período e os torneios presentes no arquivo, e podem diferir dos números oficiais de carreira.
- Os três jogadores não atuaram pelo mesmo número de temporadas, por isso o aproveitamento é mostrado junto com os totais.