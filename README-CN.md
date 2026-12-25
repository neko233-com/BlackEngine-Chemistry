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

## 氧化还原（酸性介质）

`BalanceIon` 在元素矩阵之外**多加一行电荷平衡**，并支持把电子 `e` 当成一个物种，所以半反应能靠
零空间自动解出来，而不是背表：

| 调用 | 结果 |
| --- | --- |
| `HalfReduction("MnO4")` | `MnO4 + 8H + 5e = Mn2 + 4H2O`，`Electrons = 5` |
| `HalfReduction("Cr2O7")` | `Cr2O7 + 14H + 6e = 2Cr3 + 7H2O`，`Electrons = 6` |
| `HalfOxidation("Fe2")` | `Fe2 = Fe3 + e`，`Electrons = 1` |
| `Redox("MnO4", "Fe2")` | `MnO4 + 5Fe2 + 8H = Mn2 + 5Fe3 + 4H2O` |
| `Redox("Cr2O7", "Cl")` | `Cr2O7 + 6Cl + 14H = 2Cr3 + 3Cl2 + 7H2O` |

坑在这里：离子式把电荷写成尾随数字（`Fe3` = Fe³⁺、`SO4` = SO₄²⁻），直接数原子会把 `Fe3` 读成
三个铁。`AtomFormula` 只在“尾数等于表中电荷”时去掉末位——`Fe3`→`Fe`，而 `MnO4` 的 4 ≠ 1，
保留为 4 个氧。没有这一步，`MnO4⁻` 的半反应会解出 `2MnO4 + 16H + 12e = Mn2 + 8H2O`（锰不平）。

## 接引擎（`src/Adapter.wang`）

| 函数 | 用途 |
| --- | --- |
| `PhenomenonCode(text)` | 现象文本 → `FX_*` 效果码（沉淀/气泡/褪色/变色/放热/气味） |
| `EventOf(reaction)` | 整条反应选一个最强表现：沉淀 > 气泡 > 其他 |
| `PackCoefs(reaction)` | 系数转 float 列表，渲染侧直接用来定气泡量 |
| `GasMoles(reaction)` | 生成气体总摩尔数，用于气球/冒泡动画 |

## 已知边界

- 45 个元素（1–36 号 + Ag Sn I Ba Au Hg Pb），其余 `Z = 0` / `Known = false`。
- 29 个离子，含 `MnO4⁻`、`Cr2O7²⁻`、`CrO4²⁻`、`ClO⁻`、`S2O3²⁻`。
- 氧化还原只做**酸性介质**：这是高中教材的范围，硬凑碱性通道会教出错误产物。
- 不做平衡常数 / Ksp、不做电极电势计算、除燃烧外不做有机。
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

## 网络同步 / 确定性

教学化学也得两台手机结果一致，所以 `src/Net.wang` 提供确定性容器与锁步日志：

- `Lab`：两个并行列表（`Species`、`Moles`）加 `Temp`、`Stir`、`Step` 组成烧杯。物种**始终按化学式排序**，收到同样命令的两个端索引完全一致；摩尔数归零的物种会被删掉，加了再减不留痕迹。
- `SnapshotSpecies(l)` / `SnapshotData(l)` / `l.RestoreFrom(sp, data)`：不做文本解析，名字按字符串走，数值按 `float64` 固定顺序 `[step, temp, stir, n, moles...]`；格式不对整包拒绝。
- `StateHash(l)`：量化状态的 FNV-1a，字符串走固定字母表哈希（Wang 字符串没有字节访问器）。
- `Cmd` / `CmdQueue`：`CMD_ADD`、`CMD_HEAT`、`CMD_STIR`、`CMD_RESET`；`ApplyAt(l, step)` 只应用该步的命令。
- `l.Resim(sp, data, cmds, from, to)`：从第 `from` 步回滚重演，重放 `from + 1 .. to`，`from` 那一步不重放（它已在快照里）。

这里最关键的确定性规则：**永远不要遍历 `Map`**。烧杯里的一切都是有序列表，哈希因此不会因插入顺序漂移。

MIT 协议。