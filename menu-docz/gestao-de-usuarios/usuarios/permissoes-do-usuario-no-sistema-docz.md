---
description: Menu > gestão de usuários > Usuários > NOVO ou ✏️ > aba Permissões
hidden: true
---

# Permissões do Usuário no Sistema DocZ

Cada permissão define as funcionalidades e ações que o usuário pode executar dentro do sistema. Esta tabela tem como objetivo servir de **referência rápida e prática**, auxiliando na **compreensão de cada permissão** disponível e no **ajuste seguro dos perfis de acesso**.

<mark style="color:red;">A habilitação de uma permissão não amplia automaticamente o acesso a clientes, projetos, pastas ou objetos. Considere também o tipo de usuário, as regras atribuídas ao projeto, os parâmetros do cliente e do projeto e as demais condições aplicáveis à ação. As permissões de usuário e as regras de projeto são controles distintos.</mark>

<figure><img src="../../../.gitbook/assets/image (3) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
<mark style="color:red;">**Antes de solicitar ou alterar uma permissão**</mark>

<mark style="color:red;">Uma permissão indica quais ações o perfil pode executar. Para que a ação funcione, pode ser necessário também ter acesso ao cliente, projeto, pasta e objeto, bem como atender às configurações e à situação do registro.</mark>
{% endhint %}

<details>

<summary>[novo] Por que dois usuários com a mesma permissão veem opções diferentes?</summary>

<mark style="color:red;">Os vínculos de cliente, projeto e pasta, as regras de projeto e o tipo de usuário podem ser diferentes. Por exemplo, Avaliar Lotes não permite avaliar objetos de uma pasta à qual o usuário não tem acesso. Confira o escopo antes de solicitar novas permissões.</mark>

</details>

<details>

<summary>[novo] Tenho permissão, mas o botão está indisponível. O que conferir?</summary>

<mark style="color:red;">Verifique se o cliente ou projeto habilitou o parâmetro exigido, o tipo do objeto, seu status ou etapa e se a ação é aplicável à situação atual. Por exemplo, a inclusão em empréstimo após abertura depende de O.S. aberta ou em atendimento, objeto arquivado e autorização do cliente.</mark>

</details>

<details>

<summary>[novo] A configuração de um projeto concede acesso aos demais?</summary>

<mark style="color:red;">Não. A regra Gerenciar é concedida por projeto e não substitui uma permissão de usuário. Ao solicitar acesso, informe ao responsável o cliente, o projeto e a funcionalidade necessária. Para Storage, após receber a permissão, entre novamente no sistema.</mark>

</details>

## Permissões no sistema DocZ

Cada permissão define as funcionalidades e ações que o usuário pode executar dentro do sistema. Esta tabela tem como objetivo servir de **referência rápida e prática**, auxiliando na **compreensão de cada permissão** disponível e no **ajuste seguro dos perfis de acesso**.

**Administração**

<details>

<summary>Administrador</summary>

Concede acesso irrestrito ao sistema, permitindo visualizar, cadastrar, editar, excluir e configurar todas as funcionalidades e informações.

{% hint style="warning" %}
Apenas usuários com essa permissão podem atribuí-la a outros usuários.
{% endhint %}

<figure><img src="../../../.gitbook/assets/image (615).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">Em Dados do Repositório (Storage), Administradores internos (tipo Usuário SOS) possuem acesso global, inclusive à opção Todos os clientes, à aba Storage por Cliente, às ações ATUALIZAR VALOR DO GB e CONFIGURAÇÕES e aos relatórios de Storage gerados por outros usuários. Administradores do tipo Usuário Cliente dependem da permissão Emitir Relatórios de Storage e permanecem restritos ao próprio cliente e aos projetos permitidos, sem acesso administrativo global ao Storage.</mark>

<mark style="color:red;">O Administrador também pode acessar o Dashboard e as configurações do Sentinela. O Dashboard Indexação por IA é restrito a usuários do tipo Usuário SOS autorizados, conforme o escopo de cliente e projetos aplicável.</mark>

</details>

<details>

<summary>Administrar usuários</summary>

Com essa permissão habilitada, o usuário terá acesso à funcionalidade **`Gestão de usuários`** no menu lateral.

<figure><img src="../../../.gitbook/assets/image (614).png" alt=""><figcaption></figcaption></figure>

A partir dessa tela, é possível:

* Criar novos usuários;
* Editar perfis existentes;
* Atribuir usuários a grupos.

<mark style="color:red;">A criação e edição de usuários e as alterações nas abas Dados, Permissões, Grupos e Projetos passaram a contar com registros administrativos ampliados na Trilha de Auditoria. A ação de edição da aba Permissões registra quais permissões foram adicionadas ou removidas, com identificação do responsável e data/hora. Geração de nova senha é registrada como evento, sem armazenar senha ou códigos de autenticação no log.</mark>

</details>

<details>

<summary>Gerenciar projetos usuários</summary>

Com a permissão **"Gerenciar Projetos Usuários"**, é possível atribuir permissão de acesso a projetos para usuários específicos, através da aba **"Projetos"**.

➡️ **Para atribuir um projeto:**

1. Acesse o menu e localize a opção **Gestão de Usuários**.
2. Clique em **Usuários**.
3. Na lista, selecione o usuário desejado e clique no ícone de **lápis** para editar.
4. Na pop-up que será exibida, acesse a aba **"Projetos"**.
5. Selecione o projeto desejado e clique no ícone **"+"**.
6. Clique em **Salvar** para confirmar.

<figure><img src="../../../.gitbook/assets/image (612).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (613).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">As alterações de vínculo com projetos são registradas na Trilha de Auditoria, incluindo projetos adicionados ou removidos e prazos alterados. A concessão de acesso a um projeto não equivale, por si só, à regra Gerenciar desse projeto; verifique as Regras do Projeto para definir a autorização de configuração.</mark>

</details>

<details>

<summary>Pode gerenciar projetos dos clientes</summary>

Essa permissão permite ao usuário acessar configurações administrativas dos projetos dos clientes diretamente na interface do sistema.

**O que essa permissão habilita:**

Na tela **Projetos**, ao selecionar um projeto na grade da esquerda, será exibido à direita um painel com os detalhes e botões de gerenciamento do projeto, incluindo:

* ⚙️ **SLA e Regras** do projeto
* 👥 **Permissões de acesso**
* 📝 **Edição das informações do projeto**

**Onde encontrar:**

1. Vá até o menu lateral e clique em **Projetos**.
2. Na tela exibida, selecione um projeto na lista à esquerda.
3. Na grade da direita, aparecerão os botões de gerenciamento no canto superior direito da seção de detalhes (ícones destacados na imagem abaixo).

<mark style="color:red;">O acesso à edição das configurações do projeto é destinado ao Administrador ou ao usuário com a permissão Pode Gerenciar Projetos dos Clientes, respeitando o projeto autorizado e a regra Gerenciar atribuída no próprio projeto.</mark>

