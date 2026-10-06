# Arquitetura

Camadas, da mais interna para a mais externa (dependências só apontam para dentro):

```
src/contract_parser/
  domain/          modelos e regras puras (IRRF, extração, match, reajuste) — sem IO
  application/     casos de uso (extração, relatórios, importação) — orquestram domain + infra
  infrastructure/  SQLite, OCR (Tesseract), exportação Excel/PDF, atualizador RFB (stub)
  presentation/    controllers headless + views CustomTkinter (Treeview nativo nas tabelas)
```

## Decisões que importam
- **Persistência: SQLite embarcado.** Um MySQL foi avaliado e descartado: com a ordem de centenas de contratos não há gargalo, e um banco externo quebraria o `.exe` de instalação zero. O banco usa WAL e `busy_timeout`.
- **Dinheiro em `Decimal`**, nunca `float`.
- **Extração determinística primeiro.** Cada campo devolve valor + confiança + origem; abaixo do limiar de 0,6 (ou "não encontrado") o contrato vai para revisão. Um provedor de LLM está previsto atrás de uma interface, mas desligado por LGPD.
- **Entidade repetida é deduplicada por valor, não por posição** (ex.: vários blocos "LOCADOR:").
- **Ausência esperada não gera revisão** (ver [Campos Extraídos](Campos-Extraidos)).
- **Índice e fonte são campos separados**, para o filtro do Painel não fragmentar ("IGP-M" e "IGP-M/FGV" são o mesmo índice).
- **Controllers sem dependência de tela**, testáveis sem janela; as views só desenham.
- **Painel sempre recarregado do banco** depois de qualquer operação que escreva contratos, para nunca "esquecer" registros.
- **Relatório PDF com larguras de coluna fixas** somando a área útil da página: sem isso o reportlab descarta silenciosamente o conteúdo que passa da borda.
