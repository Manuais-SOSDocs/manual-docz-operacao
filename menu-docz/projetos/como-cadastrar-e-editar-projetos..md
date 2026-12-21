# Como cadastrar e editar projetos.

{% hint style="info" %}
**Permissão para editar projeto:**

**Pode Gerenciar Projetos dos Clientes** ou **Administrador** permite editar as configurações de um projeto existente. Para o usuário não administrador, é necessário ter a regra **Gerenciar** no projeto autorizado.
{% endhint %}

### Como cadastrar um projeto

1. Acesse Projetos no menu lateral.
2.  Usuários habilitados podem iniciar o cadastro de um novo projeto pelo formulário de projetos.<br>

    <div><figure><img src="../../.gitbook/assets/image (673).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/image (674).png" alt=""><figcaption></figcaption></figure></div>
3. Preencha os dados e os parâmetros exigidos conforme as regras do cliente.
4. Salve e confira a criação do projeto.

### Como acessar e editar as configurações

{% hint style="info" %}
**Requisitos de acesso**

* Administrador ou Pode Gerenciar Projetos dos Clientes, com acesso ao projeto.
* Para quem não é administrador, a regra Gerenciar deve estar concedida no projeto.
{% endhint %}

1. No menu Projetos, selecione o projeto desejado na grade Selecione o Projeto.
2.  Na área Projeto, utilize a ação Editar Projeto.<br>

    <figure><img src="../../.gitbook/assets/image (675).png" alt=""><figcaption></figcaption></figure>
3. Navegue pelas abas e subabas da interface; utilize a pesquisa de parâmetros para localizar configurações.
4. Revise os valores e salve apenas as alterações autorizadas.

> <sup>_A regra Gerenciar concedida no projeto permite consultar e editar configurações, criar e editar campos e formulários do projeto conforme a autorização atribuída ao usuário. Não equivale à permissão administrativa global._</sup>

### <mark style="color:red;">Configurações do projeto</mark>

<details>

<summary>Dados do Projeto: informações de identificação e parâmetros gerais do projeto.</summary>

<figure><img src="../../.gitbook/assets/image (676).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="183.00006103515625">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Nome do Projeto</strong></td><td>Identificação do projeto. Deve ser único e claro para facilitar sua localização.</td></tr><tr><td><strong>Código de Guarda</strong></td><td>Código de referência utilizado para identificação e gestão do projeto no repositório. Esse campo não pode ser alterado.</td></tr><tr><td><strong>Descrição</strong></td><td>Campo de texto livre para detalhar a finalidade ou o escopo do projeto.</td></tr><tr><td><strong>Ativo</strong></td><td>Define se o projeto está ativo ou inativo no sistema.</td></tr><tr><td><strong>Principal</strong></td><td>Define se o projeto será considerado o principal dentro do cliente.</td></tr><tr><td><strong>Permitir Impressão de Etiquetas</strong></td><td>Autoriza a geração e a impressão de etiquetas para a identificação e organização física dos objetos.</td></tr><tr><td><strong>Ver Integrações</strong></td><td>Permite visualizar as integrações do projeto com outros sistemas.</td></tr><tr><td><strong>Limite Diário de Solicitações</strong></td><td>Define a quantidade máxima de solicitações que podem ser realizadas diariamente no projeto.</td></tr><tr><td><strong>Limite de Objetos para Indexação em Lote</strong></td><td>Determina a quantidade máxima de objetos que podem ser indexados simultaneamente em lote.</td></tr><tr><td><strong>Fuso Horário Padrão (UTC)</strong></td><td>Define a referência de fuso horário utilizada pelo sistema para exibir, converter e interpretar os registros de data e hora associados ao projeto.</td></tr><tr><td><strong>Armazém</strong></td><td>Permite vincular ao projeto os armazéns destinados à guarda física dos documentos.</td></tr></tbody></table>

</details>

<details>

<summary>Solicitações (O.S.): parâmetros relacionados à abertura, atendimento, acompanhamento e finalização de solicitações.</summary>

