---
hidden: true
icon: file-lines
---

# Indexação

{% hint style="info" %}
<mark style="color:red;">**Requisitos de acesso à indexação**</mark>

<mark style="color:red;">Possuir</mark> <mark style="color:red;"></mark><mark style="color:red;">**Indexador**</mark> <mark style="color:red;"></mark><mark style="color:red;">para editar os metadados dos objetos dentro do projeto autorizado. Para visualizar arquivos digitais na operação, possuir</mark> <mark style="color:red;"></mark><mark style="color:red;">**Visualizar Digitalização**</mark><mark style="color:red;">.</mark>
{% endhint %}

A funcionalidade de Indexação é utilizada para associar informações (metadados) aos documentos digitais ou físicos armazenados no sistema.

**Fluxo de uso:**

1. Na **Pesquisa**, o usuário clica no ícone <img src="../../.gitbook/assets/image (427).png" alt="" data-size="line"> vinculado ao documento.
2. É direcionado para a tela **Indexação**, onde são listadas as indexações atribuídas a ele.
3. O usuário deve clicar em <mark style="color:blue;">**Acessar Indexação**</mark>.

<figure><img src="../../.gitbook/assets/image (424).png" alt=""><figcaption></figcaption></figure>

4. Em seguida, será aberta a tela do **Formulário de Indexação**, onde é possível:

* Visualizar a digitalização do documento e preencher os campos de metadados solicitados;
* Ou, em casos específicos, consultar o documento físico para inserir os dados (dependendo do projeto).

5. Após preencher os campos, o usuário deve clicar em <mark style="color:green;">**Salvar/Confirmar**</mark>.

<figure><img src="../../.gitbook/assets/image (426).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Observação:**

* Se a **indexação for individual**, o processo é finalizado após a confirmação.
* Se a **indexação for distribuída em lote**, ao clicar em **Salvar/Confirmar**, o sistema encaminha automaticamente o usuário para o próximo formulário e documento da fila, até a conclusão do lote.
* Os **campos do formulário** a serem preenchidos podem variar de acordo com as **configurações definidas em cada projeto**.
{% endhint %}

#### 🤖 Indexação por IA (Docfy + DocZ)

A funcionalidade de **Indexação por Inteligência Artificial (IA)** permite automatizar o preenchimento de metadados dos documentos por meio da integração entre o DocZ e o DocFy.

