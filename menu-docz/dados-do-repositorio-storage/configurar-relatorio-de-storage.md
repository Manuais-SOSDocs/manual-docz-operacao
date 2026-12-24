# Configurar Relatório de Storage

A funcionalidade permite personalizar os relatórios de armazenamento de acordo com as necessidades operacionais, gerenciais e de faturamento da organização.

É possível definir filtros, selecionar as informações que serão apresentadas no Excel, estabelecer agrupamentos e salvar modelos personalizados para utilização em consultas futuras.

<figure><img src="../../.gitbook/assets/image (722).png" alt="" width="375"><figcaption></figcaption></figure>

### **1. Recorte da consulta**

Nesta seção, são apresentados o cliente e o projeto selecionados anteriormente na tela principal de Storage, além das opções de consulta por período.

<figure><img src="../../.gitbook/assets/image (723).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="151.00006103515625">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Cliente</strong></td><td>Identifica o cliente considerado na geração do relatório.</td></tr><tr><td><strong>Projeto</strong></td><td>Identifica o projeto ou conjunto de projetos considerados na consulta.</td></tr><tr><td><strong>Período de Criação</strong></td><td>Permite delimitar o intervalo de criação dos arquivos considerados no relatório.</td></tr><tr><td><strong>Últimos 30 Dias</strong></td><td>Facilita a seleção do período correspondente aos últimos 30 dias.</td></tr><tr><td><strong>Sem Período</strong></td><td>Remove a delimitação por data de criação.</td></tr></tbody></table>

{% hint style="info" %}
**Importante**

O cliente e o projeto devem ser selecionados na tela principal de Storage, antes de acessar a configuração do relatório. As informações disponibilizadas respeitam os vínculos e as permissões de acesso do usuário.
{% endhint %}

<details>

<summary>Qual data é considerada no período de criação?</summary>

Na consulta de Storage, são consideradas:

* **Arquivos originais:** data de criação do documento ou arquivo.
* **Arquivos versionados:** data de criação do respectivo registro de versão.

Alterações posteriores nos metadados não modificam a data utilizada para essa contabilização.

</details>

<details>

<summary>O que significa a indicação de dados consolidados em cache?</summary>

Significa que o sistema utiliza informações previamente calculadas e armazenadas, evitando a necessidade de realizar todos os cálculos novamente.

Isso proporciona maior agilidade na consulta. Entretanto, movimentações recentes podem ainda não estar refletidas nos dados consolidados.

</details>

### **2. Modelo**

Permite criar e reutilizar configurações de relatórios, evitando que o usuário tenha que selecionar os mesmos parâmetros sempre que precisar realizar uma nova consulta.

<figure><img src="../../.gitbook/assets/image (724).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="162.99993896484375">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Modelo Salvo</strong></td><td>Permite selecionar um modelo previamente cadastrado ou iniciar uma nova configuração selecionando <strong>Novo Modelo</strong>.</td></tr><tr><td><strong>Nome do Modelo</strong></td><td>Define o nome utilizado para identificar a configuração salva e facilitar sua localização em consultas futuras.</td></tr></tbody></table>

<details>

<summary>Como salvar um novo modelo?</summary>

1. No campo **Modelo Salvo**, selecione **Novo Modelo**.
2. Informe um nome que represente a finalidade do relatório.
3. Configure os filtros desejados.
4. Defina os agrupamentos das informações.
5. Selecione os campos que deverão compor o relatório.
6. Clique em **Salvar Modelo**, na parte inferior da janela.

O modelo ficará disponível para reutilização em futuras emissões de relatórios.

</details>

<details>

<summary>Como utilizar um modelo salvo?</summary>

1. Acesse a configuração do Relatório de Storage.
2. Localize o campo **Modelo Salvo**.
3. Selecione o modelo desejado.
4. Confira os parâmetros apresentados e o recorte da consulta.
5. Clique em **Gerar Relatório**.

</details>

<details>

<summary>É obrigatório salvar um modelo para gerar o relatório?</summary>

Não. Caso a consulta seja pontual e não exista necessidade de reutilizar a configuração, basta selecionar os parâmetros desejados e clicar em **Gerar Relatório**.

