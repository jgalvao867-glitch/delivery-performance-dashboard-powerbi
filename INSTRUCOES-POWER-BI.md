# Delivery Performance Dashboard — instruções passo a passo no Power BI Desktop

Tempo estimado: 40–60 minutos. Você vai importar o CSV, criar a tabela calendário, colar as medidas DAX e montar 3 páginas.

## 1. Importar os dados (5 min)

1. Abra o **Power BI Desktop** → **Página inicial → Obter dados → Texto/CSV**.
2. Selecione `delivery_orders_2026.csv`.
3. Na prévia, clique em **Transformar dados** (abre o Power Query).
4. Confira os tipos das colunas:
   - `order_date` → Data
   - `order_id`, `order_hour`, `items`, `delivery_minutes`, `rating` → Número inteiro
   - `gross_value`, `discount`, `delivery_fee`, `total_value` → Número decimal
   - demais → Texto
5. **Página inicial → Fechar e aplicar**.

## 2. Tabela calendário (3 min)

1. **Modelagem → Nova tabela**, cole o código `Calendario = ...` do arquivo `medidas-dax.txt` e pressione Enter.
2. Na visão de **Modelo**, arraste `Calendario[Date]` até `delivery_orders_2026[order_date]` para criar o relacionamento.
3. Selecione a tabela `Calendario` → **Ferramentas de tabela → Marcar como tabela de datas** → coluna `Date`.

## 3. Medidas DAX (5 min)

Para cada medida do arquivo `medidas-dax.txt`:
1. **Modelagem → Nova medida**.
2. Cole o código da medida e pressione Enter.
3. Formate: Receita/Ticket em moeda (R$), taxas em %, tempos com 1 casa decimal.

Medidas: Pedidos Entregues, Pedidos Cancelados, Taxa de Cancelamento, Receita, Ticket Medio, Tempo Medio de Entrega, Entregas Acima de 45min %, Avaliacao Media, Desconto Medio %, Receita Mes Anterior, Receita MoM %.

> Dica: crie uma tabela vazia chamada `_Medidas` (Inserir dados → carregar) e mova as medidas para ela, para o modelo ficar organizado.

## 4. Página 1 — Visão executiva (15 min)

Renomeie a página para **Visão executiva**.

- **5 cartões** no topo: Receita · Pedidos Entregues · Ticket Medio · Taxa de Cancelamento · Avaliacao Media
- **Gráfico de linhas**: eixo `Calendario[AnoMes]`, valores `Receita` → título "Receita por mês"
- **Gráfico de barras**: eixo `category`, valores `Receita` → "Receita por categoria"
- **Gráfico de barras**: eixo `city`, valores `Receita`, filtro Top 10 → "Receita por cidade"
- **Segmentações**: `Calendario[MesNome]`, `city`, `category`, `channel`

Valores esperados sem filtro: Receita R$ 3.143.800 · Pedidos 46.768 · Ticket R$ 67,22 · Cancelamento 3,4% · Avaliação 4,24.

## 5. Página 2 — Operação (10 min)

Nova página **Operação**.

- **Cartões**: Tempo Medio de Entrega · Entregas Acima de 45min % · Pedidos Cancelados
- **Colunas**: eixo `order_hour`, valores `Pedidos Entregues` → "Pedidos por hora"
- **Barras**: eixo `city`, valores `Tempo Medio de Entrega` → "Tempo médio de entrega por cidade"
- **Matriz**: linhas `category`, valores `Receita`, `Ticket Medio`, `Avaliacao Media`, `Tempo Medio de Entrega`

## 6. Página 3 — Clientes e canais (10 min)

Nova página **Clientes e canais**.

- **Barras**: eixo `channel`, valores `Receita` → "Receita por canal"
- **Barras**: eixo `payment_method`, valores `Receita` → "Receita por pagamento"
- **Colunas**: eixo `rating`, valores `Pedidos Entregues` → "Distribuição de avaliações"
- **Barras**: eixo `category`, valores `Desconto Medio %` → "Desconto médio por categoria"

## 7. Visual (5 min)

- **Exibição → Temas**: escolha um tema escuro, ou personalize fundo da página para azul-marinho (#0A1930) e visuais em azul claro (#38BDF8), combinando com seu banner do LinkedIn.
- Título em cada página: caixa de texto "Delivery Performance Dashboard — 2026".
- Confira se todos os gráficos têm título e rótulos legíveis.

## 8. Salvar e publicar no portfólio

1. **Arquivo → Salvar** como `delivery-performance-dashboard.pbix`.
2. Tire print de cada página (Win + Shift + S).
3. Me mande os prints aqui: eu monto o repositório no GitHub com README, dados, DAX e imagens, e adiciono o projeto ao seu LinkedIn.

## Se algo der errado

- Medida com erro de sintaxe: confira se colou o código inteiro, incluindo o nome antes do `=`.
- Receita zerada: confira o relacionamento Calendario ↔ order_date e se `status` está como "Entregue".
- Datas como texto: volte ao Power Query e mude o tipo de `order_date` para Data.
- Travou em qualquer passo: me manda um print da tela que eu te destravo.
