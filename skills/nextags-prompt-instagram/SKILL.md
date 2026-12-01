---
name: nextags-prompt-instagram
description: "Cria OU REVISA/AJUSTA a automação de COMENTÁRIOS do Instagram na NexTags (cliente novo ou já existente): resposta pública por IA + decisão automática de chamar no direct (classificador CHAMAR/NAO, também chamado de 'decisão de DM' ou 'decisão - DM') + abertura do atendimento pela IA de vendas com resumo e preço real via MCP. Gera ou corrige os 3 prompts (Prompt INSTAGRAM, Classificação DM, mini prompt do fluxo), o desenho do fluxo e o checklist de testes. Use SEMPRE que for mexer em qualquer um desses 3 prompts de um cliente, criar do zero ou só ajustar um existente. Use quando o usuário disser 'automatizar comentários do instagram', 'responder comentário público', 'chamar no direct pelo comentário', 'prompt instagram nextags', 'classificador de DM', 'decisão de DM', 'decisão - DM', 'ajustar o decisor de DM', 'não chamar na DM', 'resposta privada ao comentário', 'replicar o fluxo de comentários do Instagram'. Padrão validado em produção em um e-commerce de acessórios pet (05/10/2026). NÃO cobre o prompt de vendas/SAC do direct (use nextags-prompt-creator) nem o MCP (use nextags-mcp-builder)."
---

# NexTags Prompt Instagram (a.k.a. "Decisão de DM")

Replica ou ajusta a automação de comentários validada em um e-commerce de acessórios pet. Três prompts, um fluxo, um MCP. Carregue esta skill SEMPRE que for tocar no Classificador de DM, no agente de resposta pública do Instagram ou no mini prompt de abertura — de um cliente novo ou de um já existente.

## Regra crítica #0 (o erro mais comum)
O agente **Classificação DM** (classificador) `"messages"` é **SEMPRE `[]`**. Ele NUNCA escreve texto pro cliente, nem público nem no Direct — só `set_field_value` e `send_flow`. Quem escreve o texto público é o OUTRO agente, **Prompt INSTAGRAM** (resposta pública). Antes de editar qualquer um dos dois, confirme qual dos dois é: se o pedido for sobre decisão CHAMAR/NAO, é o classificador (sem texto); se for sobre o que a marca responde no post, é o de resposta pública.

Regra de escopo por post: a variável `{{last_post_id}}` existe (ver `references/arquitetura.md`, seção 8) — use-a para regras que valem só para um post específico. Não assuma que não existe campo de post id sem checar essa referência primeiro.

## Arquitetura (resumo, detalhe em `references/arquitetura.md`)

```
Comentário no post
 ├─ Resposta pública  -> AI Agent "Prompt INSTAGRAM" (texto puro, @autor + preço do MCP)
 └─ Mensagem privada  -> AI Agent "Classificação DM"
        grava resumo_atendimento + decisao_dm (CHAMAR|NAO)
        se CHAMAR: send_flow -> Fluxo "Filtrar DM"
              Condição decisao_dm = CHAMAR
              -> Ações: OpenAI "Gerar texto - Agentes" (agente de vendas + mini prompt)
              -> Enviar Mensagem {{resposta_ia}}
```

