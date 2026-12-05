<div align="center">

<a href="https://vfalves.github.io/cuidado_golpe_natal/">
  <img src="./assets/capa-jogo.jpg" alt="Caça-Cliques de Natal: O Labirinto do Checkout" width="100%" />
</a>

# Caça-Cliques de Natal: O Labirinto do Checkout

**Jogo arcade educativo sobre prevenção a lojas falsas, anúncios patrocinados enganosos e "brindes" de Natal com o Protocolo PARE.**

[![HTML5](https://img.shields.io/badge/HTML5-Canvas-00e5ff?style=flat-square&logo=html5&logoColor=0b1220)](https://vfalves.github.io/cuidado_golpe_natal/)
[![CSS3](https://img.shields.io/badge/CSS3-Dark%20UI-00e5ff?style=flat-square&logo=css3&logoColor=0b1220)](https://vfalves.github.io/cuidado_golpe_natal/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-ff6b00?style=flat-square&logo=javascript&logoColor=0b1220)](https://vfalves.github.io/cuidado_golpe_natal/)
[![Offline](https://img.shields.io/badge/Modo%20Offline-PWA%20%2F%20Service%20Worker-00e676?style=flat-square)](https://vfalves.github.io/cuidado_golpe_natal/)

**[▶ Jogar agora (GitHub Pages)](https://vfalves.github.io/cuidado_golpe_natal/)** • **[💼 LinkedIn](https://www.linkedin.com/in/victor-alves-861832229)**

</div>

---

## Sobre o projeto

Em períodos de alto volume de compras como o Natal, golpistas exploram a pressa e a confiança em anúncios patrocinados, páginas clonadas e falsos "brindes" com cobrança de frete via Pix. Este jogo transforma esses cenários em um *runner* rápido de decisão, incentivando a pausa e a verificação do **Protocolo PARE**.

> **Modo Offline:** após o primeiro acesso pelo navegador, o Service Worker (`sw.js`) mantém os recursos em cache, permitindo jogar mesmo sem conexão com a internet e adicionar o atalho à tela inicial do celular.

---

## Como jogar e mecânicas

| Elemento | Função no jogo | Lição de segurança |
| :--- | :--- | :--- |
| **🛒 Carrinho + ◀ ▶ / Toque** | Desvia entre 3 pistas na esteira de compras | Evita cliques impulsivos em links suspeitos |
| **⏸️ Botão FREIO: PARE** | Desacelera a esteira e destaca armadilhas | Reforça a pausa consciente antes de pagar |
| **🛡️ Escudos** | *CNPJ Válido*, *Domínio Oficial* e *Cartão Virtual* absorvem impactos e somam pontos | Mostra camadas de verificação e proteção no checkout |
| **⚠️ Ciladas** | *Brinde Grátis (Frete Pix)*, *80% OFF*, *Cadeado Falso*, *Só Aceita Pix* e *Pix Laranja* | Ilustra gatilhos comuns de fraudes digitais |

---

## Estrutura do repositório

```text
cuidado_golpe_natal/
├── index.html          # Jogo completo, HUD, ranking local e registro do Service Worker
├── sw.js               # Cache offline automático via Service Worker
├── manifest.json       # Configuração PWA para instalação no dispositivo
├── README.md           # Documentação do projeto
└── assets/
    ├── capa-jogo.jpg   # Capa visual do jogo
    └── logo-vinheta.gif# Identidade visual do autor
