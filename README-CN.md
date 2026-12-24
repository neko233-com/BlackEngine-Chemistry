# BlackEngine-Chemistry

面向 [BlackEngine](https://github.com/neko233-com) 游戏的**教学级化学库**，全
[Wang](https://github.com/neko233-com/wang) 实现。范围是中国高中（人教版必修 + 选修4 基础）——
够做一个化学版多邻国、一个反应解谜游戏，或者塞尔达式沙盒里“两样东西混在一起必须给出正确、看得懂的结果”。
不做科研化学：没有量子、没有平衡常数、没有速率方程。

- 包名 `blackengine-chemistry` `0.1.0`，入口 `src/Lib.wang`
- 21 个测试全绿：`wang test`
- 纯 Wang，零依赖

## 能力清单

| 分区 | API |
| --- | --- |
| 元素周期表 | `Find(sym)`、`ByZ(z)`、`SymbolOf/NameOf/MassOf/GroupOf/PeriodOf/CategoryOf(z)`、`Known(z)`、`Count()` —— 1–36 号 + Ag Sn I Ba Au Hg Pb |
| 离子 | `IonCharge("SO4")`、`IonName("Fe3")` —— 22 个常见离子 |
| 化学式 | `Counts("Fe2(SO4)3")` 得元素→个数表、`MolarMass` |
| 溶解性 | `Solubility` → `SOL_SOLUBLE/SLIGHT/INSOLUBLE`，`SolubilityWord` → 溶/微/不 |
| 配平 | `Balance(nReact, 反应物, 生成物)` → 整数系数 |
| 反应 | `React(a, b)` → 生成物 + 系数 + **现象**（气泡/沉淀/放热/变色），`Decompose(f)` |
| 溶液计算 | `Moles`、`MassFromMoles`、`GasVolumeL`、`Molarity`、`PH`、`HFromPH`、`DiluteVolume`、`NeutralizeVolume` |

## 快速上手

```wang
import "../src/Lib.wang" as k;

fn main() {
    let c: k.Chem = k.NewChem();
    Io.Println(c.Find("Fe").NameCN);              // 铁
    Io.Println(c.MolarMass("CaCO3"));             // 100.086
    Io.Println(c.SolubilityWord("AgCl"));          // 不

    let r: k.Reaction = c.React("CaCO3", "HCl");
    Io.Println(r.Equation);                        // CaCO3 + 2HCl = CaCl2 + H2O + CO2
    Io.Println(r.Phenomena.Get(0));                // 产生气泡（CO2），固体逐渐溶解
    Io.Println(c.PH(0.01));                        // 2.0
}
```

## 规则引擎覆盖范围

`React(a, b)` 先按金属/酸/碱/盐/氧化物/水分类，命中第一条教材规则后自动配平：

- 金属 + 酸 → 盐 + H₂（只在金属活动性顺序里排在氢之前；Cu + HCl 会明确拒绝并说明原因）
- 酸 + 碱 → 盐 + H₂O（放热）
- 酸 + 碳酸盐 → 盐 + H₂O + CO₂↑（气泡）
- 酸 + 金属氧化物 → 盐 + H₂O（CuO 变蓝、Fe₂O₃ 变黄）
- 碱 + 非金属氧化物 → 盐 + H₂O（CO₂ 使石灰水变浑浊）
- 金属 + 盐 → 新金属 + 新盐（Fe + CuSO₄ → FeSO₄ + Cu，溶液由蓝变浅绿）
- 盐 + 盐 / 碱 + 盐 → 复分解，只有生成沉淀才发生（靠溶解性表判定）
- 燃烧：C / S / H₂ / P / Mg / Fe / CxHy + O₂
- 分解：CaCO₃、H₂O₂、NaHCO₃、KMnO₄、H₂CO₃

现象文案直接面向游戏表现：`生成白色沉淀（AgCl）`、`产生气泡（CO2）`、
`铁表面析出红色铜，溶液由蓝色变浅绿色`。

## 配平原理

`Balance` 构造“元素 × 物质”矩阵（反应物取正、生成物取负），用**矩形矩阵的 RREF** 求零空间并把
最后一种物质钉成 1，再把浮点解放大成最小正整数（倍数搜索到 400，再除最大公约数）。
必须用矩形 RREF：`AgNO₃ + NaCl → AgCl + NaNO₃` 有 5 个元素行、只有 4 种物质，方阵解法会判奇异。

```
H2 + O2 = H2O                     -> 2 H2 + O2 = 2 H2O
Fe + O2 = Fe3O4                   -> 3 Fe + 2 O2 = Fe3O4
CH4 + O2 = CO2 + H2O              -> CH4 + 2 O2 = CO2 + 2 H2O
AgNO3 + NaCl = AgCl + NaNO3       -> 1 1 1 1
```

## 化学式解析

`Counts` 支持多字母元素符号、嵌套括号和水合物：

| 输入 | 结果 |
| --- | --- |
| `H2O` | H2 O1 |
| `Fe2(SO4)3` | Fe2 S3 O12 |
| `CuSO4·5H2O` | Cu1 S1 O9 H10 |
| `Ca(OH)2` | Ca1 O2 H2 |

## 已知边界

- 45 个元素（1–36 号 + Ag Sn I Ba Au Hg Pb），其余 `Z = 0` / `Known = false`。
- 22 个常见离子；没有 `MnO4⁻`、`Cr2O7²⁻` 等，所以不建模氧化还原。
- 不做氧化还原半反应配平、不做到平衡常数 / Ksp、除燃烧外不做有机。
- `React` 只覆盖上面列的规则，其余返回 `Ok = false` 并给出中文 `Note`（例如“排在氢之后”）。

## Wang 语言坑

- `Split`/`Keys` 返回 `[string]`，不是 `List<string>`。
- 方法里 `return` 列表元素会报 `E_BORROW_ESCAPE`，要把字段拷进新对象（见 `Find`/`ByZ`）或拷贝集合（`CopyStrs`）。
- 往借用的 `Map` 参数里写会报 `E_BORROW_WRITE`，改成返回新 map（见 `Merged`）。
- 方法接收者是隐式的：写 `fn Build()`，不要写 `fn Build(self)`。
- `Math.Log` 是自然对数，pH 要除 `Math.Log(10.0)`。

## 测试

```bash
wang test
wang run tools/Probe.wang    # 打印一份可读的 API 输出
```

MIT 协议。