# Holerite Fácil

Protótipo de aplicativo que ajuda quem trabalha com carteira assinada a entender um desconto no holerite, saber o que conferir e pedir ao RH o documento certo.

- **Protótipo navegável:** [abrir no Figma](https://www.figma.com/proto/CxCcBNjIG1M4cuFdnO3xfs/Holerite-F%C3%A1cil?node-id=5-3297&starting-point-node-id=5%3A3297&scaling=min-zoom&content-scaling=fixed&page-id=5%3A2722)
- **Arquivo do projeto (design system e telas):** [abrir no Figma](https://www.figma.com/design/CxCcBNjIG1M4cuFdnO3xfs/Holerite-F%C3%A1cil?node-id=5-2722)
- **Vídeo de apresentação (3 min):** [assistir no YouTube](https://youtu.be/ny5jvh8rGZE)
- **Feito com:** Figma (plano gratuito), fonte Atkinson Hyperlegible e ícones Lucide.

Projeto da disciplina Design de Interação e Interface (UX/UI), UniFECAF, 2026.

![Capa do projeto no Figma](imagens/capa.png)

---

## Objetivo do produto

Quem vê um desconto estranho no holerite costuma perguntar a um colega e receber uma resposta vaga. Em conversas com sete trabalhadores, em outubro de 2026, os sete tinham passado por isso, e explicar a regra só resolvia quando a dúvida não dependia de documentos da empresa. Quando dependia (registro de ponto, escala, contrato), faltava saber o que pedir.

O Holerite Fácil começa pelo que aconteceu, e não por um chat em branco, e termina numa ação: uma mensagem pronta para o RH. Não pede CPF, nome da empresa nem foto do holerite.

**Persona:** Diego, 22 anos, auxiliar de montagem, um ano de carteira assinada. Só abre o holerite quando recebe menos, as siglas o confundem e ele evita o RH por achar a pergunta básica. (Persona composta a partir das conversas, não é uma pessoa real.)

---

## Fluxo principal

![Fluxo principal](imagens/fluxo-principal.png)

| Tela | O que a pessoa faz | Ação principal |
|---|---|---|
| 01 Boas-vindas | Entende para que serve o aplicativo | Começar |
| 02 Cadastro | Cria a conta com três dados | Criar conta |
| 03 O que aconteceu? | Escolhe a situação parecida com a sua | Faltei e veio desconto |
| 04 Detalhes | Responde três perguntas tocando nas respostas | Ver explicação |
| 05 Resposta | Lê a regra, o que conferir e o que pedir | Ver mensagem pronta |
| 06 Mensagem ao RH | Copia a mensagem pronta | Copiar mensagem |

No protótipo, o caminho ligado é "Faltei e veio desconto". As outras situações da tela 03 usam o mesmo modelo de telas.

| | | |
|---|---|---|
| ![Tela 01](imagens/tela-01-boas-vindas.png) | ![Tela 02](imagens/tela-02-cadastro.png) | ![Tela 03](imagens/tela-03-o-que-aconteceu.png) |
| ![Tela 04](imagens/tela-04-detalhes.png) | ![Tela 05](imagens/tela-05-resposta.png) | ![Tela 06](imagens/tela-06-mensagem-ao-rh.png) |

---

## Decisões de design

**Experiência (UX)**

- **Uma ação principal por tela**, sempre embaixo, na zona do polegar, com 56 px de altura (leis de Hick e de Fitts).
- **Reconhecer em vez de lembrar:** seis situações com ícone e uma linha de explicação, em vez de uma caixa de texto vazia.
- **Poucos dados e etapas curtas:** cadastro com três campos; perguntas respondidas por toque, sem digitação (lei de Miller).
- **Status visível:** "Passo 1 de 3" com barra de progresso e confirmação ao copiar a mensagem.
- **Prevenção de erro:** perguntas de resposta única não aceitam duas respostas.
- **Controle:** "Voltar" mantém as respostas; "Meu caso não está na lista" dá saída para quem não se vê nas opções.

**Interface (UI)**

- **Conceito papel, caneta e marca-texto:** fundo em tom de papel, ações em azul de caneta e a linha do holerite em dúvida grifada em amarelo.
- **Cores com função:** azul só no que é clicável, amarelo só no destaque, verde e vermelho só em confirmação e erro (regra 60-30-10).
- **Uma família de fonte**, sem serifa, criada para leitores com baixa visão; corpo de 16 px, escala 1,25.
- **Design system no Figma:** 14 estilos de cor, 5 de texto, 18 ícones e componentes com variantes (botão com estados padrão, pressionado, desabilitado e foco; campo com erro; senha oculta e visível; respostas de escolha única e múltipla).

**Acessibilidade e inclusão**

- Contraste de todos os textos acima de 4,5:1 (WCAG nível AA); bordas e foco acima de 3:1.
- Alvos de toque de pelo menos 48 × 48 px.
- Cor nunca sozinha: seleção, erro e confirmação têm cor, ícone e texto.
- Linguagem simples: frases curtas, palavras do dia a dia e sigla explicada ("DSR é o descanso semanal pago").
- "Nome ou apelido" no cadastro, sem marcar gênero, e "contracheque" ao lado de "holerite".

![Design system: cores, tipografia e ícones](imagens/design-system-1-fundamentos.png)

---

## Como navegar no protótipo

1. Abra o [protótipo navegável](https://www.figma.com/proto/CxCcBNjIG1M4cuFdnO3xfs/Holerite-F%C3%A1cil?node-id=5-3297&starting-point-node-id=5%3A3297&scaling=min-zoom&content-scaling=fixed&page-id=5%3A2722). Não precisa de conta no Figma.
2. Toque no botão principal de cada tela. Na tela 03, toque em "Faltei e veio desconto".
3. Também funcionam: "Mostrar" a senha, as respostas da tela 04, "Copiar mensagem", "Voltar" e "Tirar outra dúvida".
