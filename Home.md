# AI Contract Parser

Aplicativo desktop (Windows) que lê contratos de locação em lote (PDF/DOCX, inclusive escaneados via OCR), extrai os dados jurídicos e financeiros, calcula o IRRF do locador, cruza os contratos com o portfólio de empresas cadastradas e gera relatórios em Excel e PDF.

## Comece por aqui
- **[Guia de Uso](Guia-de-Uso)** — as quatro abas da aplicação, passo a passo.
- **[Campos Extraídos](Campos-Extraidos)** — o que o leitor extrai de cada contrato e quando marca "revisar".
- **[Próximo Reajuste](Proximo-Reajuste)** — como a data é lida ou calculada, e o que faz o botão "Atualizar Próx. Reajuste".
- **[Arquitetura](Arquitetura)** — camadas, persistência e decisões de projeto.
- **[Desenvolvimento](Desenvolvimento)** — ambiente, testes, CI, build do `.exe` e releases.
- **[Limitações e Roadmap](Limitacoes-e-Roadmap)** — o que ainda não é coberto, de propósito.

## Baixar e usar
O `.exe` pronto está em [Releases](https://github.com/anderson561/analisecontratosaluguel/releases). Basta um arquivo: o OCR (Tesseract, idioma português) vem embutido, sem instalar nada.

Seus dados ficam em `data/contract_parser.db`, ao lado do `.exe`. Para mudar de computador ou fazer backup, **copie a pasta inteira** (o `.exe` e a subpasta `data/`).

## Privacidade
Contratos reais e dados pessoais (CPF/CNPJ/nomes) **nunca** são versionados neste repositório; os testes usam apenas dados fictícios. O motor de extração é 100% determinístico (regras/regex): nenhum conteúdo de contrato é enviado a serviço externo.
