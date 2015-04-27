* Para receber várias modalidades de entrega numa mesma requisição não envie o parametro `especif` na requisição. Dessa forma o sistema irá retornar todas as possíveis formas de entregas para um determinado destino.
* Os códigos de serviços que podem ser retornados até o momento são:
  * **45110** - Mercadoria Expressa/Documento Expresso (EMS): http://www.correios.com.br/para-voce/correios-de-a-a-z/ems-mercadoria-expressa#tab-3, http://www.correios.com.br/para-voce/correios-de-a-a-z/ems-documento-expresso#tab-3
  * **45128** - Mercadoria Econômica: http://www.correios.com.br/para-voce/correios-de-a-a-z/mercadoria-economica#tab-3
  * **45209** - Leve Internacional: http://www.correios.com.br/para-voce/correios-de-a-a-z/leve-internacional#tab-3

* Embora o código para Mercadoria Expressa EMS seja 45012, o webservice retorna 45110, que na verdade é o código para Documento Expresso EMS.

* O prazo de entrega é retornado no formato de string, não numérico.

* A url dos Correios parece ser muito lenta nos meus testes, e pode causar timeout ou outros tipos de problemas, é preciso alguma estratégia para tratar isso. Talvez enviar 3 requisições uma para cada `especif` para permitir melhor controle dos timeouts, mas ainda assim é insafisfatório. Seria legal deixar documentado essa lentidão e utilizar a estratégia padrão do WooCommerce de não calcular o frete sempre, só quando o usuário pedir, além de permitir que a pessoa escolha `especif` diferentes, tudo visando melhorar o tempo de resposta.

* Em meus testes até mesmo erro 503 Timeout foi retornado pelo webservice dos Correios.

* Link para documento da API Exporta Fácil: http://www.correios.com.br/para-sua-empresa/servicos-para-o-seu-contrato/precos-e-prazos/calculador-remoto-de-precos-e-prazos/pdf/EFI_Manual_Implementacao_Calculo_Remoto_de_Precos_e_prazos.pdf

* Link para guia técnico de encomentas: http://www.correios.com.br/para-sua-empresa/servicos-para-o-seu-contrato/guias/enderecamento/arquivos/guia_tecnico_encomendas.pdf