Essa funcionalidade é essencial para administradores e gestores de projeto que precisam configurar ou revisar os parâmetros de funcionamento de cada projeto.

<figure><img src="../../../.gitbook/assets/image (611).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">Para usuários não administradores, a regra Gerenciar, disponível em Projetos > Regras do Projeto, deve ser concedida individualmente ao usuário ou grupo no projeto correspondente. Essa regra permite visualizar e editar parâmetros, acessar Campos e criar ou editar campos e formulários (Forms) apenas nos projetos autorizados. A autorização de um projeto não é transferida a outro. Sem a regra, as ações de criação e edição dessas configurações não são disponibilizadas.</mark>

<mark style="color:red;">A regra Gerenciar não é uma nova permissão global de usuário e não concede, por si só, autorização para alteração de objetos em lote ou gerenciamento de Domínios.</mark>

<mark style="color:red;">A interface de Configurações do Projeto foi reorganizada: os parâmetros estão distribuídos em abas e subabas, incluindo dados do projeto, solicitações, notificações, pesquisa/visualização, digitalização/assinatura, permissões e metadados. Use a ação Editar (ícone de lápis) e a pesquisa de parâmetros para localizar a configuração. A imagem de referência acima pode apresentar a disposição anterior.</mark>

{% hint style="info" %}
<mark style="color:red;">**Quando a edição não aparece**</mark>

<mark style="color:red;">Confira a regra Gerenciar no projeto selecionado. Conceder acesso ao projeto não é suficiente para editar seus parâmetros. A regra não concede acesso a outros projetos nem autorização para gerenciar Domínios.</mark>
{% endhint %}

</details>

<details>

<summary>Gerenciar clientes</summary>

Essa permissão concede **acesso total às funcionalidades de cadastro e gerenciamento de clientes e contratos** no sistema Docz.

Ao habilitá-la, será exibida no menu lateral a opção **Gestão de Clientes**, que permite:

* Consultar e editar dados de clientes;
* Cadastrar novos clientes;
* Gerenciar contratos vinculados a cada cliente.

<figure><img src="../../../.gitbook/assets/image (610).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">Na configuração do cliente, o parâmetro Permitir Inclusão de Objetos em O.S Após Abertura também se aplica à modalidade Empréstimo, além de Digitalização. Verifique o parâmetro em Gestão de Clientes > cliente selecionado > Configurações Gerais. A configuração do cliente não substitui as permissões Guarda ou Realizar Solicitação exigidas para a operação de inclusão.</mark>

</details>

<details>

<summary>Visualizar clientes</summary>

Essa permissão está vinculada à permissão **Gerenciar Clientes**.

Mesmo que o usuário tenha acesso às telas de gestão de clientes, **sem essa permissão habilitada, ele não conseguirá visualizar os clientes cadastrados na base de dados**.

Portanto, é necessário habilitar **Visualizar Clientes** para que o sistema exiba os registros existentes e permita a navegação adequada nas informações.

<figure><img src="../../../.gitbook/assets/image (609).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Visualizar Dados Ocultados pela LGPD</summary>

Usuários com esta permissão habilitada podem visualizar campos sensíveis (metadados) que estão protegidos por regras de privacidade conforme a Lei Geral de Proteção de Dados (LGPD).

Essa permissão é restrita e deve ser concedida apenas a perfis autorizados, em conformidade com as diretrizes de tratamento de dados pessoais da organização.

📌 **Como marcar um campo como “Sensível”**:\
Caminho: **Pesquisar > Campos > É um dado Pessoal / É um dado Sensível**

<figure><img src="../../../.gitbook/assets/image (607).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (608).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Visualizar Painel</summary>

Usuários com esta permissão habilitada têm acesso ao **Painel Inicial** do sistema, onde são exibidas estatísticas, indicadores e gráficos relacionados às atividades e dados do repositório documental.

Ao habilitar essa permissão, a opção **Painel** será exibida no menu lateral do sistema.

<figure><img src="../../../.gitbook/assets/image (606).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">O Painel apresenta a data e hora da última atualização dos indicadores consolidados. O usuário autorizado pode acionar Atualizar para solicitar o processamento completo, mediante confirmação da operação. A atualização pode levar algum tempo e não altera o escopo de acesso do usuário.</mark>

</details>

**Gestão**

<details>

<summary>Alterar documentos em lote</summary>

Com essa permissão habilitada, o usuário poderá editar, excluir ou adicionar metadados em até 500 documentos simultaneamente.

<figure><img src="../../../.gitbook/assets/image (604).png" alt=""><figcaption></figcaption></figure>

Para acessar a funcionalidade:\
**Pesquisar > Grade de Pesquisa > selecionar os documentos na checkbox >** ![](<../../../.gitbook/assets/image (605).png>) **> Alterar Metadados**

Ao selecionar essa opção, será exibida uma lista com as ações disponíveis para alteração em lote, permitindo otimizar a gestão documental em massa.

</details>

<details>

<summary>Excluir documentos</summary>

Essa permissão permite que o usuário realize a **exclusão lógica** de documentos do ambiente ativo do sistema, ou seja, eles deixam de ser exibidos na visualização padrão, mas permanecem armazenados na base de dados para eventual recuperação.

**Como utilizar:**

1. Acesse a aba **Pesquisa**;
2. Realize a busca pelo objeto desejado;
3. Selecione os documentos por meio do checkbox na grade de resultados;
4. Clique no ícone da lixeira, exibido na parte superior da grade;
5. A exclusão será confirmada e os documentos serão ocultados da visualização padrão.

<figure><img src="../../../.gitbook/assets/image (602).png" alt=""><figcaption></figcaption></figure>

{% hint style="danger" %}
**Reversão da exclusão (exclusiva para usuários administradores):**

1. Marque a opção **"Visualizar Documentos Excluídos"** no formulário de pesquisa;
2. Os documentos reaparecerão para consulta e poderão ser reativados conforme necessário.

<img src="../../../.gitbook/assets/image (603).png" alt="" data-size="original">
{% endhint %}

<mark style="color:red;">A versão de 15/12/2026 corrigiu a apresentação de documentos excluídos na pesquisa da pasta Documentos. A consulta e a recuperação permanecem condicionadas às autorizações próprias de visualização de excluídos; a exclusão lógica não é equivalente à exclusão definitiva.</mark>

</details>

<details>

<summary>Aprovar Transferência</summary>

Permite acessar e executar as ações relacionadas à funcionalidade de **Avaliação em Lote**.

Usuários com essa permissão podem analisar documentos submetidos ao fluxo de avaliação, aprovar ou reprovar registros e controlar a liberação dos documentos para composição de lotes, conforme as regras definidas no projeto.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../pesquisar/avaliacao.md)
{% endhint %}

