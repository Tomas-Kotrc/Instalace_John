# Rozvaděč — Dlouhý John

Elektroinstalace, TN-C-S. Skříň **Eaton KLV-48UP** (pod omítku, 4×12), přístroje **Schrack**. Dokumentace skutečného zapojení.

## Topologie

```
HDS (fakturační jistič 3×25A — předpoklad, ověřit)
 └─ kabel 5×10mm², vrchem, zapojen 4vodičově (L1–L3 + PEN) ─> RH (Eaton KLV-48UP, 44/48 mod.)
     SPD T1+T2 UAS 12,5/280 (TN-C) → rozdělení PEN → jistič 3×B25
       ├─ Sporák 3×B16, Kotel 3×B16 (→ stykač HDO) — bez RCD
       └─ 3× hlavní chránič 2P 40A/30mA, jeden na fázi (L1 = 2. řada, L2 = 3. řada, L3 = 4. řada)
```

## RH — osazení

| Řada | Osazení |
|---|---|
| 1 | SPD UAS 12,5/280 (IS210448) · jistič 3×B25 (BM618325) · Sporák 3×B16 · Kotel 3×B16 |
| 2 (L1) | Chránič 40/2/0,03 · chránič 25/2/0,03 → B16 Pračka · C16 Studna · B16 Čistička · B16 Zásuvky obývák · C16 Boiler → stykač 1P BZ326471 (HDO) · stykač 3P BZ326463 kotel (HDO) |
| 3 (L2) | Chránič 40/2/0,03 · chránič 25/2/0,03 → B16 Koupelna · B16 Zásuvky kuchyně, pokoj 1, pokoj 2, chodba · B10 Ovládání stykačů |
| 4 (L3) | Chránič 40/2/0,03 · RCBO B10: Světla 1, Světla 2, Světla sklep · B16 Zásuvka lednice · B16 Vývod půda |

## Obsah repozitáře

- `rozvaděč_dlouhy_john.xlsx` — specifikace: Přehled (schéma), Rozvaděč, Popisky
- `rozvaděč_dlouhy_john.pdf` — tiskový výstup (A4 na šířku); popisky ve skutečné velikosti 17,5 mm/modul, tisknout na 100 %

## Poznámky

- Fakturační jistič 3×25A je předpoklad — ověřit na elektroměrovém rozvaděči.
- Kabely: propoje řad CYA 6mm²; světla CYKY 3C×1,5mm²; zásuvky a 1F spotřebiče CYKY 3C×2,5mm²; sporák a kotel CYKY 5C×2,5mm² (předpoklad — ověřit).
