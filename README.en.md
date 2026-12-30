<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Ethos and the line: Brand territories, a point of view on each one and the criteria to accept or decline. On the right, Chocolat the bear at work">
</picture>

# Ethos: brand territories

**Define the territories your brand should occupy, the point of view it holds in each one and the criteria for accepting or declining sponsorships, creators and partnerships.**

[Versão em português](README.md)

> **Language note.** The skill and its example are written in Brazilian Portuguese. It replies in the language you write in.

Ethos is a skill: a package of instructions that guides an AI agent through a method. Use it when a brand's sponsorships, creators and partnerships have no connection to one another.

The AI starts from the positioning, assesses candidate themes, formulates the point of view and turns it into decision criteria. The final choice belongs to the person responsible for the brand. The method serves companies that manage their own brand and professionals who work on client brands.

## The concept

A **brand territory** is a theme beyond the product that a brand chooses to occupy, with a point of view of its own, for long enough to be associated with it.

A theme alone does not differentiate: many brands can be in music. Differentiation depends on what the brand stands for on the subject and on what it declines in the name of that position.

## The architecture

There are six layers, and each one depends on the one before it.

| Layer | Question it answers |
|---|---|
| 1. Positioning | What the brand needs to prove |
| 2. Theme | On which subject it will prove it |
| 3. Point of view | What it stands for on that subject |
| 4. Boundary | What fits, what requires adjustment and what stays out |
| 5. Fronts | How the territory takes shape in presence, campaigns, people and alliances |
| 6. Consistency | What is repeated, who decides and what is measured |

## Example

Caiada, a fictional paint brand, needs to prove that anyone can paint well. The main territory chosen was "making things with your own hands".

> **Point of view:** Getting it crooked the first time is part of the process, and it beats waiting for someone to do it for you.
>
> **Painting weekend at the residents' association:** accept.
>
> **Home decor fair:** accept, provided that the prebuilt booth gives way to a wall that visitors paint.
>
> **Reality show that hands over a finished house:** decline, despite having the widest reach of the three proposals.

The [full case](skills/ethos/exemplos/tintas.md) (in Portuguese) follows the path from positioning to the three assessments.

## Deliverables

![Chocolat, at the gate of a white fence, decides which boxes may come in](assets/chocolat-cena.jpg)

1. A profile of each territory, with point of view, criteria and vetoes.
2. A summary page, with the role of each territory.
3. An assessment of each proposal received, with the rationale and a reply ready to send.
4. A record of the bets made and of the information still to be verified.

## How to use it

Describe your case to the AI or adapt one of these requests:

- "This is my brand's positioning. Which territories should it occupy?"
- "I received this sponsorship proposal. Is it worth it?"
- "These were our initiatives this year. What do they have in common?"
- "These are our territories. Which parts are weak?"

Before you send the material, remove client names, amounts and confidential information.

## Evidence and limits

- **Commercial effectiveness has not been demonstrated.** We found no study that tests brand territories as a whole. There are findings from neighboring fields, and some of them challenge the idea. The [research notes](skills/ethos/references/pesquisa.md) (in Portuguese) record what each study measured and what was not read in full.
- **Missing proof is put on record.** If the brand has never acted on the theme, the profile says so.
- **The skill does not write positioning, briefs or taglines.**

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/Ethos), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder and compress the `ethos` folder inside it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Start a conversation and describe your case.

Code execution must be enabled in the settings. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code

```
/plugin marketplace add diegodcisaac/ethos
/plugin install ethos@ethos
```

### In other agents, with a terminal

```bash
npx skills add diegodcisaac/ethos -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skill for all projects.

## Related skills

- **Before:** [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) defines the problem and the brand's central idea.
- **After:** [Strategy Scrapbook Skills](https://github.com/diegodcisaac/strategy-scrapbook-skills) guides the brief and the evaluation of the work.

## Origin of the name

In the *Iliad*, the word appears in the plural and designates the places to which horses habitually return. It also means custom and character. Applying it to brands is our interpretation: a territory is the place a brand returns to so many times that it becomes identified with it.

## Credits

Organizing themes, narrative and fit criteria was already market practice. This skill combines it with academic research. The sources are in [CREDITOS.md](CREDITOS.md) (in Portuguese).

To report an error, [open an issue](https://github.com/diegodcisaac/ethos/issues). Changes are in the [version history](CHANGELOG.md).

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE).