<mark style="color:red;">A avaliação em lote passou a respeitar as permissões de acesso às pastas do projeto. A coluna Pasta identifica a pasta do objeto. A permissão de aprovação não concede acesso a objetos de pastas que o usuário não esteja autorizado a consultar.</mark>

</details>

<details>

<summary>Desfazer relacionamentos</summary>

O usuário podera acessar a aba de relacionamentos em detalhes do objeto, Permite remover vínculos ou associações entre documentos.

Para descobrir o passo a passo, [acesse aqui.](../../pesquisar/como-pesquisar-objetos/view-object/aba-relacionamentos.md)

</details>

<details>

<summary>Indexador</summary>

Usuários com a permissão **Indexador** têm acesso à **edição de metadados** dos arquivos dentro do sistema Docz.

➡️ Para editar os metadados:

1. Acesse a **aba Detalhes do Objeto**.
2. Faça as alterações desejadas.
3. Clique no ícone de ![](<../../../.gitbook/assets/image (600).png>) **disquete** para **salvar**.

🔎 Para saber como acessar essa funcionalidade, [clique aqui e confira o passo a passo completo](../../pesquisar/como-pesquisar-objetos/view-object/aba-detalhes.md).

<figure><img src="../../../.gitbook/assets/image (601).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">Quando o formulário de indexação estiver configurado para preenchimento automático de campo conforme a localização, o sistema pode recuperar o valor correspondente da caixa ao informar seu código e preencher o campo do documento. A configuração do formulário permanece uma atribuição própria dos usuários autorizados a criar e editar formulários.</mark>

<mark style="color:red;">Ao editar documentos finalizados, respeite as regras do projeto, como Alteração de Objetos somente pelo Autor e Exigir Justificativa ao Alterar um Objeto, quando habilitadas. A justificativa deve ser salva e vinculada à versão correspondente. O histórico de Versões do objeto passou a exibir também o metadado Etapa Documental.</mark>

</details>

<details>

<summary>Criar formulários dos projetos</summary>

Esta permissão permite ao usuário configurar os formulários utilizados na etapa de **indexação de documentos** dentro de um projeto.

**Acesso ao recurso:**

1. No menu lateral, clique em **Projetos**.
2. Na grade da esquerda, selecione o projeto desejado clicando em ![](<../../../.gitbook/assets/image (598).png>).
3. Depois na grade da direita, canto inferior direito da tela, clique no botão **"Formulários".**

**Tela de configuração:**

Ao clicar em "Formulários", você será direcionado para a tela de **configuração dos campos de metadados** do formulário. Nessa tela é possível:

* Definir o tipo de formulário (ex: Indexação).
* Escolher a pasta de destino.
* Configurar etapas e status do objeto.
* Habilitar campos como: obrigatório, campo fixo, valor padrão, duplo check, OCR, entre outros.
* Adicionar e personalizar os campos que a equipe de operação deve preencher durante a indexação.

<figure><img src="../../../.gitbook/assets/image (599).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">Na configuração de campos de formulário de indexação, é possível definir o preenchimento automático conforme a localização, recuperando o valor do campo correspondente da caixa para o documento quando o parâmetro estiver habilitado. Exemplo: o campo Origem da caixa pode ser utilizado para preencher a Origem do documento ao informar o código da caixa.</mark>

<mark style="color:red;">A manutenção de Campos e Forms passou a considerar a regra Gerenciar no projeto correspondente. A criação e edição devem permanecer restritas aos projetos em que o usuário possui autorização, sem ampliar o acesso a outros projetos.</mark>

</details>

<details>

<summary>Gerenciar gestão documental</summary>

Essa permissão habilita o acesso completo à área de **Gestão Documental** dentro do sistema.

**O que essa permissão habilita:**

Ao ativar essa permissão, a opção **"Gestão Documental"** aparecerá no menu lateral, juntamente com as funcionalidades vinculadas à administração dos ciclos de vida dos documentos.

**Principais funcionalidades disponíveis:**

* 📋 Cadastro e edição da Tabela de Temporalidade Documental;
* 🔄 Gerenciamento de status documentais;
* 🏷️ Indexação e reclassificação de documentos;
* 🖨️ Gerenciamento de digitalizações;
* ⚙️ Configuração de parâmetros e fluxos ligados à gestão documental.

<figure><img src="../../../.gitbook/assets/image (597).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">Configurações do Módulo Sentinela: permite acessar a configuração das esteiras monitoradas de documentos e caixas por cliente e projeto, habilitar etapas e status, definir o tempo máximo sem avanço e configurar as situações gerenciais. O acesso é previsto para Administrador ou Gerenciar Gestão Documental.</mark>

<mark style="color:red;">Dashboard do Sentinela: permite consultar as cinco abas Posições Monitoradas, Transições Registradas, Sem Movimentação, Gargalos e Impedimentos e Histórico Detalhado, aplicando filtros, detalhando indicadores e utilizando as ações de exportação disponibilizadas. A abertura de objetos e a consulta ou manutenção de configurações dependem das permissões correspondentes. Os acessos e consultas são registrados em auditoria.</mark>

<mark style="color:red;">Configuração de etapas e status: permite consultar e gerenciar as configurações de fluxo nos escopos Cliente e Projeto, limitado ao cliente logado e respectivos projetos. As nomenclaturas devem ser selecionadas a partir dos Domínios existentes, e a opção Passagem Obrigatória define as posições que deverão integrar o fluxo. A configuração não significa que todos os mecanismos de movimentação já executem a validação; sua aplicação operacional depende das respectivas entregas.</mark>

<mark style="color:red;">Dashboard Indexação por IA: Administrador ou Gerenciar Gestão Documental, exclusivamente para usuários do tipo Usuário SOS, permite acessar as abas Por Usuário e Campos Ausentes. Os dados e filtros respeitam o cliente e os projetos autorizados. A análise de validações por usuário não constitui uma avaliação individual de desempenho.</mark>

{% hint style="info" %}
<mark style="color:red;">**Atenção ao tipo de usuário**</mark>

<mark style="color:red;">O Dashboard Indexação por IA é restrito ao tipo Usuário SOS, mesmo quando o usuário cliente possui Gerenciar Gestão Documental. O Sentinela depende do cliente, projeto e esteira configurados; abrir o objeto exige acesso àquele registro.</mark>
{% endhint %}

</details>

<details>

<summary>Visualizar digitalização</summary>

Essa permissão permite que o usuário **visualize imagens digitalizadas** armazenadas no sistema Docz.

**Como visualizar os arquivos:**

1. Acesse a aba **Pesquisa**;
2. Realize a busca pelo documento desejado;
3. Nos resultados, clique no ícone de **abrir** do documento;
4. Dentro da visualização dos detalhes, localize a aba de **Arquivos**.

