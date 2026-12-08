# Guia da Equipe de cadastro

Passo a passo para a **Equipe de cadastro** liberar uma pessoa da equipe do órgão num módulo da plataforma. O que é cada
módulo, as camadas da liberação e os perfis estão em [Liberação de módulo](liberacao-modulos.md).

!!! warning "Guia em construção"
    Este guia é a primeira versão. Os passos de cada módulo serão completados com a Equipe de cadastro.

## O que é do cadastro e o que não é

| Passo | Quem faz |
|---|---|
| Receber o pedido (e-mail ou GLPI) e conferir | Equipe de cadastro |
| Dar a permissão do módulo no SmartPass (grupo ou permissão direta) | Equipe de cadastro |
| Dar o perfil dentro do módulo | Equipe de cadastro |
| Avisar quem pediu e encerrar o pedido | Equipe de cadastro |
| Habilitar o órgão num módulo que ele ainda não usa | SETDIG e X-VIA |
| Acesso ao GitLab (Orquestrador e Design System) | Carta de serviço própria. Veja [Governança](governanca.md) |

## 1. Conferir o pedido

O pedido chega por [suporte-cadastro@fazenda.ms.gov.br](mailto:suporte-cadastro@fazenda.ms.gov.br) ou por chamado no
GLPI. Confira:

- [ ] Nome completo, CPF e e-mail de trabalho.
- [ ] Órgão e setor.
- [ ] Módulo e perfil (veja os [perfis de cada módulo](liberacao-modulos.md#4-perfis-de-cada-modulo)).
- [ ] No CMS: em quais órgãos a pessoa vai atuar.
- [ ] O chefe mandou o pedido ou está em cópia.

Faltou algo: peça a quem pediu, no mesmo e-mail ou chamado.

**O órgão já usa o módulo?** Se não usa, peça à SETDIG que habilite o órgão e espere a resposta antes de seguir.

## 2. SmartPass: dar a permissão do módulo

No console do SmartPass, abra **Usuários** e busque a pessoa pelo CPF, nome ou e-mail. Depois:

| Módulo | Como dar |
|---|---|
| X-Forms | Aba **Grupos** → **Entrar no grupo** → `portal` › `xforms-designer` › `editor` (ou `admin`) |
| CMS, X-Flows e X-Agents | Aba **Mapeamento de função** → **Atribuir função** → **Funções do cliente** → `cms-user`, `xflows-user` ou `xagents-user` |

Antes, confira se a pessoa já tem o grupo ou a permissão: não repita.

!!! note "Primeiro login"
    No CMS, no X-Flows e no X-Agents, a pessoa precisa **entrar uma vez** no módulo antes do passo 3: é aí que ela
    aparece na lista do módulo. Avise-a para entrar e espere.

## 3. Módulo: dar o perfil

| Módulo | O que fazer dentro do módulo |
|---|---|
| X-Forms | Nada. O grupo do passo 2 já define o perfil |
| X-Flows | Em **Geral › Usuários**, ativar a conta e escolher a função. No projeto da secretaria, **Add Members** com o papel pedido |
| CMS | A pessoa aparece como **Pendente (SSO)**. Abra o usuário, troque a **Função** e, para Gerente, Coordenador e Editor de órgão, marque os **Órgãos** |
| X-Agents | Em **Usuários**, editar a pessoa: escolher a **Função** (User, Admin ou Owner) e o **Grupo de permissões**. User sem grupo fica em "Acesso pendente" |

## 4. Avisar e encerrar

Responda a quem pediu, com o chefe em cópia:

> O acesso ao **<módulo>** com o perfil **<perfil>** foi liberado. Saia do portal, entre de novo e abra o módulo. Se
> aparecer "Acesso restrito", responda este e-mail com o print da tela.

## Se aparecer "Acesso restrito"

1. Confirme que a pessoa saiu e entrou de novo no portal. O login antigo não traz o acesso novo.
2. Confira o grupo ou a permissão no SmartPass e o perfil dentro do módulo.
3. Está tudo certo e continua restrito: acione a SETDIG com o print. Não mexa na configuração do SmartPass.
