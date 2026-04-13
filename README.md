# Teste técnico de Performance - BlazeDemo

Projeto de testes de performance desenvolvido em **Apache JMeter** para validar o fluxo de **compra de passagem aérea com sucesso** no site BlazeDemo.

Repositório criado como parte de um desafio técnico, com foco em modelagem de carga, análise de resultados e documentação da conclusão obtida.

---

## Objetivo

Validar o comportamento da aplicação no cenário de compra de passagem aérea, considerando o seguinte critério de aceitação:

- **250 requisições por segundo**
- **90th percentile inferior a 2 segundos**

Além do teste de carga, também foi elaborado um teste de pico para observar a estabilidade da aplicação sob variação brusca de volume.

---

## Ferramentas utilizadas

- Apache JMeter 5.6.3
- CSV Data Set Config
- Extractors para correlação dinâmica
- Assertions para validação do fluxo
- HTML Dashboard do JMeter

---

## Cenário automatizado

Fluxo validado:

1. Acessar a página inicial
2. Buscar voos disponíveis
3. Selecionar um voo
4. Finalizar a compra com sucesso

---

## Estratégia adotada

Para tornar o fluxo mais fiel ao comportamento real da aplicação, o teste foi construído com:

- **correlação dinâmica** dos dados retornados pela aplicação, como:
  - `flight`
  - `price`
  - `airline`
- **massa parametrizada** para origem e destino via CSV
- **assertions funcionais** em etapas críticas do fluxo, garantindo que a carga seja aplicada apenas sobre transações válidas

Essa abordagem evita que o script funcione apenas com valores fixos e aumenta a confiabilidade do teste.

---

## Estrutura do projeto

    performance/
    ├── jmeter/
    │   ├── blazedemo-carga.jmx
    │   ├── blazedemo-pico.jmx
    │   └── data/
    │       └── passageiros.csv
    ├── results/
    │   ├── resultado-carga.jtl
    │   └── resultado-pico.jtl
    └── reports/
        ├── relatorio-carga/
        └── relatorio-pico/

## Cenários implementados

### Teste de carga

Simula o comportamento normal de uso do sistema, com volume constante de
usuários.

-   Threads: 220
-   Ramp-up: 60 segundos
-   Duração: 300 segundos

### Teste de pico

Simula um aumento repentino de carga em um curto período.

-   Threads: 320
-   Ramp-up: 10 segundos
-   Duração: 60 segundos

## Fluxo validado

-   Acesso à página inicial
-   Busca de voos
-   Seleção de voo
-   Preenchimento dos dados do passageiro
-   Finalização da compra

## Correlação de dados

Para garantir a consistência do fluxo, foram utilizados extratores para
capturar dados dinâmicos da aplicação:

-   flight
-   price
-   airline

Esses dados são reutilizados nas requisições seguintes.

## Parametrização

Os dados são fornecidos via arquivo CSV (`passageiros.csv`), permitindo
simular múltiplos usuários.

## Como executar

### Pré-requisitos

- Java instalado
- Apache JMeter 5.6.3 configurado no PATH

---

### Teste de carga

    jmeter -n -t jmeter/blazedemo-carga.jmx -l results/resultado-carga.jtl -e -o reports/relatorio-carga
	
---

### Teste de pico

    jmeter -n -t jmeter/blazedemo-pico.jmx -l results/resultado-pico.jtl -e -o reports/relatorio-pico

## Resultados

### Teste de carga

- Throughput: 240,50 req/s
- Error %: 0,00%
- Average: 358,90 ms
- Median: 327,00 ms
- 90th percentile: 467,00 ms
- 95th percentile: 525,00 ms
- 99th percentile: 807,99 ms

### Teste de pico

- Throughput: 242,46 req/s
- Error %: 0,00%
- Average: 434,10 ms
- Median: 335,00 ms
- 90th percentile: 521,00 ms
- 95th percentile: 655,00 ms
- 99th percentile: 3109,76 ms

## Análise dos resultados

### Teste de carga

O sistema apresentou boa estabilidade, com 0% de erro e tempo de resposta bastante confortável, mantendo o 90th percentile em 467 ms, portanto abaixo do limite de 2 segundos.

Entretanto, a vazão obtida foi de 240,50 requisições por segundo, abaixo do critério de aceitação de 250 req/s.

Conclusão do teste de carga:

- critério de latência: atendido
- critério de vazão: não atendido integralmente

### Teste de pico

No teste de pico, a aplicação também manteve 0% de erro, com 90th percentile de 521 ms, ainda dentro do limite esperado.

A vazão, porém, foi de 242,46 requisições por segundo, novamente abaixo da meta de 250 req/s. Além disso, houve aumento relevante no 99th percentile, indicando degradação pontual sob maior estresse.

Conclusão do teste de pico:

- critério de latência: atendido
- critério de vazão: não atendido integralmente
- há indícios de aproximação do limite de capacidade do sistema

## Conclusão

Com base nos resultados obtidos:

- a aplicação demonstrou estabilidade
- não apresentou erros durante as execuções
- manteve o p90 abaixo de 2 segundos nos dois cenários
- porém não atingiu a vazão mínima de 250 req/s exigida pelo critério de aceitação

Dessa forma, o critério proposto no desafio não foi satisfeito integralmente.

Ainda assim, os resultados mostram que o sistema ficou próximo da meta, o que pode indicar necessidade de:

- ajuste fino no perfil de carga
- revisão da calibração do timer
- investigação de gargalos de aplicação ou ambiente

## Observações

-   Os cenários de carga e pico foram executados separadamente para
    facilitar a análise
-   A execução foi realizada em modo non-GUI
-   Foi utilizado Throughput Timer para controle da taxa de requisições
-   O uso de parametrização e correlação garante maior realismo nos
    testes

## Autor

José Raimundo
