# Descrição da API - Target Sistemas

API desenvolvida em NestJs, organizada em módulos visando independencia e escalabilidade do sistema.

Atualmente, todas as operações trabalham em memória (arquivos JSON em `src/data`), mas os serviços já foram pensados com métodos assíncronos para facilitar uma futura troca por chamadas a banco de dados ou APIs externas.

- Módulo **sales**: Cálcula comissões a partir das vendas carregadas dos arquivos JSON (simulação de um fluxo ETL fixo) e já possui um método preparado para receber vendas via body request em uma futura evolução.
- Módulo **inventory**: Aplica movimentações de estoque de entrada (`IN`) e saída (`OUT`) sobre um inventário inicial.
- Módulo **finance**: Realiza cálculos financeiros de juros/multa diária sobre pagamentos em atraso.


## Camadas

- `config/`: Centraliza configurações e “números mágicos” usados pelos módulos.
  - `config/commission`: Define as faixas de valor e porcentagens de comissão.
  - `config/interest`: Define a taxa de juros diária e parâmetros de cálculo financeiro.
  - `config/inventory`: Define o estoque inicial e dados base dos produtos.
- `shared/`: Funções utilitárias genéricas, reutilizadas entre os módulos (datas, juros, dinheiro).
- `modules/`: Agrupa os módulos de negócio (`sales`, `inventory`, `finance`).
  - `controllers/`: Controllers HTTP responsáveis pelas rotas.
  - `services/`: Services que contêm a lógica de cálculo e orquestram domínio + config + utils.
  - `dto/`: DTOs para validar entrada e saída das rotas.
  - `domain/`: Modelos e entidades de domínio (em memória).


## Módulos

- `modules/sales`: Lida com vendas e cálculo de comissões.
- `modules/inventory`: Lida com estoque e movimentações de produtos.
- `modules/finance`: Lida com cálculos financeiros ligados a juros e multas.


## Endpoints

- `http://localhost:3000/docs`  
  Interface Swagger com a documentação interativa da API, incluindo exemplos de requisição e resposta para os endpoints de vendas e de estoque.

- `GET http://localhost:3000/sales/commissions`  
  Calcula e retorna as comissões por vendedor usando os dados de vendas carregados do JSON padrão (simulação de ETL).

- `POST http://localhost:3000/sales/commissions` *(feature preparada para evolução)*  
  Calcula e retorna as comissões por vendedor a partir de uma lista de vendas enviada no corpo da requisição (DTO `CalculateCommissionRequestDto`), permitindo futura integração com um client/frontend.

- `POST http://localhost:3000/inventory/movements`  
  Aplica uma movimentação de estoque (entrada `IN` ou saída `OUT`) para um produto do inventário, recebendo os dados da movimentação no corpo da requisição (DTO `CreateInventoryMovementDto`) e retornando a quantidade final em estoque do produto movimentado (`InventoryStockDto`).

- `POST http://localhost:3000/finance/overdue-payment`  
  Calcula os juros de pagamento em atraso e o valor total a pagar a partir de um valor original e de uma data de vencimento, considerando a taxa de juros diária configurada (2,5% ao dia).  
  Recebe no corpo da requisição o DTO `CalculateOverduePaymentDto` (valor em reais, data de vencimento e, opcionalmente, data de pagamento) e retorna um `OverduePaymentResultDto` contendo: dias de atraso, valor original, valor dos juros e total em reais.

## Como Executar

1. Certifique-se de ter o Node.js (e npm) instalado na máquina.
2. No terminal, acesse a pasta raiz do projeto (onde está o arquivo `package.json`).
3. execute ambiente de desenvolvimento:
    - npm run start:dev, sobe API e expõe as endpoints mencionadas acima.
    - npm test, para executar a suíte de testes configurada com Jest.