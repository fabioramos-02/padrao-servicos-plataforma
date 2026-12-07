# Rascunho: chamado ao ITSM (não abrir antes do ok da Duda)

Abrir pela skill `abrir-chamado`: Requisição (`--tipo 2`), grupo SETDIG > STI > CSI > ITSM (39), categoria de
Requisição do ITSM (316 a 323, escolher na prévia). Requerente Fabio (19034), observadora Daniele (19071).

```
Título: Criar setor e categoria para pedido de serviço da plataforma

Solicito a criação de um setor e de uma categoria no GLPI para receber os pedidos de serviço novo da Plataforma de
Governo Digital, feitos pela TI dos órgãos.

- Grupo novo: SETDIG > SGD > Plataforma de Governo Digital, que pode receber chamado atribuído.
- Aviso por e-mail: os chamados do grupo avisam a caixa sgd@segov.ms.gov.br.
- Categoria nova: Plataforma de Governo Digital > Pedido de serviço, visível aos órgãos ao abrir o chamado e
  atribuída automaticamente ao grupo acima.
- Membros do grupo: Fabio Willian Lima Ramos (fabio.ramos) e Daniele Lins Ichiy (dichiy).
- Contato: Fabio Ramos, SGD.
```

Conferir antes de abrir:
- caixa de e-mail da SGD (o vault cita `sgd@segov.ms.gov.br`);
- quem mais entra no grupo;
- o chamado não cita TFS (regra do `chamado.py`).
