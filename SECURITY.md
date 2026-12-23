# Segurança

## Como avisar de uma falha

**Não abra issue pública.** Use o botão **Report a vulnerability**, na aba [Security](https://github.com/thaleslaray/crm-simples/security) deste repositório. A mensagem chega só para o mantenedor. Se o botão não aparecer, abra uma issue pedindo um canal privado, sem dar detalhes da falha.

Diga o que acontece, como reproduzir e qual versão você usa. **Nunca mande senha, chave ou dado de outra pessoa.**

## O que conta como falha

- Entrar no CRM, criar administrador ou ver conversa sem ter direito
- Webhook ou arquivo aceito sem o segredo certo
- Token da Uazapi ou segredo aparecer no navegador, em log ou no repositório

## O que não conta

- Bloqueio do número pelo WhatsApp
- Quem tem acesso à sua conta da Cloudflare ler o banco

## Versões cobertas

Só a [versão mais recente](https://github.com/thaleslaray/crm-simples/releases/latest).
