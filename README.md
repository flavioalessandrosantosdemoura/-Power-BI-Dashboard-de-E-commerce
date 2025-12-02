
# Dashboard de E-commerce — Power BI

Este projeto inclui:

- Receita total
- Ticket médio
- Funil de conversão (Sessões → Carrinho → Compra)
- Geolocalização por país e cidade
- Canal de aquisição (Orgânico, Anúncio, Redes Sociais)

## Arquivos incluídos

- ecommerce_raw.csv → dados brutos
- powerbi_dax.txt → métricas em DAX
- powerbi_m_query.txt → script M para importação
- Estrutura pronta para criar o pbix

## Como montar o dashboard no Power BI

1. Importar `ecommerce_raw.csv`
2. Aplicar o script M (opcional)
3. Criar medidas do arquivo `powerbi_dax.txt`
4. Criar visuais:
   - Cartões: Receita Total, Ticket Médio, Conversão
   - Mapa: Receita por País
   - Barras: Receita por Cidade
   - Funil: Sessões → Carrinho → Compras
