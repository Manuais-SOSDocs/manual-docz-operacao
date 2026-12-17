---
icon: thumbtack-angle
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Visão Geral do DocZ

O DocZ é um Sistema Informatizado de Gestão Arquivística de Documentos (SIGAD), desenvolvido para gerenciar documentos arquivísticos em conformidade com os requisitos do e-ARQ Brasil. O sistema controla o ciclo de vida dos documentos, integrando a gestão dos acervos físicos e digitais, com funcionalidades para classificação, indexação, armazenamento, recuperação, preservação, temporalidade, destinação e rastreabilidade das informações, garantindo segurança, autenticidade e conformidade com as boas práticas de gestão documental.

#### 🎯 Para que serve? <a href="#para-que-serve" id="para-que-serve"></a>

<table data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td>📁 Classificar, indexar e localizar documentos e objetos arquivísticos</td></tr><tr><td>📦 Controlar a guarda e movimentação dos acervos</td></tr><tr><td>🧾 Gerenciar Ordens de Serviço com registro digital</td></tr><tr><td>🖥️ Administrar os objetos com controle de versões, preservação e metadados</td></tr><tr><td>📑 Aplicar a Tabela de Temporalidade e acompanhar prazos de guarda e destinação documental</td></tr><tr><td>🔐 Garantir controle de acesso, auditoria e cadeia de custódia dos objetos</td></tr><tr><td>🏷️ Identificar e rastrear objetos utilizando etiquetas inteligentes e códigos de identificação</td></tr><tr><td>📊 Emitir relatórios gerenciais para acompanhamento das operações</td></tr><tr><td>🔄 Integrar a gestão documental com sistemas corporativos, como SEI, BPM e ERPs, por meio de integrações e APIs</td></tr><tr><td>📮 Compartilhar objetos com controle de acesso</td></tr></tbody></table>

#### Estrutura do DocZ

O DocZ foi desenvolvido para apoiar a gestão arquivística de documentos, organizando as informações em uma estrutura hierárquica que favorece a organização do acervo, a rastreabilidade dos documentos e o controle de todo o seu ciclo de vida.

Compreender essa estrutura é fundamental para a correta configuração do sistema, pois cada nível possui responsabilidades específicas e influencia diretamente a organização das informações e a aplicação das regras de gestão documental.

A estrutura do DocZ é composta pelos seguintes níveis:

<pre><code>Cliente
<strong>  ↓
</strong>Projeto
  ↓
Pastas
  ↓
Objetos Documentais
(Caixas e Documentos)
</code></pre>

Cada um desses níveis é descrito a seguir.

<table data-card-size="large" data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><h4>🏢Cliente</h4><p>O <strong>Cliente</strong> representa a instituição, órgão ou entidade responsável pelos documentos cadastrados no DocZ. É o nível mais alto da estrutura do sistema, onde são definidas as configurações gerais de gestão documental, como a <strong>Tabela de Temporalidade</strong>, compartilhada por todos os Projetos vinculados.</p><p><strong>Regras importantes:</strong></p><ul><li>Um Cliente pode possuir vários Projetos.</li><li>Cada Cliente possui uma única Tabela de Temporalidade.</li><li>Todos os Projetos compartilham as regras de classificação e temporalidade do Cliente.</li></ul></td></tr><tr><td><h4>🗃️Projeto</h4><p>O <strong>Projeto</strong> organiza o acervo documental dentro de um Cliente, permitindo separar documentos por áreas, departamentos, unidades ou outros critérios definidos pela instituição.</p><p>Cada Projeto possui estrutura própria de pastas, formulários de indexação, usuários, permissões e demais configurações operacionais.</p><p><strong>Regras importantes:</strong></p><ul><li>Um Cliente pode possuir vários Projetos.</li><li>Cada Projeto possui um Código de Guarda exclusivo.</li><li>As configurações podem ser definidas individualmente para cada Projeto.</li></ul></td></tr><tr><td><h4>📁Pastas</h4><p>As <strong>Pastas</strong> organizam hierarquicamente o acervo dentro de cada Projeto. Sua estrutura pode representar áreas, assuntos, processos, classes documentais ou qualquer outro modelo adotado pela instituição.</p><p>Também é nesse nível que podem ser aplicadas regras de acesso para controlar a visualização e o gerenciamento dos documentos.</p></td></tr><tr><td><h4>📄Objetos Documentais</h4><p>Os <strong>Objetos Documentais</strong> correspondem aos documentos, caixas e demais registros gerenciados pelo sistema.</p><p>Cada objeto recebe um <strong>Número da Etiqueta</strong> exclusivo, garantindo sua identificação e rastreabilidade. Todas as operações realizadas sobre esses objetos são registradas na <strong>Trilha de Auditoria</strong>, assegurando o histórico completo das ações executadas.</p></td></tr></tbody></table>

