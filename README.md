### 📊 Dashboard Controle de Despesas

[👉 Clique aqui para visualizar o dashboard no Power BI](https://app.powerbi.com/view?r=eyJrIjoiZWYzOGUxNjItYjE4NC00MzJmLTkzYzAtNGM1NDQyOWMzZGVmIiwidCI6ImQ5MDNmYzJlLTU0OTktNDllMi1iZWFkLTYzMDhhN2UxZTRjOCJ9)

---

### 🧾 Descrição do Problema

O departamento financeiro enfrenta dificuldades para identificar rapidamente gastos excessivos e desvios em relação ao orçamento previsto. Os relatórios atuais são estáticos e produzidos manualmente no Excel, o que atrasa a análise e dificulta a tomada de decisões ágeis. Isso faz com que ações corretivas sejam aplicadas tardiamente, gerando desperdícios e comprometendo o planejamento financeiro da empresa.

---

### 🎯 Objetivo do Dashboard

• Consolidar todas as despesas em um único painel interativo.

• Comparar gastos reais com o orçamento definido, permitindo identificar desvios de forma imediata.

• Permitir filtrar por período, categoria e fornecedor para análise detalhada.

• Apoiar decisões de redução de custos e otimização de recursos.

---

### 📈 Possíveis Insights que o Dashboard pode gerar

• Identificar categorias que estouram o orçamento com frequência.

• Localizar fornecedores com custos acima da média do mercado.

• Detectar sazonalidade nos gastos (ex.: aumento em determinados meses).

• Priorizar cortes em áreas de baixo impacto estratégico.

---

### 🧹 Limpeza e Tratamento dos Dados

• Utilizei o Python (Pandas) para limpar os dados, removendo dados duplicados e nulos.

Remove dados duplicados
 ```python 
df.drop_duplicates(inplace=True)
```

Preenche a célula que está sem dados com o valor de cima
```python
df['Fornecedor'].ffill(inplace=True)
```

Preenche a célula que está sem dados com a mediana 
```python
df['Orçamento Previsto'].fillna(df['Orçamento Previsto'].median(), inplace=True)
```

---

### 💻 Medidas em DAX

Despesas
```dax
Despesas = SUM('Dataset'[Valor Real])
```

Orçamento
```dax
Orçamento = SUM('Dataset'[Orçamento Previsto])
```

Saldo orçamentário
```dax
Saldo Orçamentário = [Orçamento] - [Despesas]
```

---

Valor das despesas do mês anterior
```dax
Despesas Mês Anterior = 
VAR MesAtual = MAX(Calendario[Date])
RETURN
CALCULATE(
    [Despesas],
    DATEADD(Calendario[Date], -1, MONTH)
)
```

Variação das despesas comparado com o mês anterior
```dax
Variação Despesas = 
VAR Atual = [Despesas]
VAR Anterior = [Despesas Mês Anterior]
RETURN
DIVIDE(Atual - Anterior, Anterior, 0)
```

---

Valor do orçamento do mês anterior
```dax
Orçamento Mês Anterior = 
VAR MesAtual = MAX(Calendario[Date])
RETURN
CALCULATE(
    [Orçamento],
    DATEADD(Calendario[Date], -1, MONTH)
)
```

Variação do orçamento comparado com o mês anterior
```dax
Variação Orçamento = 
VAR Atual = [Orçamento]
VAR Anterior = [Orçamento Mês Anterior]
RETURN
DIVIDE(Atual - Anterior, Anterior, 0)
```

---

Valor do saldo orçamentário do mês anterior
```dax
Mês anterior Despesas x Orçado = 
VAR MesAtual = MAX(Calendario[Date])
RETURN
CALCULATE(
    [Saldo Orçamentário],
    DATEADD(Calendario[Date], -1, MONTH)
)
```

Variação do saldo orçamentário comparado com o mês anterior
```dax
Variação Saldo Orçamentário = 
VAR Atual = [Saldo Orçamentário]
VAR Anterior = [Mês anterior Despesas x Orçado]
RETURN
DIVIDE(Atual - Anterior, Anterior, 0)
```









