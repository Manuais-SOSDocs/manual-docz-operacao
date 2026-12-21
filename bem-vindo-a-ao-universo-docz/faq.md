---
description: >-
  Encontre aqui respostas rápidas para as dúvidas mais comuns sobre o sistema.
  Caso não encontre o que precisa, entre em contato com nosso suporte.
hidden: true
icon: question
---

# FAQ

#### **🔍 Acesso e Navegação**

<details>

<summary>Como acesso o sistema DocZ?</summary>

Após o seu cadastro ser concluído no sistema pelo Suporte do Grupo SOS Docs, você receberá um e-mail automático com as informações de acesso (login e senha).

👉 Para acessar o sistema **DocZ**, [clique aqui](https://docz.sosdocs.com.br/Docz/login).\
📘 Para ver o passo a passo de como realizar o login, [clique aqui](https://manualsosdocs.gitbook.io/manual-docz/inicio/explore-o-docz#como-acessar-o-docz).

<sub>Caso não tenha recebido o e-mail ou encontre dificuldades para acessar, entre em contato com o suporte do Grupo SOS Docs.</sub>

</details>

<details>

<summary>Esqueci minha senha. E agora?</summary>

Na tela de login do sistema DocZ, clique na opção **"Recuperar senha"**.\
Em seguida, siga as instruções que serão enviadas automaticamente para o **e-mail cadastrado**.

<div align="left"><figure><img src="https://4270511437-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FTOkpktW1KcGIR73wpKDq%2Fuploads%2F84gEkhLY1kqvGGbyiLRw%2Fimage.png?alt=media&#x26;token=8d912e11-2b3c-48b7-9491-3cb3d1545ada" alt="" width="146"><figcaption></figcaption></figure></div>

📌 **Importante:** Caso não receba o e-mail de recuperação, verifique sua caixa de spam ou entre em contato com o suporte da sua unidade.

</details>

#### 📑 Projetos e Configuração

<details>

<summary>Qual a diferença entre Cliente e Projeto?</summary>

O Cliente representa a organização que utiliza o DocZ, como uma empresa ou instituição.

Já o Projeto corresponde a um ambiente de gestão documental criado para atender uma necessidade específica desse cliente. Cada projeto possui suas próprias configurações, estrutura de pastas, campos, formulários, usuários, permissões e regras de negócio.

Um mesmo cliente pode possuir vários projetos independentes.

</details>

<details>

<summary>O que preciso configurar antes de começar a indexação?</summary>

Antes de iniciar a indexação de documentos, recomenda-se que o projeto esteja devidamente configurado, incluindo:

Estrutura de pastas;

Campos;

Formulários;

Departamentos e Localizações (quando utilizados);

Tabela de Temporalidade;

Tipos de Objeto;

Permissões de usuários;

Regras do projeto.

Essas configurações garantem que os documentos sejam cadastrados corretamente e conforme os padrões definidos pela organização.

</details>

<details>

<summary>Posso alterar um projeto depois que ele já possui documentos?</summary>

Sim. Algumas configurações do projeto podem ser alteradas mesmo após o início da utilização.

Entretanto, alterações em elementos como campos, formulários, estrutura documental ou regras podem impactar documentos já cadastrados, pesquisas, relatórios, integrações e funcionalidades relacionadas.

Por esse motivo, recomenda-se avaliar cuidadosamente qualquer alteração em projetos que já possuam acervo documental.

</details>

<details>

<summary>Qual a diferença entre Campos, Formulários e Pastas?</summary>

Esses três componentes possuem funções distintas e complementares:

Campos: representam as informações que serão preenchidas durante a indexação dos documentos, como Número do Processo, CPF, Data, Assunto ou Identificador Cliente.

Formulários: agrupam os campos de indexação e definem quais informações serão apresentadas ao usuário durante o cadastro dos documentos.

Pastas: organizam os documentos dentro do projeto e determinam quais formulários poderão ser utilizados em cada estrutura documental.

De forma simplificada:

Campos → compõem os Forms → que são utilizados nas Pastas.

</details>

<details>

<summary>Como funciona a Tabela de Temporalidade?</summary>

A Tabela de Temporalidade define o ciclo de vida dos documentos.

Nela são configurados aspectos como:

Classificação documental;

Prazo de guarda;

Destinação final (Eliminação ou Guarda Permanente);

Datas utilizadas para cálculo do prazo de guarda.

Com base nessas configurações, o DocZ calcula automaticamente a data de destinação documental e identifica os documentos aptos para processos como expurgo ou recolhimento.

<table data-view="cards"><thead><tr><th align="center"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td align="center">Tabela de temporalidade</td><td><a href="../menu-docz/gestao-documental/tabela-de-temporalidade.md">tabela-de-temporalidade.md</a></td></tr><tr><td align="center">Calcular prazo de guarda</td><td><a href="../menu-docz/gestao-documental/calcular-prazo-de-guarda.md">calcular-prazo-de-guarda.md</a></td></tr><tr><td align="center">Controle de prazos e dest.</td><td><a href="../menu-docz/gestao-documental/controle-de-prazos-e-destinacoes.md">controle-de-prazos-e-destinacoes.md</a></td></tr></tbody></table>

</details>

<details>

<summary>O que acontece se eu alterar um campo que já está sendo utilizado?</summary>

Depende do tipo de alteração realizada.

Alterações como nome de exibição, descrição ou obrigatoriedade normalmente passam a valer para os novos cadastros e para a interface do sistema.

Já alterações estruturais, como tipo do campo, regras de preenchimento, exclusão ou mudanças que afetem os dados armazenados, podem impactar documentos já indexados, pesquisas, formulários, relatórios e integrações.

Antes de realizar alterações em campos utilizados pelo acervo documental, recomenda-se avaliar os impactos e, sempre que possível, realizar testes em um ambiente de homologação antes da aplicação em produção.

</details>

<details>

<summary>Por que consigo editar um projeto, mas não outro?</summary>

As autorizações são definidas por projeto. A regra Gerenciar de um projeto não permite alterar automaticamente os demais. Sem a autorização correspondente, o usuário pode consultar informações disponíveis, mas não editar parâmetros, campos ou formulários.

{% hint style="info" %}
Para mais informações acione o suporte do grupo SOSDOCS
{% endhint %}

</details>

<details>

<summary>O que acontece ao alterar um parâmetro?</summary>

Parâmetros determinam como determinadas ações funcionam naquele projeto.

_Por exemplo, exigir justificativa ao alterar objetos faz com que o usuário precise informar a razão da mudança quando a regra se aplicar. Confirme com o responsável antes de salvar, pois a alteração pode afetar a operação de outros usuários._

</details>

#### **📂 Pesquisa e Consulta**

<details>

<summary>Como faço uma busca rápida por documentos ou caixas?</summary>

👉 Para localizar documentos ou caixas no sistema de froma rápida, siga o passo a passo completo [**clique aqui**](../menu-docz/pesquisar/como-pesquisar-objetos/).

</details>

<details>

<summary>Achei o documento desejado, mas está vazio. O que fazer?</summary>

👉 Isso indica que o documento foi registrado no inventário, mas ainda não foi digitalizado.\
Para prosseguir, selecione o documento e solicite a digitalização.\
Se precisar de ajuda sobre como fazer a solicitação, siga as instruções clicando [**aqui**](../menu-docz/pesquisar/como-fazer-solicitacoes-de-objeto.md).

</details>

<details>

<summary>Não estou conseguindo localizar uma caixa ou documento no sistema. O que devo fazer?</summary>

Essas situações podem ser resolvidas com o nosso time de suporte.\
Para abrir um chamado de forma rápida e organizada [**clique aqui**](../menu-docz/painel.md#menu-lateral-esquerdo-1).

</details>

<details>

<summary>Mais de um usuário pode assinar o mesmo arquivo?</summary>

🖋️ **Sim!** Agora o sistema permite que **vários usuários realizem assinaturas (chancelas)** no mesmo arquivo, mesmo após a primeira assinatura já ter sido feita.

🔁 O **ícone de assinatura permanece ativo** para os demais usuários habilitados, permitindo a continuidade do fluxo de validação conforme necessário.

👁️ Além disso, ao clicar no ícone **“arquivo assinado”**, é possível **visualizar todas as assinaturas anteriores**, trazendo **transparência e rastreabilidade** para os processos que exigem validação em etapas ou por múltiplos responsáveis.

</details>

<details>

<summary>Por que a Pesquisa Full Text não retorna resultados?</summary>

Para que a Pesquisa Full Text funcione corretamente, alguns requisitos devem ser atendidos:

* O projeto deve possuir o recurso de OCR (Reconhecimento Óptico de Caracteres) habilitado;
* Os documentos devem ter sido processados e indexados pelo mecanismo de pesquisa;
* O ambiente deve possuir o serviço de indexação Full Text devidamente configurado.

Se a pesquisa não retornar resultados, verifique com o administrador do sistema ou com a equipe de suporte se o recurso está habilitado para o projeto e se a indexação dos documentos foi realizada.

</details>

#### 📝 **Indexação**

<details>

<summary>Como alterar metadados?</summary>

Os metadados podem ser alterados diretamente na View Object.

Para isso:

1. Localize o documento desejado.
2. Abra a View Object.
3. Acesse a aba Detalhes.
4. Altere os campos permitidos.
5. Clique no ícone Salvar Metadados.

A edição somente estará disponível para usuários que possuam a permissão de Indexador ou outra permissão equivalente configurada pelo administrador do sistema.

</details>

<details>

<summary>É possível substituir um arquivo sem perder o histórico?</summary>

Sim. O DocZ permite substituir arquivos mantendo a rastreabilidade das alterações, desde que a funcionalidade de versionamento esteja disponível e o usuário possua a permissão Versionar Arquivo.

Ao realizar a substituição, o sistema cria uma nova versão do documento, preservando o histórico de versões anteriores, que pode ser consultado na aba Versões.

</details>

<details>

<summary>Posso editar um documento depois de indexado?</summary>

Sim. Desde que o usuário possua a permissão necessária, os metadados do documento podem ser alterados após a indexação.

Dependendo das configurações do projeto, determinadas alterações podem exigir justificativa, gerar uma nova versão do documento ou ficar registradas na Trilha de Auditoria, garantindo a rastreabilidade das modificações realizadas.

</details>

#### **📋Solicitações e Ordem de Serviço**

<details>

<summary>Recebo uma mensagem de bloqueio por status ao tentar solicitar uma caixa. Como resolver?</summary>

Essas situações podem ser resolvidas com o nosso time de suporte.\
Para abrir um chamado de forma rápida e organizada [**clique aqui**](../menu-docz/painel.md#menu-lateral-esquerdo-1)

</details>

<details>

<summary>Como personalizar a assinatura na Ordem de Serviço</summary>

Sim! Agora você pode escolher como a assinatura aparece nas Ordens de Serviço do DocZ. As opções são:

* Nome do cliente
* Nome do projeto
* Nome do cliente + projeto

{% hint style="success" %}
📩 **Quer ativar?**\
É só abrir um chamado informando o modelo que você prefere. A gente cuida do resto!
{% endhint %}

</details>

<details>

<summary>Como confirmar meu atendimento usando o token da Ordem de Serviço?</summary>

Após a solicitação ser realizada, o solicitante — e os destinatários, caso adicionados — receberão um e-mail com:

* O PDF da ordem de serviço.
* O código para validação no corpo da mensagem.

<figure><img src="https://4270511437-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FTOkpktW1KcGIR73wpKDq%2Fuploads%2FXwy4oT1jE83wdBj3p1OD%2Fmenu%20smart%20(1).png?alt=media&#x26;token=4235e03c-f50d-4b81-8c39-780a3fc02091" alt="" width="563"><figcaption></figcaption></figure>

No momento de receber ou retirar os objetos solicitados, o solicitante deve fornecer esse código ao funcionário do grupo **SOS Docs** para validar o atendimento.

Após a validação, o solicitante receberá um e-mail com a confirmação do atendimento.

<figure><img src="https://4270511437-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FTOkpktW1KcGIR73wpKDq%2Fuploads%2FL7iIa7HYFMlmRMzikbC3%2Fmenu%20smart%20(2).png?alt=media&#x26;token=4a7334b1-a779-4b95-a9df-85c8bd4761b3" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Dica:** participe da pesquisa contando como foi sua experiência. É rápido e ajuda a melhorarmos cada vez mais!
{% endhint %}

</details>

<details>

<summary>O que acontece após a conclusão de uma Ordem de Serviço?</summary>

Após a conclusão da Ordem de Serviço, o DocZ executa automaticamente as ações previstas para o tipo de destinação realizado.

Dependendo da configuração do projeto, o sistema poderá:

* atualizar o status documental;
* alterar a etapa documental;
* registrar todas as operações na Trilha de Auditoria;
* remover os arquivos físicos em processos de expurgo;
* preservar os metadados configurados para retenção;
* encaminhar documentos para o RDC-Arq nos processos de recolhimento, quando aplicável.

Todas as alterações ficam registradas no sistema, garantindo a rastreabilidade e a conformidade com as regras de gestão documental adotadas pela organização.

</details>

<details>

<summary>Como acompanhar o andamento de uma O.S.</summary>

Para acompanhar uma Ordem de Serviço:

1. Acesse Solicitações > Todas as Solicitações.
2. Localize a O.S. utilizando os filtros de pesquisa, se necessário.
3. Clique no ícone da lupa para visualizar seus detalhes.

Na tela da Ordem de Serviço é possível consultar:

* situação atual da solicitação;
* responsável pelo atendimento;
* histórico de ocorrências;
* documentos vinculados;
* informações sobre transporte, quando aplicável.

</details>

<details>

<summary>Como cancelar uma Ordem de Serviço?</summary>

O cancelamento de uma Ordem de Serviço somente pode ser realizado por usuários com a permissão adequada e enquanto a O.S. estiver em um status que permita essa operação.

Para cancelar uma O.S.:

1. Acesse **Solicitações >** **Todas as Solicitações**.
2. Localize a Ordem de Serviço desejada.
3. Na última coluna da grade, clique no botão [**Cancelar**](../menu-docz/solicitacoes/solicitacoes-abertas.md#cancelar-o.s).
4. Confirme a operação.

Após o cancelamento, o status da Ordem de Serviço será atualizado e a ocorrência ficará registrada no histórico da solicitação e, quando aplicável, na **Trilha de Auditoria**.

> **Importante:** o cancelamento pode ser desfeito em até **48 horas**. Nesse período, a Ordem de Serviço poderá ser **reiterada**, retornando ao fluxo normal de atendimento.

</details>

<details>

<summary>Qual a diferença entre Expurgo, Recolhimento, Transferência, Movimentação e Saída Definitiva?</summary>

Esses tipos de Ordens de Serviço possuem finalidades diferentes dentro da gestão documental e devem ser utilizados conforme a situação do documento ou da caixa.

<table><thead><tr><th width="145.22222900390625">Tipo de O.S.</th><th>Quando utilizar</th></tr></thead><tbody><tr><td><strong>Expurgo</strong></td><td>Utilize quando documentos ou caixas já cumpriram seu prazo de guarda e possuem <strong>eliminação</strong> como destinação final na Tabela de Temporalidade. Após a conclusão da O.S., os documentos são eliminados conforme as regras configuradas no sistema.</td></tr><tr><td><strong>Recolhimento</strong></td><td>Utilize quando documentos classificados como <strong>Guarda Permanente</strong> precisam ser recolhidos para preservação definitiva. Dependendo da configuração do projeto, os documentos também poderão ser encaminhados ao <strong>RDC-Arq</strong>.</td></tr><tr><td><strong>Transferência</strong></td><td>Utilize para transferir documentos ou caixas entre unidades de guarda, setores ou fases do arquivo, preservando sua custódia e continuidade administrativa. Não altera a destinação final do documento.</td></tr><tr><td><strong>Movimentação</strong></td><td>Utilize para registrar o deslocamento físico temporário de caixas ou documentos entre locais, como depósitos, setores ou unidades. O objetivo é controlar a localização do acervo durante sua movimentação.</td></tr><tr><td><strong>Saída Definitiva</strong></td><td>Utilize quando documentos ou caixas deixam permanentemente a custódia da instituição, sem previsão de retorno, conforme as regras administrativas e arquivísticas aplicáveis.</td></tr></tbody></table>

**Em resumo:**

* **Expurgo:** elimina documentos.
* **Recolhimento:** encaminha documentos de guarda permanente para preservação definitiva.
* **Transferência:** transfere documentos entre unidades ou fases do arquivo.
* **Movimentação:** controla deslocamentos físicos temporários.
* **Saída Definitiva:** registra a retirada permanente do acervo da instituição.

</details>

#### **🗄️ Gestão Documental**

<details>

<summary>O que significa um documento estar vencido?</summary>

Um documento é considerado vencido quando a sua Data de Destinação já foi alcançada ou ultrapassada.

Isso não significa que o documento será eliminado automaticamente. Significa apenas que ele está apto para avaliação e, conforme sua destinação prevista na Tabela de Temporalidade, poderá seguir para um processo de Expurgo ou Recolhimento, mediante autorização e execução das etapas previstas.

</details>

<details>

<summary>O que é Prazo Adicional de Guarda?</summary>

O Prazo Adicional de Guarda é um período complementar, informado em anos, que pode ser acrescentado ao prazo de guarda originalmente definido na Tabela de Temporalidade.

Esse recurso é utilizado quando existe a necessidade de manter o documento armazenado por um período superior ao inicialmente previsto, sem alterar a regra de temporalidade da classificação documental.

Sempre que utilizado, o sistema recalcula automaticamente a nova Data de Destinação e registra a operação na Trilha de Auditoria.

</details>

<details>

<summary>Como recalcular o prazo de guarda?</summary>

O recálculo do prazo de guarda pode ser realizado por usuários que possuam a permissão Executar Destinação Documental.

Durante o recálculo é possível:

* alterar a Classificação Documental;
* informar um Prazo Adicional de Guarda;
* registrar uma justificativa para a alteração.

Após a confirmação, o sistema recalcula automaticamente a nova Data de Destinação e atualiza o status do prazo documental.

</details>

<details>

<summary>Quando devo utilizar Recolhimento?</summary>

O Recolhimento deve ser utilizado quando os documentos possuem Guarda Permanente como destinação final.

Nesse processo, os documentos deixam a fase corrente ou intermediária e passam a integrar o acervo permanente da instituição. Dependendo da configuração do projeto, também é possível encaminhá-los ao RDC-Arq (Repositório Arquivístico Digital Confiável) após a conclusão da Ordem de Serviço.

</details>

<details>

<summary>Expurgo Documental e Retenção de Metadados</summary>

Ao concluir uma Ordem de Serviço de **Expurgo**, o DocZ poderá eliminar os dados e os arquivos físicos dos documentos, mantendo apenas os metadados configurados para retenção.

Esse comportamento é definido por parâmetros configurados pelo administrador do projeto, permitindo atender aos requisitos de rastreabilidade e preservação mínima das informações após a eliminação documental.

#### Como funciona o processo de expurgo

Após a conclusão da Ordem de Serviço de Expurgo, o sistema executa automaticamente as seguintes ações:

* atualiza o status do documento para **Expurgado**;
* remove os arquivos físicos vinculados ao documento, quando a eliminação de dados estiver habilitada;
* preserva apenas os metadados configurados para retenção;
* registra todas as operações na Trilha de Auditoria.

Dessa forma, mesmo após a eliminação do conteúdo documental, o sistema mantém informações suficientes para garantir a rastreabilidade da operação.

#### Retenção de metadados após o expurgo

A retenção de metadados é configurada em dois níveis:

* **Projeto:** ative o parâmetro **Eliminar Dados após Conclusão da O.S. de Expurgo** em **Projetos > Editar Projeto** para que o sistema elimine automaticamente os dados e arquivos físicos ao concluir a O.S.
* **Campos:** em **Projetos > Campos**, defina quais metadados deverão ser preservados por meio do parâmetro **Manter Metadado após Eliminação Documental**.

**Campos preservados obrigatoriamente**

Os campos **Identificador SOS**, **Status** e **Usuário** são preservados por padrão e não podem ter a retenção desativada, garantindo a rastreabilidade mínima dos documentos eliminados.

**Após a conclusão do expurgo**

Quando a eliminação é executada:

* o status do documento é atualizado para **Expurgado**;
* os arquivos físicos são removidos;
* os metadados configurados para retenção permanecem disponíveis para pesquisas, relatórios, auditorias e integrações compatíveis;
* todas as operações são registradas automaticamente na **Trilha de Auditoria**, incluindo a Ordem de Serviço, documento afetado, usuário responsável, data e hora, além dos metadados eliminados e preservados.

</details>

#### **🔐 Permissões**

<details>

<summary>Por que não consigo visualizar uma funcionalidade?</summary>

A exibição das funcionalidades no DocZ depende das permissões atribuídas ao usuário e das configurações do projeto. Em alguns casos, também é necessário que determinados parâmetros estejam habilitados.

Se uma funcionalidade não estiver disponível, verifique se:

* seu usuário possui a permissão necessária;
* você tem acesso ao projeto e à pasta correspondente;
* o recurso está habilitado nas configurações do projeto;
* a funcionalidade faz parte dos módulos contratados pela organização.

Caso todos os requisitos sejam atendidos e a funcionalidade continue indisponível, entre em contato com o administrador do sistema ou com o suporte do Grupo SOS Docs.

</details>

<details>

<summary>Como funcionam as permissões de Projeto?</summary>

As permissões de projeto definem quais ações cada usuário pode executar dentro de um projeto específico.

Essas permissões são configuradas pelo administrador e controlam o acesso a funcionalidades como:

* visualização de documentos;
* edição de metadados;
* criação de caixas e documentos;
* digitalização;
* emissão de relatórios;
* destinação documental;
* assinatura digital;
* relacionamentos, entre outras operações.

Um mesmo usuário pode possuir permissões diferentes em projetos distintos.

</details>

<details>

<summary>Qual a diferença entre permissões do usuário, permissões de grupos e permissões da pasta?</summary>

O DocZ utiliza níveis de controle de acesso, cada um com uma finalidade específica.

<table><thead><tr><th width="123">Tipo de permissão</th><th>Finalidade</th></tr></thead><tbody><tr><td><strong>Permissões do Usuário</strong></td><td>Definem quais funcionalidades do sistema o usuário pode utilizar, como pesquisar documentos, emitir relatórios, realizar assinaturas, executar destinações documentais, emitir etiquetas, compartilhar documentos, entre outras ações. Essas permissões são individuais e acompanham o usuário em todos os projetos aos quais ele possui acesso.</td></tr><tr><td><strong>Permissões de Grupos</strong></td><td>Permitem atribuir permissões a um conjunto de usuários simultaneamente. Em vez de configurar cada usuário individualmente, basta adicioná-lo a um grupo para que ele herde as permissões concedidas a esse grupo, facilitando a administração dos acessos.</td></tr><tr><td><strong>Permissões da Pasta</strong></td><td>Controlam as operações que o usuário poderá executar sobre os documentos armazenados em uma determinada pasta do projeto, como visualizar, editar, indexar, excluir, criar relacionamentos e outras ações específicas daquele repositório. Essas permissões podem variar entre pastas do mesmo projeto.</td></tr></tbody></table>

> **Importante:** para executar determinadas funcionalidades, não basta possuir apenas uma das permissões. Em muitos casos, o usuário precisa atender simultaneamente às permissões do sistema e às permissões da pasta. Por exemplo, um usuário pode possuir a permissão para editar metadados, mas não conseguirá alterar um documento se não tiver permissão de **Edição** na pasta onde ele está armazenado. Da mesma forma, um usuário pertencente a um grupo com permissões amplas continuará limitado pelas regras de acesso configuradas para a pasta.

</details>

#### **📖 Conceitos Importantes**

<details>

<summary>O que é o Identificador SOS (ID SOS)?</summary>

O **ID SOS** é um código único gerado pelo sistema DocZ para identificar cada objeto (caixa ou documento).

**Exemplo de ID SOS:**

**Significado de cada parte do código:**

<table><thead><tr><th width="131">Segmento</th><th>Significado</th></tr></thead><tbody><tr><td><strong>CB / CX / DC</strong></td><td>Tipo de objeto:<br>• <strong>CB</strong> – Caixa Box<br>• <strong>CX</strong> – Caixa 20kg<br>• <strong>DC</strong> – Documento</td></tr><tr><td><strong>00100</strong></td><td>Código de guarda vinculado ao projeto</td></tr><tr><td><strong>G1 / G2 / G3 / G4 / UN</strong></td><td>Unidade de armazenamento física:<br>• <strong>G1, G2, G3…</strong> – Galpões do armazenamento<br>• <strong>UN</strong> – Unidade externa, quando não há unidade atribuída</td></tr><tr><td><strong>0000001</strong></td><td>Número sequencial do objeto no projeto.</td></tr><tr><td><strong>SOS</strong></td><td>Identificação da empresa responsável pela gestão do objeto.</td></tr></tbody></table>

{% hint style="warning" %}
Cada ID é **único** e **não pode ser duplicado ou alterado**. Ele permite localizar rapidamente qualquer objeto, garantindo **segurança** e **rastreamento completo**.
{% endhint %}

</details>

<details>

<summary>O que é um DC?</summary>

O Documento (DC) é o objeto documental cadastrado no sistema. Ele representa um conjunto documental ao qual podem ser vinculados um ou mais arquivos digitais, além de seus metadados, histórico, comentários, versões, relacionamentos e demais informações de gestão.

Em outras palavras, o DC é o registro documental, enquanto os arquivos representam seu conteúdo digital.

</details>

<details>

<summary>O que é um Arquivo?</summary>

Um Arquivo é qualquer conteúdo digital vinculado a uma DC.

Podem ser armazenados diferentes tipos de arquivos, como:

* PDF;
* imagens (TIFF, JPEG, PNG etc.);
* vídeos;
* áudios;
* planilhas;
* documentos do Microsoft Office;
* outros formatos suportados pelo sistema.

Uma mesma DC pode possuir um ou mais arquivos associados.

</details>

<details>

<summary>O que é uma Etapa Documental?</summary>

A Etapa Documental representa a fase em que um documento se encontra dentro do fluxo de tratamendo definido pelo projeto.

Ela pode ser utilizada para controlar regras de negócio, automatizar processos e restringir determinadas operações conforme a situação do documento.

</details>

#### 🔁 Integração DocZ × SEI

<details>

<summary>Como funciona o envio de documentos para o SEI?</summary>

O envio ao SEI é realizado de forma automatizada após a conclusão do fluxo documental definido para o projeto. Antes do envio, o documento deve percorrer todas as etapas previstas pela organização, como digitalização, indexação, classificação, avaliação e, quando aplicável, assinatura digital, além de atender aos requisitos e metadados exigidos pela entidade. Após o documento atingir a etapa documental configurada para a integração, geralmente após a assinatura, o DocZ o identifica como apto para envio e a aplicação responsável pela integração realiza automaticamente a transmissão ao SEI, sem necessidade de novas ações do usuário.

</details>

<details>

<summary>O envio para o SEI acontece imediatamente?</summary>

Não. O envio é executado por um serviço de integração que verifica periodicamente os documentos marcados para envio. Durante esse processo, o documento passa pelos status **"Enviando para o SEI"** e, após a conclusão, **"Enviado para o SEI/Concluído"**.

</details>

<details>

<summary>O usuário precisa acessar o SEI para enviar os documentos?</summary>

Não. O usuário apenas marca o documento para envio. A comunicação com o SEI é realizada automaticamente pela integração configurada para o ambiente.

</details>

<details>

<summary>Quais informações são necessárias para que o envio seja realizado?</summary>

Antes do envio, é necessário que o documento possua os metadados obrigatórios definidos para a integração e esteja configurado para visualização externa no SEI. Caso esses requisitos não sejam atendidos, o envio poderá ser recusado.

</details>

<details>

<summary>É possível acompanhar o andamento do envio?</summary>

Sim. O DocZ atualiza automaticamente o status do documento durante todo o processo de integração, permitindo identificar quando ele está em processamento ou quando o envio foi concluído com sucesso.

</details>

<details>

<summary>Todos os projetos utilizam a mesma configuração de integração?</summary>

Não. Os parâmetros da integração podem variar conforme o projeto e as especificações adotadas pelo órgão ou entidade que utiliza o SEI.

</details>



<a href="../" class="button secondary" data-icon="circle-left">Voltar</a>
