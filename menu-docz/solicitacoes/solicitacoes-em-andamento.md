---
description: MENU > SOLICITAÇÕES > SOLICITAÇÕES EM ANDAMENTO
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

# Solicitações em Andamento

{% hint style="info" %}
<mark style="color:red;">**Permissões de consulta e atendimento**</mark>

<mark style="color:red;">**Visualizar Solicitação**</mark> <mark style="color:red;"></mark><mark style="color:red;">permite consultar os pedidos;</mark> <mark style="color:red;"></mark><mark style="color:red;">**Guarda**</mark> <mark style="color:red;"></mark><mark style="color:red;">habilita as atividades operacionais de atendimento de O.S., respeitando o fluxo e a atribuição ao responsável.</mark>
{% endhint %}

Essa tela permite visualizar, filtrar e acompanhar as solicitações em andamento registradas no sistema, com informações detalhadas sobre tipo, status, solicitante, SLA e tempo decorrido.

<figure><img src="../../.gitbook/assets/image (350).png" alt=""><figcaption></figcaption></figure>

#### 🧭 **Filtros de Pesquisa (Parte Superior da Tela)**

<table><thead><tr><th width="238">Filtro</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Tipo de Solicitação</strong></td><td>Escolha entre empréstimo, digitalização, movimentação etc.</td></tr><tr><td><strong>Prioridade da Solicitação</strong></td><td>Filtra por normal, urgente, etc.</td></tr><tr><td><strong>Status SLA</strong></td><td>Permite consultar solicitações dentro ou fora do prazo.</td></tr><tr><td><strong>Tipo de Solicitante</strong></td><td>Interno ou cliente.</td></tr><tr><td><strong>Período (Data Inicial / Final)</strong></td><td>Delimite a busca por data de criação.</td></tr><tr><td><strong>Nº da Solicitação</strong></td><td>Busque por um número específico (sem o “0” inicial e o ano).</td></tr><tr><td><strong>Nº da Etiqueta SOS</strong></td><td>Consulte pelo código de identificação do item.</td></tr></tbody></table>

{% hint style="success" %}
Após preencher os filtros, clique em ![](<../../.gitbook/assets/image (221).png>).
{% endhint %}

#### 📥 **Resultados da Pesquisa (Parte Inferior da Tela)**

A grid exibe as solicitações conforme os critérios definidos, com colunas para:

<figure><img src="../../.gitbook/assets/image (222).png" alt=""><figcaption></figcaption></figure>

##### **Ações Disponíveis por Solicitação (Última Coluna da Tabela)**

<details>

<summary><img src="../../.gitbook/assets/image (223).png" alt="" data-size="original"> Visualizar O.S.</summary>

Permitir o gerenciamento individual dos itens de uma O.S., com ações de atribuição, visualização, impressão e controle de transporte, garantindo rastreabilidade e agilidade na gestão documental.

<figure><img src="../../.gitbook/assets/image (224).png" alt=""><figcaption></figcaption></figure>

##### 🟦 **Ações Disponíveis**

<table><thead><tr><th width="221">Botão</th><th>Função</th></tr></thead><tbody><tr><td><strong>DESTINATÁRIOS O.S.</strong></td><td>Adiciona ou consulta os destinatários da O.S. — pessoas que receberão o token e podem acompanhar o andamento da solicitação.</td></tr><tr><td><strong>IMPRIMIR LOCALIZAÇÃO GRID</strong></td><td>Gera O.S. digital com a localização do item.</td></tr><tr><td><strong>IMPRIMIR LOCALIZAÇÃO</strong></td><td>Gera O.S. digital com a localização do item.</td></tr><tr><td><strong>ALTERAR ATRIBUIÇÃO DA O.S.</strong></td><td>Permite designar ou redirecionar a O.S. para um usuário interno responsável pelo atendimento.</td></tr><tr><td><strong>IMPRIMIR O.S.</strong></td><td>Faz o download automático da versão digital da O.S.</td></tr><tr><td><strong>ACOMPANHAR TRANSPORTE</strong></td><td>Redireciona para a aba de transporte, onde é possível acompanhar a movimentação dos itens.</td></tr><tr><td><strong>VOLTAR</strong></td><td>Fecha a janela pop-up e retorna à tela anterior.</td></tr></tbody></table>

