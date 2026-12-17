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

<mark style="color:red;">O DocZ permite definir etapas documentais e status da gestão documental obrigatórios na sequência de um fluxo. A configuração é individualizada por projeto e o sistema valida a transição solicitada considerando as regras definidas.</mark>

<mark style="color:red;">Antes de alterar um status ou etapa, identifique a posição atual do objeto e o próximo destino permitido. Caso o destino pretendido não respeite uma passagem obrigatória configurada, não será possível avançar diretamente para ele; cumpra as posições exigidas e tente novamente.</mark>

<mark style="color:red;">Exemplo: em um fluxo configurado com Indexação > Revisão obrigatória > Conclusão, o operador não deve avançar diretamente da Indexação para Conclusão quando a regra exigir a passagem por Revisão.</mark>

### <mark style="color:red;">Cadastro e configuração da sequência</mark>

<mark style="color:red;">Usuários autorizados podem acessar Gestão Documental > Configurações de Etapa do Projeto e consultar as etapas documentais e os status associados ao projeto. A configuração passa a utilizar uma lista pesquisável de nomenclaturas existentes nos Domínios do DocZ, substituindo a digitação livre. Selecione os termos padronizados e defina a sequência e as passagens obrigatórias conforme a regra do projeto.</mark>

<mark style="color:red;">As etapas documentais se referem aos documentos; os status da gestão documental são utilizados para as caixas, conforme a configuração operacional aplicável. Uma posição monitorada pelo Sentinela não é automaticamente uma passagem obrigatória: são recursos relacionados, porém distintos.</mark>

<mark style="color:red;">\[Revisão editorial: validar os controles específicos de ordem, obrigatoriedade e mensagem de bloqueio na tela de configurações antes da publicação.]</mark>

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
