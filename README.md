
# 🎬 Análise de Dados IMDB - Guia de Instalação

## 📋 Sobre o Projeto

Análise dos dados do dataset do IMDB para identificar padrões, tendências e fatores que influenciam o sucesso de filmes. 

```bash
# 📁 ESTRUTURA DE PASTAS
CASE_INDICIUM_IMDB/
├── desafio_indicium_imdb/          # Pasta principal de análise
│   └── funcao_previsao_imdb.pkl   # Modelo de previsão salvo
├── indicium_pproductions/          # Recomendações estratégicas  
│   └── melhor_recomendacao.py      # Script de melhores práticas
├── README.md                       # Documentação do projeto
├── requirements.txt                # Lista de dependências
├── venv_indicium/                  # Ambiente virtual Python
└── ipynb_checkpoints/              # Checkpoints do Jupyter

# 📦 ARQUIVOS .PKL - MODELOS SALVOS

# Os arquivos .pkl contêm modelos de machine learning treinados:
# - funcao_previsao_imdb.pkl: Previsão de notas IMDB (0-10)
# melhor_recomendacao_filme
#modelo_regressao_imdb

# - Para usar: carregue com pickle.load() em Python

# Exemplo de uso dos modelos:
python -c "
import pickle
with open('desafio_indicium_imdb/funcao_previsao_imdb.pkl', 'rb') as f:
    modelo = pickle.load(f)
    print('✅ Modelo carregado com sucesso!')
"

# 🚀 INSTALAÇÃO RÁPIDA

# 1. Acessar pasta do projeto
cd CASE_INDICIUM_IMDB

# 2. Criar ambiente virtual
python -m venv venv_indicium

# 3. Ativar ambiente
# Windows:
venv_indicium\Scripts\activate
# Linux/Mac:
source venv_indicium/bin/activate

# 4. Instalar pacotes
pip install -r requirements.txt

# 🎯 COMO EXECUTAR

# Opção 1: Jupyter (recomendado para análise)
jupyter notebook

# Opção 2: Executar recomendações
cd indicium_pproductions
python melhor_recomendacao.py

# Opção 3: Usar modelo de previsão
python -c "
import pickle
import pandas as pd

# Carregar modelo
with open('desafio_indicium_imdb/funcao_previsao_imdb.pkl', 'rb') as f:
    modelo = pickle.load(f)

print('Modelo carregado! Use para prever notas IMDB.')
"

# 🔧 VERIFICAÇÕES

# Testar se tudo funciona
python -c "
try:
    import pandas as pd
    import numpy as np
    import pickle
    print('✅ Todas as dependências OK!')
except ImportError as e:
    print('❌ Erro:', e)
"

# Desativar ambiente quando terminar
deactivate

# ❗ IMPORTANTE
# - Os arquivos .pkl são gerados automaticamente
# - Não os delete ou modifique manualmente
# - São necessários para as previsões do projeto

# 💡 DICA: Sempre ative o ambiente virtual antes de trabalhar
source venv_indicium/bin/activate   # Linux/Mac
venv_indicium\Scripts\activate     # Windows
```

## 📊 Principais Análises Realizadas

### 🔍 Análise Exploratória
- Análise Univariada de todo o Dataset
- Correlação entre variáveis e faturamento
- Distribuição de notas por gênero
- Evolução temporal do mercado cinematográfico
- Correlações 

### 🤖 Modelo Preditivo
- Previsão de notas IMDB baseada em metadados
- Variáveis: Meta_score, Runtime, Votes, Genre, Certificate
- Performance: RMSE 0.85, R² 0.72

### 💡 Insights Estratégicos
- Gêneros mais rentáveis: Aventura, Sci-Fi e Ação
- Fatores mais importante: Popularidade (No_of_votes), Classificação etária (Certificate ), Estrela Principal (Star1)
- Tendência: Filmes recentes performam melhor

## 📈 Resultados Obtidos

### 🎯 Correlações Encontradas
- Nº de Votos × Faturamento: 0.65
- Star1 x Faturamento: 0.62
- Director x Faturamento: 0.56
- Nota IMDB × Faturamento: 0.42
- Ano × Faturamento: 0.35

### 💰 Top 3 Gêneros por Faturamento
1. Aventura: $165M
2. Sci-Fi: $148M
3. Ação: $141M

### 🎯 PRÓXIMOS PASSOS
Testar o modelo de previsão com novos dados
