## Dicionário de Dados



### Tabela Insurances (seguros)
|Coluna|Descrição|
|------|---------|
|customer_id|Id do cliente|
| creation_dt|data da solicitação do orçamento updated_at - data da atualização do orçamento car_id - Id do carro
| is_active|flag se o orçamento está ativo Tabela customers (clientes)
| name|Nome do cliente
| driver_id |Id dos dados de motorista
| insurance_value|valor calculado para este seguro com o valor da fipe no momento do cálculo

### Tabela drivers (motoristas)
|Coluna|Descrição
|------|---------|
| document | CNH do motorista|
| birthdate |Data de nascimento do motorista|

### Tabela Cars (veículos)
|Coluna |Descrição|
|------|---------|
| model | Modelo do veículo
| manufacturer | Fabricante do veículo
| year | Ano do Modelo do Veículo
|fipe_value |Valor do veículo

### Tabela Claims (sinistros)
|Coluna |Descrição|
|------|---------|
| car_id | Id do veículo envolvido no sinistro
| driver_id | Id do motorista envolvido no sinistro
| event_date | Data do evento do sinistro

### Tabela Car_Drivers (Motoristas dos Veículos)
|Coluna |Descrição|
|------|---------|
| car_id | Id do carro
| driver_id | Id do motorista que será condutor do veículo
| is_main_driver | Flag que sinaliza se o motorista é o principal condutor do veículo

### Tabela Insurance Params
|Coluna |Descrição|
|------|---------|
| id | id do parâmetro
| aggravating_quote | Taxa de agrave que faz o valor do seguro ficar mais alto
| initial_age | Idade inicial da faixa etária a ser verificada
| end_age | Idade final da faixa etária a ser verificada
| quote | valor percentual da fipe
| status | ACTIVE ou INACTIVE. Somente o parâmetro ACTIVE valerá para o cálculo.