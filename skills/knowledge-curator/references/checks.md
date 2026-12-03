# knowledge-curator 变更校验

> 读取时机：阶段 5，或阶段 6 的合并目标写入后。命令使用类 Unix shell、POSIX awk、grep、wc，无独立脚本和额外运行时。

只对本次变更执行。先做敏感模式检查，通过后才能继续；所有检查只输出位置或检查项，不打印正文。工具缺失、文件不可读或命令执行错误均阻塞交付。

## 目标与格式

通过文件工具选定本次实际目标，设置变量；以下示例要求 `kb_root` 已按阶段 0 解析且获得访问授权：

```bash
kb="$kb_root"
dom="前端工程"
f="$kb/知识/$dom/Vite多环境构建.md"
index="$kb/知识/$dom/INDEX.md"
```

新写笔记使用平铺 YAML：`type`、`status`、`updated_at` 为单行标量，`description` 使用非空双引号字符串（内部双引号用 `\"`，不得仅为空白）。可选字段也限单行；既有笔记使用更复杂 YAML 时，使用已具备的 YAML 解析工具验证，无法解析则报告阻塞，不改写其格式来绕过校验。

`type` 与 `status` 的值**必须是中文枚举**（`笔记`/`决策`/`术语`、`草稿`/`生效`/`归档`）。已有笔记的英文 `type` 在本次变更中迁移。旧 `status` 按 [库状态迁移](migrate-status.md) 核对笔记、索引和库规则。

新写文件链接使用标准内联形式 `[说明](相对路径.md)`，可带 `#锚点`；文件名不含空格、括号、换行。已有复杂链接需逐项用文件工具解析验证，不把下方命令未覆盖的语法当作成功。带锚点时这里只验证文件存在，锚点是否存在需另行核对；不能据此声称锚点有效。

## 1. 敏感模式（所有变更文本文件先执行）

以下只报告文件位置。`grep` 的 0 表示命中，1 表示无命中，其他非零表示执行错误。虚构示例或普通键名也可能命中，需结合上下文裁决；未裁决前暂停相关写入，不回显命中内容。

```bash
check_sensitive() {
  grep -Eiq 'sk-(proj-|svcacct-)?[[:alnum:]_-]{16,}|gh[pousr]_[[:alnum:]]{20,}|github_pat_[[:alnum:]_]{20,}|(api[_-]?key|access[_-]?token|refresh[_-]?token|token|password|密码)[[:space:]]*[:=]' "$f"
  result=$?
  case "$result" in
    0) printf '%s\n' "$f: 疑似敏感模式，暂停相关操作"; return 1 ;;
    1) return 0 ;;
    *) printf '%s\n' "$f: 敏感模式检查执行失败"; return 2 ;;
  esac
}
check_sensitive
```

模式检查只能补充阶段 0 的上下文过滤，不能证明没有凭据、客户真名或内部地址。检查器发现已有敏感信息时只报告位置与类型，不自行清理。

## 2. frontmatter 必填字段

检查首行和结束分隔符、必填项恰好出现一次且值合法；不接受正文中的同名字段。日期校验包含月天数与闰年。不打印字段值。

```bash
awk '
function bad(item) { print FILENAME ": frontmatter 检查失败：" item; failed=1 }
function trim(s) { sub(/^[[:space:]]+/, "", s); sub(/[[:space:]]+$/, "", s); return s }
function scalar(s) {
  s=trim(s)
  if (s ~ /^".*"$/) s=substr(s,2,length(s)-2)
  return s
}
function valid_date(s, y,m,d,maxday) {
  if (s !~ /^[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]$/) return 0
  y=substr(s,1,4)+0; m=substr(s,6,2)+0; d=substr(s,9,2)+0
  if (y<1 || m<1 || m>12) return 0
  maxday=31
  if (m==4 || m==6 || m==9 || m==11) maxday=30
  if (m==2) maxday=28+(y%4==0 && (y%100!=0 || y%400==0))
  return d>=1 && d<=maxday
}
NR==1 { if ($0!="---") { bad("首行分隔符"); exit }; next }
$0=="---" { closed=1; exit }
{
  if ($0 ~ /^[[:space:]]*$/ || $0 ~ /^#/) next
  if ($0 !~ /^[A-Za-z_][A-Za-z0-9_-]*:[[:space:]]*[^[:space:]]/) {
    bad("空值或不支持的 YAML 形式"); next
  }
  key=$0; sub(/:.*/, "", key)
  raw=$0; sub(/^[^:]+:[[:space:]]*/, "", raw)
  value=scalar(raw)
  count[key]++
  if (key=="type" && value!="笔记" && value!="决策" && value!="术语") bad("type（取值须为 笔记/决策/术语）")
  if (key=="status" && value!="草稿" && value!="生效" && value!="归档") bad("status（取值须为 草稿/生效/归档）")
  if (key=="updated_at" && !valid_date(value)) bad("updated_at")
  if (key=="description" && (raw !~ /^"([^"\\]|\\.)+"[[:space:]]*$/ || trim(value)=="")) bad("description")
}
END {
  if (!closed) bad("结束分隔符")
  split("type description status updated_at", required, " ")
  for (i=1;i<=4;i++) if (count[required[i]]!=1) bad(required[i] " 缺失或重复")
  exit failed ? 1 : 0
}' "$f"
```

