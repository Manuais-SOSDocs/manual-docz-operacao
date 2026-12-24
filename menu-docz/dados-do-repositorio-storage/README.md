---
icon: hard-drive
---

# STORAGE

A funcionalidade Dados do Repositório apresenta informações consolidadas sobre o armazenamento do DocZ, permitindo acompanhar a ocupação dos arquivos digitais e do repositório físico por cliente e projeto.

<figure><img src="../../.gitbook/assets/image (718).png" alt=""><figcaption></figcaption></figure>

### Como acessar

{% hint style="info" %}
**Requisitos de acesso**

* Possuir Emitir Relatórios de Storage ou ser Administrador do tipo Usuário SOS.
* Administradores do tipo Usuário Cliente também precisam da permissão Emitir Relatórios de Storage e só consultam seu próprio cliente e projetos autorizados.
* Caso a permissão tenha acabado de ser concedida, encerre a sessão e entre novamente no DocZ.
{% endhint %}

No menu lateral, selecione Dados do Repositório. O acesso às informações e às ações depende das permissões concedidas ao usuário.

### **Indicadores de armazenamento**

Os indicadores de Storage permitem acompanhar a ocupação do repositório digital, facilitando o controle do consumo de armazenamento e a análise dos dados por cliente ou projeto.

<figure><img src="../../.gitbook/assets/image (719).png" alt=""><figcaption></figcaption></figure>

#### **Entenda os indicadores**

<table><thead><tr><th width="162">Indicador</th><th>O que apresenta?</th></tr></thead><tbody><tr><td><strong>Arquivos Ativos</strong></td><td>Informações sobre os arquivos ativos no repositório digital.</td></tr><tr><td><strong>Arquivos Versionados</strong></td><td>Informações sobre os arquivos armazenados em decorrência do controle de versões.</td></tr><tr><td><strong>Repositório Físico (HD)</strong></td><td>Informações sobre a ocupação do espaço em disco, considerando a última apuração disponível.</td></tr><tr><td><strong>Relatório de Storage</strong></td><td>Informações consolidadas que auxiliam no acompanhamento e na análise do consumo de armazenamento.</td></tr></tbody></table>

{% hint style="info" %}
**Atenção**

O indicador Repositório Físico (HD) refere-se à ocupação do armazenamento digital em disco, e não à quantidade de caixas ou documentos físicos armazenados no armazém.
{% endhint %}

<details>

<summary>Por que Arquivos Ativos e Arquivos Versionados são diferentes?</summary>

Arquivos ativos representam os arquivos em uso; versionados representam arquivos mantidos em versões. Os dois indicadores atendem a finalidades diferentes. Já Repositório Físico (HD) apresenta a ocupação do armazenamento físico do sistema, não a quantidade de caixas em guarda.

</details>

### Consultar por projeto ou cliente

O sistema disponibiliza duas perspectivas de consulta, permitindo analisar o armazenamento de forma individualizada ou consolidada.

<figure><img src="../../.gitbook/assets/image (720).png" alt=""><figcaption><p>Na parte superior da página, utilize os filtros <strong>Cliente</strong> e <strong>Projeto</strong> para definir o escopo da consulta.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (721).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="187">Aba</th><th>Quando utilizar?</th></tr></thead><tbody><tr><td><strong>Storage por Projeto</strong></td><td>Para acompanhar o consumo de armazenamento de projetos específicos.</td></tr><tr><td><strong>Storage por Cliente</strong></td><td>Para acompanhar o consumo consolidado de armazenamento de um cliente.</td></tr></tbody></table>

#### **Como realizar a consulta?**

1. Selecione a aba correspondente à análise desejada.
2. Utilize os filtros disponíveis.
3. Consulte os indicadores e totalizadores apresentados.
4. Verifique a data e a hora da última atualização.
5. Quando necessário, solicite a atualização manual das informações, caso possua autorização.

<details>

<summary>Por que não aparece Todos os clientes ou Storage por Cliente?</summary>

A visão global, a opção Todos os clientes e a aba Storage por Cliente são destinadas ao administrador interno (Usuário SOS). Usuários SOS e cliente consultam os projetos que lhes foram concedidos.&#x20;

{% hint style="warning" %}
As ações Atualizar Valor do GB e Configurações são destinadas ao administrador interno (Usuário SOS).
{% endhint %}

