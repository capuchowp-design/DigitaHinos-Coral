# DigitaHinos Coral

Aplicativo gratuito para **ouvir os 480 hinos em coro** (soprano, contralto, tenor e baixo), **baixar a partitura em PDF** e **compor seus próprios arranjos**. Funciona como site (PWA instalável) e como APK Android.

## O que ele faz

**Tela inicial**
- **Hinos**: biblioteca com os 480 hinos, com busca por número ou título.
- **Compor**: o compositor em 4 vozes (continua o último arranjo ou começa um em branco).
- **Abrir arquivo**: aceita `.mid`, `.mxl`, `.musicxml`, `.xml` e `.json` (também dá para arrastar o arquivo para a tela).
- **Instalar o app** (PWA) e **Contribuir via Pix**.

**Ao abrir um hino (ou um arquivo)**
- Toca com as vozes de coro do compositor e mostra a partitura com um cursor acompanhando a música (toque num compasso para tocar a partir dali).
- Escolha **qual voz ouvir**: Coro, Soprano, Contralto, Tenor ou Baixo. Cada voz toca na sua altura escrita; a opção "outras vozes baixinho" funciona como guia de ensaio.
- **Partitura da voz escolhida**: ao tocar em Soprano, Contralto, Tenor ou Baixo, a partitura mostra só aquela voz (uma pauta, com as letras). "Coro" volta às quatro vozes.
- **Cantores animados**: quatro cantores (um por voz) abrem a boca de acordo com o áudio de cada voz. A opção "Mostrar os cantores" liga/desliga (a escolha fica salva).
- **Modo leve** (botão **⚡** no topo e na tela inicial, ou `?lite=1` / `?lite=0` no endereço): liga sozinho em aparelho fraco (memória ≤ 2 GB ou ≤ 4 núcleos) e a escolha fica salva no aparelho. Desliga animações/transições/sombras da tela, o reverb e o brilho do modo noturno, usa menos camadas em "Vários cantores", anima a ~30 quadros por segundo e limita a resolução da imagem exportada. A caixinha "Modo leve" do player faz o mesmo ajuste. As vozes de coro são carregadas só para as vogais que o hino usa (menos memória).
- **Offline**: depois da primeira visita o app funciona sem internet — as vozes de coro (`coral-voices.bin`) e os 480 hinos ficam guardados no aparelho em caches próprios, que **não são apagados quando o app atualiza**.
- **Partitura**: modo claro terroso e modo noturno (botão lua/sol no topo); no coro cada voz tem a sua pauta.
- **Baixo uma oitava abaixo**: liga/desliga.
- **Uma nota por cantor**: quando uma voz tem duas notas juntas (divisi), toca só uma: a mais grave na altura escrita, ou a mais aguda quando a voz está uma oitava abaixo.
- **Soprano e contralto 8ª abaixo**: liga/desliga (para vozes masculinas); desligado, tocam na altura escrita.
- Andamento (BPM), repetição, volume.
- **Baixar PDF**: partitura em duas pautas (S+A e T+B) com armadura, fórmula de compasso, repetições, casas 1ª/2ª e as letras das estrofes (para os hinos em MXL).
- **Editar arranjo**: abre o hino no compositor.


**Baixar o áudio de um hino** (botão *Baixar áudio* no player)
- Escolha **Coro completo, Soprano, Contralto, Tenor ou Baixo**, em **WAV** ou **MIDI**.
- Cada voz pode ser baixada **na altura de escrita** ou **uma oitava abaixo**; no coro completo valem as opções de oitava marcadas no player.
- O WAV pode ser gerado com **um cantor** ou **vários cantores** por voz, com ou sem o eco (reverberação), no andamento (BPM) que está no player.

**Quantos cantores** (player e compositor)
- *Um cantor por voz* (som original) ou *Vários cantores por voz* (cada voz vira um pequeno naipe, com afinações, entradas e vibratos levemente diferentes).

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html`, `style.css` | telas e estilos |
| `config.js` | **chave Pix** (edite aqui) |
| `home.js` | início, biblioteca de hinos e player |
| `import.js` | leitura de MXL/MusicXML/MIDI/JSON |
| `pdf.js` | gerador de partitura (PDF e visualização) |
| `singers.js` | cantores animados (boca controlada pelo volume de cada voz) |
| `app.js`, `audio.js`, `io.js`, `demos.js` | compositor e motor de áudio (do Coral Crafter) |
| `hinos/` | `index.json` + `001.mxl` … `480.mxl` |
| `coral-voices.bin` | gravações de coro (soundfont FluidR3_GM, CC BY 3.0) |
| `manifest.json`, `sw.js`, `pwa.js`, `icon*.png` | PWA (instalável e offline) |
| `package.json`, `scripts/`, `.github/workflows/build-apk.yml` | gerar o APK com Capacitor |

## Publicar o site (GitHub Pages)
1. Suba **todos** os arquivos e a pasta `hinos` para o repositório (o GitHub aceita 100 arquivos por envio pelo navegador; mande `hinos` em lotes ou use o GitHub Desktop).
2. Settings → Pages → Branch `main` / pasta `/ (root)`.
3. A cada publicação nova, mude `CACHE_NAME` em `sw.js` (ex.: `dhcoral-v2`) para os aparelhos receberem a atualização.

## Gerar o APK
Mesmos passos dos seus outros apps: cadastre os Secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD` e `KEY_ALIAS` e rode **Actions → Gerar APK assinado**. O script copia a pasta `hinos` para dentro do app.

## Trocar a chave Pix
Edite `pixKey` em `config.js`.

## Observações
- Hinos com compasso que muda no meio (ex.: 4/4 ↔ 3/4) e os em 9/8 tocam e imprimem corretamente; no compositor, as linhas de compasso seguem um compasso fixo.
- Repetições dos hinos são tocadas na ordem correta (1ª e 2ª casa); no PDF aparecem como escritas.
