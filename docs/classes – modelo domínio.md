# Diagrama de classes – modelo Domínio

| | |
| --- | --- |
| Projeto / Sistema: | Sistema de gerenciamento de orçamentos para MEIs |
| Cliente / Solicitante: | APS - Análise e projeto de sistema |
| Responsável(is): | Róger Campos |
| Data: | 09/12/26 |
| Versão: | 1.2 |

<br>

## Diagrama Mermaid

```mermaid
    %% Modelo Dominio
    classDiagram
    direction TB

    %% classes:

            class MEI{
                %% dados empresa:
                - id_mei: int
                - nome_fantasia: String
                - cnpj: String
                - nome: String
                - cpf: String
                + cadastrar(): void
                + editar(): void
            }

            class Cliente{
                %% dados cliente:
                - id_cli: int
                - nome: String
                - cpf: String
                - rg: String
                - observacoes_cli: String
                + cadastrar(): void
                + editar(): void
            }

            class Telefone{
                - id_tel: int
                - telefone: String
                + cadastrar(): void
                + editar(): void
            }

            class Email{
                - id_em: int
                - email: String
                + cadastrar(): void
                + editar(): void
            }

            class Servico{
                - id_srv: int
                - descricao: String
                - val_unitario: Decimal
                - un_medida: String
                + cadastrar(): void
                + editar(): void
                + deletar(): void
            }

            class ServicoOrcamento{
                - quantidade: float
                - val_cobrado: Decimal
                + editar_atual(): void
            }

            class Orcamento{
                - id_orc: int
                - data_criacao: DateTime
                - data_update: DateTime
                - valor_total: Decimal
                - status: StatusOrcamento
                - data_agendada: DateTime
                - data_inicio: DateTime
                - data_conclusao: DateTime
                - observacoes_orc: String
                - condicoes_pgt: String
                - condicoes_contratuais: String
                + gerar_pdf(): File
                + compartilhar(): void
                + calcular_total(): Decimal
                + adicionar_pagamento(): void
                + calcular_parcelas(parcelas: inteiro): Decimal
            }

            class Endereco{
                - id_end: int
                - cep: String
                - rua: String
                - numero: String
                - complemento: String
                - bairro: String
                - cidade: String
                - uf: String
                + buscar_por_cep(cep: String): Endereco
                + cadastrar(): void
                + editar(): void
            }

            class Material{
                - id_mat: int
                - descricao: String
                - preco_custo: Decimal
                - preco_venda: Decimal
                - estoque_atual: float
                - un_medida: String
                + cadastrar(): void
                + editar(): void
                + deletar(): void
            }

            class MaterialOrcamento{
                - quantidade: float
                - val_cobrado: Decimal
                + editar_atual(): void
            }

            class Pagamento{
                - id_pgt: int
                - valor_pago: Decimal
                - data_venc: Date
                - data_pgt: DateTime
                - forma_pgt: FormaPagamento
                - data_criacao: DateTime
                + gerar_comprovante(): File
                + registrar(): void
                + estornar(): void
                
            }

            class Anexo{
                - id_anexo: int
                - tipo_arquivo: String
                - caminho_arquivo: String
                - data_criacao: DateTime
                + acicionar(): void
                + remover(): void
            }

            class StatusOrcamento {
                <<enumeration>>
                RASCUNHO
                EM_ANALISE
                APROVADO
                EM_EXECUCAO
                CONCLUIDO
                CANCELADO
            }

            class FormaPagamento {
                <<enumeration>>
                PIX
                DINHEIRO
                CARTAO_CREDITO
                CARTAO_DEBITO
                BOLETO
                CHEQUE
                TRANSFERENCIA
            }

    %% relacionamentos: 

            Email "0..*" <--* "1" Cliente: pertence a
            Telefone "0..*" <--* "1" Cliente: pertence a
            
            Email "0..*" <--* "1" MEI: pertence a
            Telefone "1..*" <--* "1" MEI: pertence a
            
            Cliente "1" --> "0..*" Endereco: Possui
            MEI "1" --> "1" Endereco: Possui
            Orcamento "0..*" o--> "0..1" Endereco: Possui
            
            Cliente "1" <--o "0..*" Orcamento: Participa de
            MEI "1" <--o "0..*" Orcamento: Cria
            
            Orcamento "0..1" o-- "0..*" Pagamento: possui
            Cliente "1" o--> "0..*" Pagamento: realiza
            Orcamento "1" *-- "0..*" Anexo: Possui

            ServicoOrcamento "1..*" <--* "1" Orcamento: Pertence a
            Servico "1" <-- "0..*" ServicoOrcamento: compõe

            MaterialOrcamento "0..*" <--* "1" Orcamento: Pertence a
            Material "1" <-- "0..*" MaterialOrcamento: compõe

            Orcamento ..> StatusOrcamento
            Pagamento ..> FormaPagamento

```
