# \[novo] Configurações do Módulo Sentinela

<mark style="color:red;">O Sentinela permite acompanhar as esteiras operacionais de documentos e caixas por cliente e projeto, com base nas etapas documentais e nos status da gestão documental configurados para monitoramento.</mark>

### <mark style="color:red;">Como acessar</mark>

{% hint style="info" %}
<mark style="color:red;">**Requisitos de acesso**</mark>

* <mark style="color:red;">Possuir Administrador ou Gerenciar Gestão Documental.</mark>
* <mark style="color:red;">Ter acesso ao cliente e ao projeto que deseja configurar.</mark>
{% endhint %}

1. <mark style="color:red;">No menu lateral, acesse Gestão Documental > Configurações do Módulo Sentinela.</mark>
2. <mark style="color:red;">Selecione Cliente e Projeto e clique em Filtrar.</mark>
3. <mark style="color:red;">Na seção Esteiras Monitoradas por projeto, selecione a aba correspondente ao tipo de objeto.</mark>

### <mark style="color:red;">Configurar posições monitoradas</mark>

* <mark style="color:red;">Etapas Documentais monitoradas: define as posições da esteira de documentos.</mark>
* <mark style="color:red;">Status da Gestão Documental monitorados: define as posições da esteira de caixas.</mark>

1. <mark style="color:red;">Consulte a lista de etapas ou status disponíveis no domínio do projeto.</mark>
2. <mark style="color:red;">Utilize a pesquisa para localizar a posição. Clique em Adicionar para incluí-la no monitoramento ou em Remover para excluí-la da seleção.</mark>
3. <mark style="color:red;">Em Posições monitoradas, informe o Tempo máximo sem avanço de cada posição, em horas corridas ou dias corridos. A contagem é contínua desde a entrada do objeto na posição.</mark>
4. <mark style="color:red;">Confira o fluxo esperado. A lista de posições é uma configuração de monitoramento, não um cadastro de etapas ou status.</mark>

<mark style="color:red;">O tempo máximo sem avanço é obrigatório para cada posição monitorada. A manutenção cadastral das etapas e dos status continua sendo realizada nas funcionalidades próprias do DocZ.</mark>

<details>

<summary>[novo] Por que a etapa ou o status desejado não aparece?</summary>

<mark style="color:red;">O Sentinela utiliza etapas documentais e status já cadastrados e associados ao projeto. Se a posição não estiver disponível, confira o projeto, a esteira selecionada e o cadastro correspondente. Adicionar uma posição ao monitoramento não cria nem altera a etapa ou o status no fluxo de trabalho.</mark>

</details>

<details>

<summary>[novo] Por que o tempo máximo é obrigatório?</summary>

<mark style="color:red;">Cada posição monitorada precisa de um limite de permanência para que o Sentinela consiga identificar quando o objeto atingiu o tempo previsto. Informe o tempo em horas ou dias corridos; a contagem começa quando o objeto entra na posição. Por exemplo, 1 dia corrido corresponde a 24 horas, e não apenas às horas de expediente.</mark>

</details>

### <mark style="color:red;">Configurar situações gerenciais</mark>

<mark style="color:red;">As situações habilitadas serão disponibilizadas no filtro do Dashboard Sentinela conforme o cliente e o projeto selecionados.</mark>

* <mark style="color:red;">Com movimentação no período: o objeto apresenta pelo menos uma alteração de etapa ou status no intervalo consultado.</mark>
* <mark style="color:red;">Sem movimentação no período: o objeto não apresenta alteração de etapa ou status no período consultado e atingiu o tempo de referência próprio da situação. Informe o tempo obrigatório, em minutos ou horas, quando habilitada.</mark>
* <mark style="color:red;">Tempo excedido na posição: o objeto permanece continuamente na posição atual por tempo igual ou superior ao máximo configurado para essa posição.</mark>
* <mark style="color:red;">Possível gargalo: o objeto atingiu o tempo máximo sem avanço e não possui impedimento comprovado registrado.</mark>
* <mark style="color:red;">Impedimento comprovado: o objeto apresenta ocorrência ou condição impeditiva registrada no sistema.</mark>

1. <mark style="color:red;">Habilite as situações que deverão ser utilizadas no acompanhamento.</mark>
2. <mark style="color:red;">Revise os tempos e as posições selecionadas. Se necessário, utilize Restaurar para desfazer os ajustes pendentes nas posições.</mark>
3. <mark style="color:red;">Clique em Salvar Configurações para aplicar os ajustes do projeto.</mark>

<details>

<summary>[novo] Por que uma situação não aparece nos filtros do Dashboard?</summary>

<mark style="color:red;">As situações gerenciais precisam estar habilitadas e salvas para o cliente e projeto selecionados. Sem movimentação no período também exige seu próprio tempo de referência. Se a configuração for feita apenas para documentos, não altera automaticamente o monitoramento das caixas.</mark>

</details>

<details>

<summary>[novo] Qual é a diferença entre tempo excedido e impedimento?</summary>

<mark style="color:red;">Tempo excedido indica permanência igual ou superior ao limite definido na posição. Possível gargalo indica uma situação que merece investigação, sem impedimento comprovado registrado. Impedimento comprovado exige registro de uma condição impeditiva; um atraso isolado não prova que o trabalho esteja bloqueado.</mark>

</details>

### <mark style="color:red;">Boas práticas</mark>

<mark style="color:red;">Configure tempos coerentes com a operação e com as características de cada etapa. A ausência de movimentação não significa, por si só, que exista um impedimento comprovado. As configurações de documentos e caixas são independentes; revise ambas quando o projeto operar com os dois tipos de objetos.</mark>

<mark style="color:red;">Para consultar as informações consolidadas, acesse o Dashboard do Sentinela.</mark>

<mark style="color:red;">\[Revisão editorial: inserir capturas atuais da seleção de esteiras, posições monitoradas e situações gerenciais, sem expor dados reais dos clientes.]</mark>
