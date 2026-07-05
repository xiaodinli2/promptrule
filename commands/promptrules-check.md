---
description: 扫描哪些规则文件出自 /promptrules、还在不在、改动过没(留存观察)
argument-hint: 要扫描的目录(默认当前项目)
---

# /promptrules-check — 规则采用观察台

查看这个项目里 `/promptrules` 生成过哪些规则、文件还在不在、改动过没。这是最朴素的"留存观察"工具：**无埋点、无后台，纯事后扫描，零成本**。

## 输入
- 扫描目录：`$ARGUMENTS`
- 若上面替换后为空 → 默认扫**当前项目目录**（`.`）。

## 执行
把"扫描目录"（默认 `.`，或用户在 `$ARGUMENTS` 指定的目录）代入下面脚本的 `ROOT`，然后运行：

```bash
ROOT="."   # ← 若用户指定了目录，改成用户给的目录
n=0
while IFS= read -r f; do
  grep -q "由 /promptrules" "$f" 2>/dev/null || continue
  n=$((n+1))
  gen=$(grep -oE '由 /promptrules (生成|追加)于[^。>]*' "$f" | head -1 | sed 's/ *-*$//')
  cnt=$(grep -c '^- ' "$f")
  mt=$(stat -c %y "$f" 2>/dev/null || stat -f %Sm "$f" 2>/dev/null)
  echo "📄 $f"
  echo "   $gen ｜ 文件内 ${cnt} 条列表项 ｜ 最后改动 ${mt%%.*}"
done < <(find "$ROOT" \( -name CLAUDE.md -o -name AGENTS.md \) -not -path "*/node_modules/*" -not -path "*/.git/*" 2>/dev/null)
echo "—— 共 $n 个规则文件出自 /promptrules ——"
```

## 汇报（整理成中文给用户）
1. 一句话总览：共几个规则文件出自 /promptrules、各文件列表项数。
2. 逐项列出：文件路径、生成/追加日期、文件内列表项数、最后改动时间。**如实说明口径**：列表项数是整个文件的 `- ` 行数，若 /promptrules 是往你已有的文件里追加的，这个数字包含你原有的内容——看趋势变化，别当精确的"生成规则数"。
3. 若某文件"最后改动"明显晚于"生成日期"，提示一句："这份被改过——留意是你又加了规则（更深采用），还是把规则推翻了（要警惕）。"
4. 一个都没有时，如实说"这个项目还没有用 /promptrules 生成过规则"。

## 怎么用它看"成功"（提醒用户）
- 这只是事后扫描，不记录任何运行数据。
- 想看"留存"：隔几天再敲一次，对比 **文件还在不在 / 规则条数变没变**。
- 最后改动时间仅作粗略参考（被编辑器碰过也会变），真正算数的是"规则还在、且 AI 真照做"。
