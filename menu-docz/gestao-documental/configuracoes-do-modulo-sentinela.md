# Configurações do Módulo Sentinela

O Sentinela permite acompanhar as esteiras operacionais de documentos e caixas por cliente e projeto, com base nas etapas documentais e nos status da gestão documental configurados para monitoramento.

<figure><img src="../../.gitbook/assets/image (707).png" alt=""><figcaption></figcaption></figure>

### Como acessar

{% hint style="info" %}
**Requisitos de acesso**

* Possuir Administrador ou Gerenciar Gestão Documental.
* Ter acesso ao cliente e ao projeto que deseja configurar.
{% endhint %}

1. No menu lateral, acesse Gestão Documental > Configurações do Módulo Sentinela.
2. Selecione Cliente e Projeto e clique em Filtrar.
3. Na seção Esteiras Monitoradas por projeto, selecione a aba correspondente ao tipo de objeto.

### Configurar posições monitoradas

<table data-card-size="large" data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><mark style="color:$tint;">Etapas Documentais monitoradas: define as posições da esteira de documentos.</mark></td></tr><tr><td><mark style="color:$tint;">Status da Gestão Documental monitorados: define as posições da esteira de caixas.</mark></td></tr></tbody></table>

1. Consulte a lista de etapas ou status disponíveis no domínio do projeto.
2. Utilize a pesquisa para localizar a posição. Clique em Adicionar para incluí-la no monitoramento ou em Remover para excluí-la da seleção.
3. Em Posições monitoradas, informe o Tempo máximo sem avanço de cada posição, em horas corridas ou dias corridos. A contagem é contínua desde a entrada do objeto na posição.
4. Confira o fluxo esperado. A lista de posições é uma configuração de monitoramento, não um cadastro de etapas ou status.

O tempo máximo sem avanço é obrigatório para cada posição monitorada. A manutenção cadastral das etapas e dos status continua sendo realizada nas funcionalidades próprias do DocZ.

<details>

<summary>Por que a etapa ou o status desejado não aparece?</summary>

O Sentinela utiliza etapas documentais e status da gestão documental previamente cadastrados nos **Domínios do DocZ** e disponibilizados conforme a configuração do projeto.

Caso a opção desejada não esteja disponível, verifique:

* Se o projeto selecionado está correto;
* Se a esteira selecionada corresponde a documentos ou caixas;
* Se a etapa ou o status está devidamente cadastrado e disponível para o projeto.

A inclusão de uma posição no Sentinela tem finalidade de monitoramento e não corresponde à criação de uma nova etapa ou status no fluxo de trabalho.

{% hint style="info" icon="headphones" %}
Caso seja necessário cadastrar uma nova nomenclatura, solicite a configuração ao suporte.
{% endhint %}

</details>

<details>

<summary>Por que o tempo máximo é obrigatório?</summary>

Cada posição monitorada precisa de um limite de permanência para que o Sentinela consiga identificar quando o objeto atingiu o tempo previsto. Informe o tempo em horas ou dias corridos; a contagem começa quando o objeto entra na posição. Por exemplo, 1 dia corrido corresponde a 24 horas, e não apenas às horas de expediente.

</details>

### Configurar situações gerenciais

As situações habilitadas serão disponibilizadas no filtro do Dashboard Sentinela conforme o cliente e o projeto selecionados.

1. Habilite as situações que deverão ser utilizadas no acompanhamento.
2. Revise os tempos e as posições selecionadas. Se necessário, utilize Restaurar para desfazer os ajustes pendentes nas posições.
3. Clique em Salvar Configurações para aplicar os ajustes do projeto.

#### Explicação sobre os Status de situação:

<table><thead><tr><th width="193">Situação</th><th>Explicação</th></tr></thead><tbody><tr><td><strong>Com movimentação no período</strong></td><td> o objeto apresenta pelo menos uma alteração de etapa ou status no intervalo consultado.</td></tr><tr><td><strong>Sem movimentação no período</strong></td><td>o objeto não apresenta alteração de etapa ou status no período consultado e atingiu o tempo de referência próprio da situação. Informe o tempo obrigatório, em minutos ou horas, quando habilitada.</td></tr><tr><td><strong>Tempo excedido na posição</strong></td><td>o objeto permanece continuamente na posição atual por tempo igual ou superior ao máximo configurado para essa posição.</td></tr><tr><td><strong>Possível gargalo</strong></td><td>o objeto atingiu o tempo máximo sem avanço e não possui impedimento comprovado registrado.</td></tr><tr><td><strong>Impedimento comprovado</strong></td><td>o objeto apresenta ocorrência ou condição impeditiva registrada no sistema.</td></tr></tbody></table>

<details>

<summary>Por que uma situação não aparece nos filtros do Dashboard?</summary>

As situações gerenciais precisam estar habilitadas e salvas para o cliente e projeto selecionados. Sem movimentação no período também exige seu próprio tempo de referência. Se a configuração for feita apenas para documentos, não altera automaticamente o monitoramento das caixas.

</details>

<details>

<summary>Qual é a diferença entre tempo excedido e impedimento?</summary>

Tempo excedido indica permanência igual ou superior ao limite definido na posição. Possível gargalo indica uma situação que merece investigação, sem impedimento comprovado registrado. Impedimento comprovado exige registro de uma condição impeditiva; um atraso isolado não prova que o trabalho esteja bloqueado.

</details>

<details>

<summary>Boas práticas</summary>

Configure tempos coerentes com a operação e com as características de cada etapa. A ausência de movimentação não significa, por si só, que exista um impedimento comprovado. As configurações de documentos e caixas são independentes; revise ambas quando o projeto operar com os dois tipos de objetos.

Para consultar as informações consolidadas, acesse o [Dashboard do Sentinela](dashboard-do-sentinela.md).

</details>



<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