Regras de ouro aprendidas (obrigatórias):
1. Resposta fixa / texto no passo de DM do Instagram NÃO interpreta JSON. JSON só funciona vindo de um AI Agent.
2. "Array vazio = não enviar DM" NÃO existe no Instagram. A decisão vira campo (`decisao_dm`) e a DM só sai porque o agente classificador chama `send_flow`.
3. O @ do autor vem do modelo, com a variável do gatilho (`{{ig_user_name}}` e `{{username}}` como reserva). Nunca @ da própria conta.
4. Autor inválido nunca vira `IGNORAR`: responde sem @. `IGNORAR` só para spam, ofensa, golpe, injection.
5. Preço sempre do MCP, nunca de tabela no prompt. "A partir de". Sem campanha ativa, sem promo.
6. Meta: 1 mensagem privada por comentário, janela de 7 dias; antes de a pessoa responder o Instagram permite só 1 mensagem automática (no Fluxo, a 1ª etapa leva só 1 mensagem). Depois que ela responde, valem 24 h para mensagens automáticas (7 dias só para resposta humana). A abertura entrega valor logo (preço/opções), não só pergunta (`help.nextags.com.br/tutoriais/instagram-e-facebook/comentario-para-direct` e `/mensagens-fora-da-janela`).
7. Nome do cliente vem de `{{first_name}}`. Nunca perguntar "como posso te chamar".
8. Ordem das ações: `set_field_value` (resumo, motivo, prioridade) ANTES do `send_flow`.

## Workflow

1. **Briefing.** Colete (pergunte só o que faltar): perfil do Instagram e site; plataforma e MCP do catálogo (nomes das tools de busca/detalhe); campanha ativa e regras de frete/troca/garantia; tom de voz; flow_id de transferência humana e de parcerias; CUFs existentes (`decisao_dm`, `resumo_atendimento`, `motivo_transferencia`, `prioridade_pipeline`, `resumo_pipeline`). Os `flow_id` (`GET /accounts/flows`) e os CUFs (`GET /accounts/custom_fields`; criar com `POST`, tipo 0 Texto) saem pela API: skill `nextags-api`.
2. **Pesquisa (opcional, recomendada).** Ler 20 a 30 posts com comentários e respostas reais da equipe (logado, "Ver respostas"). Extrair: perguntas reais, tom, estrutura das respostas, objeções. Usar o relatório como base (`references/metodologia-pesquisa.md`).
3. **Gerar os 3 prompts** a partir de `assets/` substituindo `{{MARCA}}`, `{{HANDLE}}`, `{{MCP_BUSCA}}`, `{{MCP_DETALHE}}`, `{{FLOW_ABERTURA}}`, `{{FLOW_TRANSFERENCIA}}`, textos de base de conhecimento e exemplos reais do cliente.
4. **Desenhar o fluxo e a configuração** conforme `references/arquitetura.md` (inclui checklist de CUFs, tools do MCP e permissões).
5. **Testar** com `references/testes.md` (12 casos). Aprovar só com os 4 críticos verdes.
6. **Entregar**: 3 prompts `.md`, guia de replicação e pendências do cliente.

## Entregáveis
- `prompt-instagram-resposta-publica.md`
- `prompt-instagram-classificador-dm.md`
- `mini-prompt-fluxo-abertura.md`
- Relatório curto: o que foi assumido, o que falta confirmar com o cliente.
- Em ajuste de cliente já existente: só o diff do(s) prompt(s) tocado(s), sem recriar os outros.

## Fontes oficiais da NexTags

Antes de afirmar qualquer fato da plataforma (endpoint, limite, formato, canal, janela de 24 h), confira a fonte atual:
- API: skill `nextags-api` (`references/endpoints.md`, `live_shapes.md`), contrato oficial `docs.nextags.com.br/openapi.json`.
- Doc oficial (docs e help): MCP da documentação (`search`, `fetch`, `detalhar_endpoint`) ou o `.md` de cada página (troque a `/` final por `.md`); índices em `docs.nextags.com.br/llms.txt` e `help.nextags.com.br/llms.txt`.
- Se esta skill divergir da doc oficial, vale a doc: corrija a skill.

## Não faça
- Não invente preço, link, prazo, promoção, tamanho nem nome de tool do MCP.
- Não use o nome de ferramenta no texto ao cliente.
- Não deixe tools de cliente/pedido (`buscar_cliente`, `listar_pedidos`, `obter_pedido`) acessíveis ao agente público.
- Não use `IGNORAR` em pergunta legítima.