O salvamento de modelos é um recurso destinado a facilitar consultas recorrentes.

</details>

<details>

<summary>O modelo salvo armazena os resultados do relatório?</summary>

Não. O modelo permite reutilizar a configuração do relatório, e não os resultados de uma consulta anterior.

A geração de um novo relatório produzirá um novo arquivo Excel, considerando os dados disponíveis e o recorte da consulta.

</details>

### **3. Filtros**

Os filtros permitem restringir as informações consideradas na geração do relatório.

<figure><img src="../../.gitbook/assets/image (725).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="195">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Tipo de Objeto</strong></td><td>Permite restringir a consulta conforme o tipo de objeto ao qual os arquivos estão vinculados.</td></tr><tr><td><strong>Situação do Arquivo</strong></td><td>Permite selecionar a situação dos arquivos que serão considerados na consulta.</td></tr><tr><td><strong>Extensões / Tipos de Arquivo</strong></td><td>Permite selecionar os formatos de arquivos que deverão compor o relatório.</td></tr></tbody></table>

<details>

<summary>Extensões e tipos de arquivos disponíveis</summary>

| Opção         | Descrição                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------ |
| **PDF**       | Arquivos em formato PDF.                                                                   |
| **JPG / PNG** | Arquivos de imagem nesses formatos.                                                        |
| **TIFF**      | Arquivos de imagem em formato TIFF, frequentemente utilizados na digitalização documental. |
| **Áudio**     | Arquivos de conteúdo sonoro.                                                               |
| **Vídeo**     | Arquivos de conteúdo audiovisual.                                                          |
| **Outros**    | Demais formatos de arquivos não contemplados nas categorias anteriores.                    |

</details>

<details>

<summary>Como gerar um relatório somente de PDFs versionados?</summary>

No campo **Situação do Arquivo**, selecione a opção correspondente aos arquivos versionados.

Em **Extensões / Tipos de Arquivo**, mantenha apenas a opção PDF selecionada e desmarque as demais extensões.

Dessa forma, o relatório será direcionado ao conjunto de arquivos desejado.

</details>

### **4. Agrupamentos**

Os agrupamentos definem como as informações serão organizadas e consolidadas no relatório, facilitando a comparação dos dados de armazenamento.

<figure><img src="../../.gitbook/assets/image (726).png" alt=""><figcaption></figcaption></figure>

| Agrupamento             | Finalidade                                                 |
| ----------------------- | ---------------------------------------------------------- |
| **Projeto**             | Organiza as informações por projeto.                       |
| **Tipo de Objeto**      | Organiza as informações conforme os tipos de objetos.      |
| **Situação do Arquivo** | Organiza as informações conforme a situação dos arquivos.  |
| **Tipo / Extensão**     | Organiza as informações conforme os formatos dos arquivos. |

<details>

<summary>Exemplo de agrupamento por projeto e extensão</summary>

Exemplo ilustrativo de relatório

| Projeto        | Extensão  | Arquivos | Tamanho (GB) |
| -------------- | --------- | -------- | ------------ |
| Administrativo | PDF       | 1.200    | 15           |
| Administrativo | TIFF      | 800      | 32           |
| Financeiro     | PDF       | 2.500    | 45           |
| Financeiro     | JPG / PNG | 320      | 10           |

</details>

<details>

<summary>Qual a diferença entre filtros e agrupamentos?</summary>

Os **filtros** determinam quais informações serão consideradas no relatório.

Os **agrupamentos** determinam como essas informações serão organizadas para análise.

</details>

### **5. Campos do relatório**

Nesta seção, são selecionadas as informações que deverão compor o arquivo Excel.

<figure><img src="../../.gitbook/assets/image (727).png" alt=""><figcaption></figcaption></figure>

#### **Cliente**

<table><thead><tr><th width="97">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Alias</strong></td><td>Identificação abreviada do cliente no sistema.</td></tr><tr><td><strong>CNPJ</strong></td><td>Número de inscrição do cliente no Cadastro Nacional da Pessoa Jurídica.</td></tr></tbody></table>

#### **Arquivos e metadados**

