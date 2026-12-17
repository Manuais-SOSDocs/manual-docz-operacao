# Embarque de metadados

A funcionalidade **Embarque de Metadados** permite configurar, de forma dinâmica e por projeto, quais informações serão incorporadas aos arquivos PDF gerados pelo DocZ.

Por meio dessa configuração, é possível definir como metadados como **Assunto, Autor, Classe, Tipo Documental, Prazo de Guarda, Data de Produção** e outros atributos serão preenchidos automaticamente utilizando informações existentes nos campos de indexação do projeto.

A solução foi desenvolvida para atender requisitos de governança documental e aderência ao **Decreto nº 10.278/2020**, garantindo que os documentos digitalizados possam conter informações complementares padronizadas e rastreáveis.

![](https://manualsosdocs.gitbook.io/adm-docz/~gitbook/image?url=https%3A%2F%2F2165951091-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FH2zBMzYHjbRsfnTeRGr3%252Fuploads%252F6bcezgFIFPHeJFKZeDGW%252Fimage.png%3Falt%3Dmedia%26token%3D12a00674-ebbb-473e-b126-b54ffbc180f7\&width=768\&dpr=3\&quality=100\&sign=8ec87431\&sv=2)

##### Como Funciona? <a href="#como-funciona" id="como-funciona"></a>

O embarque de metadados é baseado em regras configuradas por projeto.

Quando um documento é processado, o DocZ analisa as regras cadastradas e identifica qual delas deve ser aplicada. A partir dessa definição, o sistema monta automaticamente os metadados do PDF utilizando os campos configurados pelo administrador.

A configuração pode ser:

* **Genérica**, aplicada a todos os documentos do projeto;
* **Específica**, aplicada apenas quando determinada condição for atendida.

Exemplo:

```
Tipo Documental = Contrato
        ↓
Aplicar Regra "Contratos"

Tipo Documental = Prontuário
        ↓
Aplicar Regra "Prontuários"

Sem regra específica
        ↓
Aplicar Regra Genérica
```

##### Regras de Embarque

Toda configuração é baseada em **Regras de Embarque de Metadados**.

Cada regra define:

* Quando ela será aplicada;
* Quais metadados serão embarcados;
* De onde virão os valores;
* Como o sistema deverá tratar campos vazios;
* Como o valor final será formatado.

<details>

<summary>Regra Genérica</summary>

Todo projeto possui automaticamente uma **Regra Genérica**, criada pelo sistema.

Essa regra funciona como comportamento padrão quando nenhuma regra específica for encontrada.

Características:

* Criada automaticamente;
* Permanece ativa;
* Não possui chave de decisão;
* Não pode ser removida quando for a única regra do projeto.

</details>

<details>

<summary>Regras Dinâmicas</summary>

Além da regra genérica, é possível criar regras específicas para diferentes cenários.

Exemplos:

* Tipo Documental = Contrato;
* Tipo Documental = Nota Fiscal;
* Status = Arquivado;
* Classe = Recursos Humanos.

Dessa forma, cada conjunto documental pode possuir seus próprios critérios de composição dos metadados.

</details>

##### Configuração das Regras de Embarque

{% hint style="info" %}
<mark style="color:red;">**Requisitos de acesso**</mark>

* <mark style="color:red;">Possuir</mark> <mark style="color:red;"></mark><mark style="color:red;">**Administrador**</mark> <mark style="color:red;"></mark><mark style="color:red;">ou</mark> <mark style="color:red;"></mark><mark style="color:red;">**Pode Gerenciar Projetos dos Clientes**</mark><mark style="color:red;">, conforme o perfil de acesso.</mark>
* <mark style="color:red;">Para usuários não administradores, o projeto precisa estar vinculado ao usuário com a regra</mark> <mark style="color:red;"></mark><mark style="color:red;">**Gerenciar**</mark><mark style="color:red;">. Se a opção de configuração não aparecer, confira o acesso ao projeto com o responsável.</mark>
{% endhint %}

<details>

<summary>Configuração da Regra</summary>

Ao selecionar uma regra, a tela apresenta os seguintes parâmetros:

<table><thead><tr><th width="182">Campo</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Projeto</strong></td><td>Projeto ao qual a configuração de embarque de metadados pertence.</td></tr><tr><td><strong>Valor da Chave</strong></td><td>Nome da regra cadastrada. Exemplos: Contratos, Prontuários, RH, Regra Genérica.</td></tr><tr><td><strong>Chave de Decisão</strong></td><td>Campo utilizado para determinar quando a regra será aplicada. Exemplos: Tipo Documental, Classe, Status ou Tipologia.</td></tr><tr><td><strong>Selecionar</strong></td><td>Valor que ativará a regra. Exemplo: se a Chave de Decisão for <strong>Tipo Documental</strong> e o valor selecionado for <strong>Contrato</strong>, a regra será aplicada aos documentos classificados como Contrato.</td></tr><tr><td><strong>Status</strong></td><td>Situação da regra. Pode ser <strong>Ativa</strong>, <strong>Inativa</strong> ou <strong>Rascunho</strong>. Apenas regras ativas são consideradas durante o embarque dos metadados.</td></tr></tbody></table>

</details>

<details>

<summary>Campos Configurados por esta Regra</summary>

Nesta seção são definidos os metadados que serão gravados no PDF.

Cada linha representa uma configuração independente.

Exemplo:

```
Metadado PDF: Assunto
        ↓
Campo DocZ: Referência
```

Resultado:

```
Assunto = valor do campo Referência
```

</details>

<details>

<summary>Adicionar Metadado</summary>

Ao clicar em **Adicionar Metadado**, o sistema permite criar uma nova configuração de embarque.

<table><thead><tr><th width="207.3333740234375">Configuração</th><th>Descrição</th></tr></thead><tbody><tr><td><strong>Metadado Destino</strong></td><td>Define qual informação será gravada no PDF. Exemplos: Assunto, Autor, Título, Classe, Tipo Documental, Prazo de Guarda, Data de Produção e Identificador do Documento Digital.</td></tr><tr><td><strong>Origem do Valor</strong></td><td>Define de onde o sistema obterá a informação para preencher o metadado.</td></tr><tr><td><strong>Campo Único</strong></td><td>Utiliza apenas um campo do formulário de indexação. Exemplo: Assunto ← Campo Referência.</td></tr><tr><td><strong>Múltiplos Campos</strong></td><td>Permite combinar até três campos para formar um único valor. Exemplo: Nome + Matrícula + Setor → JOÃO SILVA - 12345 - RH.</td></tr><tr><td><strong>Tratamento de Nulos</strong></td><td>Define como o sistema deve tratar campos sem informação.</td></tr><tr><td><strong>Ignorar Nulos</strong></td><td>Campos vazios são desconsiderados automaticamente, evitando separadores ou espaços desnecessários. Exemplo: João + (vazio) + RH → João - RH.</td></tr><tr><td><strong>Substituir por Valor Padrão</strong></td><td>Quando um campo estiver vazio, o sistema utiliza um valor previamente definido, como "Não Informado".</td></tr><tr><td><strong>Obrigatoriedade</strong></td><td>Define se o metadado deve ser obrigatoriamente composto antes da geração do PDF.</td></tr><tr><td><strong>Formato da Saída</strong></td><td>Permite padronizar a apresentação do valor gerado. Exemplos: Data (DD/MM/AAAA), Caixa Alta, Caixa Baixa e Trim Automático (remoção de espaços excedentes).</td></tr></tbody></table>

</details>

***

##### Exemplo Prático

Suponha um projeto que possua os campos:

* Nome do Colaborador
* Matrícula
* Departamento

E o administrador deseje preencher automaticamente o metadado **Autor**.

Configuração:

```
Metadado Destino: Autor

Origem:
Múltiplos Campos

Campos:
Nome do Colaborador
Matrícula
Departamento

Separador:
-
```

Resultado no PDF:

```
JOÃO SILVA - 12345 - RECURSOS HUMANOS
```

Todo o processo ocorre automaticamente durante a geração do documento, sem necessidade de preenchimento manual pelo usuário.

### <mark style="color:red;">Informações de pastas, pesquisa e ordenação dos campos</mark>

<mark style="color:red;">No Embarque Dinâmico de Metadados, a seção Informações de pastas permite utilizar o nome da pasta do projeto como fonte de informação na composição das regras de embarque. Os campos disponíveis também podem ser localizados por pesquisa e são apresentados em ordem alfabética.</mark>

1. <mark style="color:red;">Acesse Projetos e selecione o projeto autorizado.</mark>
2. <mark style="color:red;">Abra Embarque de Metadados, escolha a regra desejada e configure o metadado que deverá receber a informação.</mark>
3. <mark style="color:red;">Na lista de informações disponíveis, localize Informações de pastas e selecione Nome da Pasta quando necessário, conforme a regra.</mark>
4. <mark style="color:red;">Confira a composição e salve a regra. Valide os metadados em um PDF gerado segundo essa configuração.</mark>

<mark style="color:red;">Exemplo: se a regra precisa incorporar a informação da pasta do projeto em um campo de metadado PDF, inclua Nome da Pasta na composição da regra em vez de inserir manualmente um nome fixo.</mark>

<details>

<summary>[novo] Por que o nome da pasta pode variar entre PDFs?</summary>

<mark style="color:red;">Ao escolher Nome da Pasta na composição da regra, o DocZ utiliza a informação da pasta associada ao objeto, em vez de repetir um texto fixo. Assim, documentos de pastas diferentes podem receber valores diferentes no mesmo campo do PDF.</mark>

</details>

<details>

<summary>[novo] Por que o metadado esperado não aparece?</summary>

<mark style="color:red;">Confira se o campo faz parte da regra salva para o projeto, se a regra é aplicável ao documento e se a informação de origem está cadastrada. Gere um PDF de conferência conforme o processo autorizado. Alterar uma regra não equivale a preencher ou corrigir os dados de cadastro dos documentos; verifique a informação de origem.</mark>

</details>

<mark style="color:red;">\[Revisão editorial: conferir a apresentação atual da seção e a pílula Nome da Pasta.]</mark>

<a href="/broken/pages/T2lFblRnmenjnUYBbjyM" class="button secondary" data-icon="circle-left">Voltar</a>
