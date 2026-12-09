# Protótipos


## Mapa do site (aplicativo celular)

O aplicativo sera composto por uma tela inicial que leva a todas as funções principais, e as outras são acessiveis dentro de cada opção:
A idéia é simplicidade e acesso fácil à todas as funçoes.

```mermaid

flowchart TD
    Root["🏠 Início <br/> (Criar orcamento, clientes, histórico, serviços, materiais, configurações)"]

    %% tela inicial: Módulos Principais
    Root --> ModOrc["Orçamentos"]
    Root --> ModCli["Clientes"]
    Root --> ModFin["Recibos"]
    Root --> ModHis["Histórico"]
    Root --> ModServ["Serviços"]
    Root --> ModMat["Meteriais"]
    Root --> ModCfg["Configurações do MEI"]

    %% Nível 2: Orçamentos
    ModOrc --> selcli["Selecionar Cliente"]
    ModOrc --> selsrv["Selecionar Serviços"]

    %% Tela Clientes
    ModCli --> CliLista["Lista de Clientes"]
    ModCli --> CliNovo["Cadastrar Cliente"]
    CliLista --> CliHist["Histórico de Orçamentos e Pagamentos"]

    %% tela recibos 
    ModFin --> Finhs["Contas a Receber / Recebimentos<br/>(Filtros por Vencimento e Status)"]
    ModFin --> FinNovo["Registrar Pagamento<br/>(Vinculado a Orçamento ou Avulso)"]
    ModFin --> FinRecibo["Emitir Comprovante / Recibo"]

    %% tela histórico
    ModHis --> tlhis["Tela histórico (com filtros)"]

    %% tela Serviços
    ModServ --> tlsrv["Tela serviços (com filtros)"]
    ModServ --> nvsrv["Novo serviço (cadastro)"]

    %% tela materiais
    ModMat --> tlmat["Tela Materiais (com filtros)"]
    ModMat --> nvmat["Novo Material (cadastro)"]

    %% Configurações do MEI
    ModCfg --> CfgDados["Dados da Empresa & Empreendedor<br/>(MEI, CNPJ, CPF)"]
    ModCfg --> CfgContatos["Contatos e Endereço Comercial<br/>(Telefone, Email, Endereco)"]
    ModCfg --> CfgPadroes["Textos Padrão<br/>(Condições de Pagamento e Contratuais)"]

```

## telas

![tela inicial](/docs/prototipos/tela%20inicio.jpg)
</br>
tela inicial do app, onde leva a todas as funçoes principais.

![tela Clientes](/docs/prototipos/tela%20clientes.jpg)
</br>
tela de listagem e cadastro dos clientes.

![tela Serviços](/docs/prototipos/tela%20clientes.jpg)
</br>
tela de listagem e cadastro dos serviços.
A tela de materiais é semelhante a essa.
</br>
As outras telas seguirão o mesmo padrão.