| Campo                                 | Descrição                                                                                       |
| ------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Quantidade de Arquivos**            | Quantidade de arquivos considerados na consulta.                                                |
| **Quantidade de Imagens**             | Quantidade de imagens contabilizadas pelo sistema.                                              |
| **Arquivos Ativos**                   | Quantidade de arquivos ativos no repositório.                                                   |
| **Arquivos Versionados**              | Quantidade de arquivos armazenados em decorrência do controle de versões.                       |
| **Tamanho dos Arquivos (GB)**         | Volume de armazenamento dos arquivos, expresso em gigabytes.                                    |
| **Valor (R$)**                        | Valor calculado considerando as regras de armazenamento e o valor do GB configurado no sistema. |
| **Arquivos Excluídos**                | Informações quantitativas relacionadas aos arquivos excluídos.                                  |
| **Total de Caracteres dos Metadados** | Quantidade de caracteres contabilizados nos metadados preenchidos.                              |

#### **Posição Atual por Projeto**

Apresenta informações relacionadas à ocupação do armazenamento considerando a posição atual ou a última apuração disponível dos projetos.

| Campo                                    | Descrição                                                                             |
| ---------------------------------------- | ------------------------------------------------------------------------------------- |
| **Ocupação dos Metadados no Banco (GB)** | Espaço ocupado pelos metadados no banco de dados, expresso em gigabytes.              |
| **Arquivos no Repositório Físico**       | Quantidade de arquivos contabilizados no repositório físico de armazenamento digital. |
| **Repositório Físico (GB)**              | Volume de ocupação do armazenamento em disco, expresso em gigabytes.                  |

<details>

<summary>Atenção à posição atual do armazenamento</summary>

As informações do Repositório Físico correspondem à última apuração disponível e não necessariamente ao período de criação selecionado para os arquivos.

Os campos selecionados em **Posição Atual por Projeto** serão apresentados em uma aba específica do Excel, separada dos dados gerais do relatório.

</details>

<details>

<summary>Por que as informações de ocupação dos metadados não aparecem na tela principal de Storage?</summary>

A contabilização dos caracteres e da ocupação dos metadados no banco de dados exige um processamento específico.

Por esse motivo, essas informações são disponibilizadas na geração do Relatório de Storage, cujo processamento ocorre em segundo plano.

</details>

### **6. Ações disponíveis**

<figure><img src="../../.gitbook/assets/image (728).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="151.00006103515625">Botão</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Cancelar</strong></td><td>Fecha a janela de configuração sem solicitar a geração do relatório.</td></tr><tr><td><strong>Salvar Modelo</strong></td><td>Salva a configuração personalizada para reutilização futura.</td></tr><tr><td><strong>Gerar Relatório</strong></td><td>Solicita o processamento e a geração do relatório em formato Excel (XLSX).</td></tr></tbody></table>

Após solicitar a geração, o processamento ocorrerá em segundo plano. Quando estiver concluído, o usuário receberá uma notificação por e-mail e poderá baixar o arquivo na **Central de Downloads**.

### **Exemplos de modelos personalizados**

<table><thead><tr><th width="158.00006103515625">Nome sugerido</th><th width="293">Finalidade</th><th>Configuração sugerida</th></tr></thead><tbody><tr><td>Faturamento Mensal</td><td>Acompanhar os valores de armazenamento.</td><td>Projeto, tamanho dos arquivos e valor em reais.</td></tr><tr><td>Controle de Versionamento</td><td>Acompanhar arquivos versionados.</td><td>Situação do arquivo, quantidade de arquivos versionados e tamanho em GB.</td></tr><tr><td>Ocupação por Projeto</td><td>Comparar o consumo entre projetos.</td><td>Agrupamento por projeto e indicadores de ocupação.</td></tr><tr><td>Volume de Metadados</td><td>Analisar o volume das informações descritivas.</td><td>Total de caracteres e ocupação dos metadados no banco.</td></tr><tr><td>Armazenamento por Formato</td><td>Identificar os formatos que mais consomem armazenamento.</td><td>Agrupamento por tipo/extensão, quantidade e tamanho dos arquivos.</td></tr></tbody></table>

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
