Parent: [[Evoker]]

Battle.net spec ID: `1473`

## Queries

```powershell
node examples/spec-toolkit.js 1473
```

## Single-Button Assistant

Abilities SBA cycles through, in priority order ([guide](https://www.icy-veins.com/wow/augmentation-evoker-pve-dps-easy-mode), patch Patch 12.1):

- [Ebon Might](https://www.wowhead.com/spell=395152)
- [Prescience](https://www.wowhead.com/spell=409311)
- [Breath of Eons](https://www.wowhead.com/spell=403631)
- [Tip the Scales](https://www.wowhead.com/spell=370553)
- [Fire Breath](https://www.wowhead.com/spell=357208)
- [Upheaval](https://www.wowhead.com/spell=396286)
- [Eruption](https://www.wowhead.com/spell=395160)
- [Living Flame](https://www.wowhead.com/spell=361469)
- [Hover](https://www.wowhead.com/spell=358267)
- [Azure Strike](https://www.wowhead.com/spell=362969)

Single-Button assistant is 5.4% behind manual play; highlighting has no real loss. Known issues: re-pressing too fast cancels Empower spells (Fire Breath/Upheaval) instead of queueing; assistant won't recommend Hover and can get stuck suggesting Empowers while moving. It does not use cooldowns (Breath of Eons, Tip the Scales, Time Skip, trinkets, potion, Hover) — weave them manually and keep Eruption/Living Flame/Azure Strike keybound.

---
*Game data: `static-12.1.0_68914-us`, retrieved 2026-10-12.*
