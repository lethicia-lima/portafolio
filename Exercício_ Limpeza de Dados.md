### 🚀 Aventura de Dados: Limpando o Caos das Vendas! 🚀

 Nesta atividade, transformaremos dados de vendas bagunçados em informações cristalinas. Com a ajuda das bibliotecas pandas e numpy, vamos desvendar os mistérios dos valores nulos e deixar nosso conjunto de dados brilhando como novo!

### 🛠️ Ferramentas

 Para se juntar a nós nesta jornada de limpeza de dados, você precisará das seguintes ferramentas (também conhecidas como bibliotecas Python):

•
 **pandas*: Nosso mapa e bússola para navegar pelos DataFrames.

•
**numpy*: Para operações numéricas e para lidar com aqueles NaNs.

Para equipar-se, basta rodar no seu terminal:

Bash
pip install pandas numpy

### 🗺️ O Roteiro da Limpeza

Nosso script, que você pode chamar de limpador_de_vendas.py (ou o nome que seu coração desejar!), segue um plano bem definido:

1.
*Início da Jornada*: Criamos um pequeno universo de dados de vendas para simular o caos que encontramos por aí.

2.
*Caça aos Nulos*: Identificamos os espaços vazios (os famosos NaNs) nas colunas 'preço' e 'quantidade'. Mas não se preocupem, temos um plano!

3.
*Preenchimento*: Preenchemos os preços ausentes com a média dos preços existentes (justo, não é?). Para as quantidades, usamos a mediana, para garantir que ninguém fique sem seu produto favorito por falta de estoque!

4.
*Expulsando os Inconvenientes*: Removemos as linhas onde o 'ano_venda' está misteriosamente ausente. Afinal, não podemos vender algo que não sabemos quando foi vendido!

5.
*Revelando* : Por fim, exibimos o nosso DataFrame limpo e reluzente, com um resumo das suas estatísticas, para que todos possam ver o quão bem-sucedida foi nossa missão!

### Para testemunhar essa mágica acontecer, salve o código abaixo em um arquivo .py e execute-o:

Python

import pandas as pd
import numpy as np

*#Criação do DataFrame*
df_vendas = pd.DataFrame({
'produto':['camiseta', 'calça', 'tenis', 'jaqueta', 'boné'],
'preço': [50, 120, np.nan, 200, np.nan],
'quantidade': [10, 5, 2, np.nan, 8],
'ano_venda': [2021, 2020, 2021, np.nan, 2020]
})

*#Contagem de valores nulos*
print(df_vendas.isnull().sum())

*#Preenchendo valores nulos na coluna 'preço'*
df_vendas['preço'] = df_vendas ['preço'].fillna(df_vendas['preço'].mean())
#Preenchendo valores nulos na coluna 'quantidade' através da mediana
df_vendas['quantidade'] = df_vendas['quantidade'].fillna(df_vendas['quantidade'].median())

*#Removendo linhas onde 'ano_venda' está nulo*
df_limpo = df_vendas.dropna(subset=['ano_venda'])

*#Contagem de valores nulos após a limpeza*
print(df_limpo.isnull().sum())

*#Exibindo o DataFrame final*
print(df_limpo.head())
print(df_limpo.describe())
print(df_limpo.info())


📜 A Licença da Aventura

Este projeto é de código aberto e está sob a Licença MIT. Sinta-se à vontade para explorar, modificar e compartilhar! Para mais detalhes sobre as regras do jogo, confira o arquivo LICENSE.

*🎓 Uma Nota da Aventureira*

Este código é um registro do meu progresso e aprendizado no curso de Imersão de Dados com Python da Alura, servindo como um exemplo prático da aplicação dos primeiros conceitos ensinados. É uma pequena amostra do que se pode conquistar com dedicação e as ferramentas certas!



