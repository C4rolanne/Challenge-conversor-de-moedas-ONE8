# Challenge-conversor-de-moedas-ONE8

# Challenge Conversor de Moedas - Java (Back-end)

Projeto desenvolvido para o Challenge de Conversor de Moedas promovido pela Alura em parceria com a Oracle. O objetivo é criar uma aplicação em Java para conversão de moedas, com interação via console.

## Funcionalidades

O conversor permite:

- Realizar conversões entre diferentes moedas.
- Selecionar entre pelo menos 6 opções de conversão diretamente em um menu interativo.
- Acessar um menu extra com as 60 principais moedas do mundo para conversão personalizada.
- Taxas de câmbio sempre atualizadas, obtidas automaticamente de uma API externa.

## Instalação e Execução

1. Certifique-se de ter o Java instalado em seu computador.
2. Clone este repositório.
3. Abra o projeto na sua IDE de preferência.
4. Execute a aplicação.

## Como usar

Ao iniciar a aplicação, será exibido um menu semelhante a este:

![Menu inicial]()

Escolha a opção desejada digitando o número correspondente e pressionando Enter.

Se optar por "outras opções", você poderá escolher entre as principais moedas do mundo para realizar a conversão:

![Menu de opções de moedas]()

## Tratamento de Erros

O sistema valida as entradas do usuário para garantir o funcionamento correto:

- Apenas números positivos e válidos são aceitos para conversão.
- Apenas moedas reconhecidas e suportadas pela API podem ser utilizadas.

Se algum valor inválido for detectado, uma mensagem de erro será exibida e será solicitada uma nova entrada:

![Exemplo de erro]()

## Demonstração

A seguir, exemplos de telas do funcionamento do Conversor de Moedas:

![Exemplo de uso]()

## Consumo da API

O sistema utiliza a biblioteca padrão do Java `java.net.http.HttpClient` para buscar as taxas de câmbio em tempo real de uma API.  
A cada solicitação, a URL é montada conforme as moedas escolhidas. O resultado em JSON é processado com a biblioteca Gson, extraindo a taxa de conversão (`conversion_rate`). O valor convertido é obtido multiplicando a quantia informada por essa taxa.