> ℹ️ **Precisa de ajuda para acessar os detalhes do documento?**\
> [Clique aqui para visualizar o passo a passo completo.](../../pesquisar/como-pesquisar-objetos/view-object/aba-arquivos/)

<mark style="color:red;">Na aba Arquivos da View Object, a permissão também contempla a ação Exportar para Excel, que gera uma listagem dos metadados dos arquivos vinculados a um documento ou caixa, respeitando o acesso à visualização de arquivos. O arquivo é processado em segundo plano e disponibilizado na Central de Downloads, com aviso por e-mail após a conclusão. A exportação de metadados não equivale ao download dos arquivos digitais.</mark>

{% hint style="info" %}
<mark style="color:red;">**Exportar informações não é baixar arquivos**</mark>

<mark style="color:red;">Exportar para Excel gera uma planilha com os metadados dos arquivos vinculados ao objeto. Para baixar os arquivos digitais, é necessária a autorização de download correspondente.</mark>
{% endhint %}

</details>

<details>

<summary>Realizar upload</summary>

Ao habilitar esta permissão, o usuário será capaz de carregar documentos para dentro do Docz.

No módulo **Pesquisar**, após localizar o objeto desejado, acesse a tela de detalhes do documento. Lá, você encontrará a aba **Adicionar**, onde poderá realizar o upload dos arquivos.

Para saber como fazer o carregamento de arquivos, [**acesse aqui o passo a passo**](../../pesquisar/como-pesquisar-objetos/view-object/aba-adicionar.md)**.**

</details>

<details>

<summary>Indexar arquivos</summary>

Permite editar os metadados dos arquivos vinculados a um objeto.

<img src="https://manualsosdocs.gitbook.io/adm-docz/~gitbook/image?url=https%3A%2F%2F2165951091-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FH2zBMzYHjbRsfnTeRGr3%252Fuploads%252F73BGehoADfHWm7EzH7sj%252Fimage.png%3Falt%3Dmedia%26token%3D308a6e0a-c2bf-4fe7-98fc-3fecf66fc2ff&#x26;width=768&#x26;dpr=3&#x26;quality=100&#x26;sign=49a3d39f&#x26;sv=2" alt="" height="442" width="547">

**Como utilizar**

1. Localize o objeto (caixa ou documento) por meio da pesquisa.
2. Abra a [**View Object**](../../pesquisar/como-pesquisar-objetos/view-object/) do objeto desejado.
3. Acesse a [**aba Arquivos**](../../pesquisar/como-pesquisar-objetos/view-object/aba-arquivos/).
4. Localize o arquivo que deseja alterar e clique no ícone **Editar Metadados** ![](<../../../.gitbook/assets/image (620).png>).\
   ![](<../../../.gitbook/assets/image (621).png>)
5.  Realize as alterações necessárias e salve ( ![](<../../../.gitbook/assets/image (619).png>) ) as modificações.

    ![](https://manualsosdocs.gitbook.io/adm-docz/~gitbook/image?url=https%3A%2F%2F2165951091-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FH2zBMzYHjbRsfnTeRGr3%252Fuploads%252FYr8MeojaVfscbOAMpYBq%252Fimage.png%3Falt%3Dmedia%26token%3D475d827e-7af9-4fef-9212-bd114f0a4a84\&width=768\&dpr=3\&quality=100\&sign=5b4304ac\&sv=2)

</details>

<details>

<summary>Comentar arquivos</summary>

Usuários com esta permissão habilitada podem adicionar comentários ou anotações em documentos, promovendo a colaboração entre equipes.

Para realizar essa ação, vá até a aba **Pesquisar**, selecione o documento desejado e clique em **abrir Documento**. Em seguida, acesse a aba **Comentários** para inserir suas observações.

Para saber mais sobre como utilizar essa funcionalidade, [acesse aqui o passo a passo](../../pesquisar/como-pesquisar-objetos/view-object/aba-comentarios.md).

</details>

<details>

<summary>Excluir arquivos</summary>

Usuários com esta permissão habilitada podem remover arquivos (como fotos de Documento de Conteúdo — DC — ou de caixas físicas/Box 20kg) que foram adicionados dentro de um objeto.

Para realizar essa ação, acesse o objeto desejado, clique em **abrir documento** e, na aba **Arquivos**, selecione o item que deseja remover. Em seguida, clique no ícone ![](<../../../.gitbook/assets/image (594).png>) para excluir da visualização.

Para saber como acessar a aba de arquivos, [clique aqui](../../pesquisar/como-pesquisar-objetos/view-object/).

{% hint style="danger" %}
Importante: essa ação é registrada no sistema com captura de log para fins de auditoria e rastreabilidade.
{% endhint %}

</details>

<details>

<summary>Realizar download</summary>

Usuários com esta permissão habilitada podem realizar o **download de arquivos** diretamente do sistema.

Para isso:

1. Acesse a aba **Pesquisar**;
2. Na grade de resultados exibida na parte inferior da tela, selecione os itens desejados marcando os **checkboxes**;
3. Clique no ícone ![](<../../../.gitbook/assets/image (592).png>);
4. <mark style="color:red;">Ao acionar Download em Lote, selecione uma das modalidades de exportação. O sistema gerará um arquivo ZIP contendo os arquivos autorizados dos documentos selecionados.</mark>

<figure><img src="../../../.gitbook/assets/image (593).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">Exportação Completa: mantém a organização em uma pasta por documento (DC), contendo os respectivos arquivos.</mark>

<mark style="color:red;">Exportação Direta: reúne os arquivos na raiz do ZIP, sem pastas individuais por documento. Cada nome recebe o Identificador SOS do DC como prefixo, preservando o nome e a extensão do arquivo para identificação da origem. Escolha somente uma modalidade; a autorização de download permanece necessária.</mark>

</details>

<details>

<summary>Excluir caixas</summary>

Usuários com esta permissão habilitada podem excluir **caixas que estejam vazias** e com o status **"Não Implantado"** no sistema.

Para realizar a exclusão:

1. Acesse a aba **Pesquisar**;
2. Na grade de resultados exibida na parte inferior da tela, selecione as caixas desejadas marcando os **checkboxes**;
3. Clique no ícone de ![](<../../../.gitbook/assets/image (590).png>).

{% hint style="danger" %}
Apenas caixas **vazias** e com status **"Não Implantado"** poderão ser removidas.
{% endhint %}

<figure><img src="../../../.gitbook/assets/image (591).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Versionar Arquivo</summary>

Permite utilizar a funcionalidade **Substituir Arquivo**, disponível na tela **View Object > Aba Arquivos > Ações do Arquivo >** ![](<../../../.gitbook/assets/image (588).png>)

<figure><img src="../../../.gitbook/assets/image (589).png" alt=""><figcaption></figcaption></figure>

Ao substituir um arquivo, o sistema cria uma nova versão do documento, preservando o histórico de alterações e garantindo a rastreabilidade das versões anteriores.

Essa permissão é necessária para usuários que precisam atualizar arquivos já armazenados no sistema sem perder o histórico de versionamento.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../pesquisar/como-pesquisar-objetos/view-object/aba-arquivos/#acoes-disponiveis)
{% endhint %}

<mark style="color:red;">A funcionalidade de versionamento de arquivos é distinta do histórico de versões dos metadados do objeto. A visualização ou restauração de versões de um objeto continua condicionada à configuração e às autorizações correspondentes; o metadado Etapa Documental passou a ser apresentado no histórico do objeto.</mark>

</details>

<details>

<summary>Arquivar/desarquivar documentos</summary>

Permite movimentar um ou mais documentos para um novo status (arquivar ou desarquivar).

**Como acessar:**

No menu lateral, acesse **Gestão de guarda** > **Gerenciar Arquivamento**, informe o código do DC ou CB.

<mark style="color:$info;">Também disponível no aplicativo.</mark>

<figure><img src="../../../.gitbook/assets/image (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Monitorar prazo de guarda</summary>

Usuários com esta permissão habilitada podem acessar a funcionalidade de monitoramento dos prazos de guarda dos documentos, permitindo identificar registros com prazo de destinação próximo do vencimento ou já vencidos.

Para utilizar a funcionalidade:

* Acesse o menu correspondente ao Monitoramento de Prazo de Guarda;
* Utilize os filtros disponíveis para localizar documentos por projeto, classificação, período ou situação do prazo;
* Consulte os documentos identificados como próximos do vencimento ou vencidos;
* Analise as informações apresentadas e adote as providências necessárias conforme a política de gestão documental da organização.

A funcionalidade utiliza os cálculos automáticos de temporalidade configurados no sistema para identificar documentos que exigem atenção quanto à sua destinação final.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../gestao-documental/controle-de-prazos-e-destinacoes.md)
{% endhint %}

