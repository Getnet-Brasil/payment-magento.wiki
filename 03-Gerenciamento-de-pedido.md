# Cartão de crédito

O gerenciamento de pedido está diretamente relacionado com o perfil de "Ação do Pagamento" configurado no método de pagamento.

## Autorização - Captura Tardia
"Ação do Pagamento" definda como "Autorização". 

Nessa ação o valor da venda é "reservado" no cartão do cliente por um prazo de até 7 dias corridos, 

Nesse cenário o fluxo de pagamento será:

1. O consumidor finaliza a compra.
2. O pedido ficará definido com Pagamento em revisão (state "payment_review").
3. Após o pedido você poderá decidir pelo prazo de até 7 dias:

### Aceitar o Pagamento
O que irá gerar uma Fatura (Invoice) definida como paga em sua loja e o valor dela será capturado no cartão do cliente.

### Negar o Pagamento
O pedido é definido com Cancelado (state canceled) e o valor é desautorizado junto ao cartão do cliente.

> :warning: **Atenção**: Se o prazo de **7 dias** para a decisão de capturar ou negar não for respeitado a venda será cancelada na Getnet e você deverá cancelar manualmente em sua loja.

## Autorização e Captura - Captura Instantânea
"Ação do Pagamento" definida como "Autorização e Captura".

Nesse processo a venda já irá gerar uma fatura definida como paga.

## Reembolso
Você pode realizar um reembolso online ou offline, seja no valor total ou parcial.
Lembrando que apenas reembolso online terá comunicação com a Getnet e terá o reembolso efetuado na fatura de cartão de crédito do cliente.


# Boleto ou Pix

Dada a definição da "Ação do Pagamento" como "Pedido" o seguinte cenário está disponível

1. O consumidor finaliza a compra
2. O pedido é definido como Pendente (state "new")
3. O pedido terá atualização automática assim que ocorre a sua baixa, seja ela com a captura do pagamento ou o cancelamento do pedido.

> :warning: **Atenção**: Ações como "Cancelar", "Faturar" (no método off-line) pode ser realizadas pelo administrador da loja, no entanto não terá nenhum reflexo o status final da venda junto ao Santander.

## Notificação
> :warning: **Atenção**: Para receber CallBack é necessário enviar email para solicitar liberação da url, para suporte.edigital@getnet.com.br.

Após configurar os CallBack em sua conta Getnet haverá a comunicação com o seu site para definir os status finais desse pedido, que podem ser:

Processado - Processing
Para um pagamento recebido, onde é criada como a criação de uma fatura (invoice) definida como paga.

Cancelada - Canceled
Quando o consumidor não realizou o pagamento.

## Reembolso
Só está disponível o reembolso off-line que deve ser efetuado diretamente entre a loja e o consumidor.