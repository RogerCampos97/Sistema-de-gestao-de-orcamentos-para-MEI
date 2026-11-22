# Diagrama de classes – modelo conceitual

| | |
| --- | --- |
| Projeto / Sistema: | Sistema de gerenciamento de orçamentos para MEIs |
| Cliente / Solicitante: | APS - Análise e projeto de sistema |
| Responsável(is): | Róger Campos |
| Data: | 21/11/26 |
| Versão: | 1.0 |

<br>
<br>

```mermaid
    classDiagram
    direction TB
        class empreendedor{
        nome
        email
        telefone
        cpf
        }

        class empresa{
            nome_fantasia
            cnpj
            endereço
            telefone
        }

        class cliente{
            nome
            telefone
            endereço
            cpf

        }

        class servicos{
            cod_srv
            descrição
            val_unitario
        }

        class servicos_orcamento{
            cod_srv
            quantidade
            un_medida
        }

        class orcamento{
            cliente
            data_criação
            data_update
            serviços: list[servicos_orcamento]
            valor_total
        }

    
    

    namespace padrao_estado {
        class estado_orcamento_contexto{
        

        }
    }
    

    cliente --> orcamento
    servicos_orcamento --> orcamento
    servicos --> servicos_orcamento
    empreendedor --> empresa
    empresa --> orcamento

```
