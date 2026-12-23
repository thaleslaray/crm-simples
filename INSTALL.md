# Guia de instalação para o agente

Este arquivo é para o **agente de código** (Claude Code ou a aba Code do Claude Desktop) instalar o CRM Simples na conta da pessoa. Se você é uma pessoa, a [instalação manual do README](https://github.com/thaleslaray/crm-simples/blob/main/README.md#instalação-manual) é mais simples.

O CRM usa a Uazapi, que não é a API oficial do WhatsApp: o número pode ser bloqueado. A Cloudflare cobra o plano Workers Paid.

## Regras (valem do começo ao fim)

1. **Antes do primeiro comando**, mande à pessoa esta mensagem e espere ela dizer que pode:
   > Vou baixar o CRM Simples para a pasta `~/crm-simples`, criar um repositório privado no seu GitHub e publicar na sua Cloudflare (plano pago). Posso começar?
2. **Pare e pergunte** quando um comando pedir senha, `sudo` ou login, quando um destino já existir ou quando um comando falhar.
3. **Não use `sudo`.** Nunca peça segredo na conversa.
4. Fale com a pessoa em português do Brasil, em frases curtas e sem jargão.

## O que este guia escreve

| Onde | O que é |
|---|---|
| `~/crm-simples` | O código |
| Seu GitHub e sua Cloudflare | Repositório privado, Worker, banco, mídia e filas |

## Passo 1: baixar

```bash
test ! -e "$HOME/crm-simples" && git clone https://github.com/thaleslaray/crm-simples.git "$HOME/crm-simples"
```

## Passo 2: instalar

Leia `~/crm-simples/.claude/skills/instalar/SKILL.md` e siga os passos dele, dentro dessa pasta.

## Passo 3: dizer à pessoa o que fazer agora

> Abra o endereço do seu CRM, crie o administrador e conecte o número em Configurações > Conexão do número.