</details>

<details>

<summary>Avaliar lotes</summary>

Essa permissão permite que o usuário acesse e utilize a funcionalidade **Avaliação** para revisar e validar lotes de documentos ou caixas no sistema.

**Como utilizar:**

1. Acesse o menu **Pesquisar**;
2. Clique no ícone (**Avaliação)** na barra de ações (conforme imagem de referência);
3. Será aberta a tela de avaliação, onde o usuário poderá verificar as informações dos lotes e confirmar sua conformidade.

{% hint style="info" icon="link-horizontal" %}
[Acesse aqui o passo a passo completo.](../../pesquisar/avaliacao.md)
{% endhint %}

<figure><img src="../../../.gitbook/assets/image (31).png" alt=""><figcaption></figcaption></figure>

Essa funcionalidade é utilizada para controle de qualidade e verificação dos dados cadastrados antes de sua aprovação.

<mark style="color:red;">A avaliação em lote passou a considerar as permissões de acesso por pasta. A coluna Pasta identifica a pasta associada a cada objeto. Caso um objeto não esteja disponível, confira a autorização concedida à pasta correspondente; esta permissão não substitui as regras de acesso da pasta.</mark>

</details>

<details>

<summary>Configurar espelho personalizado</summary>

Permite criar e gerenciar espelhos personalizados para exibição de informações nas identificações de objetos (caixas).

Os espelhos definem quais campos serão exibidos ao usuário, permitindo personalizar a visualização dos resultados de acordo com a necessidade operacional de cada projeto.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../projetos/espelho-de-caixa.md)
{% endhint %}

<mark style="color:red;">A configuração individual dos campos do espelho é disponibilizada ao Administrador ou ao usuário com a permissão Configurar Espelho Personalizado. O ícone de engrenagem, exibido ao lado do campo selecionado, abre o modal Configuração do Campo para personalização de exibição e formatação. Confira a pré-visualização antes de salvar as alterações.</mark>

</details>

**Assinaturas**

<details>

<summary>Realizar assinatura em arquivos</summary>

Usuários com esta permissão habilitada podem assinar digitalmente documentos, garantindo sua validação e autenticidade. <mark style="color:red;">As modalidades de assinatura disponíveis dependem das permissões específicas concedidas. Na confirmação da assinatura com certificado, a interface utiliza a nomenclatura Certificado do usuário.</mark>

Para realizar a assinatura:

1. Acesse a aba **Pesquisar**;
2. Selecione o item desejado e clique em abrir;
3. Vá até a aba **Arquivos**;
4. Selecione o arquivo a ser assinado e clique no ícone (assinar com certificado digital).

Para descobrir como realizar todo o processo, acesse o passo a passo disponível para ver os detalhes e a assinatura de documentos [**aqui**](../../pesquisar/como-pesquisar-objetos/view-object/aba-arquivos/assinatura-de-documentos/).

</details>

<details>

<summary>Realizar chancela no arquivo</summary>

Usuários com esta permissão habilitada podem aplicar **Chancela** digitalmente aos documentos, garantindo sua validação e autenticidade.

Para aplicar a chancela:

1. Acesse a aba **Pesquisar**;
2. Selecione o item desejado e clique em abrir;
3. Vá até a aba **Arquivos**;
4. Selecione o arquivo a ser chancela e clique no ícone .

Para descobrir como realizar todo o processo, acesse o passo a passo disponível para ver os detalhes da aplicação de chancela [**aqui**](../../pesquisar/como-pesquisar-objetos/view-object/aba-arquivos/assinatura-de-documentos/).

</details>

<details>

<summary>Realizar chancela em documentos em lote</summary>

Usuários com esta permissão habilitada podem aplicar **chancela digital** em múltiplos documentos simultaneamente, garantindo a validação e autenticidade em lote.

Para aplicar a chancela em lote:

1. Acesse a aba **Pesquisar**;
2. Selecione os documentos desejados;
3. Clique na opção para aplicar **Chancela em lote**;
4. Confirme a operação para validar os documentos em grupo.

Para descobrir como realizar todo o processo, acesse o passo a passo disponível para aplicação de chancela em lote [**aqui**](../../pesquisar/como-pesquisar-objetos/view-object/aba-arquivos/assinatura-de-documentos/).

</details>

<details>

<summary>Realizar assinatura com certificado de usuário em lote</summary>

Usuários com esta permissão habilitada podem assinar digitalmente múltiplos documentos simultaneamente usando seu **Certificado Pessoal**, garantindo a validade e autenticidade em lote.

Para realizar a assinatura em lote:

1. Acesse a aba **Pesquisar**;
2. Selecione os documentos desejados;
3. Clique na opção para **Assinar com certificado pessoal em lote**;
4. Insira a senha do certificado digital.

Para descobrir como realizar todo o processo, acesse o passo a passo disponível para assinatura em lote [**aqui**](../../pesquisar/como-pesquisar-objetos/view-object/aba-arquivos/assinatura-de-documentos/).

