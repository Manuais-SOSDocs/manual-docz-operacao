---
description: MENU > SOLICITAÇÕES > SOLICITAÇÕES CANCELADAS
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

# Solicitações Canceladas

{% hint style="info" %}
<mark style="color:red;">**Requisito para consulta**</mark>

<mark style="color:red;">Possuir</mark> <mark style="color:red;"></mark><mark style="color:red;">**Visualizar Solicitação**</mark> <mark style="color:red;"></mark><mark style="color:red;">para consultar as solicitações autorizadas.</mark>
{% endhint %}

Essa tela permite visualizar e filtrar as solicitações canceladas no sistema, com informações detalhadas sobre tipo, status, solicitante, SLA e tempo decorrido.

<figure><img src="../../.gitbook/assets/image (352).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
O cancelamento **pode ser desfeito em até 48 horas após sua execução**. Após esse prazo, não será mais possível reverter a ação.
{% endhint %}

### 🧭 **Filtros de Pesquisa (Parte Superior da Tela)**

<table><thead><tr><th width="238">Filtro</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Tipo de Solicitação</strong></td><td>Escolha entre empréstimo, digitalização, movimentação etc.</td></tr><tr><td><strong>Prioridade da Solicitação</strong></td><td>Filtra por normal, urgente, etc.</td></tr><tr><td><strong>Status SLA</strong></td><td>Permite consultar solicitações dentro ou fora do prazo.</td></tr><tr><td><strong>Tipo de Solicitante</strong></td><td>Interno ou cliente.</td></tr><tr><td><strong>Período (Data Inicial / Final)</strong></td><td>Delimite a busca por data de criação.</td></tr><tr><td><strong>Nº da Solicitação</strong></td><td>Busque por um número específico (sem o “0” inicial e o ano).</td></tr><tr><td><strong>Nº da Etiqueta SOS</strong></td><td>Consulte pelo código de identificação do item.</td></tr></tbody></table>

{% hint style="success" %}
Após preencher os filtros, clique em ![](<../../.gitbook/assets/image (221).png>).
{% endhint %}

### 📥 **Resultados da Pesquisa (Parte Inferior da Tela)**

A grid exibe as solicitações conforme os critérios definidos, com colunas para:

<figure><img src="../../.gitbook/assets/image (394).png" alt=""><figcaption></figcaption></figure>

#### **Ações Disponíveis por Solicitação (Última Coluna da Tabela)**

<details>

<summary><img src="../../.gitbook/assets/image (223).png" alt="" data-size="original"> Visualizar O.S.</summary>

Permitir o gerenciamento individual dos itens de uma O.S., com ações de atribuição, visualização, impressão e controle de transporte, garantindo rastreabilidade e agilidade na gestão documental.

<figure><img src="../../.gitbook/assets/image (224).png" alt=""><figcaption></figcaption></figure>

#### 🟦 **Ações Disponíveis**

<table><thead><tr><th width="221">Botão</th><th>Função</th></tr></thead><tbody><tr><td><strong>DESTINATÁRIOS O.S.</strong></td><td>Adiciona ou consulta os destinatários da O.S. — pessoas que receberão o token e podem acompanhar o andamento da solicitação.</td></tr><tr><td><strong>IMPRIMIR LOCALIZAÇÃO GRID</strong></td><td>Gera O.S. digital com a localização do item.</td></tr><tr><td><strong>IMPRIMIR LOCALIZAÇÃO</strong></td><td>Gera O.S. digital com a localização do item.</td></tr><tr><td><strong>ALTERAR ATRIBUIÇÃO DA O.S.</strong></td><td>Permite designar ou redirecionar a O.S. para um usuário interno responsável pelo atendimento.</td></tr><tr><td><strong>IMPRIMIR O.S.</strong></td><td>Faz o download automático da versão digital da O.S.</td></tr><tr><td><strong>ACOMPANHAR TRANSPORTE</strong></td><td>Redireciona para a aba de transporte, onde é possível acompanhar a movimentação dos itens.</td></tr><tr><td><strong>VOLTAR</strong></td><td>Fecha a janela pop-up e retorna à tela anterior.</td></tr></tbody></table>

</details>

<details>

<summary><img src="../../.gitbook/assets/image (225).png" alt="" data-size="original"> Andamento O.S.</summary>

Exibir o **histórico completo de eventos** relacionados à Ordem de Serviço (O.S.), permitindo rastrear cada etapa do atendimento com clareza e precisão.

<figure><img src="../../.gitbook/assets/image (226).png" alt=""><figcaption></figcaption></figure>

#### 🟦 **Ações Disponíveis**

<table><thead><tr><th width="190">Botão</th><th>Função</th></tr></thead><tbody><tr><td><strong>NOVA OCORRÊNCIA</strong></td><td>Adiciona um novo registro sobre acontecimentos durante o atendimento.</td></tr><tr><td><strong>VOLTAR</strong></td><td>Fecha a janela pop-up e retorna à tela anterior.</td></tr></tbody></table>

</details>

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
