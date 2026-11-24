# Campos Extraídos

O leitor procura cada campo por regras determinísticas e registra, para cada um, **de onde veio** e **com que confiança**. Campo não encontrado, ou encontrado com confiança baixa, deixa o contrato marcado para **revisão**.

| Campo | Observação |
|---|---|
| Locatário e locador | Nome, documento (CPF/CNPJ) e tipo PF/PJ. |
| Locadores adicionais | Contratos com 2+ blocos "LOCADOR:" têm todos identificados e exibidos. **O IRRF considera só o locador principal.** |
| Valor do aluguel | Em reais (`Decimal`, nunca ponto flutuante). |
| Garantias | Caução, fiança, seguro-fiança, cessão fiduciária. |
| Vigência | Data de início, data de fim e prazo em meses. Prazo em "anos" é convertido para meses. |
| Dia de vencimento | Dia do mês do pagamento. |
| Reajuste | Índice (IGP-M, IPCA, INPC, IGP-DI, INCC), fonte do índice (ex.: FGV em "IGP-M/FGV"), periodicidade, próximo reajuste e se é automático. |
| Carência | Duração em **meses**. Carência em dias vai para revisão (sem conversão automática). |
| Despesas | IPTU, condomínio, seguro-incêndio, taxa de administração e outras, com o responsável (locador/locatário). |
| Prorrogação | Se é automática e o prazo, quando explícito. |

## Quando "ausente" é normal e quando é suspeito
- **Ausência esperada, sem revisão:** só um locador, fonte do índice não citada, contrato sem cláusula de carência. É o caso comum — marcar tudo isso como "revisar" seria ruído.
- **Ausência suspeita, vai para revisão:** cláusulas que um contrato bem redigido normalmente tem (despesas, prorrogação, índice) ou uma carência citada em dias.

## IRRF
O IRRF só é retido quando o **locador é pessoa física e o locatário é pessoa jurídica**. Nesse caso o valor vem da tabela progressiva vigente, com o desconto simplificado e o redutor da Lei nº 15.270/2025 aplicados (a redução aparece na coluna "Redução IRRF", e o IRRF exibido já vem reduzido). A tabela e a fonte legal estão documentadas nos ADR-003 e ADR-004 do projeto.

| Locador | Locatário | IRRF exibido |
|---|---|---|
| PJ | qualquer | R$ 0,00 |
| PF | PJ | Cálculo pela tabela progressiva |
| PF | PF | R$ 0,00, com a nota de que o locador recolhe o imposto via carnê-leão |
| PF | sem tipo identificado, mas casou com uma empresa do portfólio | Tratado como PJ: cálculo pela tabela |
| PF | sem tipo identificado e fora do portfólio | Vazio; o contrato vai para **revisão** |

O IRRF é recalculado toda vez que o Painel carrega. Por isso, ao atualizar para a v0.2.1, contratos PF→PF processados antes já aparecem com R$ 0,00, sem precisar reprocessar.

## Alertas jurídicos
Verificações determinísticas da Lei 8.245/91: múltiplas garantias na mesma locação (Art. 37), índice vedado como salário mínimo ou moeda estrangeira e periodicidade inferior a 12 meses (Art. 18).
