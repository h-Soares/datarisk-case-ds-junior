# 📊 Risco de Crédito e Inadimplência – Case Datarisk

## 1. O case e o objetivo de negócio
Este projeto resolve o case técnico para a vaga de **Cientista de Dados Júnior na Datarisk**. O objetivo é prever a probabilidade de inadimplência de cobranças financeiras na base de teste (`base_pagamentos_teste.csv`), permitindo ações preventivas e proativas de cobrança.

* **Regra de Inadimplência (`INADIMPLENTE = 1`)**: Pagamentos realizados com **5 dias ou mais de atraso** em relação à data de vencimento.
* **Adimplência (`INADIMPLENTE = 0`)**: Pagamentos efetuados em dia ou com até 4 dias de atraso.

## 2. Estrutura dos dados e relacionamentos
O ecossistema do projeto unifica 4 bases de dados conectadas pelas chaves `ID_CLIENTE` e `SAFRA_REF`:
1. **`base_cadastral`**: Informações cadastrais dos clientes.
2. **`base_info`**: Registros mensais dos clientes.
3. **`base_pagamentos_desenvolvimento`**: Histórico completo de cobranças de pagamentos, com data da cobrança, data do vencimento da cobrança, data do pagamento e valor a pagar.
4. **`base_pagamentos_teste`**: Cobranças recentes sem informação de pagamento para as quais foram geradas as probabilidades de atraso no pagamento (inadimplência).

## 3. Estrutura do Projeto

```text
.
├── data/
│   ├── raw/                 # Bases brutas fornecidas
│   └── processed/           # Arquivo submissao_case.csv gerado
├── notebooks/
│   └── datarisk-case-ds-jr.ipynb   # Notebook completo do projeto
├── case.pdf                 # Descrição em PDF do case resolvido
├── README.md                # Documentação técnica resumida
└── requirements.txt         # Bibliotecas do projeto
```

## 4. Resumo do tratamento dos dados

1. **Tratamento de Dados e Limpeza Cadastral**:
   * Padronização de datas para o formato `datetime`.
   * Preenchimento da `FLAG_PF` (muda ausentes para `PJ` e `'X'` para `PF`) e imputação do rótulo `'DESCONHECIDO'` para categóricas com nulos residuais.
2. **Tratamento Temporal e Imputação (`base_info`)**:
   * Preenchimento de lacunas de renda e número de funcionários no histórico do próprio cliente via *Forward Fill* (`ffill()`) e *Backward Fill* (`bfill()`).
3. **Engenharia de Atributos e Construção do Target**:
   * Criação do atributo `PRAZO_PAGAMENTO_DIAS` ($\text{Vencimento} - \text{Emissão}$).
   * Cálculo da diferença em dias entre o pagamento e o vencimento na base histórica para definir o rótulo binário de inadimplência.
4. **Unificação e Prevenção de Vazamento (*Data Leakage*)**:
   * Integração (*merge*) das bases pelas chaves relacionais.
   * Remoção de colunas brutas de datas e de variáveis que "entregam" o resultado do pagamento.
5. **Codificação e Padronização de Escala**:
   * Conversão de variáveis de texto em colunas numéricas binárias usando *One-Hot Encoding* (`pd.get_dummies`).
   * Divisão da base de treino/validação (80/20) com estratificação (`stratify=y`) e aplicação de padronização z-score (`StandardScaler`) para equilibrar as escalas numéricas.

## 5. Desenvolvimento do modelo com Regressão Logística

### Por que a Regressão Logística?
A **Regressão Logística** foi escolhida para desenvolver o modelo de predição por ser um algoritmo simples, de alta interpretabilidade e matematicamente ideal para mensurar probabilidades no intervalo $[0, 1]$. Ela mapeia a combinação das características dos clientes através da função sigmoide:
$$P(Y=1\vert{}X) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 X_1 + \dots + \beta_p X_p)}}$$

Para lidar com a baixa proporção de inadimplentes na base histórica, utilizou-se o parâmetro **`class_weight='balanced'`**, penalizando com mais rigor os erros na identificação da classe inadimplente.

### Desempenho e Conclusão
* **ROC AUC Score**: **`0.8341`** na validação (alta capacidade de separação do risco de inadimplência).
* **Recall de Inadimplentes**: **`0.75`** (identifica 75% de todos os clientes que viriam a atrasar o pagamento).

Com o modelo treinado, pode-se estimar as probabilidades de inadimplência para as cobranças de pagamento da base de teste, o que permitiu gerar e exportar o arquivo `data/processed/submissao_case.csv` como pedido na descrição do case.