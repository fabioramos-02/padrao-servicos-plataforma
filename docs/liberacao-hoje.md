# Liberação hoje: onde estamos e exemplos

Como cada módulo está hoje e como se libera uma pessoa na prática. As camadas e os perfis estão em
[Liberação de módulo](liberacao-modulos.md). Retrato do ambiente de desenvolvimento em **08/12/2026**.

## 1. Onde estamos

Legenda: **pronto** = funciona e está descrito · **em parte** = funciona, mas falta algo · **falta** = ainda não
existe · **não se aplica**.

| Módulo | 1. Habilitar o órgão | 2. Entrar (SmartPass) | 3. Perfil no módulo |
|---|---|---|---|
| **CMS** | **em parte**: o órgão é escolhido no cadastro da pessoa; quem cadastra órgão novo no CMS ainda não está definido | **em parte**: a permissão vai direto na pessoa, sem grupo | **pronto**: o administrador do CMS dá a função e os órgãos |
| **X-Forms** | **em parte**: a separação por órgão está em desenvolvimento pela X-VIA | **pronto**: pelo grupo, que já define o perfil | **pronto**: o grupo define Administrador ou Editor |
| **X-Flows** | **em parte**: o modelo é um projeto por secretaria, mas hoje os órgãos estão em pastas dentro de um projeto só | **em parte**: a permissão vai direto na pessoa, sem grupo | **pronto**: função na plataforma e papel no projeto |
| **X-Agents** | **falta**: não há órgão; todos ficam no mesmo espaço | **em parte**: a permissão vai direto na pessoa, sem grupo | **pronto**: o administrador dá a função e o grupo de permissões |
| **Orquestrador** | **em parte**: o padrão é um subgrupo por órgão no GitLab; quem cria e mantém o subgrupo está em definição com a X-VIA | **pronto**: acesso ao GitLab pela carta de serviço | **em parte**: Developer no subgrupo do órgão; a proteção das variáveis e quem aceita o merge estão em definição |
| **Design System** | **pronto**: o acesso já vem no modelo do Orquestrador | **não se aplica**: coberto pelo GitLab | **não se aplica** |

### O que falta, em uma linha por módulo

- **CMS:** definir quem cadastra órgão novo no CMS.
- **X-Forms:** terminar a separação por órgão (cada editor vendo só os formulários do seu órgão).
- **X-Flows:** levar os fluxos de cada órgão para o projeto da secretaria.
- **X-Agents:** decidir como separar o que cada órgão vê (por exemplo, um grupo de permissões por secretaria).
- **Orquestrador:** fechar com a X-VIA quem cria o subgrupo, quem é o mantenedor e a proteção das variáveis.

!!! note "Grupo ou permissão direta"
    Só o X-Forms usa **grupo** no SmartPass. No CMS, no X-Flows e no X-Agents a permissão de entrar vai **direto na
    pessoa**, e continua assim por enquanto.

## 2. Exemplos: como se libera hoje

Em todos os módulos com SmartPass, a pessoa precisa **entrar uma vez** no módulo antes de receber o perfil: é no
primeiro login que ela aparece na lista do módulo.

### CMS da carta de serviço

1. **SmartPass:** a pessoa recebe a permissão `cms-user`.
2. **Primeiro login:** ela entra no CMS e cai como **Pendente (SSO)**, sem ver nada.
3. **Administrador do CMS:** abre o usuário e troca a **Função** (Gerente, Coordenador, Consulta…).
4. **Órgãos:** para Gerente, Coordenador e Editor de órgão, marca em **Órgãos** onde a pessoa atua.
5. **Pronto:** a pessoa sai, entra de novo e vê as cartas dos órgãos dela.

### X-Forms

1. **SmartPass:** a pessoa entra no grupo `/portal/xforms-designer/editor` (ou `/admin`).
2. **Pronto:** ela sai, entra de novo no portal e abre o X-Forms Designer. O perfil vem do grupo; não há passo dentro
   do módulo.

### X-Flows

1. **SmartPass:** a pessoa recebe a permissão `xflows-user`.
2. **Primeiro login:** ela entra uma vez no X-Flows e passa a aparecer em **Usuários**.
3. **Administrador do X-Flows:** ativa a conta e escolhe a função na plataforma (Membro, Operador ou Administrador).
4. **Projeto:** abre o projeto da secretaria → **Add Members** → e-mail → papel (Viewer, Editor ou Administrador).
5. **Pronto:** a pessoa vê o projeto. Administrador da plataforma vê todos os projetos.

### X-Agents

1. **SmartPass:** a pessoa recebe a permissão `xagents-user`.
2. **Primeiro login:** ela entra e vê **"Acesso pendente"**, sem menu.
3. **Administrador do X-Agents:** em **Usuários**, escolhe a **Função** (User, Admin ou Owner) e o **Grupo de
   permissões**.
4. **Grupo:** define o menu e, se quiser, quais agentes, conhecimentos, integrações e competências a pessoa vê.
5. **Pronto:** a pessoa entra de novo e vê o menu do grupo.

!!! warning "Sem grupo não há acesso"
    No X-Agents, quem é **User** sem grupo fica em "Acesso pendente". O "Sem grupo (acesso total)" da tela só vale
    para Admin e Owner.

### Orquestrador e Design System

1. **GitLab:** a pessoa pede acesso pela carta de serviço "Conceder acesso ao GitLab".
2. **Subgrupo do órgão:** entra como Developer em `XVIA/orgaos/<sigla>`.
3. **Pronto:** o Orquestrador usa o login do GitLab, e o Design System já vem no modelo. Detalhes em
   [Governança](governanca.md).

### Tirar o acesso

O caminho é o mesmo, de trás para a frente: **desativar ou tirar a pessoa no módulo** e **tirar a permissão no
SmartPass** (ou o grupo, no X-Forms). Tirar só no SmartPass impede a entrada, mas a pessoa continua na lista do
módulo.