<figure><img src="../../.gitbook/assets/image (677).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="270">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Campos da Descrição da Solicitação — Documentos</strong></td><td>Define quais campos do cadastro do documento serão utilizados na composição da descrição da solicitação de documentos.</td></tr><tr><td><strong>Campos da Descrição da Solicitação — Caixas</strong></td><td>Define quais campos do cadastro da caixa serão utilizados na composição da descrição da solicitação de caixas.</td></tr><tr><td><strong>Formato de Assinatura da O.S.</strong></td><td><p>Define o formato de assinatura que será apresentado nas Ordens de Serviço do projeto, escolhendo entre:</p><ul><li><strong>Nome do Cliente</strong></li><li><strong>Nome do Projeto</strong></li><li><strong>Ambos (Cliente + Projeto)</strong></li></ul></td></tr><tr><td><strong>Permitir Solicitação de Caixa</strong></td><td>Autoriza a abertura de solicitações de caixas vinculadas ao projeto.</td></tr><tr><td><strong>Permitir Solicitação de Documento</strong></td><td>Autoriza a abertura de solicitações de documentos vinculados ao projeto.</td></tr><tr><td><strong>Permitir Solicitação de Caixa via Documento</strong></td><td>Permite solicitar uma caixa a partir de um documento vinculado a ela.</td></tr><tr><td><strong>Eliminar Dados após Conclusão da O.S. de Expurgo</strong></td><td>Quando habilitado, o sistema elimina automaticamente os dados dos objetos após a conclusão da Ordem de Serviço de Expurgo.</td></tr><tr><td><strong>Enviar Notificação de O.S.</strong></td><td>Habilita o envio de notificações automáticas por e-mail relacionadas às Ordens de Serviço.</td></tr><tr><td><strong>Exigir Destinatário na Abertura da O.S.</strong></td><td>Torna obrigatório informar o destinatário no momento da abertura da Ordem de Serviço. Quando desabilitado, a solicitação poderá ser aberta sem essa informação.</td></tr><tr><td><strong>Finalizar O.S. Digital com Dois Fatores</strong></td><td>Exige uma segunda etapa de autenticação para concluir uma Ordem de Serviço digital, proporcionando maior segurança na operação.</td></tr><tr><td><strong>Exibir Dados do Responsável pelo Transporte na O.S.</strong></td><td>Permite exibir, na Ordem de Serviço, as informações do responsável pelo transporte físico dos objetos.</td></tr><tr><td><strong>Disponibilizar Registro Fotográfico no Atendimento da O.S.</strong></td><td>Permite incluir registros fotográficos durante o atendimento da Ordem de Serviço, possibilitando documentar visualmente a execução do serviço.</td></tr><tr><td><strong>Inserir Itens Vinculados na Solicitação</strong></td><td>Permite incluir na solicitação outros objetos que possuam vínculo com o item solicitado.</td></tr><tr><td><strong>Alterar Etapa Documental após Conclusão de O.S. de Recolhimento</strong></td><td>Permite alterar automaticamente a etapa documental dos objetos após a conclusão da Ordem de Serviço de Recolhimento, conforme a etapa configurada no projeto.</td></tr><tr><td><strong>Controlar Vencimento de Empréstimo de Objeto</strong></td><td>Habilita o controle dos prazos de devolução dos objetos emprestados e disponibiliza os parâmetros relacionados ao acompanhamento dos vencimentos.</td></tr><tr><td><strong>Prazo Padrão para Devolução de Objeto (em dias)</strong></td><td>Define a quantidade de dias que o solicitante terá, por padrão, para devolver o objeto emprestado. Disponível quando o controle de vencimento de empréstimos estiver habilitado.</td></tr><tr><td><strong>Dia do Mês para Envio de Notificação de Empréstimo Vencido</strong></td><td>Define o dia do mês em que o sistema enviará notificações referentes aos empréstimos vencidos.</td></tr><tr><td><strong>Permitir Alteração do Prazo pelo Solicitante</strong></td><td>Quando habilitado, permite que o solicitante altere o prazo padrão de devolução do objeto durante a solicitação de empréstimo.</td></tr><tr><td><strong>Alterar Etapa Documental após Conclusão de O.S. de Expurgo</strong></td><td>Habilita a atualização automática da etapa documental dos objetos após a conclusão da Ordem de Serviço de Expurgo.</td></tr><tr><td><strong>Selecione a Etapa Documental após Conclusão de O.S. de Expurgo</strong></td><td>Define para qual etapa documental os objetos serão direcionados automaticamente após a conclusão da O.S. de Expurgo. Esse campo é disponibilizado quando o parâmetro anterior estiver habilitado.</td></tr></tbody></table>

</details>

<details>

<summary>Notificações e E-mails: configurações de envio e destinatários das comunicações.</summary>

