# BlackEngine-Chemistry

Teaching-grade **chemistry** for [BlackEngine](https://github.com/neko233-com) games, written in
[Wang](https://github.com/neko233-com/wang). Scope is the Chinese senior-high curriculum
(人教版必修 + 选修4 basics) — enough for a chemistry Duolingo, a puzzle game about reactions, or a
Zelda-ish sandbox where mixing two things has to produce a readable, correct result. Not research
chemistry: no quantum, no equilibrium solvers, no rate laws.

- Package: `blackengine-chemistry` `0.1.0`, entry `src/Lib.wang`
- 21 tests, all green: `wang test`
- Pure Wang, zero dependencies

## What is in the box

| Area | API |
| --- | --- |
| Periodic table | `Find(sym)`, `ByZ(z)`, `SymbolOf/NameOf/MassOf/GroupOf/PeriodOf/CategoryOf(z)`, `Known(z)`, `Count()` — Z 1–36 plus Ag Sn I Ba Au Hg Pb |
| Ions | `IonCharge("SO4")`, `IonName("Fe3")` — 22 common ions with charges |
| Formula | `Counts("Fe2(SO4)3")` → element→count map, `MolarMass` |
| Solubility | `Solubility(compound)` → `SOL_SOLUBLE/SLIGHT/INSOLUBLE`, `SolubilityWord` → 溶/微/不 |
| Balancing | `Balance(nReact, reactants, products)` → integer coefficients |
| Reactions | `React(a, b)` → products + coefficients + **phenomena** (气泡 / 沉淀 / 放热 / 变色), `Decompose(f)` |
| Solutions | `Moles`, `MassFromMoles`, `GasVolumeL`, `Molarity`, `PH`, `HFromPH`, `DiluteVolume`, `NeutralizeVolume` |

## Quick start

```wang
import "../src/Lib.wang" as k;

fn main() {
    let c: k.Chem = k.NewChem();
    Io.Println(c.Find("Fe").NameCN);              // 铁
    Io.Println(c.MolarMass("CaCO3"));             // 100.086
    Io.Println(c.SolubilityWord("AgCl"));         // 不

    let r: k.Reaction = c.React("CaCO3", "HCl");
    Io.Println(r.Equation);                       // CaCO3 + 2HCl = CaCl2 + H2O + CO2
    Io.Println(r.Phenomena.Get(0));               // 产生气泡（CO2），固体逐渐溶解
    Io.Println(c.PH(0.01));                       // 2.0
}
```

## What the rule engine covers

`React(a, b)` classifies both sides (metal / acid / base / salt / oxide / water) and fires the first
matching textbook rule, then balances the result:

- 金属 + 酸 → 盐 + H₂ (only above H in 金属活动性顺序; Cu + HCl correctly refuses with a reason)
- 酸 + 碱 → 盐 + H₂O (放热)
- 酸 + 碳酸盐 → 盐 + H₂O + CO₂↑ (气泡)
- 酸 + 金属氧化物 → 盐 + H₂O (CuO 变蓝, Fe₂O₃ 变黄)
- 碱 + 非金属氧化物 → 盐 + H₂O (CO₂ 使石灰水变浑浊)
- 金属 + 盐 → 新金属 + 新盐 (Fe + CuSO₄ → FeSO₄ + Cu，溶液由蓝变浅绿)
- 盐 + 盐 / 碱 + 盐 → 复分解，只有生成沉淀才发生（靠溶解性表判定）
- 燃烧：C / S / H₂ / P / Mg / Fe / CxHy + O₂
- 分解：CaCO₃, H₂O₂, NaHCO₃, KMnO₄, H₂CO₃

Phenomena strings are game-facing on purpose: `生成白色沉淀（AgCl）`, `产生气泡（CO2）`,
`铁表面析出红色铜，溶液由蓝色变浅绿色`.

## How balancing works

`Balance` builds the element×species matrix (reactants positive, products negative), takes the null
space by **RREF over the full rectangle** with the last species pinned to 1, then scales the float
solution to the smallest positive integers (multiplier search up to 400, then divide by the gcd).
Rectangular RREF matters: `AgNO₃ + NaCl → AgCl + NaNO₃` has 5 element rows and only 4 species, so a
square solver goes singular.

```
H2 + O2 = H2O                     -> 2 H2 + O2 = 2 H2O
Fe + O2 = Fe3O4                   -> 3 Fe + 2 O2 = Fe3O4
CH4 + O2 = CO2 + H2O              -> CH4 + 2 O2 = CO2 + 2 H2O
AgNO3 + NaCl = AgCl + NaNO3       -> 1 1 1 1
```

## Formula parsing

`Counts` handles multi-letter symbols, nested parentheses and hydrates:

| Input | Result |
| --- | --- |
| `H2O` | H2 O1 |
| `Fe2(SO4)3` | Fe2 S3 O12 |
| `CuSO4·5H2O` | Cu1 S1 O9 H10 |
| `Ca(OH)2` | Ca1 O2 H2 |

## Known limits

- 45 elements (Z 1–36 + Ag Sn I Ba Au Hg Pb). Everything else returns `Z = 0` / `Known = false`.
- Ions: 22 common ones. `MnO4⁻`, `Cr2O7²⁻` and friends are absent, so redox rules are not modelled.
- No redox half-reaction balancing, no equilibrium / Ksp, no organic chemistry beyond combustion.
- `React` covers the rule list above; anything else returns `Ok = false` with a Chinese `Note`
  explaining why (e.g. 排在氢之后).

## Wang notes

- `Split`/`Keys` return `[string]`, not `List<string>`.
- Returning a list element from a method trips `E_BORROW_ESCAPE`; copy the fields into a new object
  (see `Find`/`ByZ`) or copy the collection (`CopyStrs`).
- Writing into a borrowed `Map` parameter trips `E_BORROW_WRITE`; return a new map instead
  (see `Merged`).
- Method receivers are implicit: `fn Build()`, not `fn Build(self)`.
- `Math.Log` is natural log; pH divides by `Math.Log(10.0)`.

## Test

```bash
wang test
wang run tools/Probe.wang    # prints a readable dump of the API
```

MIT licensed.