</details>

<details>

<summary>Realizar Assinatura com certificado de usuário em arquivos</summary>

<mark style="color:red;">Usuários com esta permissão habilitada podem assinar digitalmente arquivos utilizando o Certificado do usuário. A mensagem de confirmação da assinatura apresenta essa nomenclatura; a senha do certificado continua sendo informada conforme o fluxo de assinatura.</mark>

Para realizar a assinatura:

1. Acesse a aba **Pesquisar**;
2. Selecione o item desejado e acesse seus **Detalhes**;
3. Vá até a aba **Arquivos**;
4. Selecione o arquivo a ser assinado e clique no ícone **Assinar com certificado digital**.
5. Insira a senha do certificado digital.

Para descobrir como realizar todo o processo, acesse o passo a passo disponível para ver os detalhes e a assinatura de documentos [**aqui**](../../pesquisar/como-pesquisar-objetos/view-object/aba-arquivos/assinatura-de-documentos/).

</details>

**Operações**

<details>

<summary>Emitir relatórios</summary>

Essa permissão concede ao usuário acesso completo à funcionalidade de relatórios no sistema.

**O que essa permissão habilita:**

Ao ser ativada, o item **Relatórios** será exibido no menu lateral do sistema, permitindo que o usuário:

* 📁 Acesse **Relatórios Padrões**;
* ✏️ Crie e visualize **Relatórios Personalizados**;
* 📥 Acesse a **Central de Downloads** para acompanhar os relatórios exportados em segundo plano.

<mark style="color:red;">O relatório analítico de arquivos teve a identificação das abas do Excel atualizada para os nomes das pastas do projeto. A geração observa as permissões Emitir Relatórios e Emitir Relatórios de Arquivos. O acesso ao Storage possui controle próprio: Emitir Relatórios de Storage não é concedida automaticamente pela permissão genérica de relatórios.</mark>

</details>

<details>

<summary>Emitir relatório de arquivos</summary>

Permite acessar a funcionalidade **Relatório de Projeto**, disponível em:

**Projeto > Pesquisar > Relatório de Projeto**

Por meio dessa funcionalidade, o usuário pode gerar relatórios contendo informações dos documentos e arquivos armazenados no projeto.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../pesquisar/relatorio-projeto.md)
{% endhint %}

<mark style="color:red;">No relatório analítico de arquivos, as abas do Excel passam a ser identificadas pelos nomes das pastas em vez dos identificadores. A mudança preserva o conteúdo do relatório e o escopo autorizado de projeto.</mark>

</details>

<details>

<summary>[novo] Emitir Relatórios de Storage</summary>

<mark style="color:red;">Permite acessar Dados do Repositório (Storage), consultar indicadores, filtros e a grade de armazenamento e configurar e emitir relatórios detalhados de Storage, exclusivamente para os clientes e projetos autorizados ao usuário. Esta é uma permissão específica da categoria Operações.</mark>

<mark style="color:red;">Acesso: usuários com a permissão habilitada consultam a aba Storage por Projeto, respeitando os vínculos concedidos. Administradores do tipo Usuário Cliente dependem desta permissão e permanecem limitados ao próprio cliente e seus projetos. A opção Todos os clientes, a aba Storage por Cliente e as ações ATUALIZAR VALOR DO GB e CONFIGURAÇÕES são exclusivas dos Administradores internos (Usuário SOS).</mark>

<mark style="color:red;">Como utilizar: acesse Dados do Repositório, selecione os filtros de cliente e projeto disponíveis, consulte os indicadores de Arquivos Ativos, Arquivos Versionados e Repositório Físico (HD), e utilize Configurar e Gerar Relatório para definir campos, filtros e agrupamentos. A atualização manual dos indicadores deve respeitar o recorte autorizado.</mark>

<mark style="color:red;">O relatório é processado em segundo plano, em XLSX, e disponibilizado na Central de Downloads. Quando forem selecionados campos em Posição Atual por Projeto, eles serão apresentados em uma aba específica do Excel. O sistema disponibiliza o relatório ao solicitante original; Administradores internos SOS podem visualizar e baixar também relatórios gerados por outros usuários.</mark>

<mark style="color:red;">A concessão desta permissão não amplia os vínculos com outros clientes ou projetos nem concede privilégios administrativos. Usuários sem autorização não visualizam o item de menu nem conseguem acessar a funcionalidade diretamente. Alterações na permissão são refletidas no menu após novo login.</mark>

{% hint style="info" %}
<mark style="color:red;">**Quando o menu ou o relatório não aparece**</mark>

<mark style="color:red;">Confira a autorização de Storage e os vínculos de cliente e projeto. Se a permissão foi concedida recentemente, faça novo login. A visão global e o acesso a relatórios de outros solicitantes são reservados ao administrador interno (Usuário SOS).</mark>
{% endhint %}

</details>

<details>

<summary>Visualizar relatórios padrão</summary>

Usuários com esta permissão habilitada têm acesso aos relatórios padrão do sistema Docz, podendo extrair os dados diretamente pela plataforma.

Para gerar um relatório padrão:

1. No menu lateral, acesse [**Relatórios > Relatório Padrão**](../../relatorios/relatorios-padrao.md);
2. Preencha os filtros e informações necessárias;
3. Selecione o formato desejado (XLSX ou CSV);
4. Clique em **Continuar**;
5. O download do relatório será feito automaticamente para o seu computador.

<mark style="color:red;">Quando o relatório estiver configurado para processamento em segundo plano, acompanhe sua disponibilização na Central de Downloads. Não confunda esta permissão com Emitir Relatórios de Storage, que possui autorização específica e limites próprios de consulta.</mark>

</details>

<details>

<summary>Visualizar Relatórios de Ações de Usuários</summary>

Permite acessar a funcionalidade **Relatórios de Ações de Usuários**, utilizada para consultar atividades executadas pelos usuários dentro do sistema.

Os relatórios possibilitam acompanhar operações relacionadas a:

* Geração de etiquetas;
* Processos de implantação;
* Indexação documental;
* Catalogação documental;
* Outras atividades registradas pelo sistema.

Essa funcionalidade auxilia no acompanhamento operacional, auditoria e rastreabilidade das ações realizadas pelos usuários.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../relatorios/relatorios-de-acoes-de-usuarios.md)
{% endhint %}

</details>

<details>

<summary>Compartilhar pacotes de difusão - DIP</summary>

Permite compartilhar documentos preservados por meio do **Pacote de Difusão (DIP)**.

O pacote DIP é um pacote de disseminação proveniente do Eternal, destinado ao acesso institucional, com garantia de autenticidade e integridade documental.

O compartilhamento disponibiliza um pacote contendo:

