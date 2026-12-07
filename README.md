# SetFlow

**PT-BR:** PWA bilíngue (PT-BR / EN-US) de setlist e BPM em modo escuro para DJs e apresentadores, com Tap Tempo, compatibilidade harmônica (Camelot), Modo Cabine e exportação `.TXT`.

**EN-US:** Bilingual (PT-BR / EN-US) dark-mode setlist and BPM PWA for DJs and hosts, featuring Tap Tempo, Camelot harmonic key matching, Booth Mode, and `.TXT` export.

---

## Funcionalidades / Features

### Português (PT-BR)
* **Tap Tempo:** meça o BPM no clique ou com a barra de espaço (`Spacebar`) e envie direto para o formulário.
* **Setlist & Harmonia Camelot:** organize faixas ou blocos de fala com BPM, tom (`1A`–`12B`) e notas de cue, com indicação de encaixe entre faixas.
* **Modo Cabine:** oculta a área de edição e destaca a sequência para uso ao vivo, com marcação de faixa concluída.
* **PWA & Exportação `.TXT`:** pode ser instalado no celular ou computador pelo navegador e exporta o setlist em arquivo `.TXT`.
* **Bilíngue em tempo real:** troca instantânea entre `PT-BR` e `EN-US`.

### English (EN-US)
* **Tap Tempo:** measure BPM by clicking or pressing `Spacebar` and apply it directly to a track.
* **Setlist & Camelot Harmony:** arrange tracks or host cues with BPM, Camelot key (`1A`–`12B`), and transition notes, plus next-track blend hints.
* **Booth Mode:** hides setup controls for live sets and hosts, with completion checkmarks.
* **Installable PWA & `.TXT` Export:** installable on mobile and desktop browsers, with one-click `.TXT` setlist export.
* **Real-time Bilingual UI:** instant switch between `PT-BR` and `EN-US`.

---

## Estrutura / Project Structure

* `index.html` — interface, lógica do Tap Tempo, setlist, Modo Cabine e dicionário bilíngue (`PT-BR` / `EN-US`).
* `manifest.json` — configuração de Progressive Web App (PWA).
* `icon.jpg` — ícone do aplicativo.

---

## Deploy & Próximos Passos / Deployment & Next Steps

* Hospedado via **GitHub** + **Vercel** para acesso via HTTPS e instalação como PWA.
* Próximas etapas planejadas: refinamento visual/técnico e integração com **Firebase**.