## 3. 活跃笔记的链接、索引与行数

验证所有内联 Markdown 目标（包括 `.md#章节`），要求正文链接本域 `INDEX.md`，域索引恰好登记本笔记一次。长文目录按 [taxonomy.md](taxonomy.md)「长度与结构」核对。既有笔记若使用表格等其他目录格式，按同一契约逐项核对并记录手工结果。查重仍使用阶段 2 的语义判断。

```bash
check_links_and_index() {
  [ -r "$f" ] && [ -r "$index" ] || return 2
  targets=$(awk '
    NR==1 && $0=="---" { yaml=1; next }
    yaml && $0=="---" { yaml=0; next }
    yaml { next }
    /^[[:space:]]*```/ || /^[[:space:]]*~~~/ { fence=!fence; next }
    fence { next }
    {
      line=$0
      while (match(line, /\]\([^)]*\)/)) {
        target=substr(line,RSTART+2,RLENGTH-3)
        if (target ~ /\.md($|#)/) print target
        line=substr(line,RSTART+RLENGTH)
      }
    }
  ' "$f") || return 2
  [ -n "$targets" ] || { printf '%s\n' "$f: 缺少文件链接"; return 1; }
  printf '%s\n' "$targets" | (
    failed=0
    has_index=0
    while IFS= read -r target; do
      link_path=${target%%#*}
      case "$link_path" in
        /*|*://*|file:*|*' '*|*'('*|*')'*) failed=1; continue ;;
      esac
      [ "$link_path" = INDEX.md ] || [ "$link_path" = ./INDEX.md ] && has_index=1
      [ -f "$(dirname "$f")/$link_path" ] || failed=1
    done
    [ "$has_index" -eq 1 ] || failed=1
    [ "$failed" -eq 0 ] || { printf '%s\n' "$f: 文件链接或域索引链接检查失败"; exit 1; }
  ) || return 1
  name=$(basename "$f")
  awk -v target="]($name)" '
    index($0,target) { count++ }
    END { if (count!=1) { print FILENAME ": 笔记登记须恰好一行"; exit 1 } }
  ' "$index" || return 1
}

check_long_structure() {
  awk '
  NR==1 && $0=="---" { yaml=1; next }
  yaml && $0=="---" { yaml=0; body_start=NR; next }
  yaml { next }
  {
    line=$0
    sub(/\r$/, "", line)
    if (match(line, /^ ? ? ?(````*|~~~~*)/)) {
      marker=substr(line, 1, RLENGTH)
      sub(/^ +/, "", marker)
      tail=substr(line, RLENGTH+1)
      if (!fence) {
        fence=length(marker)
        fence_type=substr(marker, 1, 1)
      } else if (substr(marker, 1, 1)==fence_type && length(marker)>=fence && tail ~ /^[[:space:]]*$/) {
        fence=0
      }
      next
    }
    if (fence) next
    if (NR-body_start<=10 && line ~ /^>[[:space:]]*\**(结论|定义)([[:space:]*：:]|$)/) has_answer=1
    if (line ~ /^#{1,6}[[:space:]]/) in_toc=0
    if (line ~ /^##[[:space:]]+/) {
      title=line
      sub(/^##[[:space:]]+/, "", title)
      sub(/[[:space:]]+#+[[:space:]]*$/, "", title)
      sub(/[[:space:]]+$/, "", title)
      if (title=="目录") {
        toc_count++
        if (NR<=60) in_toc=1
      } else {
        headings[NR]=title
      }
      next
    }
    if (in_toc && NR<=60 && line ~ /^[[:space:]]*-[[:space:]]+.+[[:space:]]+·[[:space:]]+L[1-9][0-9]*[[:space:]]*$/) {
      sub(/^[[:space:]]*-[[:space:]]+/, "", line)
      number=line
      sub(/^.*·[[:space:]]+L/, "", number)
      sub(/[[:space:]]+·[[:space:]]+L[0-9]+[[:space:]]*$/, "", line)
      if (line ~ /^\[[^]]+\]\(#[^)]+\)$/) {
        sub(/^\[/, "", line)
        sub(/\]\(#[^)]+\)$/, "", line)
      }
      if (number+0 in entries) duplicate=1
      entries[number+0]=line
      entry_count++
    }
  }
  END {
    if (NR<=150) exit 0
    if (!has_answer) {
      print FILENAME ": 长文须在正文前 10 行给出结论或定义"
      exit 1
    }
    if (toc_count!=1 || !entry_count || duplicate) {
      print FILENAME ": 长文须在文件前 60 行放置唯一的 ## 目录及有效条目"
      exit 1
    }
    for (number in entries) {
      if (!(number in headings) || entries[number]!=headings[number]) mismatch=1
    }
    for (number in headings) if (!(number in entries)) mismatch=1
    if (mismatch) {
      print FILENAME ": 长文目录须覆盖各二级章节，且标题和行号一致"
      exit 1
    }
    if (NR>600) print FILENAME ": 提示：可考虑按章节拆为系列"
  }' "$f"
}
check_links_and_index && check_long_structure
```

正文内联代码、引用式链接、编码路径或更复杂围栏可能需要文件工具补充核对；不支持的语法不得仅凭本命令报告通过。索引新登记统一使用 `[说明](文件名.md)`，重定向 stub 从索引移除。

## 4. 密度：description 不得在正文被逐字复述

`description` 是检索钩子，`> 结论` 是答案；两者同义复述即视为注水。取 `description` 原文在正文中做字面查找，命中就要求改写其中一处（通常是 description 改成「现象 + 关键词」）。

```bash
check_restate() {
  d=$(awk 'NR==1 && $0=="---" {y=1; next} y && $0=="---" {exit} y && /^description:/ {sub(/^description:[[:space:]]*/, ""); gsub(/^"|"$/, ""); print}' "$f")
  [ -n "$d" ] || { printf '%s\n' "$f: 取不到 description"; return 2; }
  body=$(awk 'NR==1 && $0=="---" {y=1; next} y && $0=="---" {y=0; next} !y' "$f")
  case "$body" in
    *"$d"*) printf '%s\n' "$f: description 在正文被逐字复述"; return 1 ;;
  esac
  return 0
}
check_restate
```

正文与 `description` 只是部分词重叠时通过这项检查。长文的目录与章节位置按第 3 节核对，条目格式见 `taxonomy.md`「长度与结构」。

---

## 5. 归档与 stub

- 设置 `source_note`、`archive_note` 为实际源路径和未占用归档路径；归档复制后、更新元信息前执行 `cmp -s "$source_note" "$archive_note"`。复制不一致或目标已存在则停止，不覆盖。
- 对归档和 stub 执行敏感模式及 frontmatter 检查。核对归档只改变 `status`、`updated_at` 和新增归档说明，原正文与 History 完整保留；可使用暂存于本次授权临时目录的原文快照做不回显内容的 `cmp`。
- 归档内新增替代链接、stub 内替代链接和完整历史链接逐个用 `test -f` 验证实际相对路径；旧路径 stub 本身不要求域索引登记或链接域索引。历史正文的相对链接按原位置解释，不以归档新目录重新判定。
- 新合并目标执行上述全部活跃笔记检查；源域索引不再含旧笔记登记。处理本次所有受影响索引与根入口，不能只检查一个示例文件。

全部检查成功且阶段 2 查重、阶段 0 上下文过滤已完成，才可报告通过。未覆盖的格式、命令错误或未核实的历史保留情况必须明确记录，不记为通过。
