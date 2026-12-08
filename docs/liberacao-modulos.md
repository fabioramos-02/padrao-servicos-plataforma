# Liberação de módulo da plataforma

Como um servidor de órgão passa a usar um módulo da plataforma (X-Forms, X-Flows, CMS, Orquestrador e outros), o
que já está escrito e o que ainda falta. Levantamento de 08/12/2026.

!!! tip "Quer ver em slides?"
    [Abra a apresentação da liberação de módulo](apresentacao/liberacao/index.html){ target=_blank }.

## 1. Três camadas

Liberar um módulo tem até três camadas:

<div class="lib lib-camadas">
<div><b>1. Habilitar o órgão</b>Uma vez por módulo. Ex.: criar o projeto da secretaria no X-Flows ou o subgrupo do órgão no GitLab.</div>
<div><b>2. Pessoa no SmartPass</b>A cada servidor. Deixa entrar no módulo, pelo grupo. Ex.: grupo <code>/portal/xforms-designer/editor</code>.</div>
<div><b>3. Pessoa no módulo</b>A cada servidor. Diz o que ela pode fazer lá dentro. Ex.: Editor no projeto do X-Flows; Coordenador no CMS.</div>
</div>

A camada 2 deixa a pessoa **entrar** no módulo. A camada 3 diz o que ela **pode fazer** lá dentro. Quem fica só com a
camada 2 vê o módulo vazio ou "Acesso restrito".

!!! warning "Regra do SmartPass"
    O papel chega pelo **grupo**, nunca atribuído direto no usuário. Quem entra num grupo precisa **sair e entrar de
    novo** no portal para o papel novo valer.

## 2. Fluxo

Clique na figura para ampliar.

[![Fluxo de liberação de módulo: pedido do órgão, conferência na matriz pela SETDIG, habilitação do órgão pela X-VIA quando falta, grupo no SmartPass, papel no módulo e teste de entrada](assets/liberacao-modulo.svg)](assets/liberacao-modulo.svg){ target=_blank }

