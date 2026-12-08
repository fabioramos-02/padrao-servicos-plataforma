# Liberação hoje: onde estamos e exemplos

Como cada módulo está hoje e como se libera uma pessoa na prática. As camadas e os perfis estão em
[Liberação de módulo](liberacao-modulos.md). Retrato do ambiente de desenvolvimento em **08/12/2026**.

## 1. Onde estamos

Cada módulo é uma linha com três estações: **habilitar o órgão**, **entrar** pelo SmartPass e **receber o perfil**
dentro do módulo. Estação cheia está pronta; meia funciona, mas falta algo; vazia ainda não existe.

<div class="lib lh">
<div class="lh-legenda"><span class="pronto"><i></i>pronto</span><span class="parte"><i></i>em parte</span><span class="falta"><i></i>falta</span><span class="na"><i></i>não se aplica</span></div>
<div class="lh-metro" role="table" aria-label="Situação de cada módulo nas três camadas">
<div class="lh-cab"><span>Módulo</span><span>1. Habilitar o órgão</span><span>2. Entrar (SmartPass)</span><span>3. Perfil no módulo</span></div>
<div class="lh-linha"><div class="lh-mod">CMS<small>carta de serviço</small></div><div class="lh-est parte" data-camada="1. Órgão"><i></i><em>em parte</em>Quem cadastra órgão novo no CMS: em definição.</div><div class="lh-est parte" data-camada="2. Entrar"><i></i><em>em parte</em>Permissão direto na pessoa, sem grupo.</div><div class="lh-est pronto" data-camada="3. Perfil"><i></i><em>pronto</em>Admin do CMS dá a função e os órgãos.</div></div>
<div class="lh-linha"><div class="lh-mod">X-Forms<small>formulários</small></div><div class="lh-est parte" data-camada="1. Órgão"><i></i><em>em parte</em>Separação por órgão em desenvolvimento pela X-VIA.</div><div class="lh-est pronto" data-camada="2. Entrar"><i></i><em>pronto</em>Pelo grupo, que já define o perfil.</div><div class="lh-est pronto" data-camada="3. Perfil"><i></i><em>pronto</em>Administrador ou Editor, vindo do grupo.</div></div>
<div class="lh-linha"><div class="lh-mod">X-Flows<small>fluxos de análise</small></div><div class="lh-est parte" data-camada="1. Órgão"><i></i><em>em parte</em>Modelo: um projeto por secretaria. Hoje: pastas num projeto só.</div><div class="lh-est parte" data-camada="2. Entrar"><i></i><em>em parte</em>Permissão direto na pessoa, sem grupo.</div><div class="lh-est pronto" data-camada="3. Perfil"><i></i><em>pronto</em>Função na plataforma e papel no projeto.</div></div>
<div class="lh-linha"><div class="lh-mod">X-Agents<small>agentes de IA</small></div><div class="lh-est falta" data-camada="1. Órgão"><i></i><em>falta</em>Não há órgão: todos no mesmo espaço.</div><div class="lh-est parte" data-camada="2. Entrar"><i></i><em>em parte</em>Permissão direto na pessoa, sem grupo.</div><div class="lh-est pronto" data-camada="3. Perfil"><i></i><em>pronto</em>Admin dá a função e o grupo de permissões.</div></div>
<div class="lh-linha"><div class="lh-mod">Orquestrador<small>serviço com código</small></div><div class="lh-est parte" data-camada="1. Órgão"><i></i><em>em parte</em>Subgrupo por órgão no GitLab; quem cria e mantém: em definição.</div><div class="lh-est pronto" data-camada="2. Entrar"><i></i><em>pronto</em>Acesso ao GitLab pela carta de serviço.</div><div class="lh-est parte" data-camada="3. Perfil"><i></i><em>em parte</em>Developer no subgrupo; proteção das variáveis em definição.</div></div>
<div class="lh-linha"><div class="lh-mod">Design System<small>componentes</small></div><div class="lh-est pronto" data-camada="1. Órgão"><i></i><em>pronto</em>Já vem no modelo do Orquestrador.</div><div class="lh-est na" data-camada="2. Entrar"><i></i><em>não se aplica</em>Coberto pelo GitLab.</div><div class="lh-est na" data-camada="3. Perfil"><i></i><em>não se aplica</em>—</div></div>
</div>
</div>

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

