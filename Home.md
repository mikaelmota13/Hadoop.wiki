# Relatório de Processamento Distribuído - Hadoop

## Visão Geral

Este projeto foi desenvolvido com o objetivo de demonstrar, na prática, como utilizar o Hadoop, orquestrado via Docker, para realizar o processamento distribuído de dados. Foram realizados dois tipos de processamento:

* Contagem de palavras do arquivo de texto `texto.txt` utilizando o exemplo `wordcount` do Hadoop.
* Contagem de elementos em cada coluna do arquivo `dados_pessoas.csv` utilizando MapReduce em Python via Hadoop Streaming.

## Princípios Envolvidos

### 1. Computação Distribuída

O Hadoop permite processar grandes volumes de dados de forma distribuída, dividindo as tarefas entre múltiplos nós (NameNode e DataNodes simulados com Docker).

### 2. HDFS (Hadoop Distributed File System)

O HDFS divide os arquivos em blocos e os replica entre os DataNodes. O NameNode gerencia a estrutura dos arquivos e os metadados, enquanto os DataNodes armazenam os blocos de dados fisicamente.

* Exemplo de envio do arquivo CSV para o HDFS:

![Upload CSV](https://github.com/user-attachments/assets/6c3441ca-e315-453a-b41e-3822ac589a6f)


* Visualização do arquivo enviado:

![Listar Arquivos](https://github.com/user-attachments/assets/c4235829-1c17-4207-ad3c-c7f1acb92cab)


### 3. MapReduce

O modelo MapReduce é composto por duas etapas:

* **Map:** O script `mapper.py` lê cada linha e emite pares chave-valor, no formato `(coluna, 1)`, para cada elemento encontrado.
* **Reduce:** O script `reducer.py` agrupa os pares por chave (coluna) e soma os valores, contabilizando quantas vezes cada coluna aparece.

### 4. Hadoop Streaming

Hadoop Streaming foi utilizado para que os scripts em Python executassem as funções de Map e Reduce sem a necessidade de codificação em Java.

## Funcionamento

### 1. Subida do Cluster Hadoop com Docker

O ambiente foi criado utilizando Docker Compose, que gerou três containers: um NameNode e dois DataNodes.

![Datanodes Subindo](https://github.com/user-attachments/assets/8a9ce1b6-e4cb-469f-8338-5507866e07fc)


### 2. Envio dos Arquivos para o HDFS

Foram enviados dois arquivos:

* `dados_pessoas.csv` — para análise de colunas.
* `texto.txt` — para o job de contagem de palavras.

### 3. Contagem de Palavras com WordCount

O job `wordcount` foi executado no Hadoop utilizando o arquivo `texto.txt`. O resultado da contagem foi:

![Resultado Wordcount](https://github.com/user-attachments/assets/9532caec-4174-4b53-8158-7c1a20451d8e)


### 4. Contagem dos Elementos no CSV (MapReduce em Python)

O job de MapReduce para contar quantos elementos existem em cada coluna do CSV foi executado com sucesso. O resultado foi:

![Resultado MapReduce CSV](https://github.com/user-attachments/assets/d0a3aa02-2a25-4d01-b225-4cc99f959782)


### 5. Verificação da Distribuição dos Dados

Foi realizada a verificação de onde os blocos dos arquivos estavam armazenados no cluster HDFS.

* Distribuição dos blocos do arquivo CSV:

![Localização Blocos CSV](https://github.com/user-attachments/assets/93344a7f-de60-4f63-9fb2-9314a62f20d1)


* Distribuição dos blocos do arquivo texto:

![Localização Blocos Texto](https://github.com/user-attachments/assets/6cccd16b-3d68-47ce-94ff-c36a84eef958)


## Benefícios da computação distribuida (Visto em sala)

* **Escalabilidade:** Foi possível observar como o HDFS divide os dados entre os nós.
* **Tolerância a falhas:** Mesmo com a desconexão de um DataNode, os dados permaneceram disponíveis.
* **Flexibilidade:** A integração com Python usando Hadoop Streaming facilitou a criação dos jobs.
