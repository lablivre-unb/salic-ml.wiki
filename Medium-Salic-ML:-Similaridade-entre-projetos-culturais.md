### Introdução

Suponha que um analista financeiro irá começar do zero (0) o processo de análise financeira de um projeto cultural do SALIC, vamos chamar este projeto de `Projeto X`. Será que a análise financeira  de outros projetos que já concluíram esta etapa pode ajudar o técnico de alguma forma a fazer a análise financeira do `Projeto X`? Acreditamos que sim.

Nossa ideia é que projetos antigos que já completaram a fase de Analise Financeira podem servir como uma espécie de jurisprudência para análise de projetos novos. Ou seja, queremos argumentar decisões de análise financeira de um novo projeto com base em análises financeiras já feitas em projetos antigos. Isto permite acelerar o trabalho dos técnicos, que vão ter respaldo em suas decisões e poderão aproveitar artefatos destas decisões: como textos de diligências, tipos de diligências aplicadas enfim, o objetivo é aumentar a produtividade da análise financeira. Isso nos leva a outra pergunta: como achar os projetos mais similares de um projeto qualquer?

### Definição de similaridade

O processo de análise de um projeto cultural do Salic passa por dezenas de etapas de análise, é analisado por diferentes pessoas em e em diferentes prazos, portanto se faz necessário explicar qual "tipo de similaridade" estamos falando. O primeiro tipo de similaridade que está sendo abordada pelo Salic-ML é em termos de estrutura do projeto: seus itens orçamentários, segmento cultural, área cultural, lista de produtos culturais, lista de itens orçamentários. Portanto nosso objetivo para este tipo de similaridade é que projetos com itens orçamentários parecidos, produtos culturais parecidos, área e segmento parecidos sejam considerados projetos similares.

Para esta definição de similaridade, as seguintes features foram consideradas relevantes para encontrar projetos de similares de um projeto em particular:


| Feature | Exemplo |
| ------------- | ------------- |
| Área | Artes Cênicas, Música, Artes Visuais, Patrimônio Cultural, Museus e Memória |
| Segmento | Teatro, Dança, Jogos eletrônicos, Canto Coral, Evento Literário, Gastronomia, Produção de Web Serie |
| Lista de produtos culturais | Livro, Seminário / Simpósio, Prêmio, Bolsa, CD-ROM, Vídeo, Cartilha, Oficina / Workshop, Filme de animação, Aplicativo, Websérie, Feira de Livros |
| Lista de itens orçamentários | Apresentador / Locutor, Banda / Grupo Nacional, Contador, Coordenador do Projeto, Diretor Artístico e musical, Figurino, Segurança, Técnico de Palco, Técnico de Som |

*Tabela 1: Exemplos de features para a Similaridade de estrutura de projetos*

### Calculando a similaridade entre dois projetos

Para medir a similaridade entre dois projetos precisamos criar uma função matemática para comparar dois projetos. Idealmente esta função deve receber como parâmetro dois projetos culturais e dar como saída um número real indicando a similaridade entre estes dois projetos, quanto maior o número maior a similaridade.

**Uma primeira versão de função de similaridade**

Vamos por um momento pensar em similaridade entre dois conjuntos `A, B` de números inteiros. Por exemplo:

- Conjunto `A` = `{2, 5, 7, 13, 16}`
- Conjunto `B` = `{1, 2, 3, 4, 7, 16, 23}`

Quão parecido é o conjunto `A` em relação ao conjunto `B`? Se fôssemos dar um número de `0` a `1` para medir "quão parecido" é estes dois conjuntos, onde `0` significa nada parecido e `1` significa o máximo possível de parecido, como podemos transformar isso em uma função matemática?

