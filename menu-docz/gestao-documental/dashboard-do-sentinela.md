# Dashboard do Sentinela

O Dashboard do Sentinela — Controladoria da Esteira Documental permite acompanhar a movimentação e a permanência de documentos e caixas nas posições monitoradas, identificar situações que requerem atenção e consultar o histórico de movimentações.

<figure><img src="../../.gitbook/assets/image (708).png" alt=""><figcaption></figcaption></figure>

### Como acessar e consultar

{% hint style="info" %}
**Requisitos de acesso**

* Possuir Administrador ou Gerenciar Gestão Documental e acesso ao cliente e projeto.
* Ter posições monitoradas e situações configuradas para a esteira de documentos ou caixas que deseja acompanhar.
{% endhint %}

1. Acesse Menu > Gestão Documental > Dashboard do Sentinela.
2.  Escolha Documentos — Etapas Documentais ou Caixas — Status da Gestão Documental. As duas esteiras possuem configurações independentes.<br>

    <figure><img src="../../.gitbook/assets/image (709).png" alt=""><figcaption></figcaption></figure>
3.  Selecione Cliente e Projeto (obrigatórios). Defina Data inicial e Data final.<br>

    <figure><img src="../../.gitbook/assets/image (710).png" alt=""><figcaption></figcaption></figure>
4. Se necessário, delimite a Posição inicial e a Posição final. O intervalo inclui ambas as posições.
5. Aplique os filtros disponíveis, como Situação Gerencial e Tipo de agente. Na consulta de documentos, o filtro Arquivo digital permite distinguir objetos com ou sem arquivo.
6. Clique em Filtrar. Utilize Atualizar para repetir a consulta com os filtros aplicados ou Limpar filtros para preparar uma nova consulta.

> _As posições e situações disponíveis dependem da_ [_configuração do Sentinela_](configuracoes-do-modulo-sentinela.md) _para o projeto. A consulta respeita o acesso do usuário._

### **Posições monitoradas**

Permite acompanhar a distribuição atual dos documentos e caixas ao longo da esteira operacional, identificando onde os objetos estão concentrados e quais posições precisam de atenção.

<figure><img src="../../.gitbook/assets/image (711).png" alt=""><figcaption></figcaption></figure>

**Nesta aba, você pode:**

* Identificar a posição atual dos objetos;
* Consultar a quantidade de objetos únicos por posição;
* Acompanhar os indicadores de atenção operacional;
* Clicar em **Detalhar** para consultar os registros que compõem o indicador, quando disponível.

<details>

<summary>Por que a posição atual não coincide com os eventos do período?</summary>

A posição atual representa onde o objeto se encontra, enquanto os eventos representam as movimentações realizadas durante o período consultado.

**Exemplo:** um documento pode ter passado pela etapa de Indexação durante o período pesquisado, mas atualmente estar na etapa de Revisão.

</details>

### Transições registradas

Permite acompanhar o caminho efetivamente percorrido pelos objetos dentro da esteira, identificando as movimentações entre as etapas ou status.

<figure><img src="../../.gitbook/assets/image (712).png" alt=""><figcaption></figcaption></figure>

**Nesta aba, você pode identificar:**

* Posição de origem e destino;
* Quantidade de objetos movimentados;
* Quantidade de eventos registrados;
* Participação da transição nas movimentações;
* Data da última ocorrência;
* Responsável predominante.

Utilize as opções de **Pesquisar**, **Detalhar** e **Exportar CSV** para aprofundar a análise.

{% hint style="info" %}
#### **Importante**

Um mesmo objeto pode realizar diversas movimentações durante o período. Por isso, a quantidade de eventos registrados não corresponde necessariamente à quantidade de objetos movimentados.

As transições também podem apresentar retornos, desvios ou movimentações cuja origem não foi identificada.
{% endhint %}

### Sem movimentação

Permite identificar as posições da esteira que não registraram entradas ou saídas de objetos durante o período pesquisado.

<figure><img src="../../.gitbook/assets/image (713).png" alt=""><figcaption></figcaption></figure>

**Nesta aba, você pode:**

* Identificar posições sem atividade;
* Consultar a quantidade atual de objetos nessas posições;
* Verificar a referência da última movimentação registrada, quando disponível;
* Consultar as posições configuradas por meio da opção **Ver configuração completa**, conforme sua permissão.

<details>

<summary>Uma posição sem movimentação significa que há objetos parados?</summary>

Não necessariamente. Uma posição pode estar sem movimentação porque não recebeu objetos durante o período ou porque os objetos existentes permaneceram nela.

A ausência de movimentação em uma posição é diferente da situação gerencial **Sem movimentação no período**, que considera o tempo de referência configurado para os objetos.

</details>