<figure><img src="../../.gitbook/assets/image (678).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="241.00006103515625">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>E-mail do Cliente para Comunicações e Notificações</strong></td><td>Define o endereço de e-mail do cliente destinado ao recebimento de comunicações e notificações gerais do sistema.</td></tr><tr><td><strong>E-mail do Cliente para Notificações de Lotes</strong></td><td>Define o endereço de e-mail destinado ao recebimento de notificações relacionadas aos lotes do projeto.</td></tr><tr><td><strong>E-mail da Gestão Documental</strong></td><td>Define o endereço de e-mail da equipe responsável pela gestão documental do projeto.</td></tr><tr><td><strong>E-mail da Digitalização</strong></td><td>Define o endereço de e-mail destinado ao recebimento de notificações relacionadas às atividades de digitalização.</td></tr><tr><td><strong>E-mail para Notificação de Novos Arquivos</strong></td><td>Define o endereço de e-mail que receberá notificações quando novos arquivos forem adicionados ao projeto.</td></tr><tr><td><strong>Notificar Vencimento de SLA — Prioridade Normal</strong></td><td>Habilita o envio automático de alertas sobre a proximidade do vencimento do prazo de atendimento das demandas classificadas como prioridade normal.</td></tr><tr><td><strong>E-mail — Prioridade Normal</strong></td><td>Define os destinatários dos alertas de vencimento de SLA de prioridade normal. É possível informar múltiplos endereços de e-mail, separados por ponto e vírgula (;).</td></tr><tr><td><strong>Tempo de Aviso Prévio — Prioridade Normal (Horas)</strong></td><td>Define com quantas horas de antecedência os alertas serão enviados antes do vencimento do SLA de prioridade normal. É possível configurar diferentes momentos de aviso. Exemplo: <code>48;24;12</code>.</td></tr><tr><td><strong>Notificar Vencimento de SLA — Prioridade Urgente</strong></td><td>Habilita o envio automático de alertas sobre a proximidade do vencimento do prazo de atendimento das demandas classificadas como prioridade urgente.</td></tr><tr><td><strong>E-mail — Prioridade Urgente</strong></td><td>Define os destinatários dos alertas de vencimento de SLA de prioridade urgente. É possível informar múltiplos endereços de e-mail, separados por ponto e vírgula (;).</td></tr><tr><td><strong>Tempo de Aviso Prévio — Prioridade Urgente (Horas)</strong></td><td>Define com quantas horas de antecedência os alertas serão enviados antes do vencimento do SLA de prioridade urgente. É possível configurar diferentes momentos de aviso.</td></tr><tr><td><strong>Enviar Relatório de Expurgo Anual Automaticamente</strong></td><td>Habilita a geração e o envio automático de um relatório consolidado dos expurgos realizados, anualmente.</td></tr><tr><td><strong>E-mail para Notificação do Relatório de Expurgo</strong></td><td>Define o endereço de e-mail destinado ao recebimento do relatório anual de expurgo.</td></tr><tr><td><strong>Notificar Prazo de Guarda a Vencer</strong></td><td>Habilita o envio de alertas referentes aos documentos que se aproximam do vencimento do prazo de guarda, considerando as regras da Tabela de Temporalidade Documental. Quando ativado, disponibiliza os campos para configuração dos intervalos de alerta e seus destinatários.</td></tr><tr><td><strong>Notificar Expurgo por E-mail</strong></td><td>Habilita o envio periódico de notificações por e-mail relacionadas ao expurgo documental. Quando ativado, disponibiliza os parâmetros de periodicidade de envio e período considerado no relatório.</td></tr></tbody></table>

</details>

<details>

<summary>Pesquisa e Visualização: recursos e restrições relacionados à pesquisa e visualização de registros.</summary>