</details>

<details>

<summary><img src="../../.gitbook/assets/image (225).png" alt="" data-size="original"> Andamento O.S.</summary>

Exibir o **histórico completo de eventos** relacionados à Ordem de Serviço (O.S.), permitindo rastrear cada etapa do atendimento com clareza e precisão.

<figure><img src="../../.gitbook/assets/image (226).png" alt=""><figcaption></figcaption></figure>

##### 🟦 **Ações Disponíveis**

<table><thead><tr><th width="190">Botão</th><th>Função</th></tr></thead><tbody><tr><td><strong>NOVA OCORRÊNCIA</strong></td><td>Adiciona um novo registro sobre acontecimentos durante o atendimento.</td></tr><tr><td><strong>VOLTAR</strong></td><td>Fecha a janela pop-up e retorna à tela anterior.</td></tr></tbody></table>

</details>

<details>

<summary><img src="../../.gitbook/assets/image (228).png" alt="" data-size="original"> Finalizar O.S.</summary>

Permitir que o usuário **registre a finalização da O.S.** após a conclusão de todas as ações necessárias (entrega, atendimento, transporte, etc.).

<figure><img src="../../.gitbook/assets/image (227).png" alt=""><figcaption></figcaption></figure>

##### 🟦 **Ações Disponíveis**

<table><thead><tr><th width="190">Botão</th><th>Função</th></tr></thead><tbody><tr><td><strong>OBSERVAÇÕES</strong></td><td><p>Espaço destinado a registrar informações adicionais relevantes sobre a finalização da solicitação. Pode ser utilizado para indicar:</p><ul><li>Detalhes sobre a entrega;</li><li>Pendências resolvidas;</li><li>Confirmações de recebimento;</li><li>Justificativas de atrasos, entre outros.</li></ul></td></tr><tr><td><strong>CONFIRMAR</strong></td><td>Clique em <strong>Confirmar</strong> para concluir oficialmente a solicitação no sistema.<br><sup><sub>Essa ação atualiza o status da O.S. para</sub><sub> </sub><sub><strong>“Finalizada”</strong></sub><sub>, encerrando o fluxo de atendimento.</sub></sup></td></tr></tbody></table>

</details>

<details>

<summary><img src="../../.gitbook/assets/image (229).png" alt="" data-size="original"> Cancelar O.S.</summary>

Permitir que o usuário **cancele uma O.S. que não será mais executada.**

<figure><img src="../../.gitbook/assets/image (218).png" alt=""><figcaption></figcaption></figure>

##### 🟦 **Ações Disponíveis**

<table><thead><tr><th width="190">Botão</th><th>Função</th></tr></thead><tbody><tr><td><strong>OBSERVAÇÕES</strong></td><td>Espaço destinado a registrar informações relevantes sobre o cancelamento da solicitação.</td></tr><tr><td><strong>CONFIRMAR</strong></td><td>Clique em <strong>Confirmar</strong> para cancelar oficialmente a solicitação no sistema.</td></tr></tbody></table>

</details>

<details>

<summary><mark style="background-color:green;">Confirmar solicitação</mark></summary>

Após clicar em <img src="../../.gitbook/assets/image (220).png" alt="" data-size="original"> , o usuário é direcionado para a tela de **validação por token**.

✅ **Como funciona?**\
O cliente (ou destinatário final) recebe um **código de validação por e-mail**, que deverá ser inserido no sistema para confirmar o **recebimento do objeto**.

<sub><kbd>🔐 Esse processo garante a segurança e rastreabilidade da entrega.<kbd></sub>