Arquivo editável: [liberacao-modulo.bpmn](assets/liberacao-modulo.bpmn) (abre no [bpmn.io](https://demo.bpmn.io/)).

Quem faz cada passo depende do módulo: veja a matriz abaixo.

## 3. Situação por módulo

**Só 3 de 9 módulos têm a liberação escrita de ponta a ponta.** Portal, Minha Área e Serviços ficam fora: são
públicos, o cidadão cria a própria conta.

<div class="lib lib-kpis">
<div class="ok"><b>9</b>passos mapeados</div>
<div><b>3</b>parciais</div>
<div class="no"><b>11</b>faltando ou não confirmados</div>
</div>

<div class="lib">
<table class="lib-grade">
<thead><tr><th>Módulo</th><th>1. Habilitar o órgão<small>uma vez</small></th><th>2. Pessoa no SmartPass<small>a cada servidor</small></th><th>3. Pessoa no módulo<small>a cada servidor</small></th><th>Quem resolve</th></tr></thead>
<tbody>
<tr><td>X-Forms</td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Não separa por órgão (em desenvolvimento).</div></td><td><div class="lib-c"><span class="lib-d ok" title="Mapeado"></span>Grupo <code>admin</code> ou <code>editor</code> do Designer.</div></td><td><div class="lib-c"><span class="lib-d ok" title="Mapeado"></span>O papel chega pelo grupo.</div></td><td>SGD</td></tr>
<tr><td>X-Flows</td><td><div class="lib-c"><span class="lib-d ok" title="Mapeado"></span>Um projeto por secretaria, criado por API.</div></td><td><div class="lib-c"><span class="lib-d pa" title="Parcial"></span>Role <code>xflows-user</code> direto no usuário; falta o grupo.</div></td><td><div class="lib-c"><span class="lib-d ok" title="Mapeado"></span>Admin, Editor ou Viewer no projeto.</div></td><td>SGD</td></tr>
<tr><td>CMS</td><td><div class="lib-c"><span class="lib-d pa" title="Parcial"></span>Quem vincula a pessoa ao órgão não está escrito.</div></td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Role <code>cms-user</code> direto; falta o grupo.</div></td><td><div class="lib-c"><span class="lib-d pa" title="Parcial"></span>Funções mapeadas (Coordenador, Gerente…); passo não escrito.</div></td><td>SGD</td></tr>
<tr><td>X-Agents</td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Não confirmado se há espaço por órgão.</div></td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Role <code>xagents-user</code> direto; falta o grupo.</div></td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Não confirmado.</div></td><td>SGD</td></tr>
<tr><td>Orquestrador</td><td><div class="lib-c"><span class="lib-d ok" title="Mapeado"></span>Subgrupo <code>XVIA/orgaos/&lt;sigla&gt;</code> no GitLab.</div></td><td><div class="lib-c"><span class="lib-d na" title="Não se aplica"></span>Login do GitLab, pela carta de serviço.</div></td><td><div class="lib-c"><span class="lib-d ok" title="Mapeado"></span>Developer no subgrupo.</div></td><td>—</td></tr>
<tr><td>Design System</td><td><div class="lib-c"><span class="lib-d ok" title="Mapeado"></span>Token de leitura já no template.</div></td><td><div class="lib-c"><span class="lib-d na" title="Não se aplica"></span>Coberto pelo GitLab.</div></td><td><div class="lib-c"><span class="lib-d na" title="Não se aplica"></span>Não se aplica.</div></td><td>—</td></tr>
<tr><td>SmartPass (sistema do órgão)</td><td><div class="lib-c"><span class="lib-d ok" title="Mapeado"></span>Client novo do sistema do órgão.</div></td><td><div class="lib-c"><span class="lib-d ok" title="Mapeado"></span>Só os admins do realm.</div></td><td><div class="lib-c"><span class="lib-d na" title="Não se aplica"></span>Não se aplica.</div></td><td>—</td></tr>
<tr><td>Servidor Seguro</td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Nada escrito.</div></td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Falta.</div></td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Falta.</div></td><td>X-VIA</td></tr>
<tr><td>Integrações</td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Nada escrito.</div></td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Falta.</div></td><td><div class="lib-c"><span class="lib-d no" title="Falta"></span>Falta.</div></td><td>X-VIA</td></tr>
</tbody>
</table>
<div class="lib-legenda"><span><span class="lib-d ok"></span>Mapeado</span><span><span class="lib-d pa"></span>Parcial</span><span><span class="lib-d no"></span>Falta</span><span><span class="lib-d na"></span>Não se aplica</span></div>
</div>

Detalhe do Orquestrador e do Design System: [Governança](governanca.md).

## 4. O que falta e com quem

| Lacuna | Com quem |
|---|---|
| Grupo no SmartPass para X-Flows, CMS e X-Agents (hoje a role vai direto no usuário) | SGD (SETDIG) |
| Separar o X-Forms por órgão | SGD (SETDIG) |
| Separar os papéis por projeto no X-Flows | SGD (SETDIG) |
| CMS: quem vincula o Coordenador e o Gerente ao órgão, e em que tela | SGD (SETDIG) |
| X-Agents: há um espaço por órgão? quem cria? | SGD (SETDIG) |
| Servidor Seguro e Integrações: alguém do órgão recebe acesso? | X-VIA |

## 5. Como a liberação vai ser automatizada

A SGD vai automatizar a liberação. Um pedido vira um arquivo; a ferramenta mostra o que vai mudar, grava com o ok
da SGD e confere que a pessoa entra. O mesmo pedido roda em desenvolvimento, homologação ou produção: só troca o
ambiente.

```mermaid
flowchart LR
  P[Pedido: órgão, módulo,<br/>pessoas e perfil] --> PL[Planejar: mostra<br/>o que vai mudar]
  A[Ambiente:<br/>dev, hom ou prod] --> PL
  PL -->|ok da SGD| AP[Aplicar: grava<br/>só o que falta]
  AP --> V[Verificar: o papel<br/>chega no login?]
```

- **Sempre pelo grupo** no SmartPass; nunca papel direto no usuário.
- **Rodar de novo não duplica:** quem já tem acesso fica como está.
- **Tirar o acesso** usa o mesmo pedido, quando a pessoa sai do órgão.
- **Sem senha no código:** cada ambiente tem a própria conta de serviço, com o mínimo de permissão.

Ordem: X-Forms (SmartPass), depois X-Flows (projeto e membros, já testado em desenvolvimento), depois CMS e X-Agents,
quando as camadas estiverem mapeadas.

!!! note "Fonte"
    A matriz completa, com a fonte de cada célula, fica na base de conhecimento da SGD
    (nota "Dar acesso a um módulo pelo SmartPass"). Esta página resume.
