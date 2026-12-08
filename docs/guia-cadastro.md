# Guia da Equipe de cadastro

Passo a passo para a **Equipe de cadastro** liberar uma pessoa da equipe do órgão num módulo da plataforma. O que é cada
módulo, as camadas da liberação e os perfis estão em [Liberação de módulo](liberacao-modulos.md).

!!! warning "Guia em construção"
    Este guia é a primeira versão. Os passos de cada módulo serão completados com a Equipe de cadastro.

## O que é do cadastro e o que não é

| Passo | Quem faz |
|---|---|
| Receber o pedido (e-mail ou GLPI) e conferir | Equipe de cadastro |
| Pôr a pessoa no grupo do módulo, no SmartPass | Equipe de cadastro |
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

## 2. SmartPass: pôr a pessoa no grupo

!!! warning "Regra do SmartPass"
    O acesso chega pelo **grupo**. Nunca atribua função direto no usuário.

1. No console do SmartPass, abra **Usuários** e busque a pessoa pelo CPF, nome ou e-mail.
2. Na aba **Grupos**, veja se ela já está no grupo do módulo.
3. Se não está: **Entrar no grupo** e escolha o grupo do módulo e do perfil. Ex.: X-Forms Editor em
   `portal` › `xforms-designer` › `editor`.

X-Flows e CMS: o grupo de cada um ainda vai ser descrito aqui (*em construção*).

## 3. Módulo: dar o perfil

| Módulo | O que fazer dentro do módulo |
|---|---|
| X-Forms | Nada. O grupo do passo 2 já define o perfil |
| X-Flows | Em **Geral › Usuários**, ativar a conta e escolher a função. No projeto da secretaria, **Add Members** com o papel pedido |
| CMS | Dar a função e os órgãos em que a pessoa atua. *Passo a passo em construção* |
| X-Agents | *Em definição* |

## 4. Avisar e encerrar

Responda a quem pediu, com o chefe em cópia:

> O acesso ao **<módulo>** com o perfil **<perfil>** foi liberado. Saia do portal, entre de novo e abra o módulo. Se
> aparecer "Acesso restrito", responda este e-mail com o print da tela.

## Se aparecer "Acesso restrito"

1. Confirme que a pessoa saiu e entrou de novo no portal. O login antigo não traz o acesso novo.
2. Confira o grupo no SmartPass e o perfil dentro do módulo.
3. Está tudo certo e continua restrito: acione a SETDIG com o print. Não mexa na configuração do SmartPass.
