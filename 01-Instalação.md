# Instalação

## Antes iniciar
É recomendável que faça um full backup de sua loja e banco de dados antes de iniciar.

## Métodos de instalação
O método recomendado é via Composer, no entanto caso queira também fazer uma instalação ou ainda via Git clone.

### Via Composer
Na pasta do projeto execute:
<details>
<summary>
<i>Para Magento 2.4.6+</i>
</summary>

```ssh
composer require getnetadquirencia/payment-magento:~105
php bin/magento setup:upgrade
```
</details>


Após a instalação pelo composer:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```