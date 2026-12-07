# Análise de pedidos de um delivery com Python

**Autora:** Bárbara Kamila Fontenele Pereira (trabalho individual)

## Sobre o trabalho

Análise exploratória em Python (Pandas, Matplotlib, Seaborn e SciPy) de uma base fictícia de pedidos de um delivery de comida, com 472 linhas e 10 colunas, simulando pedidos de janeiro a maio de 2026. A base tem problemas de qualidade de propósito (pedidos duplicados, campos vazios, categorias escritas de formas diferentes e valores absurdos) para praticar a limpeza.

## Arquivos

```
dados/pedidos_delivery.csv   base original, sem alterações
analise_delivery.ipynb       notebook executado e comentado
README.md                    este arquivo
```

A limpeza é feita só no notebook. A base é lida com caminho relativo: `dados/pedidos_delivery.csv`.

## Perguntas

1. Em quais dias da semana o delivery recebe mais pedidos?
2. Quais categorias de produto vendem mais?
3. Clientes que usam cupom gastam mais por pedido? (respondida com teste de hipótese)

## Principais conclusões

1. **Dias da semana:** sexta (85 pedidos) e sábado (84) são os mais cheios. Sexta a domingo concentram cerca de 52% dos pedidos, e segunda é o dia mais fraco (42).
2. **Categorias:** Lanches tem mais pedidos (128), mas Pizzas rende mais (R$ 7.571,50, cerca de 34% da receita), por causa do valor médio maior. A comida japonesa tem poucos pedidos, mas o maior ticket médio (cerca de R$ 90).
3. **Cupom:** a média foi R$ 53,25 com cupom e R$ 44,42 sem cupom (cerca de 20% a mais). H0: as médias são iguais; H1: a média com cupom é maior. O teste t de Welch (p ≈ 0,0014), o teste t com logaritmo (p ≈ 0,0007) e o Mann-Whitney (p ≈ 0,0009) rejeitam H0 com nível de 0,05. A diferença parece real, e não fruto do acaso.

**Limitações:** a base é fictícia; o teste mostra relação, mas não prova que o cupom causa o gasto maior; o desconto não entrou na conta; o período é curto.

## Como executar

```
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook analise_delivery.ipynb
```

No notebook, use "Reiniciar e executar tudo" para reproduzir os resultados.
