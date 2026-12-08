# Liberação de módulo da plataforma

Quais módulos a Plataforma de Governo Digital (PGD) tem, como um servidor de órgão ganha acesso a eles e o caminho do
pedido até o primeiro uso.

!!! tip "Quer ver em slides?"
    [Abra a apresentação da liberação de módulo](apresentacao/liberacao/index.html){ target=_blank }.

## 1. Os módulos da plataforma

A plataforma tem cinco camadas. Cada módulo serve a um público: o **cidadão**, o **servidor do órgão** (precisa de
liberação) ou a **plataforma** (só a X-VIA e a SETDIG mexem).

<div class="lib lib-mapa">
<div class="lib-camada"><h4>Acesso do cidadão</h4>
<div class="lib-mod cid"><b>Portal</b>Porta única dos serviços: carta de serviço e link para o serviço.<i>Cidadão</i></div>
<div class="lib-mod cid"><b>Minha Área</b>Área logada do cidadão.<i>Cidadão</i></div>
<div class="lib-mod cid"><b>Serviços (app e portal)</b>Os serviços digitais publicados.<i>Cidadão</i></div>
<div class="lib-mod srv"><b>CMS</b>Onde o órgão escreve e envia as cartas de serviço.<i>Servidor do órgão</i></div>
</div>
<div class="lib-camada"><h4>Login único</h4>
<div class="lib-mod plt"><b>SmartPass</b>Login de cidadãos e servidores. Também dá login aos sistemas dos órgãos.<i>Plataforma</i></div>
</div>
<div class="lib-camada"><h4>Construir serviço</h4>
<div class="lib-mod srv"><b>X-Forms</b>Monta o formulário do serviço, sem programar.<i>Servidor do órgão</i></div>
<div class="lib-mod srv"><b>X-Flows</b>Monta o caminho de análise do pedido dentro do órgão.<i>Servidor do órgão</i></div>
<div class="lib-mod srv"><b>Orquestrador</b>Cria o repositório do serviço com tela e regra própria.<i>Dev do órgão</i></div>
<div class="lib-mod srv"><b>Design System</b>Componentes visuais do Governo de MS.<i>Dev do órgão</i></div>
</div>
<div class="lib-camada"><h4>Troca de dados</h4>
<div class="lib-mod plt"><b>Servidor Seguro</b>Troca de dados segura entre órgãos.<i>Plataforma</i></div>
<div class="lib-mod plt"><b>Integrações</b>Ligação com os sistemas e bases do Estado.<i>Plataforma</i></div>
</div>
<div class="lib-camada"><h4>Inteligência artificial</h4>
<div class="lib-mod srv"><b>X-Agents</b>Agentes de IA para atender e orientar.<i>Servidor do órgão</i></div>
</div>
</div>

## 2. Como funciona a liberação

!!! warning "Regra do SmartPass"
    O acesso chega pelo **grupo**, nunca atribuído direto no usuário. Quem entra num grupo precisa **sair e entrar de
    novo** no portal para o acesso novo valer.

Liberar um módulo tem até três camadas:

<div class="lib lib-camadas">
<div><b>1. Habilitar o órgão</b>Uma vez por módulo. Ex.: criar o projeto da secretaria no X-Flows ou o subgrupo do órgão no GitLab.</div>
<div><b>2. Pessoa no SmartPass</b>A cada servidor. Deixa <strong>entrar</strong> no módulo, pelo grupo. Ex.: grupo <code>/portal/xforms-designer/editor</code>.</div>
<div><b>3. Pessoa no módulo</b>A cada servidor. Diz o que ela <strong>pode fazer</strong> lá dentro. Ex.: Editor no projeto do X-Flows; Coordenador no CMS.</div>
</div>

Quem fica só com a camada 2 vê o módulo vazio ou "Acesso restrito".

## 3. A jornada do servidor

<ol class="lib lib-jornada">
<li><b>Pede o acesso</b>Por e-mail à SGD ou por chamado no GLPI, com nome, CPF, órgão, módulo e perfil.</li>
<li><b>A SETDIG confere</b>Módulo, perfil e se o órgão já usa o módulo. Se não usa, habilita o órgão uma vez.</li>
<li><b>Entra no grupo</b>A SETDIG põe a pessoa no grupo do módulo no SmartPass.</li>
<li><b>Recebe o papel</b>Dentro do módulo, a pessoa ganha o papel pedido.</li>
<li><b>Sai e entra de novo</b>O servidor é avisado, sai do portal, entra de novo e abre o módulo.</li>
<li class="fim"><b>Trabalha</b>Pronto. Se aparecer "Acesso restrito", avise a SETDIG.</li>
</ol>

!!! note "Canal do pedido"
    E-mail à SGD ou chamado no GLPI é a **proposta** da SETDIG e ainda está em aprovação.

Clique na figura para ampliar.

[![Jornada da liberação: o servidor pede por e-mail ou GLPI, a SETDIG confere, a X-VIA habilita o órgão quando falta, a SETDIG põe a pessoa no grupo do SmartPass e dá o papel no módulo, o servidor sai, entra de novo e abre o módulo](assets/liberacao-modulo.svg)](assets/liberacao-modulo.svg){ target=_blank }

Arquivo editável: [liberacao-modulo.bpmn](assets/liberacao-modulo.bpmn) (abre no [bpmn.io](https://demo.bpmn.io/)).

## 4. O que pedir em cada módulo

| Módulo | Perfis que dá para pedir |
|---|---|
| X-Forms | **Administrador** (publica, aprova, exclui, baixa respostas) ou **Editor** (cria e propõe em rascunho) |
| X-Flows | **Admin**, **Editor** ou **Viewer** no projeto da secretaria |
| CMS (carta de serviço) | **Coordenador** (escreve as cartas) ou **Gerente** (responde pelas cartas do órgão e envia) |
| Orquestrador e Design System | Acesso pelo GitLab, pela carta de serviço. Veja [Governança](governanca.md) |
| X-Agents e outros | Fale com a SETDIG |
