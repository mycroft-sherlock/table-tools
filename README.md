# 表格工具 · Table Tools

**Two CSV tools that run entirely in your browser. No upload, no install, no account.**

🔗 在线使用：**https://mycroft-sherlock.github.io/table-tools/**

---

## 为什么做这个

两个很具体的场景：

**1. 从系统导出的表格是一团脏数据。**
重复行删不完、空行满屏、单元格前后带空格、中文在 Excel 里打开全是乱码、一列「上海-浦东」想拆成两列。
用 Excel 做这些事要么写公式，要么手点几十次。

**2. 两张表要核对，但 VLOOKUP 会静默出错。**
同一单号在表里出现两次时，VLOOKUP 只取第一行，**而且不报错**。你拿着看起来完全正确的结论去汇报，错了都不知道。
另外 `1,200` 和 `1200.00` 会被当成不同、列顺序不一样就匹配不上。

这两个工具就是为这两件事做的。做成单文件 HTML，因为**目标用户不会装 Python**。

---

## 两个工具

### [表格清洗器](https://mycroft-sherlock.github.io/table-tools/cleaner.html)

去重（整行 / 按列）、删空行、去首尾空格（含全角）、拆列、合并列、删列、
排序（文本 / 数值）、查找替换（支持正则）、分组汇总、撤销 20 步、
GBK 自动识别、导出带 BOM 的 CSV（Excel 打开不乱码）。

### [表格对比器](https://mycroft-sherlock.github.io/table-tools/diff.html)

按主键比对两张表，产出四类结果：只在表 A、只在表 B、值不同、完全一致。

差异定位精确到「哪个单号的哪一列，A 是多少，B 是多少」。
额外检测两个会让 VLOOKUP 静默算错的情况：**重复主键**、**空主键**。
支持数值容差、大小写不敏感、按列名对齐（两表列顺序不同也能对）、导出长表报告。

---

## 三个技术决策

**1. 单文件 HTML，而不是 Python 脚本。**
目标用户是财务、运营、行政——他们不会 `pip install`。给一个需要装环境的工具，等于交付即失效。

**2. 核心逻辑与 UI 分离，构建时内联。**
单文件交付是卖点，但单文件没法测试。所以 `core.mjs` 是独立模块、有 Node 单测，
`build.mjs` 在构建时去掉 `export` 把它内联进 `template.html`。
既有测试覆盖，交付物又只有一个文件。

**3. 不支持 .xlsx，这是刻意的。**
浏览器读 xlsx 要么引入第三方库、要么自己实现 zip+xml 解析。引库就破坏了「无网络请求」这个承诺。
所以引导用户「Excel → 另存为 → CSV UTF-8」。代价是一次另存为，换来的是**文件真的不会离开他的电脑**。

---

## 测试

| 工具 | 单元测试 | 端到端 | 浏览器自检（Edge headless） | 一致性检查 |
|---|---|---|---|---|
| 清洗器 | 30 / 30 | 5 / 5 | 18 / 18 | 24 id / 14 按钮 |
| 对比器 | 22 / 22 | 5 / 5 | 20 / 20 | 13 id / 3 按钮 |

浏览器自检里有一条专门验证 `TextDecoder('gbk')` 能解出「中文」——
因为界面上写着「自动识破 GBK」，如果这条挂了，那就是虚假宣传。

**性能**：清洗器十万行 165 ms；对比器两万行对两万行 53 ms。

---

## 本地开发

```bash
# 清洗器
cd products/csv-cleaner
node --test test.mjs
node --test e2e.mjs
node build.mjs          # → dist/表格清洗器.html
node check.mjs

# 对比器
cd products/diff-tool
node --test test.mjs
node --test e2e.mjs
node build.mjs          # → dist/表格对比器.html
node check.mjs
```

浏览器自检（需要 Edge）：

```bash
node make_selftest.mjs
msedge --headless=new --disable-gpu --no-sandbox --virtual-time-budget=4000 \
  --dump-dom "file:///.../dist/_selftest.html" | grep SUMMARY
```

---

## 隐私

没有后端，没有分析脚本，没有 Cookie，没有第三方请求。
`cleaner.html` 和 `diff.html` 里没有任何 `fetch` / `XMLHttpRequest` / `<script src>`。
断网打开，功能完全一样。想验证就按 F12 看 Network 面板。

---

## 需要定制

批量处理几百个文件、按公司规则自动分类、多表交叉核对、接内部系统自动跑 ——
这些成品工具做不到的部分可以单独做。

**zqc080224@outlook.com**

---

## License

MIT
