# Liberação de módulo da plataforma

Quais módulos a Plataforma de Governo Digital (PGD) tem, como a equipe do órgão ganha acesso a eles, os perfis de cada
módulo e o caminho do pedido até o primeiro uso.

A gestão de acesso fica com a **Equipe de cadastro**. O passo a passo dela está no
[Guia da Equipe de cadastro](guia-cadastro.md).

!!! tip "Quer ver em slides?"
    [Abra a apresentação da liberação de módulo](apresentacao/liberacao/index.html){ target=_blank }.

## 1. Os módulos da plataforma

A plataforma tem cinco camadas. Cada módulo serve a um público: o **cidadão**, a **equipe do órgão** (precisa de
liberação) ou o **sistema** (só a X-VIA e a SETDIG mexem).

<div class="lib lib-mapa">
<div class="lib-camada"><h4>Acesso do cidadão</h4>
<div class="lib-mod cid"><b>Portal</b>Porta única dos serviços: carta de serviço e link para o serviço.<i>Cidadão</i></div>
<div class="lib-mod cid"><b>Minha Área</b>Área logada do cidadão.<i>Cidadão</i></div>
<div class="lib-mod cid"><b>Serviços (app e portal)</b>Os serviços digitais publicados.<i>Cidadão</i></div>
<div class="lib-mod srv"><b>CMS</b>Onde o órgão escreve e envia as cartas de serviço.<i>Equipe do órgão</i></div>
</div>
<div class="lib-camada"><h4>Login único</h4>
<div class="lib-mod plt"><b>SmartPass</b>Login do cidadão e da equipe do órgão. Também dá login aos sistemas dos órgãos.<i>Sistema</i></div>
</div>
<div class="lib-camada"><h4>Construir serviço</h4>
<div class="lib-mod srv"><b>X-Forms</b>Monta o formulário do serviço, sem programar.<i>Equipe do órgão</i></div>
<div class="lib-mod srv"><b>X-Flows</b>Monta o caminho de análise do pedido dentro do órgão.<i>Equipe do órgão</i></div>
<div class="lib-mod srv"><b>Orquestrador</b>Cria o repositório do serviço com tela e regra própria.<i>Equipe do órgão</i></div>
<div class="lib-mod srv"><b>Design System</b>Componentes visuais do Governo de MS.<i>Equipe do órgão</i></div>
</div>
<div class="lib-camada"><h4>Troca de dados</h4>
<div class="lib-mod plt"><b>Servidor Seguro</b>Troca de dados segura entre órgãos.<i>Sistema</i></div>
<div class="lib-mod plt"><b>Integrações</b>Ligação com os sistemas e bases do Estado.<i>Sistema</i></div>
</div>
<div class="lib-camada"><h4>Inteligência artificial</h4>
<div class="lib-mod srv"><b>X-Agents</b>Agentes de IA para atender e orientar.<i>Equipe do órgão</i></div>
</div>
</div>

## 2. Como funciona a liberação

!!! warning "Como o SmartPass libera"
    No **X-Forms** o acesso chega pelo **grupo**. No **CMS**, no **X-Flows** e no **X-Agents**, hoje a permissão vai
    **direto na pessoa**. Em todos, quem recebe acesso novo precisa **sair e entrar de novo** no portal para valer.
    Situação de cada módulo e exemplos: [Liberação hoje](liberacao-hoje.md).

Liberar um módulo tem até três camadas:

<div class="lib lib-camadas">
<div><b>1. Habilitar o órgão</b>Uma vez por módulo. Ex.: criar o projeto da secretaria no X-Flows ou o subgrupo do órgão no GitLab.<br><em>Quem faz: SETDIG e X-VIA.</em></div>
<div><b>2. Pessoa no SmartPass</b>A cada pessoa. Deixa <strong>entrar</strong> no módulo. Ex.: grupo <code>/portal/xforms-designer/editor</code> no X-Forms; permissão <code>xflows-user</code> no X-Flows.<br><em>Quem faz: Equipe de cadastro.</em></div>
<div><b>3. Pessoa no módulo</b>A cada pessoa. Diz o que ela <strong>pode fazer</strong> lá dentro. Ex.: Editor no projeto do X-Flows; Coordenador no CMS.<br><em>Quem faz: Equipe de cadastro.</em></div>
</div>

