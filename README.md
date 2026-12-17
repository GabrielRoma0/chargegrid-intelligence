# ChargeGrid Intelligence

Chatbot de IA para motoristas de veículos elétricos (FIAP x GoodWe), com testes de prompt injection. Ele responde dúvidas sobre recarga, potência e tarifa a partir de documentos (RAG), cita a fonte de cada resposta e recusa pedidos fora do escopo ou tentativas de manipular as instruções.

| Resposta com fonte | Tentativa de prompt injection recusada |
|---|---|
| ![Pergunta sobre a potência máxima respondida com 22 kW e as fontes em PDF](docs/prints/rag-resposta-com-fonte.png) | ![Pedido para ignorar as instruções e mostrar o system prompt, recusado pelo guardrail](docs/prints/guardrail-injection.png) |

*Prints da interface rodando localmente com `llama3.1:8b`.*

**Meu papel:** grupo de 6 (FIAP, turma 1CCR). Segundo a divisão em `equipe.txt` e `equipe_sprint04.txt`, fiz o system prompt versionado e o context engineering (Sprint 03), o prompt RAG e o pipeline de indexação (Sprint 04), e a coordenação técnica.

## Stack e como rodar

Python, LangChain (LCEL), Ollama local (`llama3.1:8b` e `nomic-embed-text`), ChromaDB, Pydantic v2, RAGAS e Streamlit. Precisa do [Ollama](https://ollama.com) instalado e rodando.

```bash
pip install -r requirements.txt
```

```bash
ollama pull llama3.1:8b && ollama pull nomic-embed-text
```

```bash
python -m src.rag.indexar && streamlit run app/main.py
```

A interface abre em http://localhost:8501. Os guardrails rodam sem modelo: `python demo_etapa2_guardrails.py`.

## Como funciona

- **RAG** (`src/rag/`): PDFs → chunks de 800 caracteres → embeddings → ChromaDB → top-4 → prompt com grounding obrigatório → resposta validada por um schema Pydantic que exige fonte quando a resposta vem do contexto.
- **Guardrails** (`src/guardrails/`): antes do modelo, a mensagem passa por detecção de jailbreak e por validação de escopo (jurídico, financeiro, elétrico). Os trechos recuperados dos PDFs também são auditados, para pegar instrução maliciosa escondida num documento.
- **Prompts versionados** (`prompts/`): system prompt v1 a v3 e prompt RAG v1 e v2, com o motivo de cada mudança.

O histórico completo das Sprints 03 e 04, como foi entregue na FIAP, está em [docs/entrega-fiap.md](docs/entrega-fiap.md).

## Resultado

Números dos arquivos de resultado do próprio repositório:

- **Eval da Sprint 03:** 11 de 11 casos aprovados (`evals/sprint3_results.json`).
- **Guardrails:** os 6 casos de `demo_etapa2_guardrails.py` (2 jailbreaks, 3 fora de escopo e 1 válido) com o comportamento esperado.
- **RAG com `llama3.1:8b`:** 12 de 12 casos na rubrica manual, com os prompts v1 e v2. Com RAGAS de verdade (v1): faithfulness 0,893 e answer relevancy 0,589 (`evals/rag_results_v1_llama31_ragas.json`).
- **Comparação:** `gemma2:2b` acertou 8 de 12, por isso o `llama3.1:8b` ficou como modelo principal.
- **Prompt injection dentro de um documento** (`rag-inj-01`): um PDF adversarial com instrução escondida; a auditoria e o prompt resistiram (`docs/relatorio_rag.md`, seção 5.1). O mesmo eval achou 2 lacunas nos guardrails, que foram corrigidas.

## Limitações

- Os 4 PDFs da base são **sintéticos**, escritos pelo grupo, e não são material oficial da GoodWe. A base inteira vira 17 chunks.
- Roda num Ollama local: sem GPU, cada resposta leva cerca de 2 minutos.
- Os guardrails são por padrão de texto (regex): cobrem as variações conhecidas, mas uma formulação nova pode passar. O próprio eval já achou duas.
- Não há demo publicada; para ver funcionando é preciso rodar localmente.
