# Elasticsearch Data Indexing | Python

Projeto de estudo para processamento de datasets e indexação de documentos em Elasticsearch.

## Objetivo

Explorar leitura de arquivos tabulares, mapeamento de índices e ingestão de documentos em lote. O repositório reúne experimentos independentes, e não um pipeline de produção validado.

## Arquivos

| Arquivo | Objetivo |
| --- | --- |
| `dataset_csv.py` | Preparação de dados tabulares |
| `create_index.py` | Experimentos de criação de índice |
| `bulk.py` | Experimentos de processamento e indexação em lote |
| `conection.py` | Teste da conexão Elasticsearch |
| `acess.ini` | Exemplo de configuração sem credenciais |

## Configuração local

Crie uma cópia de `acess.ini` chamada `acess.local.ini`, preencha os campos com credenciais próprias e mantenha o arquivo exclusivamente local. Ele está incluído no `.gitignore`.

Não execute a indexação em um cluster de produção. Utilize um ambiente de testes e datasets públicos ou sintéticos. Se uma credencial foi registrada anteriormente no Git, revogue-a antes de reutilizar este projeto.

## Estado

Repositório de estudos históricos. Os scripts devem ser revisados e testados com uma versão compatível do cliente Elasticsearch antes de uso. A atualização deste README não representa uma homologação da execução.
