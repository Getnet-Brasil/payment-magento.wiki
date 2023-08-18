A configuração do nosso meio de pagamento em sua loja deverá ser feita em:

Lojas > Configurações > Configuração > Vendas > Forma de pagamento


# Credenciais
Aqui será definido a configuração global do método de pagamento.

![image](https://user-images.githubusercontent.com/1786389/208671324-a09aec62-8139-4dfb-8585-d2e5a8846c8f.png)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|Nome da Loja|Website|Insira o nome a ser exibido na fatura.|
|Dinâmico Mcc|Website|Insira o código do seu MCC. Consulte seu gerente de contas Getnet para obter esse valor.|
|Ambiente|Website|Defini onde será processado o pagamento. Opção: Produção/Sandbox/Homologação|
|Seller Id|Website|Esse valor está presente em sua conta Getnet.|
|Client Id|Website|Esse valor está presente em sua conta Getnet.|
|Secret Id|Website|Esse valor está presente em sua conta Getnet.|
|Debug|Website|Atenção não use debugar quando em ambiente de produção. Opção: Sim/Não|

# Cartão de crédito
Aqui você define a configuração para compra com cartão de crédito.

![image](https://user-images.githubusercontent.com/1786389/208671519-9ca696ed-e7ba-4135-94b6-8b6c882577ca.png)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitar|Website|Define se o método está ativo. Formato: Sim/Não|
|Título|Website|O nome do método de pagamento.|
|Habilitar Cofre|Website|(Vault) Define se o cliente poderá salvar e usar um cartão de crédito.|
|Tipos de Cartão de Crédito|Website|Define as bandeiras de cartão aceitas.|
|Valor mínimo de pedido|Website|O menor valor do pedido que pode ser pago.|
|Valor máximo de pedido|Website|O maior valor do pedido que pode ser pago.|
|Pagamento dos países aplicáveis|Website|Determina os países dos quais você aceita pagamento por transferência bancária. Opções: todos os países permitidos/países específicos|
|Pagamento de países específicos|Website|Identifica os países específicos dos quais você aceita pagamentos.|
|Order de exibição|Website|Define a ordem de exibição da forma de pagamento no checkout. Inicia com 0, onde 0 será exibido antes de 1, 2...|
|Ação do Pagamento|Website|Define a ação que o pagamento terá. Opções: 1 - Autorização, onde há apenas a autorização para uma futura captura / 2 - Autorização e Captura, onde haverá a captura do valor final.|

## Captura de dados do pagador
Esse grupo de configuração permite alterar dados iniciais ou coletar maiores dados para o pagamento diretamente no formulário de venda.

![image](https://user-images.githubusercontent.com/1786389/208671678-15d80ca0-c120-40c5-b410-a0bdca1b8b49.png)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|Capturar documento fiscal (CPF ou CNPJ) na guia de pagamento?|Website|O CPF/CNPJ será capturado no formulário de pagamento. Opção: Sim/Não|
|Capturar telefone no formulário de pagamento?|Website|O telefone será capturado no formulário de pagamento. Opção: Sim/Não|

## Parcelamento e Juros
Esse grupo de configuração permite definir regra de cobrança de juros para o parcelamento.

![image](https://user-images.githubusercontent.com/1786389/208671794-531d47fa-63c8-417a-b483-0db112e27bd6.png)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|Taxa de juro|Website|Define o tipo de juros a ser cobrado. Opções: Juros Simples/Juros Composto|
|Valor mínimo da parcela|Website|Define o menor valor que uma parcela pode ter.|
|Número máximo de parcelas|Website|Define o número máximo de parcela disponível no site. Formato, número inteiro de 1 até 12|
|Juros da 2ª parcela|Website|Valor do juros da parcela.|
|Juros da 3ª parcela|Website|Valor do juros da parcela.|
|Juros da 4ª parcela|Website|Valor do juros da parcela.|
|Juros da 5ª parcela|Website|Valor do juros da parcela.|
|Juros da 6ª parcela|Website|Valor do juros da parcela.|
|Juros da 7ª parcela|Website|Valor do juros da parcela.|
|Juros da 8ª parcela|Website|Valor do juros da parcela.|
|Juros da 9ª parcela|Website|Valor do juros da parcela.|
|Juros da 10ª parcela|Website|Valor do juros da parcela.|
|Juros da 11ª parcela|Website|Valor do juros da parcela.|
|Juros da 12ª parcela|Website|Valor do juros da parcela.|

# Pix
Aqui você define a configuração para compra via PIX.

![image](https://github.com/Getnet-Brasil/payment-magento/assets/1786389/f1eeac44-09be-42c7-838e-f40678dc064b)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitar|Website|Define se o método está ativo. Formato: Sim/Não|
|Título|Website|O nome do método de pagamento.|
|Instrução durante o checkout||Website|Informação exibida para o cliente no checkout|
|Expiração|Website|É o tempo que o cliente tem para pagar o PIX.|
|Valor mínimo de pedido|Website|O menor valor do pedido que pode ser pago.|
|Valor máximo de pedido|Website|O maior valor do pedido que pode ser pago.|
|Pagamento dos países aplicáveis|Website|Determina os países dos quais você aceita pagamento por transferência bancária. Opções: todos os países permitidos/países específicos|
|Pagamento de países específicos|Website|Identifica os países específicos dos quais você aceita pagamentos.|
|Order de exibição|Website|Define a ordem de exibição da forma de pagamento no checkout. Inicia com 0, onde 0 será exibido antes de 1, 2...|
|Ação do Pagamento|Website|Define a ação que o pagamento terá. Opção: Venda, criação de um pedido pendente de pagamento.|

# Boleto Bancário
Aqui você define a configuração para compra via boleto bancário.

![image](https://user-images.githubusercontent.com/1786389/208671982-648b4883-7c9a-4303-a9d9-4fe41589ef2c.png)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitar|Website|Define se o método está ativo. Formato: Sim/Não|
|Título|Website|O nome do método de pagamento.|
|Dias de vencimento|Website|Número de dias que o cliente terá para o pagamento do boleto. Formato: número|
|Instrução durante o checkout|Informação exibida para o cliente no checkout|
|Valor mínimo de pedido|Website|O menor valor do pedido que pode ser pago.|
|Valor máximo de pedido|Website|O maior valor do pedido que pode ser pago.|
|Pagamento dos países aplicáveis|Website|Determina os países dos quais você aceita pagamento por transferência bancária. Opções: todos os países permitidos/países específicos|
|Pagamento de países específicos|Website|Identifica os países específicos dos quais você aceita pagamentos.|
|Order de exibição|Website|Define a ordem de exibição da forma de pagamento no checkout. Inicia com 0, onde 0 será exibido antes de 1, 2...|
|Ação do Pagamento|Website|Define a ação que o pagamento terá. Opção: Venda, criação de um pedido pendente de pagamento.|

## Captura de dados do pagador
Esse grupo de configuração permite alterar dados iniciais ou coletar maiores dados para o pagamento diretamente no formulário de venda.

![image](https://user-images.githubusercontent.com/1786389/208671678-15d80ca0-c120-40c5-b410-a0bdca1b8b49.png)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|Capturar documento fiscal (CPF ou CNPJ) na guia de pagamento?|Website|O CPF/CNPJ será capturado no formulário de pagamento. Opção: Sim/Não|
|Capturar nome no formulário de pagamento?|Website|O nome do pagador será capturado no formulário de pagamento. Opção: Sim/Não|


# Getpay
Gere links para vendas externas, mantendo sempre a sua loja atualizada.

![image](https://user-images.githubusercontent.com/1786389/208672145-d59636f3-535e-4c46-bb26-093d23b9dcd9.png)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitar|Website|Define se o método está ativo. Formato: Sim/Não|
|Título|Website|O nome do método de pagamento.|
|Tipos de produto|Website|Classe do produto que vende.|
|Métodos Permitidos|Website|Métodos de pagamento que vão estar disponíveis no checkout Getnet.|
|Número máximo de parcelas|Website|Número máximo de parcelas disponíveis no checkout Getnet.|
|Ação do Pagamento|Website|Define a ação que o pagamento terá. Opção: Venda, criação de um pedido pendente de pagamento.|
|Valor mínimo de pedido|Website|O menor valor do pedido que pode ser pago.|
|Valor máximo de pedido|Website|O maior valor do pedido que pode ser pago.|
|Pagamento dos países aplicáveis|Website|Determina os países dos quais você aceita pagamento por transferência bancária. Opções: todos os países permitidos/países específicos|
|Pagamento de países específicos|Website|Identifica os países específicos dos quais você aceita pagamentos.|
|Order de exibição|Website|Define a ordem de exibição da forma de pagamento no checkout. Inicia com 0, onde 0 será exibido antes de 1, 2...|
|Ação do Pagamento|Website|Define a ação que o pagamento terá. Opção: Venda, criação de um pedido pendente de pagamento.|

# Antifraude
Ao ativar o antifraude lembre de incluir o novo cookie em sua página de descrição de cookies usados no site.

![image](https://user-images.githubusercontent.com/1786389/208672249-777249b6-5c70-41fa-8112-ebdf85207826.png)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|Habilitar|Website|Define se o método está ativo. Formato: Sim/Não|

# Notificação
Contém as informações que precisa para definir o CallBack em sua conta Getnet.

Lembre-se de editar a url sugerida para a real do seu site.

![image](https://user-images.githubusercontent.com/1786389/208672352-0b2d3505-c032-40ac-be44-406419ad18e7.png)

# Definição de Relacionamento de Campos
Aqui você mapeia os principais campos de sua loja com a API da Getnet.

![image](https://user-images.githubusercontent.com/1786389/208672467-e6935b37-a01b-444f-93b9-a3f960ba35fa.png)

Detalhes dos Campos

|Campo|Visão|Descrição|
|--- |--- |--- |
|O CPF/CNPJ será um atributo obtido do|Website|Em qual tipo de formulário está o sendo inserido o CPF/CNPJ. Opções: Formulário de Cadastro (taxvat) / Formulário de Endereço (vat_id)|
|O campo Rua é a|Website|Em qual linha de endereço está o sendo inserido o campo.|
|O campo Número é a|Website|Em qual linha de endereço está o sendo inserido o campo.|
|O campo Bairro é a|Website|Em qual linha de endereço está o sendo inserido o campo.|
|O campo Complemento é a|Website|Em qual linha de endereço está o sendo inserido o campo.|