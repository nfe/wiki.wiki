Para facilitar a integração do seu sistema com o [NFe.io](http://nfe.io), foi lançado em Abril de 2015 o nosso ambiente de testes. Agora você pode fazer a implementação normalmente **sem a necessidade do certificado digital** e testar as chamadas da nossa **API** como se estivesse emitindo notas fiscais reais. E quando quiser, basta fazer a **mudança do ambiente** no painel da sua empresa.

####  Ambiente de Testes 
![](http://drive.google.com/uc?export=view&id=0B1IM8-JGrWtTZlEwX1RZSmwyQUk)

Toda vez que uma nota fiscal é emitida no [NFe.io](http://nfe.io), o seu cliente recebe um e-mail com os arquivos PDF e XML referentes a essa nota fiscal. No ambiente de testes, como não estamos emitindo nenhuma nota real, você pode utilizar o seu e-mail para entender melhor o fluxo. Você receberá o nosso PDF e XML em alguns instantes depois da requisição.

##### Exemplo JSON
```javascript
// http://api.nfe.io/v1/companies/{company_id}/serviceinvoices POST
{
  "borrower": {
    "name": "Empresa Teste NFe.io",
    "federalTaxNumber": 99999999999999,
    "email": "<seu-email-aqui>",
    "address": {
      "country": "BRA",
      "street": " Rua da Simulação",
      "number": "42",
      "additionalInformation": "Complemento da Simulação",
      "district": "Bairro da Simulação",
      "city": {
        "code": "3550308",
        "name": "São Paulo"
      },
      "state": "SP"
    }
  },
  "cityServiceCode": "2798",
  "description": "Construção de WebSite e Serviço de Hospedagem",
  "servicesAmount": 0.01
}
```

#### Ambiente de Produção
![](http://drive.google.com/uc?export=view&id=0B1IM8-JGrWtTLUFGbmFYU3dvMEE)

### Duvidas Frequentes

#### Qual é o Codigo de Serviço que devo enviar?
O campo `cityServiceCode` se refere ao codigo do serviço prestado pela sua empresa e está relacionado ao **CNAE** em que ela se enquadra. Você pode encontrá-lo acessando o painel do site da prefeitura da sua cidade. Essa informação também pode ser adquirida pelo setor de contabilidade da sua empresa.
