<p align="center">
  <img src="screenshots/03_lama_alone.jpg" width="100%" alt="Obi-Wan con la spada laser e il nuovo alone, Coruscant">
</p>

<h1 align="center">⚔️ Star Wars: Obi-Wan — Native PC Port</h1>

<p align="center">
  <b>Il gioco Xbox del 2001 che gira su PC in modo nativo. Senza emulatore.</b><br>
  <i>The 2001 Xbox exclusive running natively on Windows. No emulator.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/stato-WORK%20IN%20PROGRESS-orange?style=for-the-badge" alt="Work in progress">
  <img src="https://img.shields.io/badge/renderer-Direct3D%2011-blue?style=for-the-badge" alt="Direct3D 11">
  <img src="https://img.shields.io/badge/piattaforma-Windows%2010%2F11-0078D6?style=for-the-badge" alt="Windows">
  <img src="https://img.shields.io/badge/target%20futuro-PS%20Vita-003791?style=for-the-badge" alt="PS Vita">
</p>

> [!WARNING]
> **Progetto in corso — non ancora rilasciato.**
> Il port è giocabile in molte parti ma è ancora in sviluppo: bug, crash rari ed effetti mancanti sono normali.
> Non esiste ancora un download. Questa pagina racconta lo stato dei lavori.

---

## 🎬 Video

<p align="center">
  <a href="https://www.youtube.com/watch?v=Oz9wkzGaKdc">
    <img src="screenshots/video_youtube.jpg" width="80%" alt="Guarda il video del port su YouTube">
  </a>
</p>
<p align="center"><a href="https://www.youtube.com/watch?v=Oz9wkzGaKdc"><b>▶ Guarda alcuni momenti del port su YouTube</b></a></p>

## 🌌 Cos'è

*Star Wars: Obi-Wan* (LucasArts, 2001) è uscito solo su Xbox e non è mai arrivato su PC.
Questo progetto lo porta su Windows **senza emulare la console**: il codice x86 originale del gioco viene caricato ed eseguito direttamente, mentre le parti specifiche dell'Xbox (kernel, GPU, audio, controller) vengono sostituite da implementazioni PC scritte da zero.

Obiettivo: **la versione migliore possibile del gioco, fedele all'originale**, con i vantaggi di un PC moderno.

## ✨ Cosa funziona già

| | |
|---|---|
| 🎮 **Gioco** | Dall'avvio al menu, nuova partita, salvataggi, combattimento con spada laser e Forza |
| 🗺️ **Livelli provati** | Capitoli 1–5 (Coruscant, Tempio Jedi, palude e altri) |
| 🖥️ **Grafica** | Renderer Direct3D 11, **widescreen 16:9 corretto**, risoluzione interna fino al 4K e oltre |
| 🚀 **Prestazioni** | **60 fps** stabili, MSAA fino a 8x |
| 🖼️ **Texture HD** | Pacchetto di texture ad alta risoluzione caricato in sottofondo, senza scatti |
| 🔵 **Spada laser** | Nuovo **alone luminoso** attorno alla lama, lama più definita |
| 🔊 **Audio** | Musica, voci ed effetti |
| 🕹️ **Controller** | Controller Xbox via XInput |
| 🌍 **Lingua** | La lingua è quella della tua copia del gioco: funzionerà con qualunque versione (italiana, inglese, ecc.). Negli screenshot si vede la versione italiana |
| ⚙️ **Menu grafica** | Impostazioni in gioco (F10 / Indietro+Y) |

## 📸 Galleria

<p align="center">
  <img src="screenshots/00_titolo.jpg" width="49%">
  <img src="screenshots/01_menu_missione_ita.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/02_coruscant_corridoio.jpg" width="49%">
  <img src="screenshots/06_coruscant_ponte.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/04_attacco_forza.jpg" width="49%">
  <img src="screenshots/05_colpo_a_terra.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/07_obiwan_spada_primo_piano.jpg" width="49%">
  <img src="screenshots/08_coruscant_piattaforma.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/09_spada_alone_guardia.jpg" width="49%">
  <img src="screenshots/10_spada_alone_corridoio.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/11_spada_alone_fendente.jpg" width="49%">
  <img src="screenshots/13_spada_luce_sul_muro.jpg" width="49%">
</p>
<p align="center">
  <img src="screenshots/12_palude_padawan.jpg" width="98%">
</p>

<p align="center"><i>Screenshot catturati dal port in esecuzione su PC (RTX 3080 Ti).</i></p>

## 🔧 Come funziona (in breve)

```
 XBE originale (codice x86)  ──►  caricato in memoria su Windows
          │
          ├── Kernel Xbox      ──►  HLE: funzioni riscritte per Windows
          ├── GPU NV2A         ──►  comandi tradotti in Direct3D 11
          │                         (vertex shader, register combiner → pixel shader)
          ├── Audio            ──►  stream e effetti verso l'audio di Windows
          └── Controller       ──►  XInput
```

- **Nessun emulatore di CPU**: il codice del gioco gira alla velocità nativa del processore.
- **GPU a livello di comandi**: i comandi della GPU Xbox vengono letti e ricreati con shader D3D11 moderni.
- **Miglioramenti opzionali** sopra il rendering originale: widescreen, alta risoluzione, MSAA, texture HD, alone della spada.

## 🛣️ Roadmap

- [x] Avvio, menu, salvataggi
- [x] Livelli dei capitoli 1–5 giocabili
- [x] 60 fps, widescreen 16:9, alta risoluzione, MSAA
- [x] Texture HD
- [x] Alone della spada laser
- [ ] Verifica completa di tutti i livelli fino ai titoli di coda
- [ ] Effetti grafici mancanti (cube map, ombre con confronto di profondità)
- [ ] Correggere un crash audio raro
- [ ] Rifinire la spada (punta, movimento veloce)
- [ ] Upscaling DLSS
- [ ] **Port su PS Vita** (ricompilazione statica)

## ❓ FAQ

**Posso scaricarlo?**
Non ancora. Il progetto è in sviluppo.

**Servirà il gioco originale?**
Sì. Il port non contiene e non conterrà mai file del gioco: servirà una copia originale di *Star Wars: Obi-Wan* per Xbox.

**In che lingua sarà?**
Nella lingua della tua copia del gioco. Il port usa i file della tua ISO, quindi funzionerà con qualunque versione e lingua. Io sviluppo e provo il port con la versione italiana perché sono italiano.

**Perché non usare un emulatore?**
Un port nativo è più leggero, più stabile e permette miglioramenti (widescreen, texture HD, effetti) impossibili o scomodi con un emulatore.

## ⚖️ Note legali

Progetto amatoriale, non ufficiale e senza scopo di lucro. Non affiliato a Lucasfilm, LucasArts, Disney o Microsoft.
*Star Wars* e *Obi-Wan* sono marchi dei rispettivi proprietari. Questo repository non distribuisce ISO, eseguibili o asset del gioco.

---

<p align="center"><b>Che la Forza sia con te.</b> ⭐ Metti una stella per seguire i progressi!</p>
