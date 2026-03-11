# 📊 Análise de Utilização dos Serviços de Saúde — DATASUS

Análise das mudanças no perfil de utilização da **atenção básica** e **atenção hospitalar** por faixa etária no Brasil, comparando os períodos antes, durante e após a pandemia de COVID-19.

---

## 🎯 Objetivo

Investigar se houve mudança no padrão de uso dos serviços de saúde do SUS entre os grupos etários **idosos (60+)**, **adultos (18–59)** e **jovens (0–17)**, nos períodos:

| Período | Anos |
|---|---|
| Pré-pandemia | 2018 – 2019 |
| Durante a pandemia | 2020 – 2021 |
| Pós-pandemia | 2022 – 2023 |

---

## 🗂️ Fontes de dados

Todos os dados são públicos e foram extraídos do **DATASUS**:

### SISAB — Sistema de Informação em Saúde para a Atenção Básica
- **Portal:** https://sisab.saude.gov.br
- **Relatório:** Saúde: Atendimento/Visita → Tipo de Produção: Atendimento Individual
- **Recorte:** Por estado (UF), filtrado por faixa etária
- **Arquivos:** 18 CSVs (3 grupos × 6 anos)

### SIH — Sistema de Informações Hospitalares
- **Portal:** http://tabnet.datasus.gov.br
- **Relatório:** Morbidade Hospitalar do SUS — por local de internação
- **Recorte:** Nacional, faixa etária como coluna, ano como linha
- **Arquivos:** 1 CSV com todos os anos

---

## 📁 Estrutura do repositório

```
📦 projeto
 ┣ 📓 analise_datasus.ipynb       # Notebook principal com toda a análise
 ┣ 📄 sisab_idosos_2018.csv       # Atendimentos atenção básica — idosos
 ┣ 📄 sisab_idosos_2019.csv
 ┣ 📄 sisab_idosos_2020.csv
 ┣ 📄 sisab_idosos_2021.csv
 ┣ 📄 sisab_idosos_2022.csv
 ┣ 📄 sisab_idosos_2023.csv
 ┣ 📄 sisab_adultos_2018.csv      # Atendimentos atenção básica — adultos
 ┣ 📄 sisab_adultos_2019.csv
 ┣ 📄 sisab_adultos_2020.csv
 ┣ 📄 sisab_adultos_2021.csv
 ┣ 📄 sisab_adultos_2022.csv
 ┣ 📄 sisab_adultos_2023.csv
 ┣ 📄 sisab_jovens_2018.csv       # Atendimentos atenção básica — jovens
 ┣ 📄 sisab_jovens_2019.csv
 ┣ 📄 sisab_jovens_2020.csv
 ┣ 📄 sisab_jovens_2021.csv
 ┣ 📄 sisab_jovens_2022.csv
 ┣ 📄 sisab_jovens_2023.csv
 ┗ 📄 sih_internacoes.csv         # Internações hospitalares — todos os grupos
```

---

## 🔧 Requisitos

```bash
pip install pandas matplotlib jupyter
```

---

## ▶️ Como executar

1. Clone o repositório
2. Abra o Jupyter Notebook
3. Ajuste a variável `pasta` na segunda célula com o caminho onde estão os arquivos CSV no seu computador
4. Execute as células em ordem de cima para baixo

```python
# Linha que precisa ser ajustada
pasta = r"C:\seu\caminho\aqui"
```

---

## 📈 O que a análise produz

### Gráficos
- Evolução dos atendimentos na atenção básica por faixa etária (2018–2023)
- Evolução das internações hospitalares por faixa etária (2018–2023)

### Tabela de variação percentual
Comparação das médias entre os três períodos para cada grupo, em ambas as bases:

| Métrica | Descrição |
|---|---|
| `sisab_var_pre_dur_%` | Variação na atenção básica entre pré e durante a pandemia |
| `sisab_var_dur_pos_%` | Variação na atenção básica entre durante e pós a pandemia |
| `sih_var_pre_dur_%` | Variação nas internações entre pré e durante a pandemia |
| `sih_var_dur_pos_%` | Variação nas internações entre durante e pós a pandemia |

---

## 🔍 Principais achados

- **Jovens** foram o grupo mais impactado na atenção básica durante a pandemia (−27.4%), provavelmente pelo adiamento de consultas pediátricas de rotina
- **Idosos** mantiveram o uso da atenção básica quase estável durante a pandemia (+3.3%) e tiveram crescimento expressivo no pós-pandemia (+70.9%), sugerindo demanda represada e possível mudança estrutural no acesso
- **Internações hospitalares** caíram para todos os grupos em 2020 — reflexo do cancelamento de procedimentos eletivos e da reorganização hospitalar para atendimento à COVID-19
- A comparação entre os dois níveis de atenção aponta uma possível **migração dos idosos para a atenção básica** no pós-pandemia

---

## ⚠️ Limitações metodológicas

- As faixas etárias do SIH não permitem recorte exato de 0–17 e 18–59 — foram usadas aproximações nas bordas (15–19 e 20–29)
- Os números são absolutos e não consideram o crescimento populacional no período
- O ano de 2021 ainda é um período de transição (vacinação em curso) e não representa com precisão nem o "durante" nem o "pós" pandemia
- O SISAB registra apenas atendimentos efetivamente registrados no e-SUS — atendimentos informais ou não registrados não estão contabilizados

---

## 📝 Nota técnica

Os arquivos CSV do SISAB possuem 6 linhas de cabeçalho e 2 linhas de rodapé que são ignoradas na leitura. Os números utilizam ponto como separador de milhar (padrão brasileiro), o que requer tratamento antes da conversão numérica. O encoding dos arquivos é `latin1`, padrão do DATASUS.