Quando um documento atinge a etapa documental configurada para processamento por IA, o DocZ encaminha o arquivo ao [**DocFy**](https://manualsosdocs.gitbook.io/adm-docz/projetos/formularios#entenda-o-que-e-o-docfy), responsável por analisar o conteúdo e extrair as informações definidas para o projeto. Após a extração, os metadados são devolvidos ao DocZ e preenchidos automaticamente no formulário de indexação correspondente.

Em seguida, um usuário com permissão de **Indexador** acessa a tela de indexação para conferir, corrigir e confirmar as informações extraídas antes da conclusão da indexação.

Essa abordagem combina automação e validação humana, reduzindo o esforço operacional e aumentando a produtividade sem comprometer a qualidade dos dados indexados.

##### Como Funciona para o Usuário <a href="#como-funciona-para-o-usuario" id="como-funciona-para-o-usuario"></a>

Após a configuração da funcionalidade no projeto, os usuários com permissão de **Indexador/Validador** passam a visualizar a opção:

**Indexação → Validar Extração por IA**

Ao acessar a funcionalidade, o sistema apresenta em uma única tela o documento PDF e os metadados previamente extraídos pelo **DocFy**. Dessa forma, o usuário pode conferir as informações sem a necessidade de navegar entre diferentes telas ou módulos.

Durante a validação, o usuário poderá:

* Conferir os dados extraídos pela IA;
* Corrigir informações identificadas incorretamente;
* Complementar campos não preenchidos;
* Ajustar classificações, descrições e demais metadados configurados no formulário;
* Confirmar a validação do documento.

Após selecionar **Validar Indexação**, o sistema salva as informações e disponibiliza automaticamente um novo documento para validação, quando houver itens pendentes.

<table data-card-size="large" data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><h5><strong>Distribuição Automática dos Documentos</strong></h5><p>A validação da extração por IA não utiliza filas visíveis ao usuário.</p><p>Os documentos são disponibilizados automaticamente pelo sistema conforme a configuração do formulário, utilizando o mecanismo de <strong>Distribuição Aleatória</strong>. A cada validação concluída, o DocZ busca um novo documento elegível para conferência.</p><p>Para garantir a integridade do processo, um mesmo documento não pode ser disponibilizado simultaneamente para mais de um usuário. Enquanto estiver em validação, o documento permanece reservado ao usuário responsável pela atividade.</p></td></tr><tr><td><h5><strong>Histórico de Validações</strong></h5><p>Os documentos já validados são exibidos na grade inferior da tela, permitindo consultas e revisões posteriores.</p><p>Quando necessário, o usuário poderá utilizar a ação <strong>Editar</strong> para reabrir um documento validado e realizar ajustes nos metadados, mantendo a flexibilidade operacional do processo.</p></td></tr></tbody></table>

### <mark style="color:red;">Preenchimento automático da origem do documento</mark>

{% hint style="info" %}
<mark style="color:red;">**Requisitos para preenchimento automático**</mark>

* <mark style="color:red;">O usuário precisa ter autorização para indexar documentos no projeto.</mark>
* <mark style="color:red;">O campo de origem deve estar habilitado e configurado no formulário de indexação para utilizar a origem da caixa.</mark>
* <mark style="color:red;">O valor de origem deve estar cadastrado na caixa correspondente ao código informado.</mark>
{% endhint %}

<mark style="color:red;">O campo Origem do documento pode ser preenchido automaticamente com a origem cadastrada na caixa durante a indexação.</mark>

<mark style="color:red;">Para utilizar o recurso, o campo Origem precisa estar habilitado e a opção Preencher origem do documento com a origem da caixa deve estar ativa nas configurações do projeto.</mark>

1. <mark style="color:red;">Inicie a indexação do documento.</mark>
2. <mark style="color:red;">Faça a bipagem do código da caixa no fluxo de indexação.</mark>
3. <mark style="color:red;">Confira a informação de origem recuperada da caixa e exibida no campo do documento antes de finalizar.</mark>

<mark style="color:red;">Quando a configuração não estiver habilitada, siga o procedimento de preenchimento previsto pelo projeto.</mark>

<mark style="color:red;">A interface de indexação também recebeu melhorias na tradução dos controles de pesquisa e paginação, na apresentação das imagens e no avanço automático para o próximo documento pendente da caixa. Confira o objeto apresentado antes de prosseguir com a próxima indexação.</mark>

<details>

<summary>[novo] Por que o campo Origem não foi preenchido?</summary>

<mark style="color:red;">Confira se o código da caixa corresponde ao documento que está sendo indexado, se a caixa possui a informação Origem e se o formulário está configurado para recuperar esse valor. Se não estiver, siga o preenchimento previsto no projeto e solicite a conferência da configuração ao responsável.</mark>

</details>

<details>

<summary>[novo] O preenchimento automático dispensa a conferência?</summary>

<mark style="color:red;">Não. O valor recuperado da caixa deve ser conferido antes de salvar, assim como os demais metadados do formulário. Campos obrigatórios continuam sujeitos às regras de preenchimento e validação do projeto.</mark>

</details>

<details>

<summary>[novo] Por que apareceu outro documento após concluir?</summary>

<mark style="color:red;">Quando o avanço automático se aplicar, o sistema apresenta o próximo documento pendente da caixa. Confirme o identificador do objeto e a imagem exibida antes de iniciar a nova indexação, para evitar preencher dados no registro errado.</mark>

</details>

<mark style="color:red;">\[Revisão editorial: atualizar capturas do formulário e controles de navegação, validando o comportamento de avanço automático no projeto.]</mark>

<a href="./#acoes-disponiveis-localizadas-acima-da-grade-projeto" class="button secondary" data-icon="circle-left">Voltar</a>
