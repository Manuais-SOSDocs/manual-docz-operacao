# Espelho de caixa

{% hint style="info" %}
**Requisitos de acesso**

* Possuir **Administrador** ou **Configurar Espelho Personalizado**.
* Ter autorização no projeto em que o espelho será criado ou editado.
{% endhint %}

A funcionalidade **Espelhos de Caixa** permite criar modelos personalizados para visualização e impressão das informações das caixas arquivadas no DocZ.

Por meio dessa funcionalidade, o administrador pode definir quais campos serão exibidos no espelho, como as informações serão organizadas e quais elementos visuais farão parte da impressão, sem necessidade de desenvolvimento ou customizações técnicas.

Cada projeto pode possuir seus próprios espelhos, adaptados às necessidades operacionais e aos padrões exigidos pelo cliente.

<details>

<summary><strong>O que é um Espelho de Caixa?</strong></summary>

O espelho é um modelo visual utilizado para apresentar informações de identificação e classificação de uma caixa arquivística.

Ele pode conter informações como:

* Classificação documental;
* Identificador da caixa;
* Código de barras;
* Prazo de guarda;
* Destinação final;
* Ano inicial e final;
* Campos personalizados do projeto;
* Logo da instituição.

</details>

<figure><img src="../../.gitbook/assets/image (690).png" alt=""><figcaption></figcaption></figure>

#### Como Criar um Espelho de Caixa

{% stepper %}
{% step %}
Acesse:

**Projetos → Selecione o Projeto → Espelhos de Caixa**

A tela exibirá os espelhos já cadastrados para o projeto.
{% endstep %}

{% step %}
Clique em **Novo**.

O sistema abrirá a tela de configuração do espelho.
{% endstep %}

{% step %}
No bloco **Bloco Superior**, informe:

<figure><img src="../../.gitbook/assets/image (691).png" alt=""><figcaption></figcaption></figure>

**Nome do Espelho**

Digite um nome que identifique facilmente o modelo.

Exemplos:

* Caixa RH
* Caixa Contratos
* Caixa Financeiro

**Modelo Base**

Selecione um dos modelos disponíveis.

Os modelos definem apenas a estrutura visual do espelho.

<div><figure><img src="../../.gitbook/assets/image (2) (1) (1) (1) (1).png" alt=""><figcaption><p>Modelo 01</p></figcaption></figure> <figure><img src="../../.gitbook/assets/image (1) (1) (1) (1) (1) (1).png" alt=""><figcaption><p>Modelo 02</p></figcaption></figure> <figure><img src="../../.gitbook/assets/image (2) (1) (1) (1) (1) (1).png" alt=""><figcaption><p>Modelo 03</p></figcaption></figure></div>

**Logo (Opcional)**

Caso deseje exibir a logo no espelho:

1.  Marque a opção **Incluir Logo**;

    <figure><img src="../../.gitbook/assets/image (3) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>
2. Clique em **Selecionar Logo**;
3. Escolha a imagem desejada.

Também é possível definir:

* Posição da logo (Esquerda, Centro ou Direita);
* Modo de exibição (Espaço padrão ou Preencher espaço).
{% endstep %}

{% step %}
Os campos exibidos no espelho são definidos em cada bloco da estrutura.

<table data-card-size="large" data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><p><strong>Bloco Secundário</strong></p><p>Selecione os campos que serão utilizados para identificação e classificação da caixa.<img src="../../.gitbook/assets/image.avif" alt="" data-size="original"></p></td></tr><tr><td><p><strong>Bloco Central</strong></p><p>Selecione o campo principal que será exibido no centro do espelho.<img src="../../.gitbook/assets/image (1).avif" alt="" data-size="original"></p></td></tr><tr><td><p><strong>Bloco de Temporalidade</strong></p><p>Defina os campos relacionados à temporalidade documental.<img src="../../.gitbook/assets/image (2).avif" alt=""></p></td></tr></tbody></table>
{% endstep %}

{% step %}
No bloco **Identificação**, escolha como o código de barras será gerado.

<figure><img src="../../.gitbook/assets/image (4) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

<table data-card-size="large" data-view="cards"><thead><tr><th></th></tr></thead><tbody><tr><td><p><strong>Código SOS</strong></p><p>Utiliza o identificador SOS da caixa.</p><p>Esta opção vem selecionada por padrão.</p></td></tr><tr><td><p><strong>Personalizado</strong></p><p>Permite utilizar:</p><ul><li>Identificador do Cliente (C5)</li><li>Número Concorrente (C11)</li></ul></td></tr></tbody></table>
{% endstep %}

{% step %}
Durante a configuração, acompanhe a prévia exibida na área **Visualização**.

A prévia é atualizada conforme os campos são configurados.
{% endstep %}

{% step %}
Após concluir as configurações:

1. Revise a visualização;
2. Clique em **Salvar**.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
O espelho ficará disponível para utilização nas impressões e consultas do projeto.
{% endhint %}

> A impressão dos espelhos personalizados pode ser realizada no DocZ, acessando o seguinte caminho: **Menu → Pesquisar →** [**Espelhos Personalizados**](../pesquisar/espelho-personalizado.md).

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