<figure><img src="../../.gitbook/assets/image (679).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="263">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Visualizar Versões</strong></td><td>Permite consultar as versões anteriores dos documentos, possibilitando acompanhar o histórico de alterações dos arquivos.</td></tr><tr><td><strong>Permitir Arquivar e Desarquivar Documentos</strong></td><td>Habilita as operações de arquivamento e desarquivamento de documentos no projeto, respeitando as permissões do usuário.</td></tr><tr><td><strong>Permitir Relacionamentos</strong></td><td>Permite estabelecer vínculos entre documentos e objetos, possibilitando identificar relações documentais mesmo quando possuem etiquetas ou identificadores diferentes.</td></tr><tr><td><strong>Permitir Adicionar Arquivos</strong></td><td>Habilita a inclusão de novos arquivos digitais nos objetos cadastrados no projeto, respeitando as permissões do usuário.</td></tr><tr><td><strong>Permitir Liberação de Objetos para Avaliação sem Tipologia de Arquivos</strong></td><td>Permite liberar objetos para avaliação mesmo quando seus arquivos não possuem uma tipologia definida, dispensando essa validação nessa etapa do processo.</td></tr><tr><td><strong>Habilitar Envio para o SEI</strong></td><td>Habilita a funcionalidade de envio de documentos ao Sistema Eletrônico de Informações (SEI), desde que a integração esteja devidamente configurada.</td></tr><tr><td><strong>Compartilhar Arquivos pela Pesquisa</strong></td><td>Permite realizar o compartilhamento de arquivos diretamente pela funcionalidade de pesquisa do DocZ.</td></tr><tr><td><strong>Compartilhar Arquivos pela Solicitação</strong></td><td>Permite compartilhar arquivos vinculados às solicitações realizadas no sistema.</td></tr><tr><td><strong>Compartilhar Pacotes de Preservação</strong></td><td>Habilita o compartilhamento de pacotes de preservação digital associados aos objetos documentais.</td></tr><tr><td><strong>Habilitar Valores Padrão para Metadados de Arquivo</strong></td><td>Permite configurar valores padrão para o preenchimento automático dos metadados dos arquivos, contribuindo para a padronização das informações e o atendimento aos requisitos de digitalização documental.</td></tr><tr><td><strong>Autor</strong></td><td>Define o valor padrão do metadado referente ao autor do documento.</td></tr><tr><td><strong>Local da Digitalização</strong></td><td>Define o local padrão onde é realizada a digitalização dos documentos do projeto.</td></tr><tr><td><strong>Responsável pela Digitalização</strong></td><td>Define o responsável padrão, pessoa ou organização, pela digitalização dos documentos.</td></tr><tr><td><strong>Local de Produção</strong></td><td>Define o valor padrão referente ao local onde o documento foi originalmente produzido.</td></tr><tr><td><strong>Preencher Origem do Documento com a Origem da Caixa</strong></td><td>Quando habilitado, permite preencher automaticamente o campo Origem do documento com a informação de origem da caixa à qual ele está vinculado, reduzindo o preenchimento manual durante a indexação.</td></tr></tbody></table>



</details>

<details>

<summary>Digitalização e Assinatura: funções relacionadas aos arquivos digitalizados e às assinaturas, conforme as funcionalidades autorizadas.</summary>

<figure><img src="../../.gitbook/assets/image (680).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="268">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Armazenar Documentos Digitais no Docz File Service</strong></td><td>Habilita o armazenamento dos arquivos digitais do projeto no serviço de armazenamento de arquivos do DocZ (Docz File Service).</td></tr><tr><td><strong>Permitir Digitalização</strong></td><td>Habilita a funcionalidade de digitalização de documentos no projeto, respeitando as permissões concedidas ao usuário.</td></tr><tr><td><strong>Substituir Arquivo de Fotolabel</strong></td><td>Permite substituir o arquivo de Fotolabel anteriormente associado ao objeto.</td></tr><tr><td><strong>Permitir Upload de um Arquivo por Documento via API</strong></td><td>Habilita o envio de um arquivo por documento por meio da API do DocZ, permitindo que sistemas e integrações autorizadas realizem essa operação.</td></tr><tr><td><strong>Substituir Arquivo Existente via API</strong></td><td>Permite substituir um arquivo já associado ao documento por meio da API do DocZ, mantendo o vínculo com o objeto correspondente.</td></tr><tr><td><strong>Converter Documentos para PDF/A</strong></td><td>Habilita a conversão automática de arquivos PDF para o padrão PDF/A, favorecendo a preservação digital de longo prazo. A execução da conversão está condicionada às etapas documentais configuradas no projeto.</td></tr><tr><td><strong>Etapa Documental de Entrada (PDF/A)</strong></td><td>Define a etapa documental que acionará o processo automático de conversão dos arquivos para PDF/A.</td></tr><tr><td><strong>Etapa Documental de Saída (PDF/A)</strong></td><td>Define a etapa documental para a qual o objeto será direcionado após a conclusão bem-sucedida da conversão para PDF/A. Recomenda-se que a conversão ocorra antes da assinatura digital, evitando alterações posteriores no arquivo assinado.</td></tr><tr><td><strong>Realizar Chancela em Arquivos</strong></td><td>Habilita a aplicação de chancela individual em arquivos, mediante as permissões concedidas ao usuário.</td></tr><tr><td><strong>Realizar Chancela em Lote de Arquivos</strong></td><td>Permite aplicar chancela em múltiplos arquivos simultaneamente, sem a necessidade de realizar a operação individualmente.</td></tr><tr><td><strong>Adicionar Marca D'Água em Chancela de Arquivos</strong></td><td>Habilita a inclusão de uma marca d'água nos arquivos submetidos ao processo de chancela.</td></tr><tr><td><strong>Realizar Assinatura com Certificado de Usuário</strong></td><td>Permite realizar a assinatura digital individual de arquivos utilizando o certificado digital do próprio usuário.</td></tr><tr><td><strong>Realizar Assinatura com Certificado de Usuário em Lote</strong></td><td>Permite realizar a assinatura digital de múltiplos arquivos em uma única operação, utilizando o certificado digital do próprio usuário.</td></tr></tbody></table>

