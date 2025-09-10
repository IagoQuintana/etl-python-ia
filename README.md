# Projeto ETL com IA Generativa (Gemini) - Análise de Livros

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-lightgrey.svg)
![Google Gemini API](https://img.shields.io/badge/Google%20Gemini%20API-lightblue.svg)
![ETL](https://img.shields.io/badge/Pipeline-ETL-green.svg)

## Repositório: IagoQuintana/etl-python-ia

### Visão Geral

Este projeto implementa um pipeline de ETL (Extract, Transform, Load) usando Python. O principal destaque é a etapa de Transformação, onde a API do Google Gemini é utilizada para gerar resumos curtos de descrições de livros. O objetivo é demonstrar a integração de Inteligência Artificial Generativa para enriquecimento de dados textuais.

### Tecnologias Utilizadas

* Python 3.x
* Pandas (manipulação de dados)
* Google Generative AI (API Gemini para sumarização)
* Git & GitHub

### Como Executar

Para rodar o projeto localmente, siga estes passos:

#### 1. Pré-requisitos

* Python 3.8+ instalado.
* Uma chave de API do Google Gemini.
* **Configuração da Chave:** Defina sua chave de API como a variável de ambiente `GOOGLE_API_KEY`.
    * Linux/macOS: `export GOOGLE_API_KEY="SUA_CHAVE_AQUI"`
    * Windows (CMD): `set GOOGLE_API_KEY="SUA_CHAVE_AQUI"`
    * Windows (PowerShell): `$env:GOOGLE_API_KEY="SUA_CHAVE_AQUI"`

#### 2. Clonar o Repositório /  Instalar Dependências / Rodar o Pipeline ETL

```bash
git clone [https://github.com/IagoQuintana/etl-python-ia.git](https://github.com/IagoQuintana/etl-python-ia.git)
cd etl-python-ia

pip install pandas google-generativeai

python etl_generative_ai_livros.py
```
Um arquivo livros_transformados_ia.csv será gerado com os dados enriquecidos.

Autor
Iago Quintana ([Seu perfil no GitHub](https://github.com/IagoQuintana))