* PDF/A assinado digitalmente;
* Metadados do documento e de preservação;
* Hash de autenticação;
* Declaração de Integridade e Autenticidade;
* Relatório de conformidade.

Essa funcionalidade está disponível apenas para documentos marcados como **Documento Preservado** e quando o parâmetro do projeto **Compartilhar Pacotes de Preservação** estiver habilitado.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../pesquisar/como-pesquisar-objetos/resultados-da-pesquisa.md#compartilhamento-de-documentos)
{% endhint %}

</details>

<details>

<summary>Compartilhar pacotes de preservação - AIP</summary>

Permite compartilhar documentos preservados por meio do **Pacote de Preservação (AIP)**.

O pacote AIP fornece acesso ao conjunto completo de preservação digital armazenado no Eternal, sendo indicado para auditorias, demandas jurídicas, comprovação legal e interoperabilidade entre instituições.

O compartilhamento pode incluir:

* Pacote arquivístico completo (AIP);
* Metadados de preservação;
* Logs de acesso;
* Trilha de auditoria;
* Manifestos de integridade;
* Relatório de conformidade;
* Informações de cadeia de custódia digital.

Essa funcionalidade está disponível apenas para documentos marcados como **Documento Preservado** e quando o parâmetro do projeto **Compartilhar Pacotes de Preservação** estiver habilitado.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../pesquisar/como-pesquisar-objetos/resultados-da-pesquisa.md#compartilhamento-de-documentos)
{% endhint %}

</details>

<details>

<summary>Compartilhar arquivos</summary>

Essa permissão permite que o usuário compartilhe documentos diretamente pela grade de resultados da pesquisa.

**O que essa permissão habilita:**

Ao ser ativada, será exibido um ícone ![](<../../../.gitbook/assets/image (586).png>) na grade de resultados da pesquisa, permitindo o envio rápido de documentos para outros usuários via e-mail.

<figure><img src="../../../.gitbook/assets/image (587).png" alt=""><figcaption></figcaption></figure>

**Como utilizar:**

1. 🔍 Realize uma pesquisa e localize o objeto (documento) desejado;
2. ✅ Marque o(s) documento(s) desejado(s) utilizando o **checkbox**;
3. 📎 Clique no ícone de **compartilhamento** que aparecerá na parte superior da grade;
4. 💬 Uma janela (pop-up) será exibida para confirmar os itens selecionados;
5. ✉️ Clique em **Compartilhar Itens** e preencha o formulário com:
   * O **e-mail do destinatário**;
   * O **prazo de validade do link de acesso**;
   * Uma **observação opcional**, que será exibida no corpo do e-mail enviado;
6. ✅ Finalize clicando em **Compartilhar**.

**O que o destinatário recebe:**

O usuário indicado receberá um e-mail com um **link de acesso ao(s) arquivo(s)**, válido apenas pelo período definido. Após esse prazo, o link expira automaticamente por segurança.

Essa funcionalidade é ideal para envio controlado e seguro de documentos sem necessidade de baixar arquivos localmente.

</details>

<details>

<summary>Realizar solicitação de implantação</summary>

Permite acesso a aba de Solicitações > implantação, permite criar solicitações de implantação de caixas/documentos.

Para conferir o passo a passo de como solicitar a implantação, [acesse aqui](../../solicitacoes/solicitar-implantacao.md).

<figure><img src="../../../.gitbook/assets/image (585).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Visualizar solicitação</summary>

Com essa permissão habilitada, o usuário tem acesso ao menu **Solicitações**.

Essa funcionalidade permite:

* Visualizar todas as solicitações realizadas;
* Filtrar por período, status e prioridade;
* Acessar detalhes completos do pedido;
* Adicionar ocorrências e destinatários;
* Cancelar a solicitação, se necessário;
* Visualizar e baixar a Ordem de Serviço (O.S.) digital.

<figure><img src="../../../.gitbook/assets/image (584).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">Na consulta de O.S. de Empréstimo, o histórico passa a registrar a inclusão posterior de objetos, identificando o objeto adicionado, o responsável, a data/hora e o status da O.S. A visualização da solicitação, por si só, não autoriza adicionar objetos: a operação exige Guarda ou Realizar Solicitação, além das demais condições da modalidade.</mark>

</details>

<details>

<summary>Realizar solicitação</summary>

Com essa permissão habilitada, o usuário poderá criar solicitações no sistema, como pedidos de empréstimos, digitalizações, entre outros.

Na tela de pesquisa, será exibido o ícone do **carrinho** acima da grade de resultados, permitindo a seleção de documentos para compor a solicitação.

Para conferir o passo a passo de como realizar uma solicitação, [acesse aqui](../../pesquisar/como-fazer-solicitacoes-de-objeto.md).

<figure><img src="../../../.gitbook/assets/image (583).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">A permissão Realizar Solicitação, assim como Guarda, permite incluir objetos em uma O.S. de Empréstimo existente, quando o cliente estiver com o parâmetro Permitir Inclusão de Objetos em O.S Após Abertura habilitado e a O.S. estiver ABERTA ou EM ATENDIMENTO.</mark>

<mark style="color:red;">A inclusão deve ocorrer em Itens da O.S > Adicionar Objeto. O objeto precisa estar cadastrado, com status ARQUIVADO e não vinculado à mesma O.S. A inclusão atualiza os itens sem alterar automaticamente o status ou o número da solicitação e gera registro no histórico.</mark>

{% hint style="info" %}
<mark style="color:red;">**Condições da inclusão em O.S. de empréstimo**</mark>

<mark style="color:red;">O cliente deve permitir inclusão após abertura, a solicitação deve estar ABERTA ou EM ATENDIMENTO e o objeto deve estar ARQUIVADO, sem duplicidade na O.S. Habilitar a permissão sozinha não torna a ação disponível.</mark>
{% endhint %}

</details>

**Guarda**

<details>

<summary>Guarda</summary>

Essa permissão concede acesso total às funcionalidades relacionadas ao **armazenamento físico e controle da guarda de documentos e caixas** dentro do sistema.

**O que essa permissão habilita:**

Ao ativar essa permissão, o usuário poderá realizar **atividades operacionais e estratégicas ligadas ao controle de guarda física**, incluindo o uso intensivo do painel de Ordens de Serviço (OS).

**Principais funcionalidades disponíveis:**

* 🗃️ **Cadastro, localização e movimentação de caixas/documentos físicos**;
* 🔎 **Pesquisas avançadas no acervo físico** (por número de caixa, código de barras, cliente, projeto, etc.);
* 📝 **Interação com o Painel de OS**, tanto para atendimento de demandas internas (projetos em execução) quanto externas (solicitações de clientes);
* 🔄 **Atualização do status de caixas/documentos conforme fluxo operacional**;
* 🧩 **Alimentação de projetos em andamento** com novas caixas, conforme planejamento de guarda.

