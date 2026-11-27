# Levantamento Bibliográfico — SLMs e Quantização (`llama.cpp`)

Este arquivo reúne as tabelas preenchidas com **9 artigos reais (A1–A9)** levantados em bases acadêmicas (IEEE Xplore, ACM DL, ACL/EMNLP, ICML, Scopus/MDPI e arXiv).  
> **Nota metodológica:** Os dados abaixo foram extraídos de metadados, resumos e versões de acesso aberto disponíveis publicamente. Caso você baixe os PDFs completos via acesso institucional (CAPES/universidade) ou queira adicionar mais artigos, basta anexá-los para refinarmos a contagem.

---

## B1 — Tabela 1: Planilha de Artigos Lidos

| ID | Autor(es) e Ano | Título | Base / Fonte | Link / DOI | Bloco | Modelos (SLMs) avaliados | Níveis de quantização citados | Métricas usadas | Principais achados / Notas |
|---|---|---|---|---|---|---|---|---|---|
| A1 | Lu et al. (2025) | Demystifying Small Language Models for Edge Deployment *(preprint: Small Language Models: Survey, Measurements, and Insights)* | ACL 2025 / arXiv | https://arxiv.org/abs/2409.15790 | Ambos (B1/B2) | SLMs de 0.5B–7B (Gemma-2B, Phi-3, Qwen, SmolLM, OpenELM etc.) | 4-bit, 8-bit (GGUF / edge PTQ) | Acurácia (MMLU, ARC, HellaSwag, GSM8K), Memória estática e KV cache, TTFT, Latência de decodificação (ms/tok) | Faixa ideal para edge está entre 0.5B e 3B–5B; quantização 4-bit/8-bit é essencial para caber em memória com perda mínima |
| A2 | Pham et al. (2025) | SLM-Bench: A Comprehensive Benchmark of Small Language Models on Environmental Impacts | EMNLP 2025 Findings / arXiv | https://arxiv.org/abs/2508.15478 | B1 | 15 SLMs em múltiplas tarefas e hardwares | N/A (foco em eficiência e sustentabilidade) | Acurácia/EM, Latência, Memória (RAM/VRAM), Throughput, Energia (Joules/Wh), Pegada de carbono (gCO2eq) | Propõe avaliação multidimensional de SLMs combinando qualidade, custo computacional e impacto ambiental |
| A3 | Zhang, Liu, Pan & Wang (2025) | The Rise of Small Language Models | IEEE Intelligent Systems (Vol. 40, Issue 1, pp. 30–37) | https://doi.org/10.1109/MIS.2024.3517792 | B1 | Panorama de arquiteturas SLM | Menciona PTQ/compressão como técnica de otimização | Eficiência computacional, restrições de hardware, desempenho em tarefas | Sintetiza critérios arquiteturais e de hardware para adoção e seleção de SLMs em ambientes restritos |
| A4 | Wang et al. (2025) | A Survey on Small Language Models in the Era of Large Language Models: Architecture, Capabilities, and Trustworthiness | ACM SIGKDD 2025 / arXiv | https://arxiv.org/abs/2411.03350 | B1 | Taxonomia ampla de SLMs (task-agnostic e task-specific) | Menciona quantização/destilação/poda | MMLU, GSM8K, HumanEval, TruthfulQA, SafetyBench, HaluEval, privacidade e viés | Define taxonomia de SLMs e inclui confiabilidade (segurança, alucinação, privacidade) como critério de seleção |
| A5 | Corradini, Leonesi & Piangerelli (2025) | State of the Art and Future Directions of Small Language Models: A Systematic Review | Big Data and Cognitive Computing (MDPI / Scopus) | https://doi.org/10.3390/bdcc9070189 | B1 | Revisão sistemática de 70 estudos de SLMs (até 7B) pós-2023 | Técnicas de compressão e quantização | Benchmarks padrão de acurácia, eficiência e frameworks de avaliação | Revisão sistemática sintetizando Scopus, IEEE Xplore, WoS e ACM DL sobre critérios de avaliação e seleção de SLMs |
| A6 | Sparrenberg et al. (2025) | Small and Fast LLMs on Commodity Hardware: Post-Training Quantization in llama.cpp | IEEE DSAA 2025 (IEEE Xplore) | https://doi.org/10.1109/DSAA65442.2025.11247985 | B2 | LLMs/SLMs em hardware comum (CPU/GPU) | `FP16`, `Q8_0`, `Q4_K_M`, `Q4_0`, K-quants e IQ-quants | Perplexidade (PPL), Acurácia (MMLU etc.), Tamanho/Compressão, Memória (RAM/VRAM), Throughput (prefill e decode em tok/s) | Avalia PTQ no `llama.cpp`/GGUF; destaca `Q4_K_M` como ponto ótimo (Pareto) e `Q8_0` como praticamente sem perda |
| A7 | Kurt (2026) | Which Quantization Should I Use? A Unified Evaluation of llama.cpp Quantization on Llama-3.1-8B-Instruct | arXiv | https://arxiv.org/abs/2601.14277 | B2 | Llama-3.1-8B-Instruct (SLM/LLM 8B) | 13 níveis: `FP16`, `Q8_0`, `Q6_K`, `Q5_K_M`, `Q5_0`, `Q4_K_M`, `Q4_0`, `Q3_K_M`, `Q2_K` (+ variantes K) | Perplexidade (WikiText-2), MMLU, GSM8K, HellaSwag, IFEval, TruthfulQA, Tamanho (MiB), Redução (%), Tempo de quantização, Throughput CPU (prefill/decode) | Estudo unificado no `llama.cpp`; mostra degradação suave de `Q8_0` até `Q4_K_M` e queda acentuada abaixo de 4 bits (`Q3_K_M`, `Q2_K`) |
| A8 | Egashira et al. (2025) | Mind the Gap: A Practical Attack on GGUF Quantization | ICML 2025 / arXiv | https://arxiv.org/abs/2505.23786 | Ambos (B1/B2) | Llama 3 / 3.2, Qwen 2.5 | `FP16`, `Q4_K_M` e outros níveis K-quant/GGUF | MMLU (retenção de utilidade), taxa de sucesso de ataque/jailbreak, taxa de recusa | Mostra que formatos GGUF (`Q4_K_M` etc.) preservam utilidade no MMLU, mas exigem atenção a segurança/alinhamento |
| A9 | Borgersen & Goodwin (2025) | English K_Quantization of LLMs Does Not Disproportionately Diminish Multilingual Performance | arXiv | https://arxiv.org/abs/2503.03592 | B2 | LLMs/SLMs multilíngues | `FP16`, `Q4_K_M` e K-quants com *imatrix* | Qualidade de geração e desempenho em tarefas multilíngues | Confirma que K-quantização (`Q4_K_M`) com matriz de importância em inglês não degrada desproporcionalmente outros idiomas |

