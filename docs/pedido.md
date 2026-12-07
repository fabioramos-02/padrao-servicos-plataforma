# Como pedir um serviço

**Para quem:** a equipe de TI do órgão que quer colocar um serviço novo na Plataforma de Governo Digital, no X-Forms ou
no Orquestrador.

O pedido entra por **chamado no GLPI** ([suporte.ms.gov.br](https://suporte.ms.gov.br)). O mesmo chamado acompanha o
serviço do pedido até a publicação: a SGD (Superintendência de Governo Digital) avalia, a SETDIG aprova, o órgão
constrói e a SGD homologa.

!!! warning "Em validação"
    Este fluxo é a proposta da SGD e ainda passa pela aprovação da chefia da SETDIG. A categoria do chamado no GLPI
    ainda vai ser criada.

## O fluxo

[![Fluxo do pedido de serviço pelo GLPI](assets/pedido-servico-glpi-to-be.svg)](assets/pedido-servico-glpi-to-be.svg){ target=_blank }

Clique na figura para ampliar. Arquivo editável: [pedido-servico-glpi-to-be.bpmn](assets/pedido-servico-glpi-to-be.bpmn)
(abre no [bpmn.io](https://demo.bpmn.io)).

## Passo a passo

1. **TI do órgão abre o chamado** no GLPI, na categoria *Plataforma de Governo Digital > Pedido de serviço*, com o
   [modelo abaixo](#modelo-do-chamado).
2. O GLPI manda o chamado para o setor **Plataforma de Governo Digital**, da SGD, que recebe o aviso por e-mail.
3. **A SGD avalia** os dados que o serviço pede ao cidadão e qual [dado mestre](checklist.md#1-usa-os-dados-mestres)
   usar. Se faltar informação, pede o complemento no próprio chamado.
4. **A SETDIG aprova e prioriza** o pedido. Se não aprovar, a SGD fecha o chamado com o motivo.
5. **TI do órgão constrói** o serviço no [X-Forms](xforms.md) ou no [Orquestrador](orquestrador.md) e confere o
   [checklist](checklist.md).
6. **TI do órgão pede a homologação no mesmo chamado.**
7. **A SGD homologa** pelo checklist ([como](homologacao.md)). Se houver ajustes, o chamado volta ao órgão.
8. Com o aceite, o órgão **publica o serviço e a carta**, e a SGD fecha o chamado.

## Modelo do chamado

Copie, preencha e cole na descrição do chamado.

```text
Título: Pedido de serviço - <nome do serviço>

- Órgão:
- Serviço: <nome> - <o que resolve para o cidadão, em uma frase>
- Público: <quem vai usar>
- Dados que o serviço pede ao cidadão: <lista>
- Ferramenta: X-Forms ou Orquestrador
- Responsável técnico: <nome, e-mail e telefone>
- Prazo desejado:
```

## O que a SGD avalia no pedido

| Ponto | Por quê |
|---|---|
| Dados que o serviço pede | O cidadão não digita o que a plataforma já sabe |
| Dado mestre de cada dado | Cada dado vem de uma fonte só ([dados mestres](checklist.md#1-usa-os-dados-mestres)) |
| Ferramenta escolhida | X-Forms para formulário simples; Orquestrador para regra própria ou tela específica |
| Carta de serviço | O serviço precisa de carta, nova ou atualizada |