<figure><img src="../../../.gitbook/assets/image (582).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">Além do atendimento de solicitações, a permissão Guarda permite incluir objetos em O.S. de Empréstimo já ABERTA ou EM ATENDIMENTO, desde que o cliente tenha habilitado o parâmetro Permitir Inclusão de Objetos em O.S Após Abertura. O objeto deve estar ARQUIVADO, não pode estar duplicado na mesma O.S. e a inclusão é registrada no histórico.</mark>

<mark style="color:red;">A especificação de rastreabilidade administrativa também prevê Administrador ou Guarda para acesso à Trilha de Auditoria, respeitadas as autorizações e o escopo de consulta. Os registros passaram a incluir alterações administrativas de permissões, grupos e projetos e tentativas de acesso não autorizado. Essa consulta não concede autorização para alterar as permissões de outros usuários.</mark>

</details>

<details>

<summary>Gerencia arquivamento</summary>

Funcionalidade destinada à **Operação/Guarda**, utilizada para **gerenciar o arquivamento de documentos nas caixas**.

Ao acessar o sistema, no **menu lateral**, será exibida a opção:\
**`Gestão de Guarda > Gerenciamento de Arquivamento`**

Ao clicar nesta opção, o usuário será direcionado para a **tela de arquivamento**, onde é possível:

* Distribuir caixas para arquivamento
* Atualizar automaticamente o status dos objetos no sistema durante a bipagem dos documentos

Essa funcionalidade garante maior controle, rastreabilidade e eficiência no processo de arquivamento físico.

<figure><img src="../../../.gitbook/assets/image (581).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Emitir O.S avulsa</summary>

Usuários com esta permissão habilitada podem **gerar uma Ordem de Serviço fora do fluxo padrão**, utilizada quando **um item (caixa ou documento) não é localizado via pesquisa no sistema**.

**Como utilizar:**

1. No menu lateral, acesse **Solicitações > Solicitar O.S. Avulsa**;
2. Preencha o **formulário** com as informações obrigatórias;
3. Após preencher todos os campos, clique em **Enviar Solicitação**.

A solicitação será processada para avaliação e resposta pela equipe responsável.

{% hint style="danger" %}
**Atenção**: Essa funcionalidade é exclusiva para uso do **Centro de Excelência – COE** do grupo **SOSDocs**.
{% endhint %}

<figure><img src="../../../.gitbook/assets/image (580).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Importar Objetos</summary>

Permite realizar a importação em massa de objetos documentais para o sistema, utilizando modelos e layouts previamente configurados.

Essa funcionalidade é normalmente utilizada em processos de migração de dados ou carga inicial de documentos.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../importacao/)
{% endhint %}

</details>

<details>

<summary>Emitir Ficha de Transporte de Documentos</summary>

Permite gerar a Ficha de Transporte de Documentos, utilizada para registrar formalmente a movimentação física de documentos entre unidades, áreas ou locais de guarda.

A ficha contém informações que garantem a rastreabilidade da transferência documental.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../solicitacoes/emitir-ficha-de-transporte.md)
{% endhint %}

</details>

<details>

<summary>Navegar por Fotolabel</summary>

Permite visualizar, em uma única tela, todas as **Fotolabels** vinculadas às caixas de um projeto, facilitando a consulta e o controle de qualidade dos documentos armazenados.

Com essa funcionalidade, o usuário pode navegar pela estrutura das caixas e verificar rapidamente as imagens das Fotolabels associadas, sem a necessidade de acessar cada caixa individualmente no repositório documental.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../pesquisar/como-pesquisar-objetos/mais-acoes-nas-pastas-do-repositorios.md#navegar-por-fotolabel)
{% endhint %}

</details>

<details>

<summary>Aprova reimpressão</summary>

Com essa permissão habilitada, o usuário passa a ter acesso à funcionalidade no menu: **`Gestão de Operações > Gerenciar Reimpressão`**.

[`Acesse aqui o passo a passo.`](../../gestao-de-operacoes/gerenciar-reimpressoes.md)

<figure><img src="../../../.gitbook/assets/image (579).png" alt=""><figcaption></figcaption></figure>

Essa funcionalidade permite visualizar e aprovar solicitações de impressão de etiquetas realizadas durante a operação — seja na fase de implantação ou em situações que demandem uma segunda impressão. A permissão oferece mais controle e rastreabilidade sobre o processo de rotulagem de documentos e caixas.

</details>

<details>

<summary>Gerenciar transportes</summary>

Permite criar, editar, acompanhar e finalizar operações de transporte documental.

A funcionalidade possibilita controlar a movimentação de documentos, caixas e ordens de serviço, registrando ocorrências e mantendo a rastreabilidade de todas as etapas do transporte.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../transporte/)
{% endhint %}

</details>

**Componentes e Integrações**

<mark style="color:$info;">**Aplicativo Android**</mark>

<details>

<summary>Acesso via aplicativo android</summary>

Com essa permissão habilitada, o usuário poderá utilizar o sistema por meio do **aplicativo oficial para dispositivos Android**.

Para acessar o app, vá até a **barra superior** do sistema, clique em **`Outros > Componentes`** e selecione **`Docz Android`**.

{% hint style="danger" %}
Essa funcionalidade é exclusiva para dispositivos com sistema operacional Android.
{% endhint %}

<figure><img src="../../../.gitbook/assets/image (578).png" alt=""><figcaption></figcaption></figure>

</details>

<mark style="color:$info;">**EtiPress**</mark>

<details>

<summary>Imprimir etiqueta de usuário</summary>

Permite gerar e imprimir etiquetas vinculadas ao usuário autenticado para utilização em processos de identificação documental, guarda física ou movimentação de objetos.

{% hint style="info" icon="link-horizontal" %}
[Acesse o passo a passo disponível aqui.](../../../aplicativos/etiqpress.md)
{% endhint %}

</details>

<mark style="color:$info;">**DocZ**</mark>

<details>

<summary>Realizar login externo (keycloak)</summary>

Usuários com esta permissão habilitada podem acessar o sistema utilizando **login externo via Keycloak**, ferramenta de gerenciamento de identidade e autenticação.

Essa opção é utilizada em ambientes que integram o Docz a um provedor de identidade centralizado, permitindo login único (Single Sign-On – SSO).

</details>

<details>

<summary>Acessar exclusivo por certificado digital</summary>

Com essa permissão habilitada, o sistema restringe o login exclusivamente por meio de **Certificado Digital**.

</details>

<mark style="color:$info;">**SmartDocs**</mark>

<details>

<summary>Realizar vinculação com SmartDocs</summary>

Permite associar registros do DocZ a documentos ou informações provenientes da plataforma SmartDocs.

Essa integração possibilita compartilhar informações entre os sistemas, mantendo o vínculo entre os registros relacionados e facilitando a gestão integrada dos documentos.

</details>

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