<figure><img src="../../.gitbook/assets/image (219).png" alt=""><figcaption></figcaption></figure>

**📎 Descubra como validar passo a passo** 👇

[#ordem-de-servico-digital](../pesquisar/como-fazer-solicitacoes-de-objeto.md#ordem-de-servico-digital "mention")

</details>

<details>

<summary>🔗 Vinculação de Lotes de Avaliação à Ordem de Serviço</summary>

Esta funcionalidade permite que usuários com permissão adequada registrem a ocorrência **“Vincular Lote de Avaliação”** em uma Ordem de Serviço aberta, associando um lote específico à O.S. de forma controlada, rastreável e segura.

Toda vinculação realizada é registrada automaticamente no **Histórico da O.S.**, contendo:

* **Item**: número do lote vinculado;
* **Ocorrência**: _Vinculação de Lote de Avaliação_;
* Demais informações padrão de data, usuário e contexto da ocorrência.

**Caminho no sistema:**\
**Solicitações → Todas as Solicitações →** <img src="../../.gitbook/assets/image (225).png" alt="" data-size="original"> **Andamento O.S. → Nova Ocorrência**

#### 📝 Como vincular um lote de avaliação à O.S.

1.  Acesse a **Ordem de Serviço** que esteja em andamento.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (484).png" alt="" width="563"><figcaption></figcaption></figure></div>
2.  Clique em **Nova Ocorrência**.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (485).png" alt="" width="563"><figcaption></figcaption></figure></div>
3.  No campo **Ocorrência**, selecione a opção:**Vincular Lote de Avaliação**.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (486).png" alt="" width="563"><figcaption></figcaption></figure></div>
4.  Após a seleção, será exibida uma nova seção logo abaixo, contendo a **lista de lotes disponíveis para avaliação**.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (487).png" alt="" width="563"><figcaption></figcaption></figure></div>
5. Selecione o **lote desejado**.
6.  Finalize o registro da ocorrência preenchendo o campo **Observação** e clicando em **Confirmar**.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (489).png" alt="" width="563"><figcaption></figcaption></figure></div>
7.  Após a confirmação, o lote será vinculado à O.S.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (490).png" alt="" width="563"><figcaption></figcaption></figure></div>

{% hint style="info" %}
##### O que o usuário precisa saber sobre a vinculação de lotes

* Cada vínculo gera uma nova ocorrência na O.S.
* Cada ocorrência permite vincular apenas **um lote**.
* A O.S. pode ter vários lotes vinculados, desde que **não sejam repetidos**.
* Apenas lotes do **mesmo projeto da O.S.** ficam disponíveis para seleção.
* Lotes já vinculados ou não elegíveis **não são exibidos**.
{% endhint %}

</details>

<details>

<summary>🔗 Vinculação de Ficha de transporte à Ordem de Serviço</summary>

1.  Acesse a **Ordem de Serviço** que esteja em andamento.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (484).png" alt="" width="563"><figcaption></figcaption></figure></div>
2.  Clique em **Nova Ocorrência**.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (485).png" alt="" width="563"><figcaption></figcaption></figure></div>
3.  No campo **Ocorrência**, selecione a opção:<mark style="color:orange;">**Vincular Lote de Avaliação**</mark><mark style="color:orange;">.</mark><br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (486).png" alt="" width="563"><figcaption></figcaption></figure></div>
4.  Após a seleção, será exibida uma nova seção logo abaixo, contendo a **lista de lotes disponíveis para avaliação**.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (487).png" alt="" width="563"><figcaption></figcaption></figure></div>
5. Selecione o **lote desejado**.
6.  Finalize o registro da ocorrência preenchendo o campo **Observação** e clicando em **Confirmar**.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (489).png" alt="" width="563"><figcaption></figcaption></figure></div>
7.  Após a confirmação, o lote será vinculado à O.S.<br>

    <div align="left"><figure><img src="../../.gitbook/assets/image (490).png" alt="" width="563"><figcaption></figcaption></figure></div>

{% hint style="info" %}
##### O que o usuário precisa saber sobre a vinculação de lotes

* Cada vínculo gera uma nova ocorrência na O.S.
* Cada ocorrência permite vincular apenas **um lote**.
* A O.S. pode ter vários lotes vinculados, desde que **não sejam repetidos**.
* Apenas lotes do **mesmo projeto da O.S.** ficam disponíveis para seleção.
* Lotes já vinculados ou não elegíveis **não são exibidos**.
{% endhint %}

</details>

### <mark style="color:red;">Incluir objetos em O.S. de empréstimo</mark>

{% hint style="info" %}
<mark style="color:red;">**Requisitos de acesso**</mark>

* <mark style="color:red;">Possuir a permissão Guarda ou Realizar Solicitação.</mark>
* <mark style="color:red;">O cliente deve ter o parâmetro Permitir Inclusão de Objetos em O.S Após Abertura habilitado em Configurações Gerais.</mark>
* <mark style="color:red;">A solicitação deve ser da modalidade Empréstimo e estar ABERTA ou EM ATENDIMENTO.</mark>
{% endhint %}

<mark style="color:red;">É possível adicionar um novo objeto a uma ordem de serviço de empréstimo já existente, desde que a solicitação esteja aberta ou em atendimento e a funcionalidade tenha sido habilitada para o cliente e para o perfil autorizado.</mark>

1. <mark style="color:red;">Localize a O.S. de empréstimo e abra a sua visualização.</mark>
2. <mark style="color:red;">Na seção Itens da O.S., selecione Adicionar Objeto, quando a opção estiver disponível.</mark>
3. <mark style="color:red;">Localize e selecione o objeto arquivado que deseja incluir na solicitação.</mark>
4. <mark style="color:red;">Confirme a inclusão e confira a lista de objetos da O.S.</mark>

<mark style="color:red;">O objeto precisa estar no status ARQUIVADO e não pode já estar vinculado à mesma ordem de serviço. O sistema não permite confirmar sem selecionar um objeto elegível. A inclusão é registrada no histórico da solicitação.</mark>

<mark style="color:red;">Se a ação não estiver disponível, verifique o tipo e a situação da O.S., o parâmetro do cliente e a permissão atribuída ao usuário. Solicitações finalizadas ou canceladas não são elegíveis para esse procedimento.</mark>

<details>

<summary>[novo] O botão Adicionar Objeto não aparece</summary>

<mark style="color:red;">Confira se a O.S. é de empréstimo e está ABERTA ou EM ATENDIMENTO. Se for de outra modalidade ou estiver finalizada/cancelada, esta regra não se aplica. Verifique se o cliente habilitou o parâmetro de inclusão e se você possui Guarda ou Realizar Solicitação.</mark>

</details>

<details>

<summary>[novo] Por que o sistema não permite incluir o objeto?</summary>

<mark style="color:red;">Selecione um objeto previamente cadastrado no DocZ. Para empréstimo, ele deve possuir status ARQUIVADO e ainda não estar vinculado à mesma O.S. Mesmo que um objeto já incluído esteja arquivado, ele não pode ser incluído novamente.</mark>

<mark style="color:red;">Confira a seleção, o status e os itens já vinculados. Se nenhum objeto elegível for selecionado, a confirmação não poderá ser concluída.</mark>

</details>

<details>

<summary>[novo] O que acontece com os itens que já estão na O.S.?</summary>

<mark style="color:red;">Eles permanecem vinculados. A inclusão acrescenta o novo objeto sem mudar automaticamente o número nem o status da solicitação, e registra quem realizou a inclusão, quando e em qual status a O.S. estava.</mark>

</details>

<mark style="color:red;">\[Revisão editorial: confirmar o nome exato da ação e inserir captura atualizada, sem executar uma inclusão em produção.]</mark>

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
