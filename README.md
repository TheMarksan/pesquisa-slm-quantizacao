# Pesquisa — SLMs e Quantização (`llama.cpp`)

Repositório local para organizar o levantamento bibliográfico, tarefas, artigos e resultados dos blocos **B1 (Modelos comparados)** e **B2 (Quantização)**.

## Cronograma
| Bloco | Escopo | Início | Prazo atual | Status |
|---|---|---|---|---|
| **B1** | Modelos comparados (SLMs e critérios de seleção) | 16/11/2026 | 27/11/2026 | Em andamento (base inicial A1–A5 preenchida) |
| **B2** | Quantização (`llama.cpp` / GGUF, níveis e métricas) | 23/11/2026 | 27/11/2026 | Em andamento (base inicial A6–A9 preenchida) |

## Estrutura de Pastas
```text
pesquisa-slm-quantizacao/
├── assets/
│   └── artigos/
│       ├── b1/          # PDFs dos artigos de B1 (SLMs)
│       └── b2/          # PDFs dos artigos de B2 (Quantização / llama.cpp)
├── tasks/
│   ├── B1_modelos_comparados.md
│   └── B2_quantizacao.md
├── resultados/
│   ├── notas.md                         # Notas de pesquisa, metodologia e síntese
│   ├── tabelas_pesquisa.md              # Visão consolidada das 5 tabelas
│   ├── 01_artigos_lidos.csv             # Entrega B1: planilha de artigos lidos
│   ├── 02_criterios_slm.csv             # Entrega B1: critérios de seleção com referências
│   ├── 03_matriz_selecao_modelos.csv    # B1: aplicação dos critérios (lista preliminar)
│   ├── 04_metricas_quantizacao.csv      # Entrega B2: lista de métricas com referências
│   └── 05_frequencia_quantizacao.csv    # Entrega B2: frequência de níveis na literatura
└── README.md
```

## Fluxo de Atualização
1. Salve novos PDFs em `assets/artigos/b1/` ou `assets/artigos/b2/` (ex.: `A6_Sparrenberg_2025.pdf`).
2. Atualize os registros em `resultados/` (CSVs, `tabelas_pesquisa.md` e `notas.md`).
3. Atualize o checklist em `tasks/`.
4. Registre a atualização no Git:
   ```bash
   git add .
   git commit -m "Atualiza levantamento B1/B2"
   ```
