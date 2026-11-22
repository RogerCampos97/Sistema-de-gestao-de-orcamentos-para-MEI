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

    %% classes:

            class MEI{
                %% dados empresa:
                    nome_fantasia
                    cnpj
                    endereço
                    telefone
                    email
                %% dados empreendedor:
                    nome
                    telefone_pessoal
                    cpf
                    email

            }

            class cliente{
                nome
                telefone
                endereço
                cpf
                endereco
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
                endereco
                serviços: list[servicos_orcamento]
                valor_total
            }
   
    %% relacionamentos e multiplicidade:

            cliente "1" -- "0..*" orcamento : recebe
            servicos_orcamento "1..*" -- "1" orcamento : pertencem a
            servicos "1" -- "0..*" servicos_orcamento : pertencem a
            MEI "1" -- "0..*" orcamento : cria

```