***

{% hint style="info" %}
<mark style="color:red;">**Requisitos de acesso ao sistema**</mark>

<mark style="color:red;">A permissão</mark> <mark style="color:red;"></mark><mark style="color:red;">**Realizar Login Externo (Keycloak)**</mark> <mark style="color:red;"></mark><mark style="color:red;">permite utilizar o login externo. A permissão</mark> <mark style="color:red;"></mark><mark style="color:red;">**Acessar Exclusivo por Certificado Digital**</mark> <mark style="color:red;"></mark><mark style="color:red;">restringe o acesso ao sistema exclusivamente por certificado digital, conforme a configuração da conta.</mark>
{% endhint %}

## 🚪 Como acessar o DocZ <a href="#como-acessar-o-docz" id="como-acessar-o-docz"></a>

<details>

<summary><strong>Primeiro acesso</strong></summary>

🚫 O sistema **DocZ não permite autocadastro**. Para começar a usar, é necessário solicitar a criação do seu usuário.

> 📞 **Entre em contato com o time de suporte ou com o Gestor do Projeto do Grupo SOS Docs**, informando os seguintes dados obrigatórios:
>
> <sup><sub>**`NOME COMPLETO | CPF | E-MAIL`**<sub></sup>

📩 Você vai receber um e-mail automático com seu **usuário** e uma **senha provisória**.

{% hint style="warning" %}
**Importante:** Troque essa senha no primeiro login para manter sua conta segura!
{% endhint %}

</details>

<details>

<summary><strong>Passo a passo para entrar no sistema</strong></summary>

<figure><img src=".gitbook/assets/© 2025 SOS Docs  Todos os direitos reservados. (1280 x 500 px) (2).gif" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
**Acesse 👇**