</details>

<details>

<summary>Por que os indicadores não apresentam os arquivos que acabei de adicionar?</summary>

Os indicadores de armazenamento são atualizados periodicamente. Dessa forma, inclusões, alterações ou outras movimentações recentes podem não ser refletidas imediatamente nos totalizadores.

Consulte a data e a hora de referência da atualização antes de utilizar as informações em relatórios ou análises.

</details>

<details>

<summary>Por que os dados do Repositório Físico não foram atualizados?</summary>

O Repositório Físico (HD) apresenta os dados da última apuração disponível da ocupação em disco. Por esse motivo, sua referência de atualização pode ser diferente dos demais indicadores de Storage.

</details>

### Gerar relatório detalhado de Storage

O relatório de Storage permite personalizar as informações que serão exportadas, de acordo com as necessidades de acompanhamento e análise da organização.

**Durante a configuração, você pode:**

* Selecionar campos relacionados aos arquivos e metadados;
* Consultar informações do repositório físico;
* Aplicar filtros e agrupamentos;
* Selecionar informações da posição atual por projeto;
* Utilizar modelos de relatórios reutilizáveis.

#### **Como gerar o relatório?**

1. Acesse a área **Dados do Repositório**.
2. Defina o cliente e o projeto, conforme o escopo desejado.
3. Acesse a opção **EXPORTAR RELATÓRIO**.
4. Configure os campos, filtros e agrupamentos desejados.
5. Caso necessário, selecione os campos disponíveis na grade **Posição Atual por Projeto**.
6. Solicite a geração do arquivo em Excel.
7. Após a conclusão do processamento, acesse a **Central de Downloads** para baixar o arquivo.

<figure><img src="../../.gitbook/assets/image (722).png" alt="" width="563"><figcaption></figcaption></figure>



<p align="center"><a href="configurar-relatorio-de-storage.md" class="button primary" data-icon="chart-simple-horizontal">Descubra como configurar o relatório</a></p>

<details>

<summary>Por que não consigo baixar o relatório de outro usuário?</summary>

O relatório é gerado em segundo plano para quem fez a solicitação. Quando estiver pronto, o solicitante recebe aviso por e-mail e pode baixá-lo na Central de Downloads. Somente o solicitante original e o administrador interno (Usuário SOS) podem acessar esse relatório.

</details>

<details>

<summary>Por que não encontrei determinado dado no relatório?</summary>

O arquivo reflete os campos, filtros e agrupamentos selecionados na configuração. Dados de ocupação de metadados são apurados no relatório. Para incluir a posição atual por projeto, selecione os campos desejados na seção correspondente antes de gerar o Excel.

</details>

<details>

<summary><strong>Importante - Acesso ao relatório</strong></summary>

A geração do relatório ocorre em segundo plano, permitindo que o usuário continue utilizando o sistema enquanto o arquivo é processado.

O sistema enviará uma notificação por e-mail quando o relatório estiver disponível para download.

</details>

### Estrutura do arquivo Excel

O arquivo exportado é organizado em abas, conforme as informações selecionadas durante a configuração do relatório.

<table><thead><tr><th width="153">Aba</th><th>Conteúdo</th></tr></thead><tbody><tr><td><strong>Aba principal</strong></td><td>Apresenta os dados gerais do relatório de Storage.</td></tr><tr><td><strong>Posição Atual por Projeto</strong></td><td>Apresenta exclusivamente os campos selecionados na grade correspondente durante a configuração do relatório.</td></tr></tbody></table>

<details>

<summary>Por que a aba Posição Atual por Projeto não aparece no meu Excel?</summary>

Essa aba é gerada quando o usuário seleciona campos na grade **Posição Atual por Projeto** durante a configuração do relatório.

Caso precise dessas informações, configure uma nova exportação incluindo os campos desejados.

</details>

{% hint style="danger" %}
#### **Restrições de acesso**

* As ações relacionadas à atualização do valor do GB e às configurações administrativas de Storage são destinadas aos usuários com perfil de Usuário SOS - Administrador.
* A possibilidade de consultar os indicadores de armazenamento não significa que o usuário esteja autorizado a alterar valores ou configurações administrativas.
{% endhint %}

<a href="../painel.md" class="button secondary" data-icon="circle-left">Voltar</a>