Nos módulos com SmartPass, a pessoa precisa **entrar uma vez** antes de receber o perfil: é no primeiro login que ela
aparece na lista do módulo. A cor de cada passo mostra quem age:

<p class="lib lh lh-quem lh-fluxo"><span class="sp">SmartPass</span><span class="pes">A pessoa</span><span class="adm">Admin do módulo</span><span class="git">GitLab</span></p>

### CMS da carta de serviço

<ol class="lib lh lh-fluxo"><li class="sp" data-quem="SmartPass"><b>Permissão</b><code>cms-user</code></li><li class="pes" data-quem="Pessoa"><b>Primeiro login</b>Cai em Pendente (SSO), sem ver nada</li><li class="adm" data-quem="Admin do módulo"><b>Função</b>Gerente, Coordenador, Consulta…</li><li class="adm" data-quem="Admin do módulo"><b>Órgãos</b>Onde a pessoa atua (Gerente, Coordenador, Editor de órgão)</li><li class="fim" data-quem="Pronto"><b>Sai e entra</b>Vê as cartas dos órgãos dela</li></ol>

### X-Forms

<ol class="lib lh lh-fluxo"><li class="sp" data-quem="SmartPass"><b>Grupo</b><code>/portal/xforms-designer/editor</code> ou <code>/admin</code></li><li class="fim" data-quem="Pronto"><b>Sai e entra</b>Abre o Designer; o perfil vem do grupo</li></ol>

### X-Flows

<ol class="lib lh lh-fluxo"><li class="sp" data-quem="SmartPass"><b>Permissão</b><code>xflows-user</code></li><li class="pes" data-quem="Pessoa"><b>Primeiro login</b>Passa a aparecer em Usuários</li><li class="adm" data-quem="Admin do módulo"><b>Ativar e função</b>Membro, Operador ou Administrador</li><li class="adm" data-quem="Admin do módulo"><b>Projeto</b>Add Members → papel Viewer, Editor ou Administrador</li><li class="fim" data-quem="Pronto"><b>Pronto</b>Vê o projeto da secretaria</li></ol>

### X-Agents

<ol class="lib lh lh-fluxo"><li class="sp" data-quem="SmartPass"><b>Permissão</b><code>xagents-user</code></li><li class="pes" data-quem="Pessoa"><b>Primeiro login</b>Vê "Acesso pendente", sem menu</li><li class="adm" data-quem="Admin do módulo"><b>Função e grupo</b>User, Admin ou Owner + grupo de permissões</li><li class="fim" data-quem="Pronto"><b>Entra de novo</b>Vê o menu e os recursos do grupo</li></ol>

!!! warning "Sem grupo não há acesso"
    No X-Agents, quem é **User** sem grupo fica em "Acesso pendente". O "Sem grupo (acesso total)" da tela só vale
    para Admin e Owner.

### Orquestrador e Design System

<ol class="lib lh lh-fluxo"><li class="git" data-quem="GitLab"><b>Carta de serviço</b>"Conceder acesso ao GitLab"</li><li class="git" data-quem="GitLab"><b>Subgrupo</b>Developer em <code>XVIA/orgaos/&lt;sigla&gt;</code></li><li class="fim" data-quem="Pronto"><b>Pronto</b>Orquestrador entra com o GitLab; DS já vem no modelo</li></ol>

Detalhes em [Governança](governanca.md).

### Tirar o acesso

O caminho é o mesmo, de trás para a frente: **desativar ou tirar a pessoa no módulo** e **tirar a permissão no
SmartPass** (ou o grupo, no X-Forms). Tirar só no SmartPass impede a entrada, mas a pessoa continua na lista do
módulo.
