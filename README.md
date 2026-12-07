<div align="center">

# 🎮 RetroHub

*Central de jogos para Windows: junta PS1, PS2, PS3, PSP, Nintendo e Mega Drive numa só tela, com capas, favoritos e controle.*

<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript"/>
<img src="https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white" alt="plataforma"/>
<img src="https://img.shields.io/badge/vers%C3%A3o-1.0-2ea44f?style=flat-square" alt="versão"/>
<img src="https://img.shields.io/badge/status-Funcional-f59e0b?style=flat-square" alt="status"/>
<img src="https://img.shields.io/badge/c%C3%B3digo-fechado-6b7280?style=flat-square" alt="código"/>
<img src="https://img.shields.io/badge/feito%20com-IA%20%C2%B7%20Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="feito com"/>

</div>

<p align="center"><img src="docs/captura-biblioteca.png" alt="RetroHub" width="820"/></p>

## 💡 Por que este projeto existe

Cada emulador tem a sua janela, o seu jeito de abrir jogo e o seu menu. Eu queria abrir tudo de um lugar só, do sofá, com o controle - como num console.

## 🎯 Objetivo

Encontrar os jogos nas pastas, mostrar com capa, guardar favoritos e tempo de jogo, e abrir o emulador certo com um clique ou um botão do controle.

## ✨ O que ele faz

- 14 consoles: PS1, PS2, PS3, PSP, NES, SNES, N64, Game Boy, GBA, DS, GameCube, Wii, Switch e Mega Drive
- Encontra jogos e emuladores sozinho nas pastas `Jogos` e `Emuladores`
- Busca de capas automática, favoritos e tempo de jogo
- Navegação completa por controle (Xbox/PlayStation), com teste de botões e vibração
- Verifica a BIOS do PS1/PS2 e ajuda a copiar a do seu próprio console
- Tela *Downloads seguros* só com links oficiais

## 🛠️ Feito com

<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript"/> <img src="https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron"/> <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/> <img src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML"/> <img src="https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white" alt="CSS"/>

## 🚀 Como usar

1. Baixe e extraia o RetroHub (aba *Releases*) - de preferência fora do OneDrive, ex.: `C:\RetroHub`
2. Extraia os emuladores em `Emuladores\` e coloque os seus jogos em `Jogos\<console>`
3. Abra o `RetroHub.exe` e clique em *⟳ Atualizar*
4. Clique em *🖼 Buscar capas* e escolha um jogo para jogar

## 📋 Requisitos

- Windows 10 ou 11
- Emuladores oficiais dos consoles que você for usar
- Para desenvolver: Node.js 20+

## 🔒 Segurança e limites

- *O RetroHub não inclui jogos, BIOS nem firmware.* Use cópias dos seus próprios discos e cartuchos e extraia a BIOS do seu próprio console
- Todos os links de download apontam para os sites oficiais

## 🤖 Como foi feito

Este projeto foi criado com *Vibe Coding*: eu defini o problema, descrevi o comportamento esperado, testei e revisei cada versão, e o código foi escrito em parceria com o *Claude*, a IA da Anthropic. As decisões, os testes e a responsabilidade pelo projeto são minhas.

Achou um problema ou tem uma ideia? Abra uma [issue](https://github.com/HenriqueAlvesAlmeida/retrohub/issues). 🙌

## 🗺️ Histórico e próximos passos

- [x] 14 consoles, capas, favoritos e controle
- [ ] Pacote de instalação

## 📄 Licença

Projeto de código fechado: este repositório mostra o que o programa faz e como usar. Veja [LICENSE](LICENSE).

---
<p align="center"><sub>Feito por <a href="https://github.com/HenriqueAlvesAlmeida">@HenriqueAlvesAlmeida</a> com Vibe Coding + Claude</sub></p>
