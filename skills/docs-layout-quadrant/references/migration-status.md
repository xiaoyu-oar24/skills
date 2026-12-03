# 存量文档状态迁移（一次性）

> 首次执行 `docs-layout-quadrant` 的存量文档补头和状态统一时读取。常规更新按技能阶段 3 校验本次涉及的文档。

## 1. 盘点

在项目根目录运行下方命令。首次使用 `inventory`，完成修订后将首行的参数换为 `check`。两种模式读取相同范围、报告相同问题，退出码分别为 0（盘点成功）和 0 或 1（校验通过或失败）。命令使用 Ruby 及其 YAML 标准库。环境缺少解析器时，按下方规则逐份核验并说明实际验证方式。

- 检查五个现行象限及 `aidocs/.archive/` 下的 Markdown 文件。现行索引免填文档头。使用元信息表的原子接口文件免填 YAML。两类豁免文件若提供了 YAML，仍校验其中的状态。归档文件必须标注 `status: 归档`。
- 现行功能文档及 ADR 校验最小头四项。正文里的历史字段和代码示例保留原样。

```bash
ruby - inventory <<'RUBY'
require "yaml"
require "date"

mode = ARGV.fetch(0)
abort "参数须为 inventory 或 check" unless %w[inventory check].include?(mode)
abort "请从包含 aidocs/ 的项目根目录运行" unless File.directory?("aidocs")

def issues(path)
  lines = File.read(path, encoding: "UTF-8").lines.map(&:chomp)
  archived = path.start_with?("aidocs/.archive/")
  adr = path.match?(%r{\Aaidocs/specs/决策记录/ADR-\d{4}-.+\.md\z})
  index = File.basename(path) == "INDEX.md"
  interface = path.match?(%r{\Aaidocs/specs/接口文档/[^/]+/[^/]+\.md\z}) &&
    lines.any? { |line| line.match?(/^\s*\|\s*属性\s*\|\s*值\s*\|/) }
  exempt = !archived && (index || interface)
  return exempt ? [] : ["缺 YAML 文档头"] unless lines.first == "---"

  closing = lines.drop(1).index("---")
  return ["缺 YAML 结束分隔符"] unless closing

  source = lines[1, closing].join("\n")
  header = YAML.safe_load(source, permitted_classes: [Date])
  return ["YAML 文档头必须是映射"] unless header.is_a?(Hash)

  issues = []
  keys = YAML.parse(source).root.children.each_slice(2).map { |key, _| key.respond_to?(:value) ? key.value : nil }
  issues << "YAML 文档头含重复字段" unless keys.uniq == keys
  status = header["status"]
  if archived
    issues << "归档目录要求 status: 归档" unless status == "归档"
  elsif !exempt || header.key?("status")
    allowed = adr ? %w[草稿 生效 归档] : %w[草稿 生效]
    issues << "status 缺失、值非法或与位置不符" unless allowed.include?(status)
  end
  unless archived || exempt
    issues << "tier 须为 L1 或 L2" unless %w[L1 L2].include?(header["tier"])
    domain = header["domain"]
    issues << "domain 须为非空文本" unless domain.is_a?(String) && !domain.strip.empty?
    date = header["updated_at"].to_s
    issues << "updated_at 须为有效的 YYYY-MM-DD 日期" unless
      date.match?(/\A\d{4}-\d{2}-\d{2}\z/) && Date.valid_date?(*date.split("-").map(&:to_i))
  end
  issues
rescue Psych::Exception
  ["YAML 文档头无法解析"]
end

roots = %w[reqs specs plan tracking guide .archive]
paths = roots.flat_map { |zone| Dir.glob("aidocs/#{zone}/**/*.md", File::FNM_DOTMATCH) }
failed = false
paths.sort.each do |path|
  next unless File.file?(path)

  problems = issues(path)
  next if problems.empty?

  failed = true
  puts "#{path}：#{problems.join('、')}"
end
puts "状态与文档头校验通过" if mode == "check" && !failed
exit(mode == "check" && failed ? 1 : 0)
RUBY
```

接口项目若约定其他元信息表表头，按项目约定逐条确认豁免，在汇报中说明手工核验的文件。命令执行失败时先处理报错，不能用盘点的退出码代替校验结果。

## 2. 判定与修订

- 已有状态按编写规范 §2.3.1 的映射转换。现行文件缺状态时结合正文判定。待验证用 `草稿`，已有生效依据用 `生效`，明确废弃或被替代的按阶段 3 归档。已归档文件补 `status: 归档`。
- 逐文档填写 `tier`（一般用 `L1`，全量五维用 `L2`）、`domain`（按实际主题）及 `updated_at`（补头日期）。用精确编辑保留其他字段和正文。
- 搬移文档时同步修复链接和索引，批量移动前列出具体清单并取得确认。无参考价值的文档列出待删除路径，说明恢复条件，取得确认后再删除。未跟踪文件和未提交修改不能仅凭 Git 历史恢复。
- ADR 归档时原地保留，使用替代流程同步文档头、双向链接和域索引状态。

## 3. 校验

用 `check` 模式复跑，并执行技能阶段 4 的索引与链接核对。两项通过后在 `aidocs/INDEX.md` 记录迁移日期。此后新文档缺少必填头部即判失败。

