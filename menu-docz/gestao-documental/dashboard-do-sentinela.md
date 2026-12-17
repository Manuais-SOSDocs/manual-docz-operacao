# \[novo] Dashboard do Sentinela

<mark style="color:red;">O Dashboard do Sentinela — Controladoria da Esteira Documental permite acompanhar a movimentação e a permanência de documentos e caixas nas posições monitoradas, identificar situações que requerem atenção e consultar o histórico de movimentações.</mark>

### <mark style="color:red;">Como acessar e consultar</mark>

{% hint style="info" %}
<mark style="color:red;">**Requisitos de acesso**</mark>

* <mark style="color:red;">Possuir Administrador ou Gerenciar Gestão Documental e acesso ao cliente e projeto.</mark>
* <mark style="color:red;">Ter posições monitoradas e situações configuradas para a esteira de documentos ou caixas que deseja acompanhar.</mark>
{% endhint %}

1. <mark style="color:red;">Acesse Menu > Gestão Documental > Dashboard do Sentinela.</mark>
2. <mark style="color:red;">Escolha Documentos — Etapas Documentais ou Caixas — Status da Gestão Documental. As duas esteiras possuem configurações independentes.</mark>
3. <mark style="color:red;">Selecione Cliente e Projeto (obrigatórios). Defina Data inicial e Data final.</mark>
4. <mark style="color:red;">Se necessário, delimite a Posição inicial e a Posição final. O intervalo inclui ambas as posições.</mark>
5. <mark style="color:red;">Aplique os filtros disponíveis, como Situação Gerencial e Tipo de agente. Na consulta de documentos, o filtro Arquivo digital permite distinguir objetos com ou sem arquivo.</mark>
6. <mark style="color:red;">Clique em Filtrar. Utilize Atualizar para repetir a consulta com os filtros aplicados ou Limpar filtros para preparar uma nova consulta.</mark>

<mark style="color:red;">As posições e situações disponíveis dependem da configuração do Sentinela para o projeto. A consulta respeita o acesso do usuário.</mark>

### <mark style="color:red;">Posições monitoradas</mark>

<mark style="color:red;">Apresenta a posição atual dos objetos na esteira, os objetos únicos por posição e os indicadores de atenção operacional. Use esta aba para entender onde os objetos estão concentrados e quais posições merecem acompanhamento. A ação Detalhar permite consultar os registros relacionados aos indicadores, quando oferecida.</mark>

<details>

<summary>[novo] Por que a posição atual não coincide com os eventos do período?</summary>

<mark style="color:red;">Posições Monitoradas mostra onde os objetos estão atualmente. Já as transições contabilizam mudanças efetivamente registradas no intervalo selecionado. Um documento pode estar em Revisão hoje, mas ter passado por Indexação durante o período anterior. Compare os indicadores considerando essa diferença.</mark>

</details>

### <mark style="color:red;">Transições registradas</mark>

<mark style="color:red;">Apresenta as movimentações efetivamente registradas entre uma posição de origem e uma posição de destino. A visualização pode incluir retornos, desvios e origem não identificada; por isso, não equivale necessariamente ao fluxo esperado.</mark>

<mark style="color:red;">A grade exibe origem e destino, objetos movimentados, eventos registrados, participação, última ocorrência e responsável predominante. Um objeto pode ter mais de um evento. Utilize a pesquisa para localizar transições, Detalhar para consultar os registros e Exportar CSV para obter a listagem.</mark>

### <mark style="color:red;">Sem movimentação</mark>

<mark style="color:red;">Identifica posições monitoradas sem entradas nem saídas no período consultado, inclusive posições que não possuem objetos atualmente. A consulta informa a posição atual, a quantidade de objetos e a referência do último registro, quando disponível. Utilize Ver configuração completa para consultar as posições configuradas, conforme a permissão.</mark>

<mark style="color:red;">Essa visão de posições sem entradas e saídas é diferente da situação gerencial Sem movimentação no período, que avalia os objetos segundo o tempo de referência configurado.</mark>

<details>

<summary>[novo] Uma posição sem movimentação significa que há objetos parados?</summary>

<mark style="color:red;">Não necessariamente. A aba identifica posições sem entrada e saída durante o período, mesmo que estejam vazias. Verifique a quantidade atual de objetos e os registros antes de concluir que houve atraso. O filtro gerencial Sem movimentação no período analisa objetos conforme o tempo configurado.</mark>

</details>

### <mark style="color:red;">Gargalos e impedimentos</mark>

<mark style="color:red;">Destaca posições e objetos que requerem atenção operacional. As informações incluem posição atual, tempo na posição, classificação e última alteração. Utilize Detalhar ou Ver detalhamento completo quando disponíveis para investigar os registros.</mark>

<mark style="color:red;">O Sentinela diferencia possível gargalo, tempo excedido na posição e impedimento comprovado. Não atribua uma causa ao atraso sem evidência registrada no DocZ.</mark>

<details>

<summary>[novo] Quando devo investigar um possível gargalo?</summary>

<mark style="color:red;">Quando o objeto atingir o tempo máximo definido para a posição, consulte o detalhamento, a última alteração e os registros disponíveis. A permanência acima do esperado é um sinal de atenção, não uma confirmação de impedimento. Para classificar um bloqueio como comprovado, é necessária uma condição ou ocorrência registrada.</mark>

</details>

### <mark style="color:red;">Histórico detalhado</mark>

<mark style="color:red;">Exibe uma linha por mudança efetiva de etapa documental ou status no período; o mesmo objeto pode aparecer em mais de uma linha. A grade permite consultar objeto, origem, destino ou posição atual, data e hora, tempo na posição, responsável e classificação. Pesquise o registro, utilize Detalhar ou abra o objeto pelo identificador quando disponibilizado. A opção Exportar CSV exporta os registros da consulta.</mark>

### <mark style="color:red;">Como interpretar os resultados</mark>

<mark style="color:red;">Utilize as posições monitoradas para identificar concentrações, Transições registradas para analisar o fluxo efetivo, Sem movimentação para verificar posições sem atividade, Gargalos e impedimentos para priorizar a análise e Histórico detalhado para rastrear eventos individualmente.</mark>

<mark style="color:red;">Exemplo: em uma esteira com a posição Revisão monitorada por 2 dias corridos, um documento que permanece nela continuamente por esse período atinge o tempo máximo sem avanço. A classificação depende das situações habilitadas e das evidências registradas.</mark>

<details>

<summary>[novo] Por que a consulta está vazia ou um filtro não aparece?</summary>

<mark style="color:red;">Confira o cliente, projeto, período, esteira escolhida, posições monitoradas, situações habilitadas e demais filtros. Pode não haver eventos compatíveis com o recorte. Solicite a conferência da configuração quando esperava uma posição ou situação que não está disponível.</mark>

</details>

<details>

<summary>[novo] Consigo detalhar um indicador, mas não abrir o objeto?</summary>

<mark style="color:red;">O direito de consultar o Dashboard não amplia automaticamente o acesso ao cadastro do objeto. A abertura de detalhes, a consulta das configurações e outras ações respeitam suas próprias autorizações. Solicite ao responsável a conferência do acesso, sem tentar contornar a restrição.</mark>

</details>

<mark style="color:red;">\[Revisão editorial: inserir capturas atuais dos filtros e das cinco abas, utilizando dados de demonstração anonimizados.]</mark>
