# Delivery Performance Dashboard — Power BI Portfolio Project

Dashboard de desempenho de uma operação de delivery em 2026, construído para portfólio de análise de dados/BI. Os dados são sintéticos, gerados para este projeto, com padrões realistas de sazonalidade, fim de semana, horário de pico, cancelamento e avaliação.

## Perguntas de negócio

1. Como receita e pedidos evoluem ao longo do ano?
2. Quais categorias e cidades concentram a receita?
3. Qual é o ticket médio e como ele varia por categoria/canal?
4. Onde estão os gargalos operacionais: cancelamentos, tempo de entrega e avaliação?
5. Quais horários concentram a demanda?

## KPIs do período (dados gerados)

- Pedidos entregues: **46.768**
- Receita: **R$ 3.143.800,41**
- Ticket médio: **R$ 67,22**
- Taxa de cancelamento: **3,4%**
- Tempo médio de entrega: **37,7 min**
- Avaliação média: **4,24 / 5** (28.933 pedidos avaliados)
- Maior categoria: **Pizza** (R$ 716.136)
- Maior cidade: **São Paulo** (R$ 936.946)
- Receita mensal cresce de R$ 218.995 em jan/2026 para R$ 307.223 em dez/2026

## Estrutura do dashboard (3 páginas)

### Página 1 — Visão executiva
- Cartões: Receita, Pedidos entregues, Ticket médio, Taxa de cancelamento, Avaliação média
- Linha: Receita por mês
- Barras: Receita por categoria
- Barras: Receita por cidade (top 10)
- Segmentações: mês, cidade, categoria, canal

### Página 2 — Operação
- Cartões: Tempo médio de entrega, % entregas acima de 45 min, Cancelamentos
- Barras: Pedidos por hora do dia
- Barras: Tempo médio de entrega por cidade
- Matriz: Categoria × avaliação média, cancelamento e tempo de entrega

### Página 3 — Clientes e canais
- Receita e ticket médio por canal (App/Web/Marketplace)
- Receita por método de pagamento
- Distribuição de avaliações (1–5)
- Desconto médio por categoria × ticket médio

## Como construir no Power BI Desktop

1. **Obter dados → Texto/CSV** e selecionar `data/delivery_orders_2026.csv`.
2. No Power Query: confirmar tipos (data, inteiros, decimais), renomear colunas para português se preferir e fechar/aplicar.
3. Criar tabela calendário com DAX (arquivo `medidas-dax.txt`) e relacionar `Calendario[Data]` → `delivery_orders_2026[order_date]`.
4. Criar as medidas do arquivo `medidas-dax.txt`.
5. Montar as 3 páginas conforme a estrutura acima, usando o tema escuro/azul do banner do LinkedIn para identidade visual consistente.
6. Publicar prints das páginas no GitHub e no LinkedIn (seção Projetos + Destaques), com este README.

## Dicionário de dados

| Coluna | Descrição |
|---|---|
| order_id | Identificador do pedido |
| order_date | Data do pedido |
| order_hour | Hora do pedido (9–23) |
| city / state | Cidade e UF |
| category | Categoria do pedido |
| channel | App, Web ou Marketplace |
| items | Quantidade de itens |
| gross_value | Valor bruto dos itens (R$) |
| discount | Desconto aplicado (R$) |
| delivery_fee | Taxa de entrega (R$) |
| total_value | Valor total pago (R$) |
| payment_method | Pix, crédito, débito ou dinheiro |
| status | Entregue ou Cancelado |
| delivery_minutes | Tempo de entrega em minutos |
| rating | Avaliação de 1 a 5 (nem todo pedido é avaliado) |

## Limitações

Dados sintéticos: servem para demonstrar modelagem, DAX e visualização, não representam uma empresa real. Declarar isso no GitHub/LinkedIn aumenta a credibilidade do projeto.

## Dashboard (Power BI Desktop)

Arquivo: `delivery_performance_dashboard.pbix`

### Página 1 — Visão executiva
![Visão executiva](images/pagina1-visao-executiva.png)

### Página 2 — Operação
![Operação](images/pagina2-operacao-powerbi.png)

### Página 3 — Clientes e canais
![Clientes e canais](images/pagina3-clientes-canais-powerbi.png)

## Como reproduzir

Siga `INSTRUCOES-POWER-BI.md`: importar `data/delivery_orders_2026.csv`, criar a tabela calendário e as medidas de `medidas-dax.txt`, e montar as 3 páginas.
