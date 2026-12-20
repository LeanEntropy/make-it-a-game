![Make It A Game .md: One-Shot Games, Not Tech Demos](assets/banner.webp)

# Make It A Game

Give **[MakeItAGame.md](MakeItAGame.md)** to any coding agent (Claude, Codex, Gemini and others) with a picture or an idea, and it builds a **game**, not just an impressive yet flat tech demo. Something you can have fun with: play, lose, retry and get better at.

It isn't tied to an engine (web, Godot, Unity) or a provider, though so far I've tested this version only with browser games. By default it spends $0 on paid services. It was tested initially with GPT Astra 6.3, Claude Opus 5.5 and Fable 5.2.

If what you want is to challenge newly released models to make games, this gives you a much better shot at a game worth replaying.


## Use it

1. Put `MakeItAGame.md` in an empty folder, or in your game's folder. Add `pd-playbook.md` too if you like; if it's missing, the agent downloads it.
2. Open your coding agent there and paste:

> Read MakeItAGame.md and load pd-playbook.md as it tells you to. Here's my game: ___ (and/or the attached picture). Ask me what you need, then build the smallest version I can play, fail at and replay, and polish it from there. Spend $0 on paid services unless I approve a price.

Only have a picture? The agent says what game it sees and offers a few quick questions. Answer them, or tell it you're feeling lucky.

**To check that it read the playbook,** ask "Did you read the playbook?" It should show you a receipt line from its notes.


## The two files

| File | What it does |
|---|---|
| [MakeItAGame.md](MakeItAGame.md) | The brief. It turns your picture or idea into a short game description, then takes the agent from a playable loop to feel, depth, look, sound and handoff, with checks it must run at each step |
| [pd-playbook.md](pd-playbook.md) | The recipes. A short Core every build reads, with a colour check script and the pass or fail gates, then sections to open when needed: heroes, 3D kits, 2D art, surfaces, effects, sound, music, frame time and a troubleshooting table |

What the brief insists on:

- **The game comes before the art.** When time runs short, the agent cuts scenery, not play.
- **Choices are real.** If one strategy always wins, the build isn't done.
- **Skill pays.** A good run clearly beats a careless one, and later play asks for something new.
- **The look is measured.** The agent compares its game with your picture, side by side and in numbers, and rebuilds the picture instead of pasting it in.
- **Reports are honest.** Anything the agent didn't run is marked *unrun*.

Whether a game is fun is still for you to judge. Play it, then tell the agent what felt wrong. The brief ends with prompts you can paste for the usual problems.


## Why I made it

I've been in the game industry for over 20 years, designed games and led game development teams, working on games downloaded and played by many millions. Over the past year I have developed [PlayDreams](https://github.com/LeanEntropy/playdreams-harness), a harness for developing commercial games using AI models and tools.

I have seen **so many** "one-shot" games that were visually impressive but completely flat and boring as games. When I saw PJ Accetturo's [GAME.md](https://gist.github.com/theatlas-hub/3b0c9acff4ae13ce65025151faa184ae) I thought it could be interesting to see if I could make a better one. I wrote MakeItAGame based on my experience and the principles PlayDreams works by.

My early versions did worse than GAME.md, to be honest. I kept testing and rewriting for a few days. Eventually I reached a point where using MakeItAGame.md generated better games (imho!) than using Game.md or using nothing but giving the model an image and writing "Make a game that looks like this".

## What it's for, and what it isn't

If what you want is to generate an impressive game from an image when a new model is out, this is for you. It gives you a much better shot at something that's fun to play, not just nice to look at.

Keep in mind - if you want to create a proper commercial game, a prompt and an image won't get you there, regardless of the LLM model you'll use. [PlayDreams](https://github.com/LeanEntropy/playdreams-harness) and other such systems can help you more, but there is no escape from actually working on it.


## Credits

The idea was inspired by **[GAME.md](https://gist.github.com/theatlas-hub/3b0c9acff4ae13ce65025151faa184ae)** by **PJ Accetturo**, published on the theatlas-hub account. 

Parts of `pd-playbook.md` are based on advice from *Making games with fal: a playbook for agents*, from the [Space Hoops](https://github.com/kevintngo/space-hoops) project, mainly regarding producing art and sound.

## License

[MIT](LICENSE).
