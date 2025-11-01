# Desafio DIO: Executando Tarefas Automatizadas com Lambda Function e S3

Este repositório documenta a prática do desafio "Executando Tarefas Automatizadas com Lambda Function e S3", do bootcamp DIO. O objetivo foi explorar o padrão de arquitetura serverless mais comum da AWS, onde o **Amazon S3** atua como gatilho (trigger) para uma função **AWS Lambda**.

O laboratório abordou desde o conceito básico até a automação de implantação e o teste local.

## 1. O Padrão Serverless: S3 -> Lambda -> DynamoDB

O principal fluxo de trabalho explorado neste módulo foi o `Upload de Arquivos com Processamento e Registro no DynamoDB`. Esta é uma arquitetura clássica baseada em eventos:

1.  **Gatilho (S3):** Um usuário ou sistema faz o upload de um objeto (ex: `arquivo.csv`) para um bucket no Amazon S3.
2.  **Evento:** O S3 é configurado para disparar um evento `s3:ObjectCreated:*` sempre que um novo objeto é criado.
3.  **Invocação (Lambda):** Este evento aciona automaticamente uma função AWS Lambda, passando para ela as informações do evento (nome do bucket, chave do objeto).
4.  **Processamento (Lambda):** A função Lambda (escrita em Python, Node.js, etc.) executa sua lógica de negócios. Ela pode, por exemplo, ler o `arquivo.csv`, processar os dados ou apenas extrair seus metadados.
5.  **Registro (DynamoDB):** Após o processamento, a função Lambda grava um registro em uma tabela do Amazon DynamoDB, (ex: `{"id": "arquivo.csv", "status": "PROCESSADO", "linhas": 100}`).

## 2. Teste Local: Configurando com LocalStack

Um dos conceitos mais valiosos do módulo foi o uso do **LocalStack**. Em vez de depender do deploy na nuvem da AWS para cada teste, o LocalStack permite simular os serviços da AWS (S3, Lambda, DynamoDB, SQS, etc.) localmente em um contêiner Docker.

* **Vantagens:**
    * **Ciclo de Desenvolvimento Rápido:** Testar o trigger S3-Lambda localmente é instantâneo, sem esperar pelo deploy.
    * **Sem Custo:** Permite testes de integração complexos sem incorrer em custos na AWS.
    * **Desenvolvimento Offline:** Possibilidade de desenvolver e testar a arquitetura serverless sem conexão com a internet.

A prática `Trabalhando arquivos localmente com LocalStack` demonstrou como usar a AWS CLI (ou SDKs) apontando para o *endpoint* local do LocalStack para simular todo o fluxo de upload e processamento.

## 3. Automação Avançada: S3 Object Lambda com CloudFormation

O estudo de caso final, baseado na documentação "Automatizar a configuração do S3 Object Lambda com um modelo do CloudFormation", introduziu um conceito mais avançado.

* **O que é S3 Object Lambda?**
    Diferente de um gatilho de *evento* (que reage *após* a criação do objeto), o S3 Object Lambda permite que uma função Lambda modifique dados *enquanto eles estão sendo recuperados* (interceptando a requisição `GET`).

* **Exemplo de Caso de Uso:**
    * Remover dados sensíveis (PII) de um arquivo antes de entregá-lo a um usuário.
    * Converter formatos (ex: XML para JSON) dinamicamente.
    * Redimensionar uma imagem com base nos parâmetros da solicitação.

* **Automação com CloudFormation:**
    O recurso demonstrou como provisionar toda essa arquitetura complexa (o S3 Access Point, o S3 Object Lambda Access Point, a função Lambda e as permissões de IAM necessárias) de forma automatizada e padronizada usando um único template do CloudFormation.

## Insights e Documentação da Experiência

Este desafio conectou todos os pontos da automação na nuvem:

1.  **O Padrão (S3 -> Lambda -> DynamoDB):** A base da computação serverless e orientada a eventos.
2.  **O Fluxo de Trabalho (LocalStack):** Como desenvolver e testar esse padrão de forma eficiente e local.
3.  **A Automação (CloudFormation):** Como provisionar e gerenciar a infraestrutura para esse padrão como código (IaC).
4.  **O Conceito Avançado (S3 Object Lambda):** Como expandir o padrão básico para casos de uso mais complexos, como o processamento de dados em tempo real na leitura.
