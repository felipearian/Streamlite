# Streamlite: dashboard do FIFA 23 em Streamlit

App em Streamlit para navegar pelos dados oficiais do FIFA 23: escolha um clube e veja o elenco, ou escolha um jogador e veja idade, posição, overall, valor de mercado, salário e multa rescisória. Foi meu primeiro app com Streamlit e com páginas múltiplas.

![Elenco de um clube](docs/images/teams.png)

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

## O que faz

- **home**: apresenta o dataset e tem um botão que abre a página dele no Kaggle. Ao abrir, carrega o CSV do FIFA 23, mantém só jogadores com valor de mercado maior que zero e contrato válido até o ano atual ou depois, ordena pelo overall e guarda tudo em `st.session_state`.
- **teams**: na barra lateral você escolhe o clube. A tabela mostra o elenco com idade, overall e salário semanal em barras de progresso, valor, data de contratação, altura, peso, fim do contrato e multa.
- **players**: escolha clube e jogador. A página mostra clube, posição, idade, altura, peso em kg, o overall numa barra e três métricas: valor de mercado, salário semanal e cláusula de rescisão.

## Telas

| home | players |
|---|---|
| ![Página inicial](docs/images/home.png) | ![Ficha do jogador](docs/images/players.png) |

Os prints são do app rodando local. As fotos dos jogadores, bandeiras e escudos são links para o `cdn.sofifa.net` que vêm no próprio CSV; hoje esse CDN responde 403, por isso essas imagens aparecem vazias.

## Dados

A pasta `datasets/` tem os CSVs limpos do FIFA 17 ao FIFA 23 ([dataset no Kaggle](https://www.kaggle.com/datasets/kevwesophia/fifa23-official-datasetclean-data)). O app usa só o do FIFA 23.

| Arquivo | Jogadores | Clubes |
|---|---|---|
| `CLEAN_FIFA17_official_data.csv` | 17.560 | 632 |
| `CLEAN_FIFA18_official_data.csv` | 17.927 | 647 |
| `CLEAN_FIFA19_official_data.csv` | 17.943 | 651 |
| `CLEAN_FIFA20_official_data.csv` | 17.104 | 865 |
| `CLEAN_FIFA21_official_data.csv` | 17.108 | 843 |
| `CLEAN_FIFA22_official_data.csv` | 16.710 | 869 |
| `CLEAN_FIFA23_official_data.csv` | 17.660 | 926 |

## Como rodar

```bash
git clone https://github.com/felipearian/Streamlite.git
cd Streamlite
python -m venv .venv
.venv\Scripts\activate        # no Linux/macOS: source .venv/bin/activate
pip install streamlit pandas
streamlit run "🏠home.py"
```

Abra sempre pela home: as páginas teams e players leem os dados que a home coloca no `session_state`. Se você entrar direto pela URL de uma delas, dá erro.

## Estrutura

```
Streamlite/
├── 🏠home.py            # página inicial, carrega e filtra o CSV
├── pages/
│   ├── ⚽ teams.py       # elenco por clube
│   └── 🏃‍♂️ players.py    # ficha do jogador
└── datasets/            # CSVs do FIFA 17 ao 23
```