</details>

<details>

<summary>Permissões Avançadas: parâmetros que controlam ações específicas e condições de acesso.</summary>

<figure><img src="../../.gitbook/assets/image (681).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="233">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Restringir Acesso a Documentos por Departamento do Usuário</strong></td><td>Quando habilitado, restringe o acesso aos documentos de acordo com o departamento ao qual o usuário está vinculado, respeitando as regras de acesso do projeto.</td></tr><tr><td><strong>Tempo de Inatividade para Bloqueio do Usuário (em dias)</strong></td><td>Define a quantidade máxima de dias que o usuário poderá permanecer sem acessar o sistema antes que sua conta seja bloqueada automaticamente por inatividade.</td></tr><tr><td><strong>Alteração de Objetos Somente pelo Autor</strong></td><td>Quando habilitado, restringe a alteração dos objetos ao usuário responsável pela sua autoria, considerando a etapa documental configurada no projeto. Caso outro usuário tente realizar uma alteração sujeita a essa regra, o sistema impedirá a operação.</td></tr><tr><td><strong>Etapa Documental — Alteração pelo Autor</strong></td><td>Define a etapa documental em que será aplicada a regra de restrição de alteração dos objetos somente pelo autor.</td></tr><tr><td><strong>Exigir Justificativa ao Alterar um Objeto</strong></td><td>Torna obrigatório o preenchimento de uma justificativa ao realizar alterações nos objetos sujeitos à regra de alteração pelo autor. A alteração gera uma nova versão, mantendo a anterior preservada no histórico de versões e garantindo a rastreabilidade da operação.</td></tr><tr><td><strong>Inativar Arquivos</strong></td><td>Habilita a inativação de arquivos sem excluí-los definitivamente do sistema. O arquivo permanece disponível para consulta e exportação, recebe o status <strong>Inativo</strong> e apresenta a marca d'água <strong>ARQUIVO INATIVO</strong> na visualização do PDF.</td></tr><tr><td><strong>Etapa Documental — Inativação</strong></td><td>Define a etapa documental na qual será disponibilizada a funcionalidade de inativação de arquivos, respeitando as permissões concedidas ao usuário.</td></tr></tbody></table>

</details>

<details>

<summary>Configurar Metadados: configurações relativas aos campos e metadados utilizados no projeto.</summary>

Permite configurar os metadados que serão disponibilizados como filtros na pesquisa avançada do projeto, adequando a pesquisa às características do acervo documental.

<figure><img src="../../.gitbook/assets/image (683).png" alt=""><figcaption><p>Localizada no menu lateral</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (682).png" alt=""><figcaption></figcaption></figure>

Os campos nativos da pesquisa são:

<table><thead><tr><th width="185.00006103515625">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Identificador SOS</strong></td><td>Identificador atribuído ao objeto no DocZ.</td></tr><tr><td><strong>Nº Concorrente</strong></td><td>Identificador de referência associado ao objeto.</td></tr><tr><td><strong>Identificador Cliente</strong></td><td>Código utilizado pelo cliente para identificação do objeto documental.</td></tr></tbody></table>

{% hint style="info" %}
**Personalização dos metadados de pesquisa**

Além dos campos nativos do sistema, outros metadados podem ser criados de acordo com as características, necessidades e especificações do acervo documental de cada projeto.

Uma vez configurados, esses metadados poderão ser selecionados como campos de busca na Pesquisa Personalizada, facilitando a recuperação das informações.
{% endhint %}

</details>

<details>

<summary>Como localizar os parâmetros na nova interface</summary>

Pesquise pelo nome da configuração desejada. Visualizar Versões, Permitir Arquivar e Desarquivar Documentos e Permitir Relacionamentos ficam na área Dados do Projeto. Verifique também as abas Solicitações e Notificações para localizar parâmetros que antes estavam em Prazos e Expurgo.

<figure><img src="../../.gitbook/assets/image (684).png" alt=""><figcaption></figcaption></figure>

</details>

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
