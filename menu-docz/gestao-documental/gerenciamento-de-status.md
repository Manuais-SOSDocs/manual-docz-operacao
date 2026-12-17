---
description: MENU > GESTÃO DOCUMENTAL > GERENCIAMENTO DE STATUS
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Gerenciamento de Status

Esta tela permite ao usuário realizar a atualização do **status das caixas** ou documentos no processo de gestão documental.

<figure><img src="../../.gitbook/assets/image (337).png" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
Selecione o Status desejado no campo "Status"
{% endstep %}

{% step %}
Insira o número da caixa:

Digite manualmente no campo indicado ou faça a bipagem com o leitor de código de barras.
{% endstep %}

{% step %}
A caixa será adicionada automaticamente à lista de movimentação.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
Acompanhe o campo **“Última numeração bipada”**, que mostra o último código lido, ajudando na conferência.
{% endhint %}

### <mark style="color:red;">Transições e passagem obrigatória</mark>

{% hint style="info" %}
<mark style="color:red;">**Requisitos de acesso**</mark>

<mark style="color:red;">Para configurar as etapas e os status, é necessário possuir Administrador ou Gerenciar Gestão Documental, conforme o acesso ao cliente e projeto. A autorização para configurar não substitui as permissões das ações operacionais.</mark>
{% endhint %}

<mark style="color:red;">O DocZ permite configurar, por projeto, a sequência de etapas documentais e status da gestão documental, indicando as posições de passagem obrigatória. Nas ações operacionais que utilizam essa validação, o sistema considera a sequência configurada.</mark>

<mark style="color:red;">Se uma ação que valida passagens obrigatórias impedir a mudança direta, confira a posição atual do objeto e a sequência exigida pelo projeto. Realize as etapas necessárias antes de tentar avançar novamente.</mark>

<mark style="color:red;">Exemplo: em um fluxo configurado com Indexação > Revisão obrigatória > Conclusão, o operador não deve avançar diretamente da Indexação para Conclusão quando a regra exigir a passagem por Revisão.</mark>

### <mark style="color:red;">Cadastro e configuração da sequência</mark>

<mark style="color:red;">Usuários autorizados podem acessar Gestão Documental > Configurações de Etapa do Projeto e consultar as etapas documentais e os status associados ao projeto. A configuração passa a utilizar uma lista pesquisável de nomenclaturas existentes nos Domínios do DocZ, substituindo a digitação livre. Selecione os termos padronizados e defina a sequência e as passagens obrigatórias conforme a regra do projeto.</mark>

<mark style="color:red;">As etapas documentais se referem aos documentos; os status da gestão documental são utilizados para as caixas, conforme a configuração operacional aplicável. Uma posição monitorada pelo Sentinela não é automaticamente uma passagem obrigatória: são recursos relacionados, porém distintos.</mark>

<details>

<summary>[novo] Por que não consigo avançar diretamente para a conclusão?</summary>

<mark style="color:red;">Se a operação estiver sujeita à validação de passagem obrigatória, o documento deve cumprir as posições exigidas. Por exemplo, quando Revisão é uma etapa obrigatória entre Indexação e Conclusão, não se deve saltá-la. A regra preserva a sequência do trabalho e não depende apenas da preferência do operador.</mark>

</details>

<details>

<summary>[novo] Por que não consigo digitar uma nova etapa ou status?</summary>

<mark style="color:red;">Os nomes devem ser selecionados entre os termos já cadastrados em Domínios. Pesquisar um nome não cria uma nova etapa ou status. Caso o termo não exista, solicite o cadastro ao responsável autorizado.</mark>

</details>

<details>

<summary>[novo] Monitorar uma posição torna sua passagem obrigatória?</summary>

<mark style="color:red;">Não. O Sentinela acompanha tempos e movimentações; as passagens obrigatórias são definidas na configuração da sequência do projeto. Documentos utilizam etapas documentais e caixas utilizam status da gestão documental. Confira a configuração correspondente ao objeto.</mark>

</details>

<mark style="color:red;">\[Revisão editorial: validar os controles específicos de ordem, obrigatoriedade e mensagem de bloqueio na tela de configurações antes da publicação.]</mark>

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
