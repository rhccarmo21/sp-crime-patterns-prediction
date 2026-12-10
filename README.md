# São Paulo Crime Patterns

## Project overview

Spatial and predictive analysis of reported crime in São Paulo.

## Research or development question

How do reported crime patterns vary across time and space?

## Objectives and proposed methodology

Compare spatial and temporal baselines with reporting-bias checks; avoid individual risk attribution.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# **SP Crime Patterns Prediction**  
**Modelos preditivos para identificação de padrões de criminalidade em São Paulo**  

---

## 🔍 **Visão Geral**  
Este projeto utiliza **aprendizado de máquina** e **análise espacial** para prever e identificar padrões de criminalidade na cidade de São Paulo, com foco em:  

- **Previsão de hotspots criminais** (roubos, furtos, homicídios)  
- **Identificação de fatores de risco** (iluminação pública, densidade populacional, transporte)  
- **Análise temporal** (sazonalidade, horários de pico)  
- **Deploy de alertas preventivos** (para gestão pública e segurança)  

---

## 📊 **Fontes de Dados**  
- **[SSP-SP (Ocorrências Policiais)](https://www.ssp.sp.gov.br/transparenciassp/)**  
- **[GeoSampa (Dados Geográficos)](http://geosampa.prefeitura.sp.gov.br/)**  
- **[OpenStreetMap (Infraestrutura Urbana)](https://www.openstreetmap.org/)**  
- **[IBGE (Dados Demográficos)](https://www.ibge.gov.br/)**  
- **[CET (Dados de Tráfego)](http://www.cetsp.com.br/)**  

---

## 🛠️ **Tecnologias Utilizadas**  
- **Python** (Pandas, Scikit-learn, XGBoost)  
- **GeoPandas/Shapely** (Análise espacial)  
- **Folium/Kepler.gl** (Visualização de mapas)  
- **TensorFlow/PyTorch** (Redes Neurais para séries temporais)  
- **Dash/Streamlit** (Dashboard interativo)  
- **Airflow/Prefect** (Orquestração de pipelines)  

---

## 📂 **Estrutura do Projeto**  

```
sp-crime-patterns-prediction/  
├── data/  
│   ├── raw/                 # Dados brutos (CSV, Shapefiles)  
│   ├── processed/           # Dados tratados (normalizados, georreferenciados)  
│   └── outputs/             # Modelos treinados e previsões  
├── notebooks/               # Análises exploratórias (EDA, feature engineering)  
├── scripts/  
│   ├── data_processing/     # Limpeza e engenharia de features  
│   ├── modeling/            # Treinamento e validação de modelos  
│   └── evaluation/          # Métricas e interpretabilidade (SHAP, LIME)  
├── app/                     # Dashboard (Streamlit/Dash)  
│   ├── assets/              # CSS, ícones, mapas estáticos  
│   └── utils/               # Funções auxiliares  
├── models/                  # Modelos salvos (pickle, ONNX)  
├── docs/                    # Documentação técnica  
└── README.md                # Este arquivo  
```

---

## 🚀 **Como Executar**  

### **Pré-requisitos**  
- Python 3.10+  
- Docker (opcional para deploy)  

### **Instalação**  
1. Clone o repositório:  
   ```bash  
   git clone https://github.com/seu-usuario/sp-crime-patterns-prediction.git  
   cd sp-crime-patterns-prediction  
   ```  

2. Crie e ative o ambiente virtual:  
   ```bash  
   python -m venv venv  
   source venv/bin/activate  # Linux/Mac  
   .\venv\Scripts\activate   # Windows  
   ```  

3. Instale as dependências:  
   ```bash  
   pip install -r requirements.txt  
   ```  

4. Execute o pipeline de dados:  
   ```bash  
   python scripts/data_processing/pipeline.py  
   ```  

5. Treine o modelo:  
   ```bash  
   python scripts/modeling/train_model.py  
   ```  

6. Inicie o dashboard:  
   ```bash  
   streamlit run app/main.py  
   ```  

---

## 📈 **Modelos Implementados**  
✔ **Regressão Espaço-Temporal** (SARIMA, Prophet)  
✔ **Classificação de Hotspots** (Random Forest, XGBoost)  
✔ **Clustering Criminal** (DBSCAN, K-Means)  
✔ **Deep Learning para Séries Temporais** (LSTM, Transformers)  

---

## 🗺️ **Visualizações**  
✅ **Mapas de calor** (densidade de crimes)  
✅ **Séries temporais interativas** (tendências mensais)  
✅ **Importância de variáveis** (SHAP, Feature Importance)  
✅ **Alertas em tempo real** (via API ou Telegram bot)  

---

## 🤝 **Como Contribuir**  
1. **Reporte bugs** ou sugira melhorias (*issues*)  
2. **Adicione novos modelos** ou fontes de dados (*PRs*)  
3. **Melhore a documentação** ou visualizações  

---

## ⚖️ **Licença**  
**MIT License** - Consulte [LICENSE](LICENSE) para detalhes.  

---

## ✉️ **Contato**  
**Equipe de Ciência de Dados Aplicada** - seguranca.sp@exemplo.com  

🔗 **Link do Projeto**: [github.com/seu-usuario/sp-crime-patterns-prediction](https://github.com/seu-usuario/sp-crime-patterns-prediction)  

---  

**Tecnologia para uma São Paulo mais segura!** 👮♂️📊
