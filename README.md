# DataView – Análise de Dados de Vendas

## Sobre o projeto
Projeto desenvolvido como mini-projeto avaliativo do Módulo 1 do curso de
Desenvolvedor(a) em IA para Análise Preditiva no SENAI.

O DataView faz uma análise exploratória completa de um dataset de vendas:
leitura, limpeza, transformação, agregação, visualização e exportação de resultados.

## O que o projeto analisa
- Receita total e volume de vendas por mês e trimestre
- Top produtos e categorias por receita
- Desempenho por região
- Segmentação de clientes por nível de gasto (Bronze, Prata, Ouro)
- Comparação entre dados com e sem outliers (v1 e v2)

## Decisão sobre versão final
Escolhi a v2 (outliers removidos) como base da análise final porque os outliers
distorciam a média de receita e afetavam a segmentação de clientes. A v1 está
salva em data/processed/v1_com_outliers/ para consulta.

## Conceitos aplicados
- Lógica de programação: condicionais, loops, funções com retorno
- Funções lambda e função de ordem superior
- Pandas: DataFrames, limpeza, groupby, filtros e transformações
- NumPy: arrays, operações vetorizadas, broadcasting, np.select
- Detecção e tratamento de outliers com IQR
- Módulo datetime para extração de mês, trimestre e ano
- Expressões regulares com re.sub() para limpeza de strings
- Matplotlib e Seaborn: 3 gráficos exportados em PNG
- Leitura e escrita de arquivos CSV e JSON

## Como executar
### Google Colab (recomendado)
1. Faça upload do arquivo `dataview.ipynb` no Colab
2. Execute as células na ordem, de cima para baixo

### Localmente com VS Code
1. Instale Python 3.10+
2. Instale as dependências:
   pip install pandas numpy matplotlib seaborn
3. Abra o arquivo `dataview.ipynb` no VS Code e execute as células

## Estrutura do projeto
projeto/
├── data/
│   ├── raw/                        # dataset bruto gerado no código
│   ├── processed/
│   │   ├── v1_com_outliers/        # dados limpos, outliers mantidos
│   │   └── v2_outliers_tratado/    # dados limpos, outliers removidos
│   └── final/                      # dataset final usado na análise
├── notebooks/
│   └── dataview.ipynb              # notebook principal
├── outputs/
│   ├── metricas_por_mes.csv
│   ├── segmentacao_clientes.csv
│   ├── estatisticas_gerais.json
│   └── graficos/
│       ├── receita_por_mes.png
│       ├── top_produtos.png
│       └── dist_regiao.png
└── README.md

## Ferramentas utilizadas
- Python 3.10+
- Google Colab
- pandas, numpy, matplotlib, seaborn, re, datetime, os, json, random

## Vídeo de demonstração
https://drive.google.com/file/d/1Cxz3--snJ9F3ZyKgqSJ_TOijp8LYuYOB/view?usp=sharing
