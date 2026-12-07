# Design curto: pedido de serviço pelo GLPI

**Task:** [#1387869](https://tfs.sgi.ms.gov.br/tfs/Global/XVIA/_workitems/edit/1387869) (com a predecessora #1380577, fluxo atual × proposto)
**Data:** 07/12/2026 · **Status:** aguardando ok do Fabio

## Intenção

A TI do órgão pede um serviço novo da plataforma por chamado no GLPI. A SGD recebe, avalia os dados e o dado mestre,
a Duda aprova, o órgão constrói, e a SGD homologa pelo checklist. O pedido fica registrado e dá para acompanhar o que
cada órgão está evoluindo (#1377738). Pedido da Duda no alinhamento de 07/12/2026.

## Metas, não-metas, anti-metas

- **Meta:** uma página "Como pedir um serviço" no guia de padrão de serviço, com o fluxo e o modelo do chamado, para a
  Duda validar e, depois, para os órgãos seguirem.
- **Meta:** rascunho do chamado ao ITSM para criar o setor e a categoria no GLPI.
- **Não-meta:** abrir o chamado ao ITSM agora (só depois do ok da Duda); montar o dashboard de acompanhamento.
- **Anti-meta:** fluxo com etapas que ninguém decidiu apresentadas como regra. O que é proposta da SGD aparece como tal.

## Decidido pelo Fabio (07/12/2026)

- Quem abre o chamado é a **TI do próprio órgão**, no suporte.ms.gov.br.
- Setor novo nosso no GLPI: **SETDIG > SGD > Plataforma de Governo Digital**, avisando no e-mail da SGD.
- Entrega no **guia de padrão de serviço** (opção A), não em HTML avulso nem Google Docs.
- Formato do fluxo: **BPMN** (regra: fluxo em BPMN, estrutura em Excalidraw).

## Abordagens

| | Opção | Troca |
|---|---|---|
| **A (escolhida)** | Página nova no guia | Uma fonte só, que o órgão já lê; depende de um push no guia |
| B | HTML em `anexos/` para a Duda | Rápido de ajustar, mas duplica quando for para o guia |
| C | Google Docs | Formal, mas o fluxo vira imagem solta e não chega aos órgãos |

## O que muda no guia

1. `docs/pedido.md` — **Como pedir um serviço**: o fluxo (SVG do BPMN), passo a passo em lista, o modelo do chamado e
   o que a SGD avalia. Entra no menu logo depois de "Início".
2. `docs/index.md` — a caixa "Órgão pede o serviço" do fluxo aponta para a página nova.
3. `docs/homologacao.md` — "Como pedir": a homologação é pedida no **mesmo chamado**.
4. Arquivos do BPMN em `docs/assets/pedido-servico.bpmn` e `.svg`.

## Fluxo (proposta da SGD, a validar com a Duda)

Raias: **TI do órgão** · **SGD (setor Plataforma de Governo Digital)** · **Duda**.

1. TI do órgão abre o chamado na categoria "Plataforma de Governo Digital > Pedido de serviço", com o modelo.
2. O GLPI atribui ao setor; o aviso chega no e-mail da SGD.
3. SGD avalia: os dados que o serviço pede e qual dado mestre usar. Falta informação → pede complemento no chamado.
4. Duda aprova e prioriza. Não aprovado → SGD fecha o chamado com o motivo.
5. TI do órgão constrói no X-Forms ou no Orquestrador e confere o checklist.
6. TI do órgão pede a homologação no mesmo chamado.
7. SGD homologa pelo checklist. Ajustes → volta ao órgão. Aceite → publica o serviço e a carta; SGD fecha o chamado.

## Modelo do chamado (proposta)

Órgão · nome do serviço e o que resolve para o cidadão · público · dados que pede ao cidadão · ferramenta (X-Forms ou
Orquestrador) · responsável técnico e contato · prazo desejado.

## Pedido ao ITSM (rascunho, não abrir)

Requisição ao grupo ITSM (39): criar o grupo SETDIG > SGD > Plataforma de Governo Digital, com notificação para o
e-mail da SGD, e a categoria "Plataforma de Governo Digital > Pedido de serviço", visível aos órgãos e atribuída a esse
grupo. Sem citar TFS (regra do abrir-chamado).

## Em aberto (não confirmei)

- Caixa de e-mail da SGD: o vault cita `sgd@segov.ms.gov.br`.
- Se a Duda aprova cada pedido ou só os que mudam prioridade.
- De onde o acompanhamento (#1377738) lê: GLPI pela API ou registro no TFS.

## Fica para quem constrói

Texto final em linguagem simples, layout do BPMN (skill bpmn-modelagem) e build do MkDocs antes do push.
