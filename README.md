# Auditoria de Copy E-PSAAR (skill para Claude)

Skill que audita copy de marketing como um estrategista de growth faria. Ela não
pergunta se o texto está bonito. Ela pergunta se **a peça faz a pessoa certa concluir a
coisa certa e dar o próximo passo certo**, e mostra onde essa cadeia quebra.

Funciona com:
- anúncio (Meta, Google, TikTok, LinkedIn)
- texto (e-mail, WhatsApp, post, carrossel, legenda, roteiro de vídeo curto)
- landing page (estrutura e copy)

## O framework

**E-PSAAR** = Estímulo → Pensamento → Sentimento → Atitude → Ação → Resultado.

Cada peça é tratada como uma hipótese de comportamento. A copy (estímulo) precisa gerar
um pensamento dominante. Esse pensamento favorece um sentimento, que vira intenção. A
intenção só vira ação se a pessoa tiver capacidade e um gatilho para agir agora. A ação
produz o resultado. A auditoria acha o elo que quebra.

## O que você recebe

- **Nota** numa rubrica de 10 critérios
- **Cadeia reconstruída:** o que a peça tenta fazer a pessoa pensar, sentir e fazer
- **Achados priorizados** (P0, P1, P2), sempre com o trecho citado
- **Reescrita** dos pontos fracos, ou variações da peça
- **Hipótese de teste** para validar a mudança com dado real

Um exemplo completo de auditoria está em
[`references/exemplo-auditoria.md`](auditoria-copy-epsaar/references/exemplo-auditoria.md).

## Como instalar

**Claude Code** (todos os projetos):
```bash
git clone https://github.com/estrategistaemgrowth-hub/skill-auditoria-copy-epsaar.git
cp -r skill-auditoria-copy-epsaar/auditoria-copy-epsaar ~/.claude/skills/
```

Só num projeto: copie a pasta `auditoria-copy-epsaar` para `.claude/skills/` dentro do
projeto.

**Claude.ai / app do Claude:** compacte a pasta `auditoria-copy-epsaar` em `.zip` e
envie na área de Skills das configurações.

## Como usar

Cole a copy e peça, por exemplo:
- "Audita essa copy de anúncio: {texto}"
- "Por que esse anúncio não converte?"
- "Revisa minha landing page: {link ou texto}"
- "Dá uma nota E-PSAAR pra esse e-mail"

Se você disser quem é o público, qual é a oferta e o canal, a auditoria fica mais
precisa. Sem isso, a skill assume o cenário mais provável e diz o que assumiu.

## Estrutura

```
auditoria-copy-epsaar/
├── SKILL.md                      fluxo da auditoria, rubrica e formato da entrega
└── references/
    ├── fundamentos.md            a teoria condensada
    ├── anuncios.md               critérios específicos de anúncio
    ├── textos.md                 e-mail, WhatsApp, post, roteiro
    ├── landing-page.md           estrutura e copy de página
    └── exemplo-auditoria.md      uma auditoria completa de exemplo
```

## Créditos e bases

O E-PSAAR foi organizado por Robson Fernandes para o uso em growth marketing, a partir de:
- o modelo PSAR (Pensamento → Sentimento → Atitude → Ação → Resultado)
- os estágios de consciência de Eugene Schwartz (*Breakthrough Advertising*)
- a distância entre intenção e comportamento (Sheeran, 2002)
- o modelo de comportamento de BJ Fogg: motivação, capacidade e gatilho

## Autor

**Robson Fernandes**, estrategista em growth marketing e agentes de IA.

Se você quer estruturar o comercial da sua empresa ou colocar agentes de IA para
trabalhar no seu time, é isso que eu faço:
**[estrategistaemgrowth.com](https://estrategistaemgrowth.com/)**

- LinkedIn: [linkedin.com/in/estrategistaemgrowth](https://www.linkedin.com/in/estrategistaemgrowth)
- Instagram: [@estrategistaemgrowth](https://www.instagram.com/estrategistaemgrowth/)

Também do mesmo autor: [Caçador de Cases](https://github.com/estrategistaemgrowth-hub/cacador-de-cases),
dois agentes que transformam notícia do dia em post de LinkedIn e carrossel de
Instagram, para qualquer nicho.

## Licença

[MIT](LICENSE)
