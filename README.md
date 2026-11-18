# reel7etapas

[![reel7etapas](guia/assets/banner.jpg)](https://inematds.github.io/reel7etapas/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

> **Novo padrÃ£o (18/10/2026): [r7ex](https://github.com/inematds/r7ex).** O roteiro de 7 etapas daqui continua; o vÃ­deo
> agora Ã© montado no acabamento de telejornal do eventosextremospub, num repo prÃ³prio e independente. Para reel novo,
> use o r7ex. Este repo segue como o motor antigo (Pillow) e o histÃ³rico. Resumo abaixo; a explicaÃ§Ã£o completa estÃ¡ no
> README do r7ex.

## Como chegamos ao r7ex (18/10/2026)

| Lote | ConteÃºdo | Forma | Resultado |
|---|---|---|---|
| 1. r7e antigo | assunto do dia, nicho, gancho = **promessa**, medo fraco | foto de banco de imagens desfocada, rosto em meia tela, Anton com Ã¢mbar | sem visualizaÃ§Ã£o no TikTok/Instagram |
| 2. "-gatilho" (mesmo avatar) | fala igual | sÃ³ o gancho: gatilho + nÃºmero, imagem nÃ­tida, #FACC15 com contorno | melhor, "ainda padrÃ£o" |
| 3. D10 | **plano antes da fala**, teses fortes, gatilho primeiro, CTA inema.club, prints reais | este motor, com tarja e diagramas Pillow | "ficou padrÃ£o" |
| 4. **r7ex** | o mesmo do lote 3 (mesmo avatar) | motor do eventosextremospub: tÃ­tulo na arte, preto e dourado, painÃ©is, contador, karaokÃª | padrÃ£o novo |

- Exemplos: evento extremo de referÃªncia https://www.youtube.com/shorts/DfdtX9HbkWg;
  lote 1 https://www.youtube.com/shorts/E5Y94BLfuJU; lote 3 https://www.youtube.com/shorts/xpDV5qQe5oE;
  r7ex https://youtube.com/shorts/DG30IdeqWcg.
- **O conteÃºdo** acertou no lote 3 (plano, gatilho com nÃºmero, fala nova). **A forma** acertou no lote 4.

### Como mudar neste repo (motor antigo)
- **Layout:** `reel7etapas.py`: `LAYOUTS` (abre, quadro, caixaâ€¦), `letra: forte|tarja` no roteiro, `capa.desfoque`,
  `capa.avatar`; diagramas em `diagramas.py`.
- **Estrutura:** as 7 `etapas` do `roteiro.yaml` (exatamente 7; Ã¢ncora = palavra da fala onde a etapa comeÃ§a;
  `passos:` para diagrama em sequÃªncia).
- **Planejamento:** regras no `skill/SKILL.md` (gancho = gatilho D9; propÃ³sito e plano D10) e no kit inema-design.

## O que Ã©

O reel7etapas Ã© um modelo para escrever vÃ­deos curtos (Reels, Shorts, TikTok) e uma ferramenta que monta esses vÃ­deos sozinha. O roteiro segue sempre a mesma ordem de 7 etapas, pensada para segurar quem estÃ¡ rolando a tela e terminar com um pedido simples: comentar uma palavra. Serve para quem cria conteÃºdo e quer um caminho repetÃ­vel, em vez de comeÃ§ar do zero a cada vÃ­deo. Para sÃ³ usar o modelo, basta ler a tabela das 7 etapas; para gerar o vÃ­deo, a ferramenta usa o avatar do Nei no HeyGen, imagens geradas pelo Codex e um script em Python.

**Uma ideia vira um reel 9:16 em 7 etapas de gatilho** â€” gancho â†’ desejo â†’ medo â†’ facilidade â†’ descoberta â†’ benefÃ­cio â†’ comentÃ¡rio â€” com o avatar do Nei falando, uma imagem por etapa, manchete e painel que trocam na palavra certa da fala, legenda palavra a palavra e o fecho "COMENTA &lt;PALAVRA&gt;".

ðŸ“– Guia: **https://inematds.github.io/reel7etapas/guia/**

![As 7 etapas no exemplo JARVIS](edicoes/2026-10-11-jarvis/mapa.jpg)

## O modelo

| # | Etapa | O que faz | Exemplo (JARVIS) |
|---|---|---|---|
| 1 | Gancho | mostra o resultado desejado em 2 s, antes da tecnologia | "VOCÃŠ DORME. ELE TRABALHA." |
| 2 | Desejo | a pessoa se imagina com o que quer | um funcionÃ¡rio dentro do PC |
| 3 | Medo | o risco de estar gastando Ã  toa | tem gente pagando uma fortuna |
| 4 | Facilidade | derruba a objeÃ§Ã£o que faz desistir | nÃ£o precisa ser programador |
| 5 | Descoberta | dÃ¡ nome Ã  soluÃ§Ã£o, com verbos simples | crie o seu prÃ³prio JARVIS |
| 6 | BenefÃ­cio | como fica a vida depois | um funcionÃ¡rio digital sÃ³ seu |
| 7 | ComentÃ¡rio | uma aÃ§Ã£o pequena: comentar uma palavra | COMENTA JARVIS |

â–¶ Reel: https://www.youtube.com/shorts/V92t50ceCRg

## Uso

```bash
python3 reel7etapas.py novo <slug>               # cria edicoes/<data>-<slug>/roteiro.yaml a partir do exemplo
echo "aprovado" > edicoes/<pasta>/avatar/APROVADO_HEYGEN
python3 reel7etapas.py fazer    edicoes/<pasta>  # imagens (Codex) â†’ avatar â†’ montar â†’ validar â†’ mapa, com portÃµes
python3 reel7etapas.py imagens  edicoes/<pasta> 3 7   # refaz sÃ³ as imagens 3 e 7
python3 reel7etapas.py validar  edicoes/<pasta>  # zona segura, legenda, ritmo, âˆ’14 LUFS, qa_short.py + folhas de revisÃ£o
python3 reel7etapas.py publicar edicoes/<pasta>  # bot do Telegram + YouTube (yt-pubx)
```

PortÃµes que bloqueiam: imagem vertical, clara e sem repetiÃ§Ã£o; tudo dentro da zona segura do Reels/Shorts; legenda com no mÃ¡ximo 3 palavras e fonte â‰¥ 64 px; imagem mudando a cada â‰¤ 3,5 s; fala igual ao roteiro; âˆ’14 LUFS; `qa_short.py` do makeshorts aprovado.

Fecho padrÃ£o da fala: "TÃ¡ tudo no inema ponto club. Ou comenta &lt;PALAVRA&gt; que eu te mando o link."

Exemplo completo: [`edicoes/2026-10-11-jarvis/roteiro.yaml`](edicoes/2026-10-11-jarvis/roteiro.yaml). Para o Claude Code ou o Codex, a skill estÃ¡ em [`skill/SKILL.md`](skill/SKILL.md).

## DependÃªncias

[reelcomenta](https://github.com/inematds/reelcomenta) (transcriÃ§Ã£o, recorte do rosto, estÃºdio HeyGen, envio), cardshorts (MusicGen, Whisper), explicavideos (estÃºdio HeyGen), Codex CLI (`image_gen`; flux2-klein local sÃ³ como reserva), makeshorts (`qa_short.py`), ffmpeg, Pillow, OpenCV, PyYAML.

Parte do ecossistema **[INEMA.CLUB](https://inema.club)**. LicenÃ§a MIT.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe