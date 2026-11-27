# Notas de Pesquisa e Resultados

## 1. Linha do Tempo
- **16/11/2026:** Início do bloco **B1 (Modelos comparados)**.
- **23/11/2026:** Início do bloco **B2 (Quantização)**.
- **27/11/2026:** Consolidação inicial do levantamento bibliográfico (A1–A9), critérios de seleção de SLM, lista de métricas e tabela de frequência de quantização no `llama.cpp`.

---

## 2. Principais Notas — B1 (Seleção de SLMs)
- **Faixa de tamanho predominante:** A literatura recente (Lu et al., 2025 [A1]; Zhang et al., 2025 [A3]) situa os SLMs práticos para execução local/*edge* entre **1B e 8B parâmetros**, com ponto ideal (*sweet spot*) entre **1.5B e 3B–5B** para dispositivos com pouca memória e até **7B–8B** em desktops/notebooks com 8–16 GB de RAM/VRAM.
- **Dimensões obrigatórias de avaliação:** Além da acurácia tradicional (MMLU, GSM8K, ARC, HellaSwag), estudos de 2025 (A1, A2, A4) destacam que a seleção de SLMs exige avaliar **pegada de memória (pesos + KV cache)**, **latência (TTFT e tokens/s)** e, opcionalmente, **consumo energético** e **confiabilidade/segurança**.
- **Candidatos mais recorrentes:** Famílias **Llama 3.1/3.2**, **Qwen 2.5**, **Phi-3.5/4**, **Gemma 2** e **SmolLM2** (todos com pesos abertos e suporte consolidado a GGUF).

---

## 3. Principais Notas — B2 (Quantização no `llama.cpp` / GGUF)
- **Padrão dominante (`Q4_K_M`):** Presente em **100% (4/4)** dos estudos específicos de `llama.cpp`/GGUF analisados (A6, A7, A8, A9). Reduz o modelo em ~69–75% em relação ao `FP16`, eleva o throughput de geração (limitado por banda de memória) e mantém degradação mínima (~1–3% em benchmarks / pequena variação de perplexidade).
- **Referência quase sem perda (`Q8_0`):** Usado como referência *near-lossless* (A6, A7), com perda de perplexidade praticamente nula (~+0.02%), mas ocupando quase o dobro de memória de `Q4_K_M`.
- **Alternativa intermediária (`Q5_K_M` / `Q6_K`):** Recomendados em A7 (e na família K-quant em A6) quando há folga de RAM/VRAM, recuperando grande parte da pequena perda de `Q4_K_M`.
- **Limiar de degradação (`Q3_K_M` e `Q2_K`):** Abaixo de 4 bits ocorre queda acentuada de qualidade em tarefas de raciocínio e matemática (ex.: GSM8K em A7).
- **Métricas mais frequentes:** Acurácia em benchmarks (5 artigos), Memória RAM/VRAM (4), Throughput de geração em tokens/s (4), Prefill/TTFT (3), Perplexidade em WikiText-2 (2) e Tamanho/Compressão (2).

---

## 4. Pendências e Próximos Passos
- [ ] Baixar os PDFs completos (especialmente A3, A4 e A6 via acesso institucional IEEE/ACM) e salvar em `assets/artigos/`.
- [ ] Revisar os subníveis exatos de K-quants e IQ-quants avaliados no texto completo de A6 para atualizar `resultados/05_frequencia_quantizacao.csv`.
- [ ] Definir a especificação do hardware-alvo (RAM/VRAM/CPU/GPU) para fechar a coluna `Cabe_Hardware_C6` em `resultados/03_matriz_selecao_modelos.csv`.
