# Guia de Uso

A janela tem quatro abas, na ordem do fluxo de trabalho.

## 1. Empresas
Cadastro do portfólio de empresas (locatárias) que devem ter contrato.
- **Importar .xlsx/.csv/.ods…** carrega várias empresas de uma vez (uma tela de confirmação permite escolher aba, linha de cabeçalho e colunas, com barra de progresso).
- **Adicionar**, **Salvar edição** e **Remover** trabalham por CNPJ e Razão Social.

## 2. Carregar Contratos
- **Selecionar pasta e processar…** lê todos os PDF/DOCX da pasta.
- **Selecionar arquivo(s) e processar…** lê arquivos avulsos.
- Arquivos já processados (mesmo conteúdo) não são duplicados. Documentos escaneados passam por OCR.
- Tudo o que é processado fica salvo; ao reabrir o programa o histórico volta sozinho.

## 3. Painel de Contratos (Relatório 01)
Uma linha por contrato, com as colunas: Locatário, Locador, Locador(es) Adicional(is), Valor, IRRF, Redução IRRF, Índice, Fonte do Índice, Próx. Reajuste, Auto?, Vencimento, Carência, Despesas, Prorrogação e Revisão.

- **Filtros:** por índice de reajuste, "Só reajuste automático" e busca livre por locatário/locador. **Filtrar** aplica, **Limpar** zera.
- **Atualizar Próx. Reajuste:** recalcula as datas de próximo reajuste que foram *calculadas* (ver [Próximo Reajuste](Proximo-Reajuste)) e informa quantos contratos mudaram.
- **Excluir selecionado** e **Limpar tudo** apagam do histórico (pedem confirmação; não há como desfazer).
- Linhas em destaque com "⚠ revisar" precisam de conferência humana; passe o mouse sobre a célula da coluna **Revisão** para ver o motivo.

## 4. Conformidade (Relatório 02)
Cruza o portfólio com os contratos encontrados e lista as pendências, no formato:

> Contrato da Empresa *Razão Social* / *CNPJ* não encontrado

Daqui saem as exportações **Exportar Excel…** (abas "Contratos" e "Conformidade") e **Exportar PDF…**.
