---
description: 'Versão: Docz v: 2026.12.16.04.632953fc'
icon: bullhorn
---

# Novidades da Versão Publicada em 15/12/2026.

Esta atualização reúne aprimoramentos de monitoramento operacional, solicitações, configurações de projeto, relatórios e integrações, além de correções no fluxo de indexação, pesquisa e segurança.

### Novas funcionalidades e melhorias

{% hint style="info" %}
**Como utilizar as melhorias**

As funcionalidades podem exigir permissões específicas, acesso ao projeto ou parâmetros habilitados. Confira as orientações nas páginas correspondentes antes de testar uma ação.
{% endhint %}

#### Sentinela

O Dashboard Sentinela foi ampliado com cinco abas para as esteiras de documentos e caixas: Posições Monitoradas, Transições Registradas, Sem Movimentação, Gargalos e Impedimentos e Histórico Detalhado. As visões permitem analisar posições, fluxos efetivos, eventos, movimentações e situações de atenção.

#### Ordens de Serviço de empréstimo

<details>

<summary>Quando é possível incluir novos objetos?</summary>

A O.S. precisa ser de empréstimo, estar ABERTA ou EM ATENDIMENTO e o cliente deve permitir a inclusão após abertura. O usuário deve possuir Guarda ou Realizar Solicitação. Somente objetos ARQUIVADOS e ainda não vinculados à mesma solicitação podem ser incluídos.

</details>

Passa a ser possível incluir objetos em ordens de serviço de empréstimo abertas ou em atendimento, respeitando a configuração do cliente, as permissões e as regras de elegibilidade dos objetos. As inclusões são registradas no histórico da solicitação.

#### Configuração dos projetos

A interface de configurações foi reorganizada em abas e subabas, proporcionando melhor localização dos parâmetros de dados do projeto, solicitações, notificações, pesquisa e visualização, digitalização e assinatura, permissões e metadados.

#### Avaliação em lote

<details>

<summary>Por que um objeto pode não aparecer na avaliação?</summary>

O acesso à avaliação não substitui a autorização para acessar a pasta onde o objeto está. Confira a coluna Pasta e as permissões concedidas pelo responsável do projeto.

</details>

A avaliação em lote passa a considerar as permissões por pasta. A coluna Pasta auxilia na identificação da pasta a que o objeto pertence.

#### Relatórios

* No relatório analítico de arquivos, as abas do Excel passam a ser identificadas pelos nomes das pastas, em vez dos identificadores.
* No relatório de Storage, os campos selecionados da posição atual por projeto passam a ser apresentados em uma aba separada do Excel, mantendo os dados gerais na aba principal.

#### Suporte

O acesso ao suporte disponível no sistema passa a direcionar o usuário para o Yuupe.

#### Integrações

As integrações de SLA, ocupação de caixas por endereço e faturamento por linhas de serviço foram ampliadas. As especificações de API e integrações destinam-se à documentação técnica.

### Correções operacionais

* Ajustes na indexação, incluindo o comportamento de imagem e o avanço automático para o próximo documento pendente na caixa.
* Correção da apresentação de documentos excluídos nos resultados da pesquisa da pasta Documentos.
* Correção do salvamento da justificativa obrigatória e do vínculo com o versionamento em alterações de documentos finalizados.
* Obrigatoriedade de definir nova senha no procedimento de recuperação de senha.

### Comunicação de mudança futura

Foi comunicada a obrigatoriedade de validação por token para finalização de ordens de serviço digitais a partir de 01/01/2027. Trata-se de uma alteração anunciada para data futura, que deve ser confirmada no ambiente após a implantação.

<figure><img src="../../.gitbook/assets/image (730).png" alt=""><figcaption></figcaption></figure>



🚀 Seguimos evoluindo o DocZ com foco em conformidade SBIS, segurança digital, rastreabilidade, integração e eficiência operacional.

{% hint style="info" %}
Ficou com dúvidas ou quer saber mais? Fale com o time de Suporte
{% endhint %}



<a href="../" class="button secondary" data-icon="circle-left">Voltar</a>
