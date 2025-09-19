# 📊 Dashboard de Metas

Este projeto é um **Dashboard Interativo** desenvolvido em **Streamlit** para acompanhamento de metas e performance de uma equipe comercial.  
Ele consome dados de uma planilha hospedada no Google Sheets e apresenta métricas, gráficos e tabelas dinâmicas.

## 🚀 Funcionalidades
- Filtro por **ano**, **mês** e **comercial**.
- Gráficos dinâmicos usando **Plotly**.
- Cálculo automático de metas diárias e mensais.
- Indicadores visuais com cores:
  - 🟢 Verde = Meta atingida.
  - 🔴 Vermelho = Meta não atingida.
- Tabela detalhada com formatação condicional.

## 📂 Estrutura do Projeto
```
├── app.py              # Código principal do dashboard
├── requirements.txt    # Dependências do projeto
└── README.md           # Documentação do projeto
```

## ⚙️ Instalação e Execução

1. **Clone este repositório**
   ```bash
   git clone https://github.com/seu-usuario/dashboard-metas.git
   cd dashboard-metas
   ```

2. **Crie um ambiente virtual (opcional, mas recomendado)**
   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux/Mac
   venv\Scripts\activate    # Windows
   ```

3. **Instale as dependências**
   ```bash
   pip install -r requirements.txt
   ```

4. **Execute o dashboard**
   ```bash
   streamlit run app.py
   ```

5. **Acesse no navegador**
   O Streamlit exibirá um link no terminal, como:
   ```
   Local URL: http://localhost:8501
   ```

## 🌐 Atualização Automática
Os dados são carregados diretamente de uma planilha pública no Google Sheets.  
Sempre que a planilha for atualizada, o dashboard refletirá as mudanças automaticamente.

## 🛠️ Tecnologias Utilizadas
- [Streamlit](https://streamlit.io/) - Interface interativa.
- [Pandas](https://pandas.pydata.org/) - Manipulação de dados.
- [Plotly](https://plotly.com/python/) - Criação de gráficos interativos.
- [NumPy](https://numpy.org/) - Operações matemáticas.

## 📊 Fonte de Dados
Os dados utilizados vêm de uma planilha pública do Google Sheets.  
Certifique-se de que o link da planilha esteja configurado corretamente no código (`URL`).

---
Desenvolvido com 💙 para análise de performance comercial.