### Gargalos e impedimentos

Auxilia na identificação de situações que precisam de atenção, permitindo ao gestor investigar possíveis dificuldades na continuidade do fluxo operacional.

<figure><img src="../../.gitbook/assets/image (714).png" alt=""><figcaption></figcaption></figure>

**Nesta aba, você pode consultar:**

* Posição atual do objeto;
* Tempo de permanência na posição;
* Classificação da situação gerencial;
* Última alteração registrada.

Utilize as opções **Detalhar** ou **Ver detalhamento completo**, quando disponíveis, para investigar os registros.

#### **Entenda as situações gerenciais**

<table><thead><tr><th width="172.00006103515625">Situação</th><th>O que significa?</th></tr></thead><tbody><tr><td><strong>Tempo excedido na posição</strong></td><td>O objeto ultrapassou o tempo máximo de permanência configurado para aquela posição.</td></tr><tr><td><strong>Possível gargalo</strong></td><td>Foi identificada uma situação que pode estar comprometendo a continuidade do fluxo e precisa ser investigada.</td></tr><tr><td><strong>Impedimento comprovado</strong></td><td>Existe evidência registrada de um impedimento à continuidade do fluxo.</td></tr></tbody></table>

<details>

<summary>Quando devo investigar um possível gargalo?</summary>

Sempre que os indicadores sinalizarem situações que possam comprometer o andamento das atividades, como a concentração de objetos em determinada posição ou a permanência prolongada.

_<mark style="color:$danger;">Um possível gargalo é um sinal de atenção, não uma confirmação da causa do atraso.</mark>_

</details>

### Histórico detalhado

Permite consultar individualmente as movimentações realizadas pelos documentos e caixas, oferecendo uma visão cronológica do caminho percorrido por cada objeto.

<figure><img src="../../.gitbook/assets/image (715).png" alt=""><figcaption></figcaption></figure>

**Nesta aba, você pode consultar:**

* Identificação do objeto;
* Posição de origem e destino;
* Data e hora da movimentação;
* Tempo de permanência na posição;
* Responsável pela movimentação;
* Classificação da situação.

Utilize a pesquisa para localizar registros específicos, a opção **Detalhar** para consultar informações complementares e **Exportar CSV** para obter a listagem da consulta. ↙️

<figure><img src="../../.gitbook/assets/image (716).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
#### **Importante**

Cada linha representa uma movimentação registrada. Portanto, um mesmo objeto pode aparecer diversas vezes no histórico, conforme as mudanças de etapa ou status realizadas durante o período.
{% endhint %}

### **Como interpretar os resultados**

Cada aba do Sentinela responde a uma necessidade diferente de acompanhamento operacional.

<table><thead><tr><th width="512">Se você deseja saber...</th><th align="center">Acesse</th></tr></thead><tbody><tr><td>Onde os objetos estão atualmente?</td><td align="center"><strong>Posições monitoradas</strong></td></tr><tr><td>Qual caminho os objetos estão percorrendo?</td><td align="center"><strong>Transições registradas</strong></td></tr><tr><td>Quais posições estão sem atividade?</td><td align="center"><strong>Sem movimentação</strong></td></tr><tr><td>Quais situações precisam de atenção?</td><td align="center"><strong>Gargalos e impedimentos</strong></td></tr><tr><td>O que aconteceu com determinado objeto?</td><td align="center"><strong>Histórico detalhado</strong></td></tr></tbody></table>

#### **Exemplo prático**

{% columns %}
{% column %}
Considere uma esteira documental composta pelas seguintes etapas:

<figure><img src="../../.gitbook/assets/image (717).png" alt=""><figcaption></figcaption></figure>
{% endcolumn %}

{% column %}
Se um documento permanecer continuamente na etapa **Em revisão** durante dois dias corridos, ele atingirá o tempo máximo sem avanço configurado para essa posição.

A situação gerencial apresentada dependerá das configurações de monitoramento e das evidências registradas no sistema.
{% endcolumn %}
{% endcolumns %}

### **Dúvidas frequentes**

<details>

<summary>Por que a consulta está vazia ou um filtro não aparece?</summary>

Verifique se:

* O projeto selecionado está correto;
* A esteira de documentos ou caixas está configurada para monitoramento;
* Existem registros correspondentes ao período pesquisado;
* As posições desejadas estão configuradas no Sentinela;
* O usuário possui acesso ao projeto consultado.

</details>

<details>

<summary>Consigo detalhar um indicador, mas não abrir o objeto?</summary>

O acesso aos indicadores do Sentinela não concede automaticamente acesso aos objetos monitorados.

Para abrir um documento ou caixa, o usuário precisa possuir as permissões de acesso correspondentes ao objeto.

</details>



<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