Quem fica só com a camada 2 vê o módulo vazio ou "Acesso restrito".

## 3. A jornada da equipe do órgão

<ol class="lib lib-jornada">
<li><b>Pede o acesso</b>À Equipe de cadastro, por e-mail ou chamado no GLPI, com o chefe em cópia.</li>
<li><b>O cadastro confere</b>Dados, módulo, perfil e se o órgão já usa o módulo. Se não usa, pede à SETDIG que habilite o órgão.</li>
<li><b>Ganha a entrada</b>O cadastro dá a permissão do módulo no SmartPass: o grupo, no X-Forms, ou a permissão direta, nos demais.</li>
<li><b>Recebe o perfil</b>Dentro do módulo, o cadastro dá o perfil pedido.</li>
<li><b>Sai e entra de novo</b>Quem pediu é avisado, sai do portal, entra de novo e abre o módulo.</li>
<li class="fim"><b>Trabalha</b>Pronto. Se aparecer "Acesso restrito", responda ao cadastro com o print.</li>
</ol>

### Como pedir

- **E-mail:** [suporte-cadastro@fazenda.ms.gov.br](mailto:suporte-cadastro@fazenda.ms.gov.br), ou
- **Chamado no GLPI** para a Equipe de cadastro.

No pedido vão o **nome completo**, o **CPF**, o **e-mail** de trabalho, o **órgão** e o setor, o **módulo** e o
**perfil**. O **chefe** da pessoa manda o pedido ou vai em cópia: é o aval do órgão.

!!! note "Em validação"
    A gestão de acesso com a Equipe de cadastro é a proposta da SETDIG e ainda está em validação.

Clique na figura para ampliar.

[![Jornada da liberação: a equipe do órgão pede à Equipe de cadastro por e-mail ou GLPI com o chefe em cópia; o cadastro confere e, se o órgão ainda não usa o módulo, a SETDIG e a X-VIA o habilitam; o cadastro põe a pessoa no grupo do SmartPass, dá o perfil no módulo e avisa; a pessoa sai, entra de novo e abre o módulo](assets/liberacao-modulo.svg)](assets/liberacao-modulo.svg){ target=_blank }

Arquivo editável: [liberacao-modulo.bpmn](assets/liberacao-modulo.bpmn) (abre no [bpmn.io](https://demo.bpmn.io/)).

## 4. Perfis de cada módulo

### CMS da carta de serviço

Cada pessoa tem **uma função** e os **órgãos** em que atua. No pedido, diga a função e os órgãos.

| Função | Onde atua | O que faz |
|---|---|---|
| **Gerente** | Só nos órgãos dele | Responde pelas cartas do órgão: escreve, cria nova versão da carta publicada e envia para aprovação. Cuida dos dados do órgão e das unidades |
| **Coordenador** | Só nos órgãos dele | Escreve e edita a carta em rascunho. Quem envia é o Gerente |
| **Consulta** | Só nos órgãos dela | Só lê |
| **Aprovador Central** | Todos os órgãos | A CGE: consulta e aprova ou devolve a carta enviada |
| **Administrador** | Todos os órgãos | SETDIG: usuários, categorias e configuração |
| **Consulta Geral** | Todos os órgãos | Só lê |

O órgão pede **Gerente**, **Coordenador** ou **Consulta**. As funções centrais são da SETDIG e da CGE.

### Demais módulos

| Módulo | Entrar (SmartPass) | Perfil dentro do módulo |
|---|---|---|
| X-Forms | Grupo do X-Forms; o grupo já define o perfil | **Administrador** (publica, aprova, exclui, baixa respostas) ou **Editor** (cria e propõe em rascunho) |
| X-Flows | Acesso ao X-Flows | Na plataforma: **Membro**, **Operador** ou **Administrador**. No projeto da secretaria: **Viewer**, **Editor** ou **Administrador** |
| Orquestrador e Design System | Não usa o SmartPass | GitLab, no subgrupo do órgão, pela carta de serviço. Veja [Governança](governanca.md) |
| X-Agents | Acesso ao X-Agents | **User**, **Admin** ou **Owner**, mais um **grupo de permissões**, que define o menu e os agentes que a pessoa vê. User sem grupo fica em "Acesso pendente" |
