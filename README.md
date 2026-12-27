<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Ethos e a frase: Os temas em que a marca quer estar, o que ela pensa sobre eles e o que recusar. À direita, a ursa Chocolat em cena">
</picture>

# Ethos: territórios de marca

**Escolha os temas em que a sua marca quer estar, diga o que ela pensa sobre eles e saiba o que recusar.**

[English version](README.en.md)

Serve para quando a marca patrocina, contrata influenciador e faz parceria, e as ações não têm relação entre si. Com esta skill, a IA ajuda a escolher poucos temas, a escrever o que a marca pensa sobre cada um e a criar critérios para aceitar ou recusar o que chega. As escolhas são suas.

Uma skill é um conjunto de instruções que ensina a IA a fazer um trabalho. Esta serve para quem cuida do próprio negócio e para quem trabalha com marcas de outras pessoas.

## Por que Ethos

Na *Ilíada*, a palavra aparece no plural para dizer os lugares a que os cavalos estão acostumados a voltar. Ela também significa costume e caráter. A ligação com marca é interpretação nossa: território é o lugar a que a marca volta tantas vezes que passa a dizer quem ela é.

## Experimente

Copie um destes e complete com o seu caso:

- "Este é o posicionamento da minha marca. Que territórios ela deveria ocupar?"
- "Recebi esta proposta de patrocínio. Vale a pena?"
- "Estas foram as nossas ações do ano. O que elas têm em comum?"
- "Estes são os nossos territórios. O que está fraco?"

Antes de enviar, tire nomes de clientes, valores e o que for confidencial.

## A arquitetura

| Camada | O que responde |
|---|---|
| 1. Posicionamento | O que a marca quer provar |
| 2. Tema | Em que assunto ela vai provar |
| 3. Ponto de vista | O que ela pensa sobre o assunto |
| 4. Fronteira | O que entra, o que entra com ajuste e o que fica fora |
| 5. Frentes | Como aparece em presença, campanhas, pessoas e alianças |
| 6. Constância | O que se repete, quem decide e o que medir |

## Veja funcionando

Uma marca de tintas quer provar que qualquer pessoa consegue pintar bem. O território escolhido foi "fazer com as próprias mãos". O caso é inventado.

> **O ponto de vista:** Ficar torto da primeira vez faz parte, e é melhor do que esperar alguém fazer por você.
>
> **Fim de semana de pintura na associação de moradores:** aceitar.
>
> **Feira de decoração:** aceitar, se o estande montado virar uma parede em que o visitante pinta.
>
> **Reality que entrega a casa pronta:** recusar, mesmo com o maior alcance dos três.

Leia [o caso inteiro](skills/ethos/exemplos/tintas.md).

## O que você recebe

![Chocolat, no portão de uma cerca branca, decide quais pacotes podem entrar](assets/chocolat-cena.jpg)

1. Uma ficha por território, com ponto de vista, critérios e vetos.
2. Uma página com o conjunto e o papel de cada um.
3. Um parecer para cada proposta, com o motivo e a resposta pronta para enviar.
4. O que ainda é aposta e o que falta conferir.

## O que ela não faz

- **Não inventa prova.** Se a marca nunca fez nada no tema, isso aparece escrito.
- **Não promete venda.** Não encontramos estudo que teste território de marca como conjunto. O que há são achados de áreas vizinhas, e alguns contestam a ideia. Estão em [pesquisa.md](skills/ethos/references/pesquisa.md), com o que cada estudo mediu e o que não foi lido por inteiro.
- **Não cria posicionamento, briefing nem slogan.**
- **Não decide por você.**

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code**, depois em **Download ZIP**, e descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `ethos` que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin**, e envie o arquivo. Se o seu menu mostrar **Customize**, vá em Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Abra uma conversa e conte o seu caso.

A execução de código precisa estar ligada nas configurações. Se o menu estiver diferente, veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/ethos
/plugin install ethos@ethos
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/ethos -g
```

Precisa do [Node.js](https://nodejs.org) 22.20 ou mais novo. O `-g` instala para todos os seus projetos.

## Antes e depois desta skill

O [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) vem antes: ajuda a entender o problema e a decidir a ideia central da marca. O [Strategy Scrapbook Skills](https://github.com/diegodcisaac/strategy-scrapbook-skills) vem depois: ajuda a escrever o briefing e a avaliar as peças.

## Créditos

Organizar temas, narrativa e critérios de encaixe já é prática de mercado, e não nasceu aqui. Esta skill junta essa prática com pesquisa acadêmica. As fontes estão em [CREDITOS.md](CREDITOS.md).

Encontrou um erro? [Abra uma issue](https://github.com/diegodcisaac/ethos/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

Feito por [Diego Isaac](https://diegoisaac.com.br), estrategista de marcas explorando a IA, com a ajuda da Chocolat, a assistente pessoal de IA que aparece nas imagens desta página.

## Licença

[MIT](LICENSE).