[![Logo](https://manualsosdocs.gitbook.io/~gitbook/image?url=https%3A%2F%2Fdocz.sosdocs.com.br%2FDocz%2Fimages%2Ffavicon.ico\&width=20\&dpr=4\&quality=100\&sign=6d3ace28\&sv=2)Docz](https://docz.sosdocs.com.br/Docz/login)

<figure><img src="https://manualsosdocs.gitbook.io/~gitbook/image?url=https%3A%2F%2F4270511437-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FTOkpktW1KcGIR73wpKDq%252Fuploads%252FP6H08sgFP1gz7iqwjqvJ%252F455161132100.png%3Falt%3Dmedia%26token%3D64b65292-d679-420f-b08c-5935383147b2&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=cbdb268b&#x26;sv=2" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
No campo **Cliente**, digite o nome **como informado no e-mail de primeiro acesso.**

![](https://manualsosdocs.gitbook.io/~gitbook/image?url=https%3A%2F%2F4270511437-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FTOkpktW1KcGIR73wpKDq%252Fuploads%252F7DZV8edlhaHdJCP9ooQ5%252Fimage.png%3Falt%3Dmedia%26token%3D14bc7003-faa0-43ca-b094-bdc590a06fe8\&width=768\&dpr=4\&quality=100\&sign=2069ee4b\&sv=2)
{% endstep %}

{% step %}
Em **Usuário**, informe o e-mail cadastrado.

![](https://manualsosdocs.gitbook.io/~gitbook/image?url=https%3A%2F%2F4270511437-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FTOkpktW1KcGIR73wpKDq%252Fuploads%252F3DwNDa1LRqJuDLv3NeQ8%252Fimage.png%3Falt%3Dmedia%26token%3De99488a8-c39a-40a5-8a98-c6cfc06bb3ed\&width=768\&dpr=4\&quality=100\&sign=1bb52fb7\&sv=2)
{% endstep %}

{% step %}
Digite sua **senha** _(ou a senha provisória, caso seja o primeiro acesso)._

![](https://manualsosdocs.gitbook.io/~gitbook/image?url=https%3A%2F%2F4270511437-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FTOkpktW1KcGIR73wpKDq%252Fuploads%252Fy6MqZKfIRUJH400AqqVe%252Fimage.png%3Falt%3Dmedia%26token%3D4a45964f-69cb-4cc4-a99b-ccf080e97e23\&width=768\&dpr=4\&quality=100\&sign=f7af8230\&sv=2)
{% endstep %}

{% step %}
Clique botão azul **Entrar** 👉 ![](https://manualsosdocs.gitbook.io/~gitbook/image?url=https%3A%2F%2F4270511437-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FTOkpktW1KcGIR73wpKDq%252Fuploads%252FEFT8TkeP22bKwGamwVQB%252Fimage.png%3Falt%3Dmedia%26token%3D0ca90cee-f8a1-4b27-a51a-6a9fbfbd3720\&width=300\&dpr=4\&quality=100\&sign=ad2687ca\&sv=2)
{% endstep %}
{% endstepper %}

{% hint style="success" %}
Você será levado para o painel inicial da sua instituição
{% endhint %}

</details>

***

## 🛡️Recomendações de Uso e Segurança

Para garantir a segurança das informações e o uso adequado do sistema, recomenda-se que os usuários sigam as boas práticas de utilização da plataforma.

<details>

<summary><strong>Boas práticas de uso</strong></summary>

O acesso ao DocZ deve ser realizado por meio de **credenciais individuais**, sendo proibido o compartilhamento de usuários ou senhas entre pessoas.

Recomenda-se que:

* cada usuário utilize apenas sua própria conta de acesso;
* as permissões sejam atribuídas conforme a função desempenhada;
* acessos de usuários que não utilizam mais o sistema sejam desativados;
* as funcionalidades do sistema sejam utilizadas apenas para fins relacionados às atividades da organização.

Essas medidas contribuem para manter o controle de acesso e a rastreabilidade das operações realizadas na plataforma.

</details>

<details>

<summary><strong>Atualização de senha</strong></summary>

Por motivos de segurança, as senhas de acesso ao sistema possuem **prazo de validade de 90 dias**, sendo necessária a sua atualização periódica.

Além disso, recomenda-se que o usuário altere sua senha sempre que houver suspeita de uso indevido ou comprometimento das credenciais.

A senha é pessoal e intransferível, devendo ser mantida sob sigilo.

</details>

<details>

<summary><strong>Termo de uso e proteção de dados (LGPD)</strong></summary>

O uso do sistema DocZ está condicionado à aceitação do **Termo de Uso e da Política de Privacidade da plataforma**, que estabelecem as responsabilidades dos usuários quanto à utilização adequada do sistema e à proteção das informações armazenadas.

O tratamento de dados pessoais no DocZ segue as diretrizes da **Lei Geral de Proteção de Dados (LGPD)** e das políticas internas de proteção de dados do Grupo SOS Docs, garantindo a confidencialidade, integridade e uso adequado das informações. termo de uso docz - publicado

<figure><img src=".gitbook/assets/termo de uso docz 1.png" alt=""><figcaption></figcaption></figure>

{% file src=".gitbook/assets/termo de uso docz - publicado.pdf" %}

Ao acessar o sistema, o usuário será apresentado a uma mensagem solicitando a **leitura e aceitação dos Termos de Uso e da Política de Privacidade**, confirmando sua ciência sobre o uso da plataforma e o tratamento de dados realizado no sistema.

Caso o termo seja atualizado, o sistema solicitará novamente a **leitura e aceitação do documento**, garantindo que todos os usuários estejam cientes das condições vigentes de utilização da plataforma.

Os usuários devem utilizar o sistema exclusivamente para as finalidades autorizadas e em conformidade com as políticas de segurança e privacidade da organização.

</details>

<details>

<summary><strong>Limitações, Restrições de Uso e Compatibilidades</strong></summary>

Para garantir o correto funcionamento da plataforma DocZ, é importante que os usuários estejam cientes das **limitações técnicas, restrições de uso e ambientes compatíveis** com o sistema.

<mark style="color:blue;">**Limitações técnicas**</mark>

O DocZ é disponibilizado na modalidade **Software como Serviço (SaaS)** e requer **conexão com a internet** para funcionamento.\
O acesso ao sistema é realizado exclusivamente por **navegador web**, sem necessidade de instalação local.

Algumas funcionalidades podem depender de **integrações com serviços externos** ou da infraestrutura do ambiente do cliente.\
O armazenamento e a proteção dos dados são gerenciados pela infraestrutura da plataforma.

***

<mark style="color:blue;">**Restrições de uso**</mark>

Para garantir a segurança da plataforma, devem ser observadas as seguintes restrições:

* acesso permitido apenas a **usuários autenticados e autorizados**;
* **proibição de compartilhamento de credenciais** de acesso;
* utilização do sistema conforme os **níveis de permissão definidos**;
* uso da plataforma apenas para **finalidades autorizadas**, em conformidade com os termos de uso.

***

<mark style="color:blue;">**Compatibilidades**</mark>

O DocZ é acessado por meio de navegadores modernos.

<table data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><p><strong>Navegadores suportados</strong></p><ul><li>Google Chrome</li><li>Microsoft Edge</li><li>Mozilla Firefox</li></ul><p>Recomenda-se o uso de <strong>versões atualizadas</strong>.</p></td></tr><tr><td><p><strong>Sistemas operacionais</strong></p><ul><li>Windows</li><li>macOS</li><li>Linux (compatível com navegadores suportados)<br></li></ul></td></tr><tr><td><p><strong>Certificados digitais</strong></p><p>Quando aplicável, o sistema suporta autenticação ou assinatura com <strong>certificados digitais compatíveis com a ICP-Brasil</strong>.</p></td></tr></tbody></table>

</details>

***

## 🏅 Certificação SBIS <a href="#certificacao-sbis" id="certificacao-sbis"></a>

{% columns %}
{% column width="41.66666666666667%" %}
O sistema DocZ v2026.06, da empresa SOS Docs, recebeu a Certificação SBIS Edição 2021 v5.2 na modalidade de Segurança da Informação (S-RES), no estágio de maturidade Estágio 1 – NGS2.

A certificação atesta que o sistema foi avaliado conforme os requisitos estabelecidos pela Sociedade Brasileira de Informática em Saúde (SBIS) para a modalidade Segurança da Informação (S-RES).
{% endcolumn %}

{% column width="58.33333333333333%" %}
![](https://manualsosdocs.gitbook.io/adm-docz/~gitbook/image?url=https%3A%2F%2F2165951091-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FH2zBMzYHjbRsfnTeRGr3%252Fuploads%252FL3B7tJcuXMjA07XXtVqk%252FSelo_194.png%3Falt%3Dmedia%26token%3D137b6ab2-1e54-4621-939a-3329ce938d8c\&width=768\&dpr=3\&quality=100\&sign=a9b6da7a\&sv=2)

**Certificação:** SBIS Edição 2021 v5.2\
**Sistema Certificado:** DocZ v2026.06\
**Modalidade:** Segurança da Informação (S-RES)\
**Estágio de Maturidade:** Estágio 1 – NGS2\
**Número do** **Certificado:** nº 194
{% endcolumn %}
{% endcolumns %}

> A validade da certificação pode ser consultada na relação oficial de sistemas certificados disponibilizada pela SBIS.
>
> [https://sbis.org.br/certificacoes/certificacao-software/sistemas-certificados/](https://sbis.org.br/certificacoes/certificacao-software/sistemas-certificados/)

<details>

<summary><strong>O que é a SBIS?</strong></summary>

A **Sociedade Brasileira de Informática em Saúde (SBIS)** é uma entidade científica sem fins lucrativos fundada em 1986, dedicada ao desenvolvimento e à promoção da tecnologia da informação aplicada à saúde no Brasil.

Entre suas atividades, a SBIS incentiva a pesquisa, o desenvolvimento tecnológico, a disseminação de boas práticas e a certificação de sistemas, contribuindo para a melhoria da qualidade, da segurança e da confiabilidade das soluções utilizadas no setor de saúde.

> Fonte: [https://sbis.org.br/sbis/sobre/](https://sbis.org.br/sbis/sobre/)

</details>

<details>

<summary><strong>O que foi alcançado com a certificação?</strong></summary>

Com a certificação **S-RES – Segurança da Informação**, o DocZ demonstrou conformidade com requisitos voltados à proteção das informações armazenadas e processadas pelo sistema, incluindo aspectos relacionados à confidencialidade, integridade, rastreabilidade, controle de acesso e registro de operações.

A certificação obtida reforça o compromisso do sistema DocZ com boas práticas de governança da informação, gestão documental e segurança dos dados, proporcionando maior confiabilidade para organizações que utilizam a plataforma em seus processos de negócio.

</details>

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
