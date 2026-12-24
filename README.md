![Lume — Oito braços, um comando.](./assets/brand/lume-banner.png)

# 🐙 Lume

> _Oito braços, um comando._

**Lume** é um bot utilitário para WhatsApp projetado para uso pessoal e em grupos autorizados. Reúne ferramentas de mídia, inteligência artificial, moderação, automação e utilidades do dia a dia em uma interface limpa, pensada para leitura rápida no celular.

> [!NOTE]
> Este repositório é dedicado exclusivamente à **apresentação e documentação** do projeto. O código-fonte não é público.

---

## Principais Recursos

### 🎨 Mídia, Figurinhas & Downloads
- **Figurinhas sob medida (`/sticker`, `/s`, `/fig`)** — Converte imagens, GIFs, vídeos curtos e links diretos (Pinterest, Tenor, Giphy, Imgur) em figurinhas WebP 512×512.
- **Personalização & Memes (`/roubar`, `/ttp`, `/meme`)** — Altera metadados de pack/autor, cria figurinhas de texto estilizadas e gera memes diretamente no chat.
- **Conversão reversa (`/toimg`, `/tovid`, `/togif`)** — Transforma figurinhas estáticas ou animadas de volta em PNG, MP4 ou GIF.
- **Downloads & Áudio (`/baixar`, `/mp3`, `/tts`)** — Baixa vídeos de redes sociais (TikTok, Reels, X, Shorts), extrai áudio em MP3 e converte texto em mensagem de voz.
- **Busca visual & QR Code (`/img`, `/qr`)** — Busca imagens na web enviadas em carrossel e gera QR Codes instantâneos.

### 🤖 Inteligência Artificial & Áudio
- **Assistente multimodal (`/ia` ou `@Lume`)** — Entende texto, mensagens citadas, imagens e áudios, mantendo memória contextual por chat.
- **Transcrição e resumo de áudios (`/transcrever`, `/ouvir`)** — Transcreve notas de voz longas ou entrega um resumo direto ao ponto.
- **Resumo de grupos (`/resumirchat`)** — Sintetiza em tópicos as últimas mensagens de um grupo movimentado.

### ⏰ Produtividade & Automação
- **Lembretes persistentes (`/lembrar`, `/lembretes`, `/cancelar`)** — Agendamento flexível por duração (`10m`, `1h30m`, `2d`) ou horário fixo (`18:30`).
- **Listas por chat (`/lista`, `/notas`, `/todo`)** — Controle de tarefas, compras e anotações persistentes.
- **Gatilhos e rotinas (`/gatilho`, `/agendar`, `/aniversario`)** — Respostas automáticas por palavra-chave, mensagens recorrentes no horário de Brasília e parabéns automáticos de aniversário.

### 🛡️ Grupos & Moderação
- **Proteção ativa (`/antilink`, `/advertir`)** — Remoção automática de links de não-admins e sistema de 3 advertências com expulsão automática.
- **Gestão rápida (`/abrir`, `/fechar`, `/ban`, `/promover`, `/rebaixar`, `/apagar`)** — Controle administrativo completo direto pelo chat.
- **Engajamento (`/rank`, `/enquete`, `/boasvindas`, `/regras`, `/todos`)** — Ranking de atividade, enquetes nativas, mensagens de boas-vindas personalizáveis e menção geral.

### 🧰 Utilidades & Jogos
- **Ferramentas do dia a dia (`/traduzir`, `/clima`, `/moeda`, `/resumo`)** — Tradução multilíngue, previsão do tempo, cotação de moedas/cripto e resumo de links.
- **Jogos rápidos (`/sortear`, `/dado`, `/caraoucoroa`, `/ppt`, `/quiz`)** — Entretenimento leve para grupos e conversas.

---

## Experiência no Chat

Todas as respostas seguem um padrão visual próprio de cards minimalistas, facilitando a leitura em telas pequenas:

```text
╭── 🐙 *Lume* · Clima · São Paulo, Brasil ──
│ 🌤️ *Parcialmente nublado*
│ • Agora: *25.4°C* (sensação 26.0°C)
│ • Mín / Máx: 18.0°C / 27.5°C
│ • Umidade: 62% · Vento: 11.2 km/h
╰───────────────────
```

O menu `/ajuda` funciona de forma interativa: basta responder com o número da categoria (`1`–`6`) para navegar pelos comandos sem poluir o chat.

---

## Controle de Acesso

- **Chat pessoal:** sempre disponível para uso e testes individuais.
- **Grupos:** o bot inicia **desativado por padrão** em todos os grupos, respondendo apenas após autorização explícita do dono (`/ativar` / `/desativar`).

---

## Stack & Engenharia

- **Runtime & Linguagem:** Node.js · TypeScript (ESM)
- **Integração WhatsApp:** `@whiskeysockets/baileys` v7 (com suporte a código de pareamento)
- **Processamento de Mídia:** FFmpeg · Sharp · yt-dlp
- **Qualidade:** Arquitetura modular por comandos, serviços e storage persistente, coberta por suíte de testes automatizados em Vitest.

---

## Identidade Visual

O manual completo da marca — conceito, paleta de cores, tipografia e padrões de microcopy — está disponível em [BRAND.md](./BRAND.md).

---

Desenvolvido por **Murilo Ferreira** — [@muril0.ferr3ira](https://instagram.com/muril0.ferr3ira) · [github.com/Muril0-Ferr3ira](https://github.com/Muril0-Ferr3ira)
