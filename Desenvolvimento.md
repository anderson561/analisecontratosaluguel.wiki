# Desenvolvimento

## Ambiente
Python 3.11+ e, só para OCR real, Tesseract-OCR com o idioma `por`.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -e ".[dev]"
copy .env.example .env
```

## Testes e lint
```bash
pytest -q                         # suíte completa
pytest -q -m "not integration"    # sem os testes que exigem Tesseract/LLM/contratos reais
ruff check src tests              # zero avisos é o padrão
```
Testes `integration` pulam sozinhos quando o recurso não existe. O harness de contratos reais (`CONTRATOS_REAIS_DIR`) roda sobre arquivos **fora** do repositório — por LGPD eles nunca são versionados.

## Integração contínua
O workflow `CI` (GitHub Actions, Windows) roda `ruff` e `pytest -m "not integration"` a cada push e pull request na `main`.

## Gerar o `.exe`
```bash
build.bat
```
Gera `dist\ContractParser.exe` com PyInstaller, com o Tesseract e o idioma `por` embutidos. Quem **recompila** precisa do Tesseract instalado (o `.spec` copia os binários de `C:\Program Files\Tesseract-OCR`, ou de `TESSERACT_BUILD_DIR`). Depois de compilar, confira o horário do `.exe` gerado — um build que "terminou sem erro" mas não rodou deixa o executável antigo no lugar.

## Fluxo de contribuição e releases
- Uma branch por tarefa, commits no padrão Conventional Commits (`feat`, `fix`, `docs`, `ci`...), PR para a `main`.
- Todo PR atualiza o `README.md` e o `CHANGELOG.md`.
- Versões seguem SemVer. Cada release (`vX.Y.Z`) traz as notas do CHANGELOG e o `.exe` correspondente.

## Dados de teste
Só fixtures sintéticas (nomes e documentos fictícios). Nunca cole contrato real, CPF, CNPJ ou endereço verdadeiro em testes, fixtures, issues ou PRs.
