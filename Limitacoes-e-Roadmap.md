# Limitações e Roadmap

Itens abaixo são decisões deliberadas ou pendências conhecidas — não esquecimentos.

## Limitações conhecidas
- **IRRF com 2+ locadores:** só o locador principal entra no cálculo. Os adicionais são identificados e exibidos, mas não retidos. É uma fase futura separada.
- **Carência em dias** (ex.: "60 dias") vai para revisão; converter para meses envolve arredondamento com efeito financeiro e não foi decidido.
- **Vários locadores só em blocos rotulados** ("LOCADOR:" repetido). Locadores citados apenas em texto corrido não são cobertos.
- **Data de início quebrada em duas linhas** ("início" numa linha e a data na seguinte) pode não ser lida — a validar com texto extraído de contratos reais.
- **Próximo reajuste calculado** assume periodicidade anual quando o contrato não diz outra coisa; por isso sempre vai para revisão.

## Fora do escopo desta versão
- **Docker:** adiado; app e banco rodam nativos no Windows.
- **Provedor de LLM externo:** adiado por LGPD. Campos ambíguos vão para revisão manual.
- **Revalidação online da tabela de IRRF na RFB:** a interface existe, o adaptador de rede ainda é um stub; vale a última tabela persistida.

## Próximos passos prováveis
1. Cálculo de IRRF para múltiplos locadores.
2. Conversão de carência em dias, depois que a regra de arredondamento for definida.
3. Leitura de locadores adicionais em texto corrido.
