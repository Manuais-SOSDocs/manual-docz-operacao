# \[novo] Dados do Repositório — Storage

<mark style="color:red;">A funcionalidade Dados do Repositório apresenta informações consolidadas sobre o armazenamento do DocZ, permitindo acompanhar a ocupação dos arquivos digitais e do repositório físico por cliente e projeto.</mark>

### <mark style="color:red;">Como acessar</mark>

{% hint style="info" %}
<mark style="color:red;">**Requisitos de acesso**</mark>

* <mark style="color:red;">Possuir Emitir Relatórios de Storage ou ser Administrador do tipo Usuário SOS.</mark>
* <mark style="color:red;">Administradores do tipo Usuário Cliente também precisam da permissão Emitir Relatórios de Storage e só consultam seu próprio cliente e projetos autorizados.</mark>
* <mark style="color:red;">Caso a permissão tenha acabado de ser concedida, encerre a sessão e entre novamente no DocZ.</mark>
{% endhint %}

<mark style="color:red;">No menu lateral, selecione Dados do Repositório. O acesso às informações e às ações depende das permissões concedidas ao usuário.</mark>

### <mark style="color:red;">Indicadores de armazenamento</mark>

* <mark style="color:red;">Arquivos Ativos: informações relativas aos arquivos ativos do repositório.</mark>
* <mark style="color:red;">Arquivos Versionados: informações relativas aos arquivos armazenados em versões.</mark>
* <mark style="color:red;">Repositório Físico (HD): dados da última apuração disponível da ocupação física do armazenamento. Não confunda a ocupação em disco com a quantidade de caixas do armazém.</mark>
* <mark style="color:red;">Relatório de Storage: informações consolidadas para consulta e análise da ocupação.</mark>

<details>

<summary>[novo] Por que Arquivos Ativos e Arquivos Versionados são diferentes?</summary>

<mark style="color:red;">Arquivos ativos representam os arquivos em uso; versionados representam arquivos mantidos em versões. Os dois indicadores atendem a finalidades diferentes. Já Repositório Físico (HD) apresenta a ocupação do armazenamento físico do sistema, não a quantidade de caixas em guarda.</mark>

</details>

### <mark style="color:red;">Consultar por projeto ou cliente</mark>

1. <mark style="color:red;">Acesse a aba Storage por Projeto ou Storage por Cliente, conforme a necessidade.</mark>
2. <mark style="color:red;">Utilize os filtros disponíveis para restringir a consulta às informações autorizadas.</mark>
3. <mark style="color:red;">Consulte os indicadores e totalizadores. Confira a data e hora de referência da atualização antes de utilizar os dados em análises.</mark>
4. <mark style="color:red;">Quando necessário e autorizado, solicite atualização manual dos indicadores. O Repositório Físico apresenta os dados da última apuração disponível.</mark>

<mark style="color:red;">A atualização das informações é realizada de forma periódica; indicadores consolidados podem não refletir instantaneamente as últimas movimentações.</mark>

<details>

<summary>[novo] Por que não aparece Todos os clientes ou Storage por Cliente?</summary>

<mark style="color:red;">A visão global, a opção Todos os clientes e a aba Storage por Cliente são destinadas ao administrador interno (Usuário SOS). Usuários de cliente e demais perfis autorizados consultam os projetos que lhes foram concedidos. As ações Atualizar Valor do GB e Configurações também são administrativas.</mark>

</details>

<details>

<summary>[novo] Por que o filtro de datas está indisponível?</summary>

<mark style="color:red;">A seleção de datas depende do recorte de cliente e projeto específico. Quando estiver disponível, informe data inicial e final, com a inicial anterior ou igual à final, em intervalo de até 365 dias. Ajuste o recorte se a consulta não aceitar o período.</mark>

</details>

<details>

<summary>[novo] Por que os valores não mudaram após atualizar?</summary>

<mark style="color:red;">Os dados são consolidados periodicamente. Uma atualização manual pode levar tempo e, enquanto estiver sendo processada, o último resultado válido permanece disponível. Confira a referência de atualização antes de comparar valores. O indicador Repositório Físico (HD) utiliza a última apuração disponível e pode ter referência diferente dos demais.</mark>

</details>

### <mark style="color:red;">Gerar relatório detalhado de Storage</mark>

<mark style="color:red;">O recurso de relatório permite selecionar informações relacionadas aos arquivos, aos metadados e ao repositório físico, incluindo campos, filtros, agrupamentos e modelos reutilizáveis.</mark>

1. <mark style="color:red;">Selecione o escopo de cliente e projeto.</mark>
2. <mark style="color:red;">Acesse as opções de relatório e configure os campos desejados.</mark>
3. <mark style="color:red;">Quando desejar obter dados da posição atual por projeto, selecione os campos correspondentes no grid Posição Atual por Projeto.</mark>
4. <mark style="color:red;">Gere a exportação em Excel. O processamento ocorre em segundo plano.</mark>
5. <mark style="color:red;">Após o processamento, consulte a Central de Downloads. O sistema envia aviso por e-mail quando o arquivo estiver pronto.</mark>

<details>

<summary>[novo] Por que não consigo baixar o relatório de outro usuário?</summary>

<mark style="color:red;">O relatório é gerado em segundo plano para quem fez a solicitação. Quando estiver pronto, o solicitante recebe aviso por e-mail e pode baixá-lo na Central de Downloads. Somente o solicitante original e o administrador interno (Usuário SOS) podem acessar esse relatório.</mark>

</details>

<details>

<summary>[novo] Por que não encontrei determinado dado no relatório?</summary>

<mark style="color:red;">O arquivo reflete os campos, filtros e agrupamentos selecionados na configuração. Dados de ocupação de metadados são apurados no relatório. Para incluir a posição atual por projeto, selecione os campos desejados na seção correspondente antes de gerar o Excel.</mark>

</details>

### <mark style="color:red;">Estrutura do arquivo Excel</mark>

<mark style="color:red;">A aba principal mantém os dados gerais do relatório. Quando houver campos selecionados em Posição Atual por Projeto, uma aba específica apresenta somente os campos selecionados para essa posição.</mark>

<mark style="color:red;">A opção EXPORTAR RELATÓRIO está disponível na área de Dados do Repositório. As ações de atualização de valor do GB e configurações destinam-se aos perfis autorizados e devem seguir a política administrativa da organização.</mark>

<details>

<summary>[novo] Por que não há uma aba Posição Atual por Projeto?</summary>

<mark style="color:red;">Essa aba é gerada quando o usuário seleciona campos em Posição Atual por Projeto. Ela apresenta apenas os campos escolhidos; se nenhum for selecionado, a ausência da aba é esperada. Revise as opções de exportação e gere um novo relatório se precisar dessas informações.</mark>

</details>

<mark style="color:red;">\[Revisão editorial: validar a denominação exata dos filtros, dos botões de atualização e das abas geradas no Excel, bem como a captura do formulário detalhado de exportação. Não alterar valores ou configurações no ambiente produtivo.]</mark>
