🚀 ETL Simples com Python

Este projeto é um exemplo prático e introdutório de um pipeline ETL (Extract, Transform, Load). O objetivo é demonstrar como manipular estruturas de dados em Python e persistir informações em formato JSON, simulando um fluxo de engenharia de dados.



📋 Sobre o Projeto

O script simula as três etapas fundamentais de um processo de dados:



Extract (Extração): Inicia com uma lista de dicionários representando usuários (users), simulando dados vindos de uma API ou banco de dados.



Transform (Transformação): Aplica lógica de negócio para enriquecer os dados, atualizando o campo news de cada usuário com informações específicas.



Load (Carregamento): Exporta os dados processados para um arquivo usuarios.json, garantindo a persistência e portabilidade da informação.



🛠️ Tecnologias Utilizadas

Python 3



Jupyter Notebook



Biblioteca JSON (Nativa do Python)



📂 Estrutura do Código

O projeto está dividido nas seguintes células lógicas:



1\. Extração

Criação da base de dados inicial em memória:



Python



users = \[

&nbsp;   {'id': 1, 'name': 'Breno', 'news': \[]},

&nbsp;   {'id': 2, 'name': 'Igor', 'news': \[]},

&nbsp;   # ...

]

2\. Transformação

Manipulação direta das listas para inserção de dados (Exemplo):



Python



\# Adicionando informações específicas aos usuários

users\[0]\['news'].append("Breno tem 20 anos")

users\[1]\['news'].append("Igor tem 12 anos")

3\. Load (Saída)

O resultado é salvo automaticamente no formato JSON com indentação para facilitar a leitura:



Python



with open('usuarios.json', 'w', encoding='utf-8') as arquivo:

&nbsp;   json.dump(users, arquivo, indent=4, ensure\_ascii=False)

🚀 Como Executar

Clone este repositório.



Abra o arquivo ETL com python.ipynb em um ambiente Jupyter (JupyterLab, VS Code ou Google Colab).



Execute todas as células sequencialmente.



Verifique o diretório local: um novo arquivo chamado usuarios.json será criado com os dados atualizados.



📄 Exemplo de Saída (usuarios.json)

JSON



\[

&nbsp;   {

&nbsp;       "id": 1,

&nbsp;       "name": "Breno",

&nbsp;       "news": \[

&nbsp;           "Breno tem 20 anos"

&nbsp;       ]

&nbsp;   },

&nbsp;   ...

]

autor

Desenvolvido para fins de estudo em Python e Engenharia de Dados.

