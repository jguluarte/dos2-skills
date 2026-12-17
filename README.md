# DOS2 Skills

Look up Divinity: Original Sin 2 skills by the skill trees they need, while
you play: <https://jguluarte.github.io/dos2-skills/>

Pick a primary tree to see its skills, then add others to see what you can
combine. You can hide or single out skills that need one tree or cost source
points, and choose the order they're listed in. Your filters are kept in the
URL, so a link brings the same view back.

It's built for a phone beside the game.

## Running it

[devbox](https://www.jetify.com/devbox) and direnv set up the tools.

```bash
make start    # dev server on http://localhost:8000
make test
make lint
```

The skills are in `src/data/skills.yaml`. A merge to `main` deploys the page.

## Credits

Skill data comes from the
[Fextralife wiki](https://divinityoriginalsin2.wiki.fextralife.com/).
