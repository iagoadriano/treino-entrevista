# treino-entrevista — English Job Interview Practice App

**[🇧🇷 Português abaixo](#português)**

Open-source, single-page web app that helps Portuguese speakers practice **English job interviews** with AI. Runs entirely in the browser — no server needed. Uses the user's own Anthropic API key for privacy and cost control.

**Live:** https://iagoadriano.github.io/treino-entrevista/

## Features

- **Interview simulator** — AI interviewer asks questions one by one; user responds (typing or voice); gets a 0–10 score, correction in Portuguese, improved version in simple English, and written pronunciation guide
- **STAR responses** — builds a bank of 4–6 stories in Situation · Task · Action · Result format from the user's actual profile (never fabricates experience)
- **Tough questions** — prepares answers for common tricky questions using the "bridge" pattern: acknowledge the gap → connect to closest experience → show you're learning
- **Prep kit** — 10 likely questions with model answers based on the user's resume
- **Interpreter** — faithfully translates what the user said into English, without adding anything
- **Optional Supabase login** — syncs data across devices and stores the API key server-side

## Why it matters

Built to help Brazilian workers with basic English prepare for international job interviews. Designed for accessibility — works on any device with a browser, costs only the API usage (using Claude Haiku, the most affordable model).

## Tech Stack

- Vanilla HTML/CSS/JS — single `index.html`, no build step
- Anthropic Claude API (Haiku) for AI features
- Web Speech API for voice input/output
- Optional: Supabase for auth, sync, and key vault

## License

[MIT](LICENSE)

---

<a id="português"></a>

# 🇧🇷 Treino de Entrevista em Inglês

App de **uma página só**, em português, para quem tem inglês básico praticar entrevista
de emprego em inglês. Abre no navegador, sem instalar nada. Toda a inteligência roda com
a **sua** chave da API Anthropic, que fica salva só no seu navegador e vai direto para a
Anthropic — nada passa por servidor nosso.

👉 **Use agora:** <https://iagoadriano.github.io/treino-entrevista/>

## O que ele faz

| Aba | Para quê |
|-----|----------|
| **Treinar** | Um entrevistador de IA faz perguntas, uma a uma. Você responde (digitando ou falando), recebe **nota de 0 a 10**, correção em português, uma **versão melhorada** em inglês simples e a **pronúncia** escrita do jeito que se lê. Guarda seu progresso. |
| **Respostas STAR** | Monta um banco de 4 a 6 histórias no formato **S**ituação · **T**arefa · **A**ção · **R**esultado, usando **só os fatos do seu perfil** — nunca inventa experiência. Você edita e decora. |
| **Perguntas difíceis** | Prepara as perguntas que pegam ("qual sua maior fraqueza?", "você não tem X"). Para o que falta, usa o padrão **ponte**: reconhece a lacuna → liga à experiência mais próxima → mostra que está aprendendo. Também gera **perguntas pra você fazer** ao entrevistador. |
| **Kit de preparação** | 10 perguntas prováveis com respostas modelo, a partir do seu currículo. Dá pra copiar tudo. |
| **Intérprete** | Traduz a pergunta do entrevistador e passa **fielmente** pro inglês o que **você** disse — sem acrescentar nada. |

O **estágio da entrevista** (triagem / técnica / rodada final) molda as perguntas e a
preparação em todas as abas.

## Honestidade primeiro

O app **nunca inventa** experiências, números ou empresas que não estejam no seu perfil.
Ele ajuda você a dizer melhor o que é verdade — não a mentir. Plataformas como a micro1
proíbem respostas geradas durante a entrevista: o **Intérprete** só traduz o que você
mesmo escreveu, e serve para treinar antes, não para colar na hora.

## Como usar

1. Abra o link acima (ou o arquivo `index.html`).
2. Crie uma chave em [console.anthropic.com](https://console.anthropic.com) e cole no campo do topo.
3. Ajuste **seu perfil e a vaga** e escolha o **estágio**.
4. Treine. Fale em voz alta. Repita até sair de memória.

> A voz (ouvir a pronúncia e falar no microfone) usa recursos nativos do navegador e
> funciona melhor no Chrome. A chave da API é sua e tem custo de uso na Anthropic — o
> app usa o modelo mais barato e rápido (Claude Haiku).

## Entrar (opcional): nuvem + cofre da chave

O app funciona sem login (dados no navegador, você cola sua chave). Mas se você **entrar
com o e-mail**, ganha duas coisas, via Supabase:

1. **Sincronização** — perfil, histórico, banco STAR e kit ficam num banco e aparecem em
   qualquer dispositivo onde você entrar.
2. **Cofre da chave** — a chave da Anthropic fica como *secret no servidor* (numa Edge
   Function). O navegador nunca vê a chave; ele só chama a função, que fala com a Anthropic.

### Configuração (Supabase)

O backend já está provisionado no projeto Supabase (`SB_URL`/`SB_ANON` no `index.html`):
tabela `treino_entrevista_state` com RLS, e a Edge Function `treino-anthropic`
(ver `supabase/`). Faltam **3 passos manuais** no painel:

1. **Edge Functions → Secrets** → adicione:
   - `ANTHROPIC_API_KEY` = sua chave `sk-ant-...`
   - `ALLOWED_EMAILS` = seu e-mail (vários separados por vírgula). Só esses e-mails podem
     usar o cofre, para ninguém mais gastar sua chave.
2. **Authentication → URL Configuration → Redirect URLs** → adicione a URL do app
   (ex.: `https://iagoadriano.github.io/treino-entrevista/`) e, para testar local,
   `http://localhost:8000`. Sem isso o link mágico do e-mail não volta para o app.
3. **Authentication → Providers → Email** → garanta que o login por e-mail está ligado.

> Só entre quem você liberar em `ALLOWED_EMAILS`. Se o e-mail não estiver na lista, o app
> entra mas o cofre recusa a chamada (e você pode seguir com a sua própria chave).

## Privacidade

- Sem login: a chave da API e seus dados (perfil, histórico, STAR, kit) ficam **só no seu
  navegador** (`localStorage`). Nada sai dele além das chamadas diretas à Anthropic.
- Com login: seus dados vão para o seu banco no Supabase (isolado por RLS — cada pessoa só
  vê o que é seu) e a chave fica no cofre do servidor, nunca no navegador.
- Limpar os dados do site apaga a cópia local; `Sair` + limpar remove a sessão.

## Rodar / hospedar

É um único arquivo estático. Qualquer uma destas opções serve:

```bash
# local, só abrir o arquivo
xdg-open index.html        # ou dê duplo-clique

# ou servir localmente
python3 -m http.server 8000   # acesse http://localhost:8000
```

Publicado via **GitHub Pages** a partir da branch padrão (pasta raiz). Veja
`.github/workflows/pages.yml`.

## Créditos

O **método de preparação** (banco STAR, padrão ponte para lacunas, perguntas pra fazer ao
entrevistador, prep por estágio) foi inspirado no fluxo `/interview` do projeto
[ai-job-search](https://github.com/ai-job-search-dev/ai-job-search), adaptado para um app
de navegador voltado a quem está começando no inglês.

Licença: MIT.
