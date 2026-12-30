<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Ethos e a frase: Os territórios da marca, o ponto de vista em cada um e os critérios para aceitar ou recusar. À direita, a ursa Chocolat em cena">
</picture>

# Ethos: territórios de marca

**Defina os territórios que a sua marca deve ocupar, o ponto de vista que ela sustenta em cada um e os critérios para aceitar ou recusar patrocínios, influenciadores e parcerias.**

[English version](README.en.md)

O Ethos é uma skill: um pacote de instruções que orienta um agente de IA na execução de um método. Use quando os patrocínios, os influenciadores e as parcerias da marca não guardam relação entre si.

A IA parte do posicionamento, avalia os temas candidatos, formula o ponto de vista e o converte em critérios de decisão. A escolha final cabe a quem responde pela marca. O método atende empresas que cuidam da própria marca e profissionais que trabalham com marcas de clientes.

## O conceito

**Território de marca** é um tema além da oferta que a marca escolhe ocupar, com um ponto de vista próprio, por tempo suficiente para ser associada a ele.

O tema isolado não diferencia: muitas marcas podem estar em música. A diferenciação depende do que a marca defende sobre o assunto e do que recusa em nome dessa posição.

## A arquitetura

São seis camadas, e cada uma depende da anterior.

| Camada | Questão que resolve |
|---|---|
| 1. Posicionamento | O que a marca precisa provar |
| 2. Tema | Em que assunto vai provar |
| 3. Ponto de vista | O que defende sobre o assunto |
| 4. Fronteira | O que se encaixa, o que exige ajuste e o que fica de fora |
| 5. Frentes | Como o território se expressa em presença, campanhas, pessoas e alianças |
| 6. Constância | O que se repete, quem decide e o que se mede |

## Exemplo

A Caiada, marca fictícia de tintas, precisa provar que qualquer pessoa consegue pintar bem. O território principal escolhido foi "fazer com as próprias mãos".

> **Ponto de vista:** Ficar torto da primeira vez faz parte, e é melhor do que esperar alguém fazer por você.
>
> **Fim de semana de pintura na associação de moradores:** aceitar.
>
> **Feira de decoração:** aceitar, desde que o estande montado dê lugar a uma parede em que o visitante pinta.
>
> **Reality que entrega a casa pronta:** recusar, apesar de ter o maior alcance das três propostas.

O [caso completo](skills/ethos/exemplos/tintas.md) mostra o percurso, do posicionamento aos três pareceres.

## Entregas

![Chocolat, no portão de uma cerca branca, decide quais pacotes podem entrar](assets/chocolat-cena.jpg)

1. Ficha de cada território, com ponto de vista, critérios e vetos.
2. Página do conjunto, com o papel de cada território.
3. Parecer sobre cada proposta recebida, com a justificativa e a resposta pronta para envio.
4. Registro das apostas e das informações pendentes de verificação.

## Como usar

Descreva o seu caso à IA ou adapte um destes pedidos:

- "Este é o posicionamento da minha marca. Que territórios ela deveria ocupar?"
- "Recebi esta proposta de patrocínio. Vale a pena?"
- "Estas foram as nossas ações do ano. O que elas têm em comum?"
- "Estes são os nossos territórios. O que está fraco?"

Antes de enviar o material, remova nomes de clientes, valores e informações confidenciais.

## Evidências e limites

- **A eficácia comercial não está demonstrada.** Não encontramos estudo que teste território de marca como conjunto. Há achados de áreas vizinhas, e alguns contestam a ideia. O arquivo [pesquisa.md](skills/ethos/references/pesquisa.md) registra o que cada estudo mediu e o que não foi lido por inteiro.
- **A falta de prova fica registrada.** Se a marca nunca atuou no tema, a ficha informa.
- **A skill não escreve posicionamento, briefing nem slogan.**

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `ethos`, que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Inicie uma conversa e descreva o seu caso.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/ethos
/plugin install ethos@ethos
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/ethos -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala a skill para todos os projetos.

## Skills relacionadas

- **Antes:** o [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) define o problema e a ideia central da marca.
- **Depois:** o [Strategy Scrapbook Skills](https://github.com/diegodcisaac/strategy-scrapbook-skills) orienta o briefing e a avaliação das peças.

## Origem do nome

Na *Ilíada*, a palavra aparece no plural e designa os lugares a que os cavalos estão habituados a voltar. Também significa costume e caráter. A aplicação a marcas é interpretação nossa: território é o lugar a que a marca retorna tantas vezes que passa a ser identificada com ele.

## Créditos

A organização de temas, narrativa e critérios de encaixe já era prática de mercado. Esta skill a combina com pesquisa acadêmica. As fontes estão em [CREDITOS.md](CREDITOS.md).

Para apontar um erro, [abra uma issue](https://github.com/diegodcisaac/ethos/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE).
