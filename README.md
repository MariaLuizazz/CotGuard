# CotaGuard 🛡️

**Assistente de IA para compras que lê e-mails de cotação, detecta tentativas de golpe e recomenda o melhor fornecedor para cada item.**

> 🚧 **Status:** em construção. O projeto está sendo desenvolvido passo a passo, um passo por dia. Veja o [roteiro](#-roteiro) abaixo.

---

## 📌 O problema

Quem trabalha em suprimentos conhece duas dores:

1. **Comparar cotações é manual e lento.** Cada fornecedor responde de um jeito: em tabela, em texto corrido, em PDF, em inglês ou em dólar. Antes de comparar, alguém precisa organizar tudo à mão.
2. **Compras é alvo frequente de fraude.** Pedidos falsos de troca de conta bancária, boletos adulterados, e-mails de domínios parecidos com o do fornecedor verdadeiro e mensagens que fingem vir de um diretor pedindo para "pular o processo".

O CotaGuard nasceu da minha experiência no estágio em suprimentos somada ao que estudo de segurança da informação.

## 💡 A solução

O CotaGuard recebe os e-mails de cotação e, para cada mensagem:

- 🔍 **verifica se é uma tentativa de golpe** e classifica o risco como baixo, médio ou alto, explicando o motivo;
- 📋 **extrai os dados da proposta**: item, preço, moeda, prazo de entrega, condição de pagamento, frete e validade;
- ⚖️ **compara as ofertas** pelo custo total, já considerando frete e câmbio;
- ✅ **recomenda o melhor fornecedor por item**, com justificativa.

Os resultados vão para uma planilha, aparecem em um painel web, e mensagens de risco alto disparam um alerta.

## 🤖 Arquitetura: três agentes em sequência

Cada agente usa um modelo de IA diferente. Isso permite comparar a precisão de Claude, GPT e Gemini na mesma tarefa.

| Agente | Modelo | O que faz |
|---|---|---|
| **1. Triagem** | Claude (Anthropic) | Compara remetente e dados bancários com o cadastro de fornecedores, consulta o CNPJ, procura sinais de golpe e classifica o risco (baixo / médio / alto) com explicação. |
| **2. Extrator** | GPT (OpenAI) | Transforma o texto livre do e-mail em dados estruturados (JSON): item, preço, moeda, prazo, pagamento, frete e validade. |
| **3. Comparador** | Gemini (Google) | Calcula o custo total de cada oferta (com frete e câmbio) e recomenda o fornecedor por item, com justificativa. |

```mermaid
flowchart LR
    A[📧 Gmail<br/>e-mails de cotação] --> B[n8n<br/>orquestração]
    B --> C{Agente 1<br/>Triagem<br/>Claude}
    C -->|consulta| D[(Cadastro de<br/>fornecedores)]
    C -->|consulta| E[BrasilAPI<br/>CNPJ]
    C -->|risco alto| F[🚨 Make<br/>alerta]
    C -->|risco baixo/médio| G[Agente 2<br/>Extrator<br/>GPT]
    G --> H[Agente 3<br/>Comparador<br/>Gemini]
    H -->|câmbio| I[BCB PTAX<br/>cotação do dólar]
    H --> J[(Google Sheets)]
    J --> K[📊 Painel web]
    J --> L[Zapier<br/>resumo diário]
```

## 🧰 Stack planejada

| Camada | Ferramenta |
|---|---|
| Modelos de IA | Claude (Anthropic), GPT (OpenAI), Gemini (Google) |
| Orquestração dos agentes | n8n |
| Alerta de risco alto | Make |
| Resumo diário | Zapier |
| Entrada | Gmail (caixa de teste) |
| Armazenamento | Google Sheets |
| APIs públicas | [BrasilAPI](https://brasilapi.com.br/) (CNPJ) e [BCB PTAX](https://dadosabertos.bcb.gov.br/) (câmbio) |
| Painel | Front-end feito com vibe coding (v0 / Bolt / Cursor) |
| Avaliação | Script que compara as saídas com um gabarito |

## 🗺️ Roteiro

- [ ] **0. Setup**: conta e repositório no GitHub, chaves de API (Claude, OpenAI e Gemini), conta Google (Gmail de teste + Sheets), n8n, Make e Zapier.
- [ ] **1. Dados de teste**: pedido de cotação (papel A4, caixa de papelão, toner), cadastro de 5 fornecedores (CNPJ, domínio, banco), 12 e-mails (7 legítimos em formatos variados, incluindo inglês, dólar, tabela e PDF, e 5 golpes) e o gabarito.
- [ ] **2. Prompts e avaliação**: prompt de extração em JSON, prompt de risco e script que mede a precisão contra o gabarito, com iterações v1 → v2 → v3.
- [ ] **3. Fluxo básico no n8n**: Gmail → LLM → Sheets.
- [ ] **4. Três agentes + APIs**: triagem, extração e comparação, consultas à BrasilAPI e ao PTAX, regras contra o cadastro, custo total e comparação de precisão entre os modelos.
- [ ] **5. Painel web**: dashboard feito com vibe coding lendo a planilha, com registro dos prompts usados.
- [ ] **6. Insights e automações**: análise de dados com IA, alerta de risco alto no Make e resumo diário no Zapier.
- [ ] **7. Entrega**: README final com resultados, diagrama, export do fluxo n8n e vídeo de demonstração.

## 📊 Resultados

> ⏳ Esta seção será preenchida conforme o projeto avança. Nenhum número abaixo foi medido ainda.

### Precisão da triagem de risco

| Métrica | Resultado |
|---|---|
| Golpes detectados (de 5) | _a medir_ |
| Falsos positivos (de 7 legítimos) | _a medir_ |

### Precisão da extração

| Versão do prompt | Campos corretos |
|---|---|
| v1 | _a medir_ |
| v2 | _a medir_ |
| v3 | _a medir_ |

### Comparação entre modelos

| Tarefa | Claude | GPT | Gemini |
|---|---|---|---|
| Triagem de risco | _a medir_ | _a medir_ | _a medir_ |
| Extração | _a medir_ | _a medir_ | _a medir_ |
| Recomendação | _a medir_ | _a medir_ | _a medir_ |

## 🎬 Demonstração

_Vídeo e capturas do painel serão adicionados na etapa 7._

## 📁 Estrutura do repositório

_Será definida conforme as etapas forem construídas (dados de teste, prompts, avaliação, export do n8n e painel)._

## 👩‍💻 Autora

**Maria Luiza (malu)**: estagiária em suprimentos, estudante de segurança da informação e entusiasta de IA aplicada a problemas reais de negócio.

- GitHub: [@MariaLuizazz](https://github.com/MariaLuizazz)