---

## B1 — Tabela 2: Critérios de Seleção de SLM (com Referência)

| ID | Critério | Descrição / Regra de corte | Justificativa | Referência(s) |
|---|---|---|---|---|
| C1 | Faixa de parâmetros (tamanho) | Modelos entre **1B e 8B** (ou até 10B) parâmetros; foco *edge* entre 0.5B–5B | Define o escopo de SLM viável para execução em hardware comum/local | Lu et al. (2025) [A1]; Zhang et al. (2025) [A3]; Corradini et al. (2025) [A5] |
| C2 | Licença / Pesos abertos (*open-weights*) | Licença permissiva/aberta (Apache 2.0, MIT, Llama Community, Gemma) | Permite download local, conversão para GGUF, quantização e reprodutibilidade | Lu et al. (2025) [A1]; Wang et al. (2025) [A4] |
| C3 | Compatibilidade com `llama.cpp` (GGUF) | Suporte oficial ou conversão estável para o formato GGUF | Requisito técnico para executar os níveis de quantização do bloco B2 | Sparrenberg et al. (2025) [A6]; Kurt (2026) [A7] |
| C4 | Diversidade de famílias/arquiteturas | Incluir famílias distintas (ex.: Llama, Qwen, Phi, Gemma, SmolLM) | Evita viés de arquitetura única (ex.: variação de memória e KV cache entre arquiteturas) | Lu et al. (2025) [A1]; Pham et al. (2025) [A2]; Wang et al. (2025) [A4] |
| C5 | Desempenho em benchmarks padrão | Resultados competitivos em raciocínio, conhecimento e código (MMLU, GSM8K, ARC, HellaSwag, HumanEval) | Garante qualidade mínima antes de aplicar compressão/quantização | Lu et al. (2025) [A1]; Pham et al. (2025) [A2]; Wang et al. (2025) [A4]; Corradini et al. (2025) [A5] |
| C6 | Pegada de memória (RAM/VRAM + KV cache) | Modelo + janela de contexto devem caber no hardware-alvo sem *swap*/OOM | Principal gargalo prático para inferência local/*edge* | Lu et al. (2025) [A1]; Pham et al. (2025) [A2]; Sparrenberg et al. (2025) [A6] |
| C7 | Latência e velocidade de inferência | TTFT e taxa de geração (tokens/s) compatíveis com uso interativo | Determina viabilidade de uso real em CPU/GPU doméstica | Lu et al. (2025) [A1]; Pham et al. (2025) [A2]; Zhang et al. (2025) [A3] |
| C8 | Suporte a idioma / capacidade multilíngue | Retenção de qualidade em português/inglês sob quantização | Relevante para tarefas fora do inglês e validação de K-quants | Borgersen & Goodwin (2025) [A9] |
| C9 | Confiabilidade e segurança *(opcional)* | Baixa alucinação e preservação de alinhamento (TruthfulQA, SafetyBench) | Importante para aplicações locais com dados sensíveis | Wang et al. (2025) [A4]; Egashira et al. (2025) [A8] |
| C10 | Eficiência energética *(opcional)* | Consumo em Watts/Joules por inferência | Relevante se o experimento incluir restrição de energia/*edge* | Pham et al. (2025) [A2]; Lu et al. (2025) [A1] |

---

## B1 — Tabela 3: Aplicação dos Critérios (Lista Preliminar de Modelos)

> Sugestão preliminar baseada nos modelos mais citados em A1, A2, A7 e A8. Ajuste a coluna **Cabe no Hardware (C6)** conforme a RAM/VRAM da máquina onde você rodará os testes.

| Modelo Candidato | Família | Parâmetros (C1) | Licença (C2) | Suporte GGUF (C3) | Benchmarks (C5) | Multilíngue/PT (C8) | Cabe no Hardware (C6) | Selecionado? | Observações |
|---|---|---|---|---|---|---|---|---|---|
| Llama 3.2 3B Instruct | Meta | 3B | Llama 3.2 | Sim | Forte em instrução/raciocínio | Sim | Sim (~2 GB em Q4_K_M) | Sim | Citado em A1, A8 |
| Llama 3.1 8B Instruct | Meta | 8B | Llama 3.1 | Sim | Referência da faixa 8B | Sim | Verificar (~4.7 GB em Q4_K_M) | Sim | Modelo base do estudo unificado A7 |
| Qwen 2.5 3B / 7B Instruct | Alibaba | 3B / 7B | Apache 2.0 | Sim | Excelente em MMLU/GSM8K/código | Forte | Sim (~2–4.5 GB em Q4_K_M) | Sim | Citado em A1, A8 |
| Phi-3.5 / Phi-4 Mini | Microsoft | 3.8B | MIT | Sim | Muito forte em raciocínio/math | Moderado | Sim (~2.3 GB em Q4_K_M) | Sim | Citado em A1 |
| Gemma 2 2B / 9B IT | Google | 2B / 9B | Gemma | Sim | Forte para o porte | Sim | Sim (2B: ~1.6 GB em Q4_K_M) | Sim | Citado em A1 |
| SmolLM2 1.7B Instruct | HuggingFace | 1.7B | Apache 2.0 | Sim | Bom para ultra-leve (<2B) | Básico | Sim (~1.1 GB em Q4_K_M) | Opcional | Bom se quiser testar faixa sub-2B (A1) |

---

## B2 — Tabela 4: Lista de Métricas de Avaliação de Quantização (com Referências)

| ID | Categoria | Métrica | Unidade / Escala | O que avalia | Benchmark / Ferramenta comum | Referência(s) |
|---|---|---|---|---|---|---|
| M1 | Qualidade estatística | Perplexidade (PPL) | Valor numérico (menor é melhor) | Degradação estatística da predição de tokens causada pela quantização | WikiText-2, `llama-perplexity` | Sparrenberg et al. (2025) [A6]; Kurt (2026) [A7] |
| M2 | Qualidade em tarefas | Acurácia / Exact Match | % (maior é melhor) | Retenção de conhecimento, raciocínio lógico, matemática e instrução | MMLU, GSM8K, HellaSwag, ARC, IFEval, TruthfulQA | Lu et al. (2025) [A1]; Pham et al. (2025) [A2]; Sparrenberg et al. (2025) [A6]; Kurt (2026) [A7]; Egashira et al. (2025) [A8] |
| M3 | Qualidade multilíngue | Retenção de desempenho cross-lingual | % / score | Impacto da quantização em idiomas além do inglês | Benchmarks multilíngues | Borgersen & Goodwin (2025) [A9] |
| M4 | Desempenho (velocidade) | Throughput de geração (*Decode*) | tokens/s (maior é melhor) | Velocidade de geração autorregressiva (limitada por banda de memória) | `llama-bench` | Lu et al. (2025) [A1]; Pham et al. (2025) [A2]; Sparrenberg et al. (2025) [A6]; Kurt (2026) [A7] |
| M5 | Desempenho (velocidade) | Prompt Processing (*Prefill*) / TTFT | tokens/s ou ms | Velocidade de processamento do prompt e tempo até o 1º token | `llama-bench` | Lu et al. (2025) [A1]; Sparrenberg et al. (2025) [A6]; Kurt (2026) [A7] |
| M6 | Recursos computacionais | Uso de memória (RAM / VRAM + KV cache) | GB ou MiB (menor é melhor) | Consumo de memória estática e dinâmica durante a inferência | Monitoramento de processo / GPU | Lu et al. (2025) [A1]; Pham et al. (2025) [A2]; Sparrenberg et al. (2025) [A6]; Kurt (2026) [A7] |
| M7 | Armazenamento / Compressão | Tamanho do arquivo e Taxa de compressão | MiB / GB e % de redução | Redução física do modelo `.gguf` em relação ao baseline FP16 | Tamanho do arquivo `.gguf` | Sparrenberg et al. (2025) [A6]; Kurt (2026) [A7] |
| M8 | Custo de preparação | Tempo de quantização | segundos / minutos | Custo computacional para converter/quantizar o modelo | `llama-quantize` | Kurt (2026) [A7] |
| M9 | Eficiência energética *(opcional)* | Consumo energético e pegada de carbono | Watts, Joules/tok, gCO2eq | Custo energético da inferência em dispositivos locais/*edge* | RAPL, medidores de potência, SLM-Bench | Pham et al. (2025) [A2]; Lu et al. (2025) [A1] |
| M10 | Segurança / Alinhamento *(opcional)* | Taxa de jailbreak / recusa segura | % | Alteração no comportamento de segurança pós-quantização | SafetyBench, TruthfulQA, ataques adversariais | Wang et al. (2025) [A4]; Egashira et al. (2025) [A8] |

---

## B2 — Tabela 5: Frequência dos Níveis de Quantização do `llama.cpp` na Literatura

> Base de cálculo atual: **n = 4 estudos específicos de `llama.cpp`/GGUF (A6, A7, A8, A9)**.  
> *(A1 também avalia quantização 4-bit e 8-bit em SLMs, mas sem discriminar os sufixos exatos de K-quants na tabela principal; ao anexar mais PDFs de B2, atualizamos o denominador `n` e os percentuais.)*

| Nível de Quantização (`llama.cpp` / GGUF) | Bits/peso (aprox.) | Tipo | Artigos que citam/avaliam (IDs) | Frequência (n / 4) | Frequência (%) | Papel típico na literatura |
|---|---|---|---|---|---|---|
| `FP16` / `BF16` | 16.0 | Baseline (sem quantização) | A6, A7, A8, A9 | 4 | 100% | Linha de base obrigatória para medir perda de qualidade |
| `Q4_K_M` | ~4.89 | K-quant (4-bit, médio) | A6, A7, A8, A9 | 4 | 100% | **Mais usado e recomendado** (ponto ótimo Pareto entre tamanho, velocidade e qualidade) |
| `Q8_0` | ~8.50 | Legado (8-bit) | A6, A7 | 2 | 50% | Referência quase sem perda (*near-lossless*, ΔPPL ~+0.02%) |
| `Q4_0` | ~4.50 | Legado (4-bit) | A6, A7 | 2 | 50% | Baseline histórico de 4-bit para comparação contra K-quants |
| `Q5_K_M` | ~5.70 | K-quant (5-bit, médio) | A7 *(e família K-quant em A6)* | 1 *(2 c/ família)* | 25% | Equilíbrio superior quando há folga de RAM/VRAM |
| `Q6_K` | ~6.60 | K-quant (6-bit) | A7 *(e família K-quant em A6)* | 1 *(2 c/ família)* | 25% | Qualidade muito próxima a `Q8_0`/`FP16` com menor memória |
| `Q5_0` | ~5.50 | Legado (5-bit) | A7 | 1 | 25% | Comparação entre legado 5-bit e K-quant 5-bit |
| `Q3_K_M` | ~3.90 | K-quant (3-bit, médio) | A7 *(e família K-quant em A6)* | 1 *(2 c/ família)* | 25% | Limiar onde a degradação em raciocínio/código se acentua |
| `Q2_K` | ~2.6–3.3 | K-quant (2-bit) | A7 *(e família K-quant em A6)* | 1 *(2 c/ família)* | 25% | Teste de compressão extrema (forte queda de qualidade) |
| `IQ*` (ex.: `IQ4_XS`, `IQ3_XS`) | ~2.1–4.2 | Importance Matrix (I-quant) | A6 *(e imatrix em A9)* | 1 *(2 c/ imatrix)* | 25% | Compressão agressiva com matriz de importância |
