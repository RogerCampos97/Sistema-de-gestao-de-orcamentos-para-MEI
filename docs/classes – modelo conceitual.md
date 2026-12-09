# Diagrama de classes – modelo Conceitual

| | |
| --- | --- |
| Projeto / Sistema: | Sistema de gerenciamento de orçamentos para MEIs |
| Cliente / Solicitante: | APS - Análise e projeto de sistema |
| Responsável(is): | Róger Campos |
| Data: | 08/12/26 |
| Versão: | 1.1 |

<br>

## Diagrama Mermaid

```mermaid
    %% Modelo Conceitual
    classDiagram
    direction TB

    %% classes:

            class MEI{
                %% dados empresa:
                id_mei
                nome_fantasia
                cnpj
                nome
                cpf
            }

            class Cliente{
                %% dados cliente:
                id_cli
                nome
                cpf
                rg
                observacoes_cli
            }

            class Telefone{
                id
                telefone
            }

            class Email{
                id
                email
            }

            class Servico{
                id_srv
                descricao
                val_unitario
                un_medida
            }

            class ServicoOrcamento{
                quantidade
                val_cobrado
            }

            class Orcamento{
                id_orc
                data_criacao
                data_update
                valor_total
                status: Enum
                data_agendada
                data_inicio
                data_conclusao
                observacoes_orc
                condicoes_pgt
                condicoes_contratuais
                gerar_pdf()
                compartilhar()
                calcular_total()
            }

            class Endereco{
                id_end
                cep
                rua
                numero
                complemento
                bairro
                cidade
                uf
            }

            class Material{
                id_mat
                descricao
                preco_custo
                preco_venda
                estoque_atual
                un_medida
            }

            class MaterialOrcamento{
                quantidade
                val_cobrado
            }

            class Pagamento{
                id_pgt
                valor_pago
                data_venc
                data_pgt
                forma_pgt
                data_criacao
                gerar_comprovante()
            }

            class Anexo{
                id_anexo
                tipo_arquivo
                caminho_arquivo
                data_criacao
            }

    %% relacionamentos: 

            Email "0..*" --* "1" Cliente: pertence a
            Telefone "0..*" --* "1" Cliente: pertence a
            
            Email "0..*" --* "1" MEI: pertence a
            Telefone "1..*" --* "1" MEI: pertence a
            
            Cliente "1" -- "0..*" Endereco: Possui
            MEI "1" -- "1" Endereco: Possui
            Orcamento "0..*" o-- "0..1" Endereco: Possui
            
            Cliente "1" --o "0..*" Orcamento: Participa de
            MEI "1" --o "0..*" Orcamento: Cria
            
            Orcamento "0..1" o-- "0..*" Pagamento: possui
            Cliente "1" o-- "0..*" Pagamento: realiza
            Orcamento "1" *-- "0..*" Anexo: Possui

            ServicoOrcamento "1..*" <--* "1" Orcamento: Pertence a
            Servico "1" -- "0..*" ServicoOrcamento: compõe

            MaterialOrcamento "0..*" --* "1" Orcamento: Pertence a
            Material "1" -- "0..*" MaterialOrcamento: compõe


```
