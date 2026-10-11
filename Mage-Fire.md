Parent: [[Mage]]

Battle.net spec ID: `63`

## Queries

```powershell
node examples/spec-toolkit.js 63
```

## Single-Button Assistant

Abilities SBA cycles through, in priority order ([guide](https://www.icy-veins.com/wow/fire-mage-pve-dps-easy-mode), patch 12.1):

- [Combustion](https://www.wowhead.com/spell=190319)
- [Pyroblast](https://www.wowhead.com/spell=11366)
- [Meteor](https://www.wowhead.com/spell=153561)
- [Fire Blast](https://www.wowhead.com/spell=108853)
- [Scorch](https://www.wowhead.com/spell=2948)
- [Fireball](https://www.wowhead.com/spell=133)

Assisted Highlight loses ~10-20% damage. Single-Button Assistant loses ~30-40% because its GCD penalty blocks queueing spells together (e.g. Fireball into Pyroblast) and hurts Fire's many instant casts. Neither casts/highlights Combustion, racials, or trinkets (use Combustion on cooldown manually).

---
*Game data: `static-12.1.0_68914-us`, retrieved 2026-10-11.*
