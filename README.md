# Desafio 02 — Investigue uma Pergunta com Python

## Integrantes da Equipe
- **Integrante 1 (50%):** Ana Clara Araújo
- **Integrante 2 (50%):** Renato da Fonseca Oliveira

---

## 1. A Base Escolhida
Utilizamos a base `dados/pedidos_delivery.csv`, contendo **450 registros únicos** (451 linhas na base bruta original, incluindo 1 duplicata exata para demonstração de limpeza) e 9 colunas (`id_pedido`, `dia_semana`, `hora_pedido`, `categoria`, `usou_cupom`, `clima`, `valor_pedido_brl`, `tempo_entrega_min` e `avaliacao_cliente`).

A base atende ao requisito mínimo de 300 linhas e permite analisar o comportamento operacional de um serviço de delivery, o desempenho por categoria de produto e o impacto de cupons promocionais no valor gasto por pedido. A base original em `dados/pedidos_delivery.csv` foi mantida intacta, sem alterações.

---

## 2. Perguntas Investigadas e Relevância para o Negócio
1. **Em quais dias da semana o delivery recebe mais e menos pedidos?**
   - *Relevância:* Ajuda a dimensionar equipes de cozinha, escalas de entregadores e compras de insumos perecíveis nos picos do fim de semana, evitando gargalos operacionais e ociosidade em dias de menor movimento.
2. **Quais categorias vendem mais em quantidade de pedidos e qual gera maior faturamento total?**
   - *Relevância:* Permite equilibrar itens de alto giro com produtos de maior ticket médio, orientando promoções, combos, destaque no cardápio e reposição de estoque.
3. **Clientes que usam cupom gastam um valor diferente por pedido em relação aos que não usam cupom?**
   - *Relevância:* Verifica se o uso de cupom está associado a pedidos de maior valor (por exemplo, por regra de pedido mínimo ou adição de itens), apoiando decisões de campanha promocional com controle de margem.

---

## 3. Preparação dos Dados
A base original em `dados/pedidos_delivery.csv` foi preservada sem modificações. No notebook `analise_perguntas_python.ipynb`, realizamos:
- **Verificação de estrutura e qualidade:** Checagem de tipos de dados, valores nulos e linhas duplicadas.
- **Remoção de duplicatas:** Exclusão de **1 linha duplicada** exata, restando **450 pedidos únicos**.
- **Tratamento de valores ausentes:** Imputação pela **mediana** em `avaliacao_cliente` (2 valores ausentes) e `tempo_entrega_min` (1 valor ausente), preservando todas as 450 observações sem distorção causada por valores extremos.

---

## 4. Análise, Estatística e Visualizações
No notebook `analise_perguntas_python.ipynb`, cada pergunta é respondida com código em `pandas`/`numpy`/`scipy`, tabelas resumo e visualizações gráficas (`matplotlib`):

- **Dias da semana:** **Sábado** lidera o volume com **97 pedidos (21,6%)**, seguido por **Sexta** (**77 pedidos / 17,1%**) e **Domingo** (**71 pedidos / 15,8%**). **Segunda-feira** apresenta o menor volume (**42 pedidos / 9,3%**).
- **Categorias:** **Lanches** lidera em quantidade de pedidos (**118 pedidos**), enquanto **Pizzas** lidera em faturamento total (**R$ 8.031,50**), evidenciando a diferença entre volume de giro e receita gerada.
- **Visualizações:** Os gráficos de volume por dia da semana, comparação entre quantidade de pedidos e faturamento por categoria e distribuição/comparação de valores por uso de cupom estão gerados e exibidos diretamente no notebook.

---

## 5. Teste de Hipótese (Uso de Cupom vs. Valor do Pedido)
- **Hipótese nula ($H_0$):** O valor gasto por pedido é igual entre clientes que usam cupom e clientes que não usam cupom.
- **Hipótese alternativa ($H_1$):** O valor gasto por pedido é diferente entre clientes com cupom e sem cupom ($\alpha = 0,05$).
- **Resultados descritivos e testes:**
  - **Com cupom ($n = 159$):** média de **R$ 73,66** e mediana de **R$ 72,83**.
  - **Sem cupom ($n = 291$):** média de **R$ 67,85** e mediana de **R$ 68,01**.
  - **Teste *t* de Welch:** `valor-p = 0.0067` (`valor-p < 0,05`).
  - **Teste de Mann-Whitney U:** `valor-p = 0.0202` (`valor-p < 0,05`).
- **Interpretação do valor-p:** Como o valor-p ficou abaixo de `0,05` nos dois testes, rejeitamos $H_0$: há evidência estatística de diferença no valor por pedido entre os grupos (clientes com cupom registraram valores médios e medianos maiores nesta base).

---

## 6. Conclusões
- Concentrar capacidade de cozinha e logística nos fins de semana (especialmente sexta, sábado e domingo) e planejar menor escala às segundas-feiras otimiza a operação.
- Combinar categorias de alto giro (*Lanches*) com categorias de maior receita total (*Pizzas*) ajuda a estruturar ofertas e estoque.
- O uso de cupom está associado a pedidos de maior valor na base analisada, mas o uso de cupons deve sempre ser avaliado junto à margem líquida após o desconto.

---

## 7. Reflexão e Divisão de Trabalho (50% / 50%)
- **Python vs. Planilha:** Com `pandas`, `numpy`, `matplotlib` e `scipy`, a limpeza dos dados, as agregações, os gráficos e os testes de hipótese ficam reproduzíveis em código, evitando edições manuais na base bruta e permitindo reexecutar tudo do início ao fim com um clique.
- **Divisão de trabalho (50% Ana Clara Araújo / 50% Renato da Fonseca Oliveira):**
  - **Ana Clara Araújo (50%):** Definição das perguntas de negócio, preparação e limpeza dos dados (tratamento de duplicatas e valores ausentes), análise de dias da semana e categorias, elaboração das conclusões de negócio e revisão da documentação no `README.md`.
  - **Renato da Fonseca Oliveira (50%):** Carregamento e validação da base original, implementação das análises estatísticas e do teste de hipótese (teste *t* de Welch e Mann-Whitney), construção das visualizações gráficas no notebook, validação da execução completa ("Reiniciar e executar tudo") e organização/versionamento no GitHub.

---

## 8. Como Executar o Notebook
```bash
pip install pandas numpy matplotlib scipy jupyter
jupyter notebook analise_perguntas_python.ipynb
```
Antes da entrega final, utilize **"Reiniciar e executar tudo"** para garantir que todas as células sejam executadas em sequência sem erros, lendo a base com caminho relativo `dados/pedidos_delivery.csv`.
