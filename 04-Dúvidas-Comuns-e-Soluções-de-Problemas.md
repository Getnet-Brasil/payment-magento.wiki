## Dúvidas Comuns

### Autenticação
<details>
<summary>
<i>Onde obter as informações de credenciais?</i>
</summary>

Para o Ambiente de produção, os dados estão disponíveis em:

[Minha Conta > Produtos e Serviços > Chaves de autenticação Plataforma Digital](https://minhaconta.getnet.com.br/produtos-servicos/chaves)

> :warning: **Atenção**: As suas chaves ficam codificadas depois de 7 dias que criou a conta Getnet. Após esse prazo você precisa entrar em contato com 4020-4009.

No Ambiente Sandbox:

[Menu Configurações](https://developers.getnet.com.br/dashboard#/api)

</details>

<details>
<summary>
<i>Erro 401</i>
</summary>

Para realizar vendas é necessário configurar suas [credenciais](https://github.com/Getnet-Brasil/payment-magento/wiki/02-Configura%C3%A7%C3%A3o#credenciais).

Além disso é necessário ativar o cron da loja:
```ssh
bin/magento cron:install
```
**Ou criar um cron exclusivo** para a getnet
```ssh
crontab -e
*/15 * * * * /usr/bin/php /var/www/html/bin/magento cron:run --group getnet_paymentmagento_base
```

Alternativamente você ainda pode antes de cada teste rodar a geração do token manualmente:
```ssh
bin/magento getnet:basic:referesh_token
```

> :warning: **Atenção**: Os ambientes de Produção, Sandbox ou Homolog, possuem credenciais exclusivas para cada uma delas.

</details>

<details>
<summary>
<i>Eu não posso configurar o cron em minha loja, o que faço?</i>
</summary>

É realmente necessário que a rotina de atualização do token de pagamento seja efetuada, em nosso módulo entregamos ao cron da Magento essa tarefa, no entanto como medida alternativa você pode:

Rodar apenas o grupo de tarefas Getnet

Abra o crontab do servidor:
```ssh
crontab -e
```

Insira o código baixo no arquivo e salve, lembrando de editar o caminho da root da sua magento.

```ssh
*/15 * * * * /usr/bin/php /var/www/html/bin/magento cron:run --group getnet_paymentmagento_base
```

Ou implementar apenas a execução de refresh do token

```ssh
*/15 * * * * /usr/bin/php /var/www/html/bin/magento getnet:basic:referesh_token
```
Note que nesse cenário o serviço de conciliação de status não irá ser acionado, por isso não aconselhamos essa ação.

</details>

### Realização de Testes

<details>
<summary>
<i>Preciso homologar esse módulo?</i>
</summary>

Não, esse módulo já foi homologado pela Getnet.

</details>
<details>
<summary>
<i>Como obter suporte?</i>
</summary>

Você pode desde reportar um [issues](https://github.com/Getnet-Brasil/payment-magento/issues) ou ainda caso precise informar dados restritos encaminhar um email para getnet@o2ti.com

</details>
<details>
<summary>
<i>Posso realizar teste diretamente em produção?</i>
</summary>

Não é recomendado que faça teste em produção, no entanto os métodos de pagamentos por **Pix** ou **Boleto Bancário**, não afetaria o score da análise de risco, mas lembre-se que pode ser cobrado por sua geração. Use o ambiente de Sandbox para testes gratuitos.

> :warning: **Atenção**: Nunca realize teste no ambiente de produção com o meio de pagamento por cartão de crédito.

</details>
<details>
<summary>
<i>Como realizar um teste?</i>
</summary>

Você precisa criar uma conta no [ambiente sandbox](https://developers.getnet.com.br/register) da Getnet. E então configurar o módulo para esse novo ambiente.

</details>

<details>
<summary>
<i>Qual número de cartão eu posso usar para teste?</i>
</summary>

Quando o ambiente está definido como **sandbox**, você pode usar qualquer número válido, que pode ser gerado por [aqui](https://www.4devs.com.br/gerador_de_numero_cartao_credito).

Você ainda pode testar cenários específicos como por exemplo:

|Bandeira|Número do Cartão|Tipo de Teste|Resultado do Teste|
|:---:|--- |--- |--- |
|![Mastercard](https://github.com/Getnet-Brasil/payment-magento/raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5155901222280001|Transação Autorizada|:heavy_check_mark: Transação Aprovada|
|![Visa](https://github.com/Getnet-Brasil/payment-magento/raw/Magento%402.4.6/view/base/web/images/cc/vi.svg)|4012001037141112|Transação Autorizada|:heavy_check_mark: Transação Aprovada|
|![Mastercard](https://github.com/Getnet-Brasil/payment-magento/raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5155901222270002|Transação Não Autorizada|:no_entry_sign: Cartão Inválido|
|![Mastercard](https://github.com/Getnet-Brasil/payment-magento/raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5155901222260003|Transação Não Autorizada|:no_entry_sign: Cartão Vencido|
|![Mastercard](https://github.com/Getnet-Brasil/payment-magento/raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5155901222270004|Transação Não Autorizada|:no_entry_sign: Estabelecimento Inválido|
|![Mastercard](https://github.com/Getnet-Brasil/payment-magento/raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5155901222270005|Transação Não Autorizada|:no_entry_sign: Saldo Insuficiente|
|![Mastercard](https://github.com/Getnet-Brasil/payment-magento/raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5155901222270006|Transação Não Autorizada|:no_entry_sign: Autorização Recusada|
|![Mastercard](https://github.com/Getnet-Brasil/payment-magento/raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5155901222270007|Transação Não Autorizada|:no_entry_sign: Transação Não Processada|
|![Mastercard](https://github.com/Getnet-Brasil/payment-magento/raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5155901222270008|Transação Não Autorizada|:no_entry_sign: Excede o Limite de Retiradas|

</details>

### Notificações - Webhook - CallBack
<details>
<summary>
<i>Como configurar o Webhook</i>
</summary>

Você deve obter a url de configuração em 
> Lojas > Configurações > Vendas > Formas de Pagamento > Getnet > Notificações
![image](https://github.com/Getnet-Brasil/payment-magento/assets/1786389/43967a21-e1f5-43a3-afb5-62251ea5de63)

A url de notificação é composta por:
{{seu_site}}/getnet/notification/{{metodo}}/seller_id/{{seu_seller_id}}

::warning:: Atenção: Para receber CallBack é necessário enviar email para solicitar liberação da url, para suporte.edigital@getnet.com.br.

Após configurar os CallBack em sua conta Getnet haverá a comunicação com o seu site para definir os status finais desse pedido, que podem ser:
</details>

## Soluções de Problemas
<details>
<summary>
<i>Erro - O pagamento por boleto</i>
</summary>

Apenas clientes do banco Santander podem emitir boletos.

Caso já seja um cliente do banco Santander entre em contato com seu gerente de contas Santander, para obter:

- Definir o certificado digital como o da Getnet
- O convênio deve estar vinculado a caixa postal da Getnet
- E contrato CISA

Após obtido, deve se encaminhar as informações para suporte da [Getnet](mailto:suporte.edigital@getnet.com.br?subject=Boleto).


</details>

## Compatibilidade

<details>
<summary>
<i>Magento 2.4.6+</i>
</summary>

Compatível com nossa branch [Magento@2.4](https://github.com/Getnet-Brasil/payment-magento/tree/Magento%402.6) e versionado com 103.x.

É necessário ter o cron ativo e configurado.

</details>

<details>
<summary>
<i>Magento 2.4.0 até 2.4.5-x</i>
</summary>

Compatível com nossa branch [Magento@2.4](https://github.com/Getnet-Brasil/payment-magento/tree/Magento%402.4) e versionado com 102.x.

É necessário ter o cron ativo e configurado.

</details>

<details>
<summary>
<i>Magento 2.3.0 até 2.3.x</i>
</summary>

Compatível com nossa branch [Magento@2.3](https://github.com/Getnet-Brasil/payment-magento/tree/Magento%402.3) e versionado com 101.x.

É necessário ter o cron ativo e configurado.

</details>