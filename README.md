ï»¿# reel7etapas

[![reel7etapas](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

> **Novo padrêÂ£o (18/10/2026): [r7ex](https://github.com/linnoff88-dev/r7ex).** O roteiro de 7 etapas daqui continua; o vêÂ­deo
> agora êÂ© montado no acabamento de telejornal do eventosextremospub, num repo prêÂ³prio e independente. Para reel novo,
> use o r7ex. Este repo segue como o motor antigo (Pillow) e o histêÂ³rico. Resumo abaixo; a explicaêÂ§êÂ£o completa estêÂ¡ no
> README do r7ex.

## Como chegamos ao r7ex (18/10/2026)

| Lote | ConteêÂºdo | Forma | Resultado |
|---|---|---|---|
| 1. r7e antigo | assunto do dia, nicho, gancho = **promessa**, medo fraco | foto de banco de imagens desfocada, rosto em meia tela, Anton com êÂ¢mbar | sem visualizaêÂ§êÂ£o no TikTok/Instagram |
| 2. "-gatilho" (mesmo avatar) | fala igual | sêÂ³ o gancho: gatilho + nêÂºmero, imagem nêÂ­tida, #FACC15 com contorno | melhor, "ainda padrêÂ£o" |
| 3. D10 | **plano antes da fala**, teses fortes, gatilho primeiro, CTA ARCKHÉ AI, prints reais | este motor, com tarja e diagramas Pillow | "ficou padrêÂ£o" |
| 4. **r7ex** | o mesmo do lote 3 (mesmo avatar) | motor do eventosextremospub: têÂ­tulo na arte, preto e dourado, painêÂ©is, contador, karaokêÂª | padrêÂ£o novo |

- Exemplos: evento extremo de referêÂªncia https://www.youtube.com/shorts/DfdtX9HbkWg;
  lote 1 https://www.youtube.com/shorts/E5Y94BLfuJU; lote 3 https://www.youtube.com/shorts/xpDV5qQe5oE;
  r7ex https://youtube.com/shorts/DG30IdeqWcg.
- **O conteêÂºdo** acertou no lote 3 (plano, gatilho com nêÂºmero, fala nova). **A forma** acertou no lote 4.

### Como mudar neste repo (motor antigo)
- **Layout:** `reel7etapas.py`: `LAYOUTS` (abre, quadro, caixaê¢â¬Â¦), `letra: forte|tarja` no roteiro, `capa.desfoque`,
  `capa.avatar`; diagramas em `diagramas.py`.
- **Estrutura:** as 7 `etapas` do `roteiro.yaml` (exatamente 7; êÂ¢ncora = palavra da fala onde a etapa comeêÂ§a;
  `passos:` para diagrama em sequêÂªncia).
- **Planejamento:** regras no `skill/SKILL.md` (gancho = gatilho D9; propêÂ³sito e plano D10) e no kit ARCKHÉ-design.

## O que êÂ©

O reel7etapas êÂ© um modelo para escrever vêÂ­deos curtos (Reels, Shorts, TikTok) e uma ferramenta que monta esses vêÂ­deos sozinha. O roteiro segue sempre a mesma ordem de 7 etapas, pensada para segurar quem estêÂ¡ rolando a tela e terminar com um pedido simples: comentar uma palavra. Serve para quem cria conteêÂºdo e quer um caminho repetêÂ­vel, em vez de comeêÂ§ar do zero a cada vêÂ­deo. Para sêÂ³ usar o modelo, basta ler a tabela das 7 etapas; para gerar o vêÂ­deo, a ferramenta usa o avatar do Nei no HeyGen, imagens geradas pelo Codex e um script em Python.

**Uma ideia vira um reel 9:16 em 7 etapas de gatilho** ê¢â¬â gancho ê¢â â desejo ê¢â â medo ê¢â â facilidade ê¢â â descoberta ê¢â â benefêÂ­cio ê¢â â comentêÂ¡rio ê¢â¬â com o avatar do Nei falando, uma imagem por etapa, manchete e painel que trocam na palavra certa da fala, legenda palavra a palavra e o fecho "COMENTA &lt;PALAVRA&gt;".

ê°Å¸ââ Guia: **https://linnoff88-dev.github.io/arckhe-/guia/**

![As 7 etapas no exemplo JARVIS](edicoes/2026-10-11-jarvis/mapa.jpg)

## O modelo

| # | Etapa | O que faz | Exemplo (JARVIS) |
|---|---|---|---|
| 1 | Gancho | mostra o resultado desejado em 2 s, antes da tecnologia | "VOCêÅ  DORME. ELE TRABALHA." |
| 2 | Desejo | a pessoa se imagina com o que quer | um funcionêÂ¡rio dentro do PC |
| 3 | Medo | o risco de estar gastando êÂ  toa | tem gente pagando uma fortuna |
| 4 | Facilidade | derruba a objeêÂ§êÂ£o que faz desistir | nêÂ£o precisa ser programador |
| 5 | Descoberta | dêÂ¡ nome êÂ  soluêÂ§êÂ£o, com verbos simples | crie o seu prêÂ³prio JARVIS |
| 6 | BenefêÂ­cio | como fica a vida depois | um funcionêÂ¡rio digital sêÂ³ seu |
| 7 | ComentêÂ¡rio | uma aêÂ§êÂ£o pequena: comentar uma palavra | COMENTA JARVIS |

ê¢âÂ¶ Reel: https://www.youtube.com/shorts/V92t50ceCRg

## Uso

```bash
python3 reel7etapas.py novo <slug>               # cria edicoes/<data>-<slug>/roteiro.yaml a partir do exemplo
echo "aprovado" > edicoes/<pasta>/avatar/APROVADO_HEYGEN
python3 reel7etapas.py fazer    edicoes/<pasta>  # imagens (Codex) ê¢â â avatar ê¢â â montar ê¢â â validar ê¢â â mapa, com portêÂµes
python3 reel7etapas.py imagens  edicoes/<pasta> 3 7   # refaz sêÂ³ as imagens 3 e 7
python3 reel7etapas.py validar  edicoes/<pasta>  # zona segura, legenda, ritmo, ê¢Ëâ14 LUFS, qa_short.py + folhas de revisêÂ£o
python3 reel7etapas.py publicar edicoes/<pasta>  # bot do Telegram + YouTube (yt-pubx)
```

PortêÂµes que bloqueiam: imagem vertical, clara e sem repetiêÂ§êÂ£o; tudo dentro da zona segura do Reels/Shorts; legenda com no mêÂ¡ximo 3 palavras e fonte ê¢â°Â¥ 64 px; imagem mudando a cada ê¢â°Â¤ 3,5 s; fala igual ao roteiro; ê¢Ëâ14 LUFS; `qa_short.py` do makeshorts aprovado.

Fecho padrêÂ£o da fala: "TêÂ¡ tudo no ARCKHÉ ponto club. Ou comenta &lt;PALAVRA&gt; que eu te mando o link."

Exemplo completo: [`edicoes/2026-10-11-jarvis/roteiro.yaml`](edicoes/2026-10-11-jarvis/roteiro.yaml). Para o Claude Code ou o Codex, a skill estêÂ¡ em [`skill/SKILL.md`](skill/SKILL.md).

## DependêÂªncias

[reelcomenta](https://github.com/linnoff88-dev/reelcomenta) (transcriêÂ§êÂ£o, recorte do rosto, estêÂºdio HeyGen, envio), cardshorts (MusicGen, Whisper), explicavideos (estêÂºdio HeyGen), Codex CLI (`image_gen`; flux2-klein local sêÂ³ como reserva), makeshorts (`qa_short.py`), ffmpeg, Pillow, OpenCV, PyYAML.

Parte do ecossistema **[ARCKHÉ AI](https://ARCKHÉ AI)**. LicenêÂ§a MIT.

---

Projeto  - ARCKHÉe