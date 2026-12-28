# 🔵 Jarvis Pessoal

> **▶ Testar o app (demonstração): [layse-soc.github.io/jarvis-pessoal](https://layse-soc.github.io/jarvis-pessoal/)**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Web Speech API](https://img.shields.io/badge/Web%20Speech%20API-00C2E8?style=for-the-badge&logo=googlechrome&logoColor=white) ![Open-Meteo](https://img.shields.io/badge/Open--Meteo-2E7D32?style=for-the-badge) ![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

Painel pessoal estilo Jarvis que uso no PC e no celular para organizar o meu dia, acompanhar meus estudos e conversar com o meu assistente por voz ou texto.

## 🎯 Propósito

Eu queria um ponto único, bonito e rápido de abrir, para começar o dia sabendo o que importa — clima, compromissos, estudos e foco — sem abrir vários aplicativos, e para aprender, na prática, como se constrói uma aplicação com IA generativa que eu realmente uso todos os dias. O Jarvis Pessoal resolve isso reunindo, em uma única tela, um holograma animado, um ritual de despertar com briefing falado e módulos de organização pessoal.

## ✨ O que faz

- **Holograma e standby:** núcleo holográfico ciano animado que reage ao estado do painel (em espera, ouvindo e falando), com relógio em tela cheia no modo standby.
- **Ritual de despertar:** ao acordar o painel com “Bom dia, Jarvis, acorda!”, ele apresenta um briefing falado do dia — clima de Fortaleza, candidaturas, laboratório de estudos em SOC e notícias.
- **Módulos de organização:** objetivos, notas e foco (timer), para acompanhar metas, registrar ideias e manter a concentração nos estudos.
- **Conversa por voz e texto:** interação com o assistente por texto e por voz — reconhecimento de voz no Edge/Chrome e, no Opera GX, ditado pelo atalho Win+H do Windows.

## ⚙️ Como funciona

O fluxo principal é **voz → texto → IA → ação**:

1. **Voz:** o microfone capta o que eu falo e a Web Speech API transcreve para texto (ou eu digito/dito com Win+H).
2. **Texto:** o painel interpreta o comando ou a pergunta em português.
3. **IA:** na minha versão pessoal, o assistente processa o pedido e prepara a resposta e as ações; na demonstração pública, as respostas são simuladas no navegador, sem chamar o assistente.
4. **Ação:** o painel responde falando (síntese de voz), atualiza o holograma e os módulos (objetivos, notas, foco, briefing).

O clima vem da API pública Open-Meteo. Tudo roda no navegador, sem servidor próprio.

## 🛠️ Tecnologias

| Tecnologia | Para que serve no projeto |
|---|---|
| **HTML5** | Estrutura do painel e dos módulos |
| **CSS3** | Visual azul-noite, holograma ciano animado e layout responsivo (PC e celular) |
| **JavaScript** | Lógica do painel, estados do holograma, briefing, foco e conversa |
| **Web Speech API** | Reconhecimento de voz (fala → texto) e síntese de voz (texto → fala) |
| **Open-Meteo** | Dados de clima para o briefing do dia |
| **GitHub Pages** | Publicação da demonstração testável |

## 🔐 O que aprendi / relação com segurança de IA

Construindo e usando este painel todos os dias, aprendi na prática como uma aplicação com IA generativa funciona de ponta a ponta: a voz vira texto, o texto é interpretado pela IA e a interpretação vira resposta e ação. Desenhei prompts e fluxos de conversa, testei limites e respostas diante de pedidos inesperados ou ambíguos e pensei na privacidade dos dados pessoais desde o desenho do app — por isso a demonstração pública não chama o assistente nem expõe informações minhas. É experiência de projeto pessoal e estudo, não testes adversariais profissionais nem trabalho na área; é a mentalidade de observar e testar como a IA se comporta que levo para os meus estudos em segurança de IA.

## ▶ Como testar

Abra a demonstração: **[layse-soc.github.io/jarvis-pessoal](https://layse-soc.github.io/jarvis-pessoal/)**

É uma cópia testável do app, com dados de exemplo. Tudo o que você digitar ou falar fica só no seu navegador — nada é enviado para servidor nenhum.

## 📝 Nota honesta

Este é um projeto pessoal de estudo e uso próprio, criado com assistência de IA. Não é um produto comercial nem representa experiência profissional. A versão que uso no dia a dia é privada; este repositório traz a apresentação e a demonstração pública, sem dados pessoais.

---

## English summary

**Jarvis Pessoal** is a personal, Jarvis-style dashboard I use on my PC and phone: an animated cyan hologram with standby clock, a spoken wake-up briefing (“Bom dia, Jarvis, acorda!”), goal/note/focus modules, and voice or text conversation with my assistant. Built with HTML, CSS, JavaScript, the Web Speech API and Open-Meteo, published on GitHub Pages. It is a personal study project created with AI assistance — not a commercial product or professional experience.
