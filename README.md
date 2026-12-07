# Desafio 02 — Investigue uma Pergunta com Python

## Integrantes da Equipe
- **Integrante 1:** Ana Clara Araújo
- **Integrante 2:** Renato da Fonseca Oliveira

## 1. A Base Escolhida
Utilizamos a base `dados/pedidos_delivery.csv`, contendo **450 registros únicos** (451 linhas na base bruta original, incluindo 1 duplicata exata para demonstração de limpeza) e 9 colunas (`id_pedido`, `dia_semana`, `hora_pedido`, `categoria`, `usou_cupom`, `clima`, `valor_pedido_brl`, `tempo_entrega_min` e `avaliacao_cliente`). A base atende ao requisito mínimo de 300 linhas e permite investigar comportamento operacional, mix de produtos e efeito promocional no ticket dos pedidos.

## 2. Perguntas Investigadas e Relevância para o Negócio
1. **Em quais dias da semana o delivery recebe mais e menos pedidos?**  
   *Importância:* Permite dimensionar turnos de cozinha, compras de insumos perecíveis e alocação de entregadores nos picos do fim de semana sem gerar gargalos nem ociosidade no início da semana.
2. **Quais categorias vendem mais em quantidade e qual gera maior faturamento total?**  
   *Importância:* Ajuda a equilibrar categorias de alto giro com categorias de maior ticket médio, orientando combos, destaques no cardápio e reposição de estoque.
3. **Clientes que usam cupom gastam um valor diferente por pedido em relação aos que não usam cupom?**  
   *Importância:* Avalia se cupons estão associados a pedidos de maior valor (por exemplo, exigindo valor mínimo ou incentivando itens adicionais), fornecendo base para decisões de marketing promocional.

## 3. Preparação dos Dados
A base original em `dados/pedidos_delivery.csv` foi preservada sem alterações. No notebook `analise_perguntas_python.ipynb`, realizamos:
- Remoção de **1 linha duplicada**, restando **450 linhas**.
- Tratamento de valores ausentes (`avaliacao_cliente` com 2 nulos e `tempo_entrega_min` com 1 nulo) por imputação pela **mediana**, preservando todas as observações sem distorção por valores extremos.

## 4. Resumo dos Resultados, Estatística e Teste de Hipótese
- **Dias da semana:** **Sábado** teve o maior volume (**97 pedidos**, **21,6%**), seguido por **Domingo** (**80 pedidos**, **17,8%**) e **Sexta** (**73 pedidos**, **16,2%**); **Segunda-feira** registrou o menor volume (**42 pedidos**, **9,3%**).
- **Categorias:** **Lanches** liderou em quantidade de pedidos (**118 pedidos**), enquanto **Pizzas** liderou em faturamento total (**R$ 8031.50**).
- **Teste de hipótese (Uso de Cupom vs. Valor do Pedido):**
  - **Hipótese nula ($H_0$):** O valor médio do pedido é igual entre clientes com cupom e sem cupom.
  - **Hipótese alternativa ($H_1$):** O valor médio do pedido é diferente entre os dois grupos ($lpha = 0,05$).
  - **Resultados:** Clientes com cupom ($n = 159$) apresentaram média de **R$ 73.66** (mediana **R$ 72.83**), contra média de **R$ 67.85** (mediana **R$ 68.01**) para clientes sem cupom ($n = 291$). O teste *t* de Welch retornou **valor-p = 0.0067** (e o teste de Mann-Whitney retornou **valor-p = 0.0202**). Como **valor-p < 0,05**, rejeitamos $H_0$: há diferença estatisticamente significativa no valor dos pedidos entre os grupos.

## 5. Conclusões e Reflexão
- **Conclusões:** Concentrar capacidade operacional nos fins de semana, destacar itens de maior ticket e usar cupons de forma direcionada (monitorando sempre a margem após o desconto) são caminhos práticos apoiados pelos dados.
- **Python vs. Planilha:** Em Python (`pandas` e `scipy`), agregações, limpeza reproduzível, gráficos e testes estatísticos ficam documentados em código, permitindo reexecutar todo o fluxo em segundos com *"Reiniciar e executar tudo"*.

## Como Executar o Notebook
```bash
pip install pandas numpy matplotlib scipy jupyter
jupyter notebook analise_perguntas_python.ipynb
```
*(Antes de entregar, execute **Reiniciar e executar tudo** para garantir que todas as células rodem do início ao fim sem erros.)*
