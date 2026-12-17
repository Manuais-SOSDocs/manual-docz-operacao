# Aba - Versões

A aba **Versões** permite acompanhar todo o histórico de alterações realizadas no objeto, garantindo rastreabilidade, transparência e controle sobre as modificações efetuadas ao longo do seu ciclo de vida.

Cada alteração registrada gera uma nova versão, permitindo consultar quando a modificação ocorreu, quem a realizou e quais informações foram alteradas.

{% hint style="info" %}
Nem todos os usuários possuem permissão para visualizar ou restaurar versões. Em caso de dúvidas, entre em contato com o gerente de projeto ou suporte da equipe SOS Docs.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/image (566).png" alt=""><figcaption></figcaption></figure>

📌 **Informações disponíveis na aba:**

{% columns %}
{% column %}
* **Versão:** número sequencial de controle da versão do documento.
* **Operações:** tipo de ação realizada, como `UPDATE`, indicando que houve uma modificação.
* **Responsável:** quem foi o responsável direto pela ação.
* **Data:** data em que a versão foi registrada no sistema.
{% endcolumn %}

{% column %}
* **Usuário:** nome ou e-mail do usuário que realizou a modificação.
* **🔍 Ícone de lupa:** Ao clicar no ícone de **lupa**, o sistema exibe uma ficha detalhada com os metadados completos do documento naquela versão específica e o comparativo com versões anteriores.
{% endcolumn %}
{% endcolumns %}

{% hint style="info" %}
🧠 **Você sabia?**

No DocZ, quando você **versiona** um arquivo, os **metadados de todas as versões** são preservados para garantir rastreabilidade. As versões anteriores não ficam visíveis para o usuário logado, mas podem ser acessadas diretamente no repositório técnico — nesse caso, é necessário acionar o **suporte do grupo SOSDocs**.

Já ao **substituir**, apenas o arquivo mais recente permanece disponível na interface do usuário, sem manter as versões anteriores para consulta.

👉 Em resumo: **versionar = histórico técnico** | **substituir = manter só a versão atual**.
{% endhint %}

***

##### **Comparação entre versões**

Ao clicar no ícone de **lupa**, o sistema exibe um comparativo detalhado entre a versão selecionada e a versão atual do objeto.

Nessa visualização é possível identificar exatamente quais metadados foram alterados, facilitando auditorias, validações e análises de alterações realizadas ao longo do tempo.

Os campos que sofreram modificações são destacados visualmente pelo sistema, permitindo localizar rapidamente as diferenças entre as versões comparadas.

<figure><img src="../../../../.gitbook/assets/image (564).png" alt=""><figcaption><p>Para visualizar o comparativo, deve-se clicar no ícone da lupa</p></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (565).png" alt=""><figcaption><p>Abrirá a pop-up, onde o usuário poderar escolher a versão que deseja comparar.</p></figcaption></figure>

**Controle de rastreabilidade**

O histórico de versões é utilizado para registrar alterações realizadas manualmente pelos usuários e também modificações executadas automaticamente pelo sistema, como processos de reclassificação, atualização de temporalidade e recálculo de prazos documentais.

> Importante: o versionamento preserva o histórico das informações do objeto, permitindo consultar alterações realizadas ao longo do tempo e garantindo conformidade com requisitos de auditoria e rastreabilidade documental.

### <mark style="color:red;">Histórico de mudanças da Etapa Documental</mark>

{% hint style="info" %}
<mark style="color:red;">**Requisitos de acesso**</mark>

<mark style="color:red;">Possuir acesso ao objeto e autorização para visualizar seu histórico. O parâmetro Visualizar Versões deve estar habilitado no projeto. A consulta não concede automaticamente permissão para restaurar uma versão.</mark>
{% endhint %}

<mark style="color:red;">O metadado Etapa Documental é apresentado no histórico da aba Versões, junto aos demais campos alterados. Ao consultar ou comparar versões de um objeto, verifique a alteração da etapa e as demais informações registradas na versão correspondente, como data e usuário, quando disponíveis.</mark>

<mark style="color:red;">A aba Versões permite rastrear alterações de metadados do objeto; o Dashboard do Sentinela oferece uma visão complementar das movimentações operacionais das esteiras monitoradas.</mark>

<details>

<summary>[novo] Por que a mudança de etapa aparece nas versões?</summary>

<mark style="color:red;">A etapa documental também é uma informação do objeto. Quando a alteração é registrada no histórico, é possível comparar os valores e conferir quando e por quem ocorreu a mudança. O histórico ajuda a compreender a situação anterior sem modificar o registro.</mark>

</details>

<details>

<summary>[novo] Versão do objeto ou versão do arquivo?</summary>

<mark style="color:red;">A aba Versões registra alterações das informações do objeto, como a etapa documental. As versões de arquivos digitais dizem respeito ao conteúdo dos arquivos. Para uma dúvida sobre movimentações de etapas e status monitorados, consulte também o Sentinela; uma consulta não substitui a outra.</mark>

</details>

<a href="./" class="button secondary" data-icon="circle-left">Voltar</a>
