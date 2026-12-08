# Liberação de módulo da plataforma

Como um servidor de órgão passa a usar um módulo da plataforma (X-Forms, X-Flows, CMS, Orquestrador e outros), o
que já está escrito e o que ainda falta. Levantamento de 08/12/2026.

## 1. Três camadas

Liberar um módulo tem até três camadas:

| Camada | Quando | Exemplo |
|---|---|---|
| **1. Habilitar o órgão** | Uma vez por módulo | Criar o projeto da secretaria no X-Flows; criar o subgrupo do órgão no GitLab |
| **2. Pessoa no SmartPass** | A cada servidor | Pôr a pessoa no grupo `/portal/xforms-designer/editor` |
| **3. Pessoa no módulo** | A cada servidor | Dar o papel Editor no projeto do X-Flows; dar a função Coordenador no CMS |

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

Legenda: ✅ mapeado · 🟡 parcial · ❌ falta · ➖ não se aplica

| Módulo | 1. Habilitar o órgão | 2. Pessoa no SmartPass | 3. Pessoa no módulo |
|---|---|---|---|
| X-Forms | ❌ Não há separação por órgão (em desenvolvimento) | ✅ Grupo `admin` ou `editor` do `xforms-designer` | ✅ O papel chega pelo grupo |
| X-Flows | ✅ Um projeto por secretaria, criado por API | 🟡 Role `xflows-user` direto no usuário; falta o grupo | ✅ Papel no projeto: Admin, Editor ou Viewer |
| CMS (carta de serviço) | 🟡 Vínculo da pessoa ao órgão: quem faz não está escrito | ❌ Role `cms-user` direto; falta o grupo | 🟡 Funções mapeadas (Coordenador, Gerente, Aprovador Central…); passo não escrito |
| X-Agents | ❌ Não confirmado | ❌ Role `xagents-user` direto; falta o grupo | ❌ Não confirmado |
| Orquestrador | ✅ Subgrupo `XVIA/orgaos/<sigla>` no GitLab | ➖ Login do GitLab, pela carta de serviço | ✅ Developer no subgrupo |
| Design System | ✅ Token de leitura no template | ➖ Coberto pelo GitLab | ➖ |
| SmartPass Login (sistema do órgão) | ✅ Client novo do sistema do órgão | ✅ Só os admins do realm | ➖ |
| Servidor Seguro | ❌ | ❌ | ❌ |
| Integrações | ❌ | ❌ | ❌ |
| Portal, Minha Área, Serviços | ➖ Público: o cidadão cria a própria conta | ➖ | ➖ |

Detalhe do Orquestrador e do Design System: [Governança](governanca.md).

## 4. O que falta e com quem

| Lacuna | Com quem |
|---|---|
| Grupo no SmartPass para X-Flows, CMS e X-Agents (hoje a role vai direto no usuário) | Victor Carnaval (X-VIA, SmartPass) |
| Separar o X-Forms por órgão | Aylime (X-VIA, Squad 2) |
| Separar os papéis por projeto no X-Flows | Aylime (X-VIA, Squad 2) |
| CMS: quem vincula o Coordenador e o Gerente ao órgão, e em que tela | X-VIA, time do CMS |
| X-Agents: há um espaço por órgão? quem cria? | X-VIA, time do X-Agents |
| Servidor Seguro e Integrações: alguém do órgão recebe acesso? | X-VIA |

## 5. O que dá para automatizar

Em ordem de prioridade:

1. **X-Forms, camada 2:** pôr a pessoa no grupo pela API do SmartPass. Depende da credencial de administrador.
2. **X-Flows, camadas 1 e 3:** criar o projeto e pôr os membros por API (já testado em desenvolvimento). Falta a
   camada 2 e a decisão do grupo.
3. **Teste de ponta a ponta:** depois da liberação, um robô entra com a pessoa e confere que o módulo abre.

!!! note "Fonte"
    A matriz completa, com a fonte de cada célula, fica na base de conhecimento da SGD
    (nota "Dar acesso a um módulo pelo SmartPass"). Esta página resume.
