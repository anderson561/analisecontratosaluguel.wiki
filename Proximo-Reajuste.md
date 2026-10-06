# Próximo Reajuste

## Data lida do contrato
Se o texto traz uma data explícita ("próximo reajuste em 03/2025"), ela é usada como está. **Nunca é sobrescrita.**

## Data calculada
Quando o contrato **não** traz a data, ela é calculada:

1. Parte-se da **data de início** da vigência.
2. Soma-se a periodicidade do reajuste — a extraída do contrato ou, na falta dela, **12 meses (anual)**.
3. Repete-se até cair numa data **igual ou posterior a hoje**.

Regras que valem sempre:
- O primeiro reajuste ocorre **um período depois** do início (a data de início em si não é reajuste).
- Se hoje é exatamente o aniversário, esse dia ainda conta como "o próximo".
- Cada data é calculada a partir do início original, sem acumular erro em fim de mês ou ano bissexto (31/01 + 1 mês = 28/02 ou 29/02, e depois 31/03).

Como a premissa "reajuste anual" não foi confirmada no texto, o valor calculado fica **marcado para revisão** com confiança baixa.

## Botão "Atualizar Próx. Reajuste"
Uma data calculada "envelhece" com o tempo. O botão, na aba **Painel de Contratos**, recalcula as datas calculadas de **todos** os contratos do Painel e grava o resultado:
- só mexe em datas **calculadas**; datas lidas do contrato ficam intactas;
- só grava quando o valor muda — clicar de novo logo em seguida informa que não há nada a atualizar;
- mostra quantos contratos foram atualizados.

## Para quem desenvolve
- A função de cálculo é pura (`domain/reajuste_calc.py`): recebe a data de referência como parâmetro e nunca lê o relógio do sistema.
- A origem "calculada" é um valor próprio (`OrigemExtracao.REGRA_CALCULADA`), usado pelo botão para decidir o que recalcular — nunca se inspeciona texto livre.
- O relógio é injetado no extrator (`ExtratorContrato(hoje=...)`, desligado por padrão) e só a composição da aplicação passa `date.today`.
