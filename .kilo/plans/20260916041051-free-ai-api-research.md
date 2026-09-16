# Pesquisa Completa: APIs de IA Gratuitas — Primeiro Mês e Sempre Gratuitas

> Pesquisa realizada em setembro de 2026. Fontes: documentação oficial de OpenAI, Anthropic, Google, Groq, Hugging Face, Cohere, Mistral AI, Together AI e outras.

---

## 1. RESUMO EXECUTIVO

O ecossistema de APIs de IA em 2026 oferece duas categorias principais de acesso gratuito:
- **Promoções de primeiro mês**: provedores oferecem créditos gratuitos temporários para novos usuários (geralmente US$ 5–50 de crédito).
- **Tier gratuito permanente (sempre grátis)**: provedores que mantêm limites gratuitos contínuos sem necessidade de pagamento.

---

## 2. OPENAI (GPT-5, GPT-4, DALL-E, etc.)

### 🎁 Primeiro Mês / Créditos Iniciais
- **Tier Free**: US$ 5 de crédito inicial para novos contas em geografias elegíveis (verificar [supported countries](https://platform.openai.com/docs/guides/supported-countries))
- O nível gratuito permite acesso ao GPT-4o mini, GPT-4o e modelos de imagem com limite de US$ 10/mês de uso
- Não há "primeiro mês grátis" formal; o crédito é consumido conforme uso e reseta mensalmente enquanto permanecer no Tier Free

### ♻️ Sempre Grátis
| Recurso | Disponibilidade |
|---------|----------------|
| GPT-4o mini (chat) | ✅ Sim, com limite US$ 10/mês |
| GPT-4o (chat) | ✅ Sim, com limite US$ 10/mês |
| DALL-E (geração de imagens) | ✅ Sim, com limite US$ 10/mês |
| GPT-5 / GPT-5 Mini / GPT-5 nano | ✅ Sim, com limite US$ 10/mês |
| Whisper (transcrição) | ✅ Sim, limitado |
| Embeddings | ✅ Sim, limitado |

### 📊 Pricing de API (pago)
| Modelo | Input | Output |
|--------|-------|--------|
| GPT-5 | $1.25/1M tokens | $10/1M tokens |
| GPT-5 Mini | $0.25/1M tokens | $2/1M tokens |
| GPT-5 nano | $0.05/1M tokens | $0.40/1M tokens |
| GPT-4o | $2.50/1M tokens | $10/1M tokens |
| GPT-4o mini | $0.15/1M tokens | $0.60/1M tokens |

### 📋 Sistema de Usage Tiers (acesso diferenciado)
| Tier | Qualificação | Limite mensal |
|------|-------------|---------------|
| Free | Geografia elegível | US$ 100/mês |
| Tier 1 | US$ 5 pagos | US$ 100/mês |
| Tier 2 | US$ 50 pagos | US$ 500/mês |
| Tier 3 | US$ 100 pagos | US$ 1,000/mês |
| Tier 4 | US$ 250 pagos | US$ 5,000/mês |
| Tier 5 | US$ 1,000 pagos | US$ 200,000/mês |

---

## 3. ANTHROPIC (Claude 5, Opus, Sonnet, Haiku, Fable)

### 🎁 Primeiro Mês / Créditos Iniciais
- **Claude Web/app**: Plano gratuito disponível para todos (não é "primeiro mês", é permanente)
- **API**: Sem créditos gratuitos explícitos de "primeiro mês" divulgados publicamente; acesso via trial keys pode estar disponível mediante solicitação
- Programa **Anthropic for Startups** pode oferecer créditos para projetos qualificados

### ♻️ Sempre Grátis (App/Web)
| Recurso | Disponibilidade |
|---------|----------------|
| Claude Sonnet | ✅ Sim (com limites de uso) |
| Claude Haiku | ✅ Sim (com limites de uso) |
| Pesquisa web | ✅ Sim |
| Code execution | ✅ Sim (50h/dia por org gratuitamente) |
| Artifacts | ✅ Sim |
| Claude Code | ❌ Apenas planos pagos |

### 📊 Pricing de API (pago)
| Modelo | Input | Output | Prompt Caching (Read) |
|--------|-------|--------|----------------------|
| Fable 5.1 | $10/MTok | $50/MTok | $0.25/MTok |
| Opus 5 | $5/MTok | $25/MTok | $0.50/MTok |
| Sonnet 5 | $2/MTok | $10/MTok | $0.20/MTok |
| Haiku 4.5 | $1/MTok | $5/MTok | $0.10/MTok |
| **Sonnet 4.6** (legado) | $3/MTok | $15/MTok | $0.30/MTok |

### 📋 Planos App Claude
| Plano | Preço | Modelos incluídos |
|-------|-------|-------------------|
| Free | $0 | Sonnet, Haiku |
| Pro | $17/mês (anual) / $20/mês | Opus, Sonnet, Haiku, Fable |
| Max 5x | From $10/mês | Todos + 5x uso |
| Max 20x | From $10/mês | Todos + 20x uso |

---

## 4. GOOGLE (Gemini)

### 🎁 Primeiro Mês / Créditos Iniciais
- **Google AI Studio**: Gratuito para desenvolvedores, sem cartão de crédito necessário
- **Vertex AI**: Créditos de US$ 300 para novos clientes em 90 dias (promoção padrão do Google Cloud)
- Gemini API via API Key: gratuito com limites de taxa (ver abaixo)

### ♻️ Sempre Grátis (Google AI Studio / API)
| Recurso | Disponibilidade |
|---------|----------------|
| Gemini 2.5 Flash | ✅ Sim (15 RPM, 1M TPM) |
| Gemini 2.5 Pro | ✅ Sim (60 RPM, 2M TPM) |
| Gemini 2.0 Flash | ✅ Sim |
| Gemini 2.0 Flash-Lite | ✅ Sim |
| Geração de imagens (Imagen) | ✅ Sim (limitado) |

### 📊 Pricing de API (pago via Google AI Studio)
- Gemini 2.5 Flash: US$ 0.10/1M tokens (input), US$ 0.40/1M tokens (output)
- Gemini 2.5 Pro: US$ 0.75/1M tokens (input), US$ 3.00/1M tokens (output)
- Rate limits gratuitos: 15 RPM e 1M TPM (Flash); 60 RPM e 2M TPM (Pro)

---

## 5. GROQ (LLMs open-source via API)

### 🎁 Primeiro Mês / Créditos Iniciais
- **Gratuito para sempre** — Groq oferece API gratuita sem tempo limitado
- Spend limit: US$ 10/mês (não cobra automaticamente; bloqueia quando atinge o limite)
- Sem cartão de crédito obrigatório para começar

### ♻️ Sempre Grátis
| Recurso | Disponibilidade |
|---------|----------------|
| Accesso a LLMs open-source | ✅ Sim |
| Llama 3.3 70B | ✅ Sim |
| Llama 3.1 8B/70B/405B | ✅ Sim |
| Mixtral 8x7B | ✅ Sim |
| Gemma 2 9B/27B | ✅ Sim |
| Qwen 2.5 7B/72B | ✅ Sim |
| DeepSeek R1/V3 | ✅ Sim |
| OpenAI gpt-oss 20B/120B | ✅ Sim |
| Groq Orpheus (TTS) | ✅ Sim |
| OCR / Vision | ✅ Sim (limitado) |
| Speech-to-Text | ✅ Sim (limitado) |

### 📋 Rate Limits (Free Tier)
- Rate limits publicados em [docs.groq.com/docs/rate-limits](https://docs.groq.com/docs/rate-limits)
- Valores típicos gratuitos: ~14,400 requests/dia para modelos menores
- Modelos maiores (70B+): ~60 requests/minuto
- **Não é "primeiro mês" — é permanente e ilimitado em tempo, limitado em volume**

---

## 6. HUGGING FACE (Inference Providers)

### 🎁 Primeiro Mês / Créditos Iniciais
- **Free Tier**: Inclui créditos generosos para serverless inference
- **PRO**: US$ 9/mês — créditos adicionais de inferência gratuitos inclusos
- **Team & Enterprise**: Créditos adicionais negociáveis

### ♻️ Sempre Grátis (Free Tier)
| Recurso | Disponibilidade |
|---------|----------------|
| Serverless Inference (provedores parceiros) | ✅ Sim (créditos limitados por mês) |
| Acesso a centenas de modelos | ✅ Sim |
| Chat Completions (LLM) | ✅ Sim |
| Text-to-Image | ✅ Sim (via parceiros) |
| Text-to-Video | ✅ Sim (via parceiros) |
| Speech-to-Text | ✅ Sim (via parceiros) |
| Feature Extraction / Embeddings | ✅ Sim |

### 📋 Provedores Integrados
Baseten, Cerebras, Cohere, DeepInfra, Fireworks AI, Groq, HF Inference, Novita, OVHcloud, Public AI, Replicate, Scaleway, Together, WaveSpeedAI, Z.ai

### 💡 Vantagem Chave
- **Zero vendor lock-in**: Use modelos de múltiplos provedores via API unificada
- **Drop-in OpenAI compatible endpoint**: `https://router.huggingface.co/v1`
- **Seleção automática**: `:fastest`, `:cheapest`, `:preferred`

---

## 7. COHERE (Command A, Command R+, Embeddings)

### 🎁 Primeiro Mês / Créditos Iniciais
- **Trial Keys**: Gratuitas, limitadas a **1,000 chamadas API/mês**
- Não exige cartão de crédito para trial keys

### ♻️ Sempre Grátis (Trial Keys)
| Recurso | Disponibilidade | Rate Limit Trial |
|---------|----------------|-----------------|
| Command A | ✅ Sim | 20 req/min |
| Command A Reasoning | ✅ Sim | 20 req/min |
| Command R+ | ✅ Sim | 20 req/min |
| Command R | ✅ Sim | 20 req/min |
| Rerank | ✅ Sim | 10 req/min |
| Embed | ✅ Sim | 2,000 inputs/min |
| Tokenize | ✅ Sim | 100 req/min |
| Parse | ✅ Sim | 500 req/min |
| Audio Transcription | ✅ Sim | 5 req/min |

### ⚠️ Limitação
- Trial keys são para avaliação; uso em produção requer chaves de produção (pagas)
- Para modelos mais novos (Command A Reasoning, Command A+): prod keys funcionam como trial keys

---

## 8. MISTRAL AI (Mistral Small 4, Medium 3.5, Voxtral)

### 🎁 Primeiro Mês / Créditos Iniciais
- **Studio Free mode**: Ativação gratuita no Studio com geração de API key
- Créditos de teste disponíveis ao ativar conta

### ♻️ Sempre Grátis (Free Tier)
| Recurso | Disponibilidade |
|---------|----------------|
| Mistral Small 3.1 | ✅ Sim (via API) |
| Mistral Medium 3.5 | ✅ Sim (limitado) |
| Voxtral (transcrição) | ✅ Sim (limitado) |
| OCR | ✅ Sim (limitado) |
| Studio Playground | ✅ Sim |

### 📊 Modelos Principais
| Modelo | Licença | Versão |
|--------|---------|--------|
| Z.ai GLM 5.2 | Open | v5.2 |
| Mistral Medium 3.5 | Modified MIT | v26.04 |
| Mistral Small 4 | Apache 2.0 | v26.03 |
| Voxtral Mini Transcribe | Apache 2.0 | v26.02 |

---

## 9. TOGETHER AI (Open-source models)

### 🎁 Primeiro Mês / Créditos Iniciais
- **Free Tier**: Créditos gratuitos para serverless inference ao criar conta
- Modelos open-source com preços extremamente baixos (alguns a $0.00)

### ♻️ Sempre Grátis / Custo Zero
| Modelo | Preço Input | Preço Output |
|--------|------------|-------------|
| Ternary Bonsai 27B | $0.00 | $0.00 |

### 💡 Observação Importante
Embora Together AI seja principalmente pago, muitos modelos open-source disponíveis via Hugging Face (e Groq) são gratuitos permanentemente. Juntar Hugging Face + Groq cobre a maioria dos casos de uso open-source.

---

## 10. DEEPSEEK (R1, V3, V4)

### 🎁 Primeiro Mês / Créditos Iniciais
- Disponível via Groq (gratuito), Hugging Face (free tier), e Together AI (low cost)
- DeepSeek R1 e V3 acessíveis via API de provedores de inferência

### ♻️ Sempre Grátis (via provedores)
| Provedor | Modelo | Acesso Gratuito |
|----------|--------|----------------|
| Groq | DeepSeek R1/V3 | ✅ Sim |
| Hugging Face | DeepSeek R1 | ✅ Sim (free tier) |
| Together AI | DeepSeek V4 Flash | US$ 0.30/1M tokens (input) — muito barato |

---

## 11. TABELA COMPARATIVA — PRIMEIRO MÊS

| Provedor | Créditos Primeiro Mês | Requer CC? | Onde |
|----------|----------------------|-----------|------|
| **OpenAI** | US$ 5 (Free Tier) + $100/mês uso | Opcional | platform.openai.com |
| **Anthropic** | Sem promoção específica | Sim (pro) | anthropic.com |
| **Google** | US$ 300 (Vertex, 90 dias) | Sim (Cloud) / Não (AI Studio) | aistudio.google.com |
| **Groq** | Gratuito permanente | Não | console.groq.com |
| **Hugging Face** | Free tier generoso | Não | huggingface.co |
| **Cohere** | 1,000 calls/mês (Trial) | Não | dashboard.cohere.com |
| **Mistral AI** | Free tier no Studio | Não | console.mistral.ai |
| **Together AI** | Free tier (créditos) | Sim | together.ai |

---

## 12. TABELA COMPARATIVA — SEMPRE GRÁTIS

| Provedor | Modelos Gratuitos | Limite | Duração |
|----------|------------------|--------|---------|
| **Groq** | 15+ modelos open-source | US$ 10/mês spend limit | 🟢 Permanente |
| **Hugging Face** | Centenas via provedores | Créditos free tier | 🟢 Permanente |
| **Google AI Studio** | Gemini 2.5 Flash/Pro | 15-60 RPM | 🟢 Permanente |
| **OpenAI** | GPT-4o mini, GPT-5 mini | US$ 10/mês | 🟡 Enquanto Free Tier |
| **Cohere** | Command A, R+, R | 1,000 calls/mês | 🟡 Trial (reavaliável) |
| **Mistral AI** | Small 3.1, etc. | Limitado | 🟡 Free tier Studio |
| **Anthropic** | Sonnet, Haiku (app) | Uso limitado | 🟢 Permanente (app) |

---

## 13. RECOMENDAÇÕES POR CASO DE USO

### Para Desenvolvedores Iniciantes / Prototipagem
1. **Groq** → Gratuito permanente, OpenAI-compatible, modelos open-source rápidos
2. **Google AI Studio** → Gemini 2.5 Flash grátis, limites generosos
3. **Hugging Face** → Acesso a milhares de modelos, API unificada

### Para Produção com Custo Mínimo
1. **Groq** → Modelos open-source, sem custo de API direta
2. **Together AI** → Preços extremamente baixos (DeepSeek V4 Flash: $0.30/1M tokens input)
3. **Hugging Face** → Roteador multi-provedor, seleção `:cheapest`

### Para Modelos Proprietários Premium Gratuitos
1. **OpenAI Free Tier** → GPT-4o / GPT-5 (limitado a US$ 10/mês)
2. **Claude Free** → Sonnet e Haiku via app (limitado)
3. **Google AI Studio** → Gemini 2.5 Pro (60 RPM)

### Para Open-Source Full Control
1. **Groq** → Llama 3.3 70B, Qwen 2.5 72B, DeepSeek R1 (gratuito)
2. **Hugging Face** → Qualquer modelo open-source no hub via provedores
3. **Self-hosted** → Vellum, Ollama, vLLM (custo de infra apenas)

---

## 14. ESTRATÉGIA ÓTIMA: "TODOS OS GRÁTIS"

Para maximizar uso gratuito de IA em 2026, recomenda-se usar **combinação de provedores**:

| Necessidade | Melhor Opção Gratuita |
|-------------|----------------------|
| Chat / Texto geral | Google AI Studio (Gemini 2.5 Pro) |
| Código / Raciocínio | Groq (DeepSeek R1, Llama 3.3) |
| Multimodal (imagem+texto) | OpenAI Free Tier (GPT-4o) |
| Embeddings / RAG | Hugging Face (Cohere embed free) |
| Geração de imagens | Hugging Face (FLUX via provedores) |
| Transcrição de áudio | Groq (Whisper) / Mistral (Voxtral) |
| RAG / Documentos | Cohere Trial (Command R+) |
| Alta escala sem custo | Groq + Hugging Face Router |

---

## 15. ATENÇÕES E LIMITAÇÕES

1. **Geografia**: OpenAI Free Tier exige estar em geografias elegíveis. Verificar [supported countries](https://platform.openai.com/docs/guides/supported-countries)
2. **Rate Limits**: Todos os tiers gratuitos têm rate limits que podem mudar sem aviso prévio
3. **Trial Keys**: Cohere e outros provedores podem reavaliar/revogar trial keys
4. **Spend Limits Groq**: O limite de US$ 10/mês do Groq é flexível — pode ser ajustado nas configurações
5. **Hugging Face Free Tier**: Créditos são consumidos por uso; não são um valor fixo mensal
6. **Mudanças Frequentes**: O ecossistema de IA muda rapidamente; promos de "primeiro mês" variam por período

---

## 16. LINKS OFICIAIS DE REFERÊNCIA

| Provedor | URL |
|----------|-----|
| OpenAI Platform | https://platform.openai.com |
| OpenAI Rate Limits | https://platform.openai.com/docs/guides/rate-limits |
| OpenAI GPT-5 Docs | https://platform.openai.com/docs/models/gpt-5 |
| Anthropic Pricing | https://www.anthropic.com/pricing |
| Google AI Studio | https://aistudio.google.com |
| Groq Docs | https://docs.groq.com |
| Groq Models | https://docs.groq.com/docs/models |
| Hugging Face Inference | https://huggingface.co/inference-api |
| Cohere Rate Limits | https://docs.cohere.com/docs/rate-limits |
| Mistral AI | https://docs.mistral.ai |
| Together AI Pricing | https://www.together.ai/pricing |
| Together AI Models | https://www.together.ai/models |
