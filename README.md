<div align="center">

**Não apenas jogamos o jogo. Redefinimos as regras.**

Landing page oficial da APEXI, um estúdio independente de games.

[Ver o design no Figma](https://www.figma.com/design/e1ICgDgnN929fxBp0yN1ti/APEXI?node-id=19-360)

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-00D4FF?style=for-the-badge)
![Astro](https://img.shields.io/badge/Astro-0D0D18?style=for-the-badge&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-0D0D18?style=for-the-badge&logo=typescript&logoColor=3178C6)
![GSAP](https://img.shields.io/badge/GSAP-0D0D18?style=for-the-badge&logo=greensock&logoColor=88CE02)

</div>

---

## Sobre a APEXI

APEXI vem de **ápice**. Somos um estúdio de games que começou pequeno e quer chegar ao topo, um projeto de cada vez.

Nosso primeiro jogo é um **shooter arcade**: você assume o controle de uma nave e precisa sobreviver a uma chuva de asteroides. Desvie, mire e destrua cada rocha antes que ela te alcance, numa partida rápida que fica mais intensa a cada segundo.

Esta landing page é a nossa porta de entrada: apresenta o estúdio, mostra o jogo em desenvolvimento, apresenta o time e convida as pessoas a acompanhar a jornada até o lançamento.

## Destaques

- **Logo animado:** o triângulo da marca gira e flutua com GSAP
- **Navbar de vidro:** efeito glassmorphism que deixa o conteúdo aparecer por trás
- **Faixa de palavras infinita** com as ideias que movem o estúdio
- **Barra de progresso** mostrando em que etapa o jogo está
- **Seção do time** com foto, LinkedIn e GitHub de cada integrante
- **Lista de novidades:** quem deixa o e-mail recebe o aviso de lançamento
- **Responsiva** e com suporte a "reduzir movimento" para acessibilidade

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| [Astro](https://astro.build) + TypeScript | Estrutura do site |
| HTML5 + CSS3 | Layout e estilo |
| [GSAP](https://gsap.com) | Animações |
| Cloudflare Pages | Hospedagem |

## Como começar

Requisitos: Node.js `>=22.23.4` e npm.

```sh
npm install
npm run dev
```

Para gerar a versão estática:

```sh
npm run build
```

O build estático é gerado em `dist/`, pronto para deploy no Cloudflare Pages.

## Estrutura do projeto

```text
public/
├── icons/                 # Ícones servidos sem processamento
└── images/                # Imagens e demais assets estáticos
src/
├── components/
│   ├── layout/             # Peças estruturais compartilhadas
│   ├── sections/           # Seções das páginas
│   └── ui/                 # Elementos reutilizáveis de interface
├── data/                   # Conteúdo separado da apresentação
├── layouts/                # Estruturas base das páginas
├── pages/                  # Rotas do Astro
├── scripts/                # Interações e animações TypeScript
└── styles/                 # Tokens e estilos globais
```

## Identidade visual

<table>
<tr>
<td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20-07070D?style=flat-square" /><br/><sub>Fundo<br/><code>#07070D</code></sub></td>
<td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20-00D4FF?style=flat-square" /><br/><sub>Ciano<br/><code>#00D4FF</code></sub></td>
<td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20-C77DFF?style=flat-square" /><br/><sub>Roxo<br/><code>#C77DFF</code></sub></td>
<td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20-B14BFF?style=flat-square" /><br/><sub>Roxo escuro<br/><code>#B14BFF</code></sub></td>
<td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20-F2F2F7?style=flat-square" /><br/><sub>Texto<br/><code>#F2F2F7</code></sub></td>
</tr>
</table>

**Fontes:** Unbounded nos títulos · Inter nos textos · JetBrains Mono nos rótulos

## Time

| | Nome | Função |
| --- | --- | --- |
| 🎨 | **Nayelly** | Design |
| 💻 | **Pedro** | Front-end |
| 💻 | **Bárbara** | Front-end |
| ⚙️ | **[Loghan](https://github.com/Loghan454)** | Back-end |
---

<div align="center">
<sub>© 2026 · Feito com 💜 por um time que mira o topo</sub>
</div>
