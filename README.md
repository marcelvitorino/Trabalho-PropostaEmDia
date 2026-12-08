# Proposta em Dia

Aplicação acadêmica em OutSystems 11 para acompanhar propostas comerciais B2B. O painel reúne clientes, propostas, valores e próximas datas de contato, informações que podem ficar dispersas entre planilhas e mensagens.

[Abrir a aplicação](https://personal-sysvvs0l.outsystemscloud.com/PropostaEmDia_EndUser/)

## Funcionalidades

- Cadastro de clientes pelo nome.
- Cadastro de propostas com título, cliente, valor, data de envio, próximo contato e status. O formulário abre com **Aberta** como opção inicial.
- Dashboard com total de propostas, valor total em reais e quantidade de contatos atrasados.
- Linha do tempo de follow-ups em ordem cronológica, com data, proposta e cliente.
- Tabela com valores em reais, datas no formato brasileiro e avisos **Contato atrasado** e **Contatar hoje**.

## Arquitetura e dados

| Módulo                     | Responsabilidade                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------ |
| `PropostaEmDia_EndUser`    | Interface Reactive Web, formulários, validação, dashboard e linha do tempo.          |
| `PropostaEmDia_Core`       | Entidades e operações de persistência, incluindo `SalvarCliente` e `SalvarProposta`. |
| `PropostaEmDia_StyleGuide` | Tema e recursos visuais compartilhados na base de interface.                         |

Cada registro de `Proposta` referencia um `Cliente` por `ClienteId` e um registro da entidade estática `PropostaStatus` por `StatusId`. Um cliente pode ter várias propostas. O atributo `Valor` é do tipo Decimal e mantém os centavos para os cálculos.

**Tecnologias e componente do Forge.** OutSystems 11, Service Studio, Reactive Web, Aggregates e OutSystems UI. A linha do tempo usa o padrão `Navigation\TimelineItem` do [OutSystems UI](https://www.outsystems.com/forge/component-overview/1385/outsystems-ui-o11), repetido para cada registro de follow-up.

## Automação de follow-up

A aplicação compara a data do próximo contato com a data atual. Se a data for anterior a hoje, a tabela mostra **Contato atrasado** em vermelho e a proposta entra no contador de atrasos. Se a data for hoje, a tabela mostra **Contatar hoje** em verde. Datas futuras aparecem sem aviso. Registros sem data ficam fora da linha do tempo e do contador de atrasos. Os avisos combinam texto e cor para que o significado permaneça visível mesmo sem distinguir as cores.

## Como testar

1. Abra o dashboard e confira os indicadores.
2. Clique em **Novo Cliente**, informe um nome fictício, como **Cliente Demonstração**, e salve.
3. Abra **Nova Proposta**, selecione o cliente criado e preencha título, valor, data de envio e próximo contato. Confira se o status inicial é **Aberta**.
4. Marque o próximo contato para hoje, salve a proposta e confira se ela aparece na tabela e na linha do tempo. A tabela deve mostrar **Contatar hoje**, o total de propostas deve subir em uma unidade e o valor total deve aumentar pelo valor informado.
5. Para testar o atraso, cadastre outra proposta com envio anterior e próximo contato de ontem. Confira **Contato atrasado** e o acréscimo de uma unidade no contador correspondente.

## Capturas de tela

| Evidência                                                                                                    | O que mostra                                                                                               |
| ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| [Dashboard](/Users/marcel_gonzales/Desktop/TRABALHO OUTSYSTEM/Trabalho PropostaEmDia/Dashboard.png)          | Quatro propostas, dois contatos atrasados, valor total de R$ 140.150,00, linha do tempo e avisos de prazo. |
| [Nova Proposta](https://github.com/marcelvitorino/Trabalho-PropostaEmDia/blob/main/Cadastro_de_Proposta.png) | Formulário preenchido com o status **Aberta**.                                                             |
| [Novo Cliente](https://github.com/marcelvitorino/Trabalho-PropostaEmDia/blob/main/Cadastro_de_Cliente.png)   | Campo obrigatório **Nome** e botão **Salvar Cliente**.                                                     |

Use dados fictícios nos testes do ambiente acadêmico.