A função [Jaccard Index](https://en.wikipedia.org/wiki/Jaccard_index) é uma função conhecida na estatística e serve para esse propósito: dar um número entre `0` e `1` para a similaridade entre dois conjuntos. A *Figura 1* apresenta a definição desta função.

![jaccard](images/jaccard_index.png)

*Figura 1: fórmula matemática do Jaccard Index para calcular a similaridade entre dois conjuntos de números*

Por exemplo, se fôssemos calcular o Jaccard Index para os conjuntos de exemplo `A, B` teríamos:

`A intersecção B` = `{2, 7, 16}`

`A união B` = `{1, 2, 3, 4, 5, 7, 13, 16, 23}`

`J(A, B) = 3 / 9 = 0.33`

Portanto, segundo a função Jaccard Index a similaridade entre os conjuntos `A` e `B` é de `0.33` (aproximadamente).

**Utilizando a função de Jaccard Index para calcular a similaridade entre dois projetos culturais**

Utilizando o Jaccard Index o Salic-ML calculou a similaridade entre dois projetos culturais da seguinte forma:

```
similaridade(p1, p2) = peso_area * jaccard(area_p1, area_p2) +
                       peso_segmento * jaccard(segmento_p1, segmento_p2) +
                       peso_item * jaccard(itens_p1, itens_p2) +
                       peso_produto * jaccard(produtos_p1, produtos_p2)
```

Segue na *Tabela 2* uma definição de cada um dos termos utilizados:

| Feature | Exemplo |
| ------------- | ------------- |
| `similaridade(p1, p2)` | Função que recebe como entrada os projetos culturais `p1, p2` e retorna um número real indicando a similaridade entre os dois |
| `peso_area, peso_segmento, peso_item, peso_produto` | Números reais indicando peso às featuers comparadas. Quanto maior o valor do peso, maior impacto tem esta feature no cálculo da similaridade |
| `area_p` | Número inteiro indicando área cultural do projeto |
| `segmento_p` | Número inteiro indicando segmento cultural do projeto |
| `itens_p, produtos_p` | Listas de números inteiros indicando itens orçamentários do projeto ou produtos culturais do projeto |

*Tabela 2: Definição dos termos utilizados na função de similaridade de projetos culturais*

Note que os pesos são números reais arbitrários definido por nós. O conhecimento do negócio e do mundo real podem dar uma noção relativa entres pesos. Por exemplo, para o nosso entendimento do negócio, dois projetos terem um produto em comum é mais impactante na similaridade do que os dois projetos terem um item em comum. Sendo assim, damos maior peso (valor) para produtos culturais em relação ao peso de itens orçamentários.

Note que é possível normalizar a função acima, pois com certeza ela produz um número real dentro do intervalo `[0, (soma dos pesos)]`. Portanto se quisermos um valor entre `[0, 1]` basta fazer `similaridade(p1, p2) / (soma dos pesos)`.


**Usos da função de similaridade**

Com a funçao de similaridade em mãos, é possível calcular os `k` projetos mais similares de um projeto específico. Por exemplo, para achar os 5 projetos mais similares em comparação com um projeto em particular, basta utilizar esta função com o projeto de interesse com todos os outros projetos disponíveis. No caso do Salic-ML o objetivo é criar uma lista com os 5 projetos mais similares em relação ao projeto de interesse. Assim um técnico pode comparar um projeto em análise com outros 5 projetos similares que já passaram por esta análise.

### Similaridade textual

### Conclusão

Existem diversos tipos de similaridade e diversos usos de similarides. É importante pensar num possível uso final da similarade antes de definir com exatidão as features para a similaridade. Com um objetivo de uso real em mente é mais fácil identificar quais features devem ser selecionadas para o cálculo da similarade, e quais os pesos de importância cada feature deve ter. Para as features numéricas, o Salic-ML optou por utilizar a função de Jaccard Index para o cálculo de similaridade pois ela retorna um número dentro de um intervalo previsível `[0, 1]` o que torna menos abstrato o processo de validação da função de similaridade e mais fácil de implementar features no front-end que levam em consideração a proporção de similaridade dos projetos.

**Anexos:**

- https://github.com/lappis-unb/salic-ml/blob/master/notebooks/doing/projects_similarity_feature_engineering.ipynb
