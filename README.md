# Combustíveis — ETL e Análise Comparativa de Preços (ANP)

> Repositório verdade do estudo de caso publicado em [camarajordan.dev](https://camarajordan.dev) (PUC Minas, Tecnologia em Banco de Dados, Eixo 1, 2023/1).

![Prancha do pipeline ANP](./portfolio/plate.svg)

## Sobre o projeto

Primeiro projeto real de ETL da graduação: pipeline em **Python (Pandas + SQLAlchemy)** e **PostgreSQL** sobre quatro arquivos CSV públicos da ANP (2018 e 2020, janeiro e fevereiro), organizado nas camadas **SoR → SoT → Spec** até a construção do painel comparativo no **Power BI**.

## Estrutura do repositório

- `src/`: código-fonte redigido das etapas 1 e 2 (`etapa-1/` e `etapa-2/`), sem bases CSV brutas nem credenciais.
- `docs/`: documentação técnica e notas de auditoria dos artefatos entregues.
- `portfolio/`: contrato de sincronização automática com o portfólio `camarajordan.dev` (`case.json`, `plate.svg` e `assets/`).
- `.github/workflows/notify-portfolio.yml`: dispara atualização automática no `camarajordan-dev` sempre que `portfolio/**` muda na `main`.

## Entregáveis originais (Release `v1.0.0`)

Os binários pesados (`.pbix`, `.pptx`, `.docx`, `.pdf`) ficam anexados na **[Release v1.0.0](https://github.com/camarajordan/anp-combustiveis-etl/releases/tag/v1.0.0)** para manter o histórico Git leve:

- `Etapa1-Relatorio.pdf`
- `Etapa2-Tratamento-de-Dados.docx`
- `Etapa3-Tratamento-de-Dados.docx`
- `Etapa4-Tratamento-de-Dados.docx`
- `Etapa5-Documentacao-do-Projeto.docx`
- `Etapa5-Tarefa5.pbix`
- `Etapa6-Apresentacao-Precos-Combustiveis.pptx`

## Aviso de privacidade

Nenhum arquivo CSV bruto ou credencial real é versionado neste repositório. Os scripts em `src/` foram redigidos para inspeção segura.

---

**Autor:** Jordan Câmara (projeto acadêmico desenvolvido em equipe na PUC Minas).
