# 博客分类统一改为英文

## Context
博客分类及文章 `category` 的实际值统一由“技术 / 生活 / 其他”改为 `work / life / others`，分别一一对应。仓库内已有文章全部迁移，不保留中文分类兼容或自动转换逻辑。

## Approach
一次性迁移仓库内文章和分类契约，继续使用现有常量、类型和校验；仅替换作为博客分类的值，不改文章正文中普通中文词汇。仓库外 Obsidian 笔记没有 frontmatter，且用户在导入时通过参数指定分类，因此无需检查或修改仓库外笔记；今后导入使用英文 `--category`。

## Files to modify
- `src/lib/blogTypes.ts`：将 `BLOG_CATEGORIES` 改为 `work`、`life`、`others`，`BlogCategory` 自动同步。
- `content/blog/*.md`：迁移全部 13 篇文章的 frontmatter（包括草稿）；`content/blog/markdown-format-test.md` 中两处以旧分类为例的代码/JSON 也同步更新，不替换其他正文。
- `scripts/import-obsidian-blog.mjs`：同步分类白名单、帮助文字和示例；来源 frontmatter 和 `--category` 均只接受英文，参数仍优先于源文件。
- `README.md`：更新博客列表分类说明。

## Reuse / 影响范围
- `src/lib/blog.ts` 的 `assertFrontmatter` 复用共享常量进行严格校验，错误提示自动更新，无需修改；读取、摘要和静态页面构建会受到校验影响，迁移必须与常量变更一起完成。
- `src/components/blog/BlogIndexView.tsx` 直接使用常量渲染按钮，并以实际值筛选，自动生效，无需修改。
- `src/app/blog/[slug]/page.tsx` 的 JSON-LD `articleSection` 直接使用 `post.category`，将自动变为英文；URL、slug、正文、日期和图片不变，无需重定向。
- `src/app/blog/page.tsx` 的中文描述是自然语言介绍而非分类枚举，保留；`docs/` 未发现分类契约。现有代码库未发现专门的自动化测试套件。
- 导入脚本是独立 Node ESM，现有分类常量与 TypeScript 常量分开维护；本次两处同步，不为这一改动引入新的跨运行时共享模块。

## Steps
- [x] 更新共享分类常量及导入脚本白名单和使用说明。
- [x] 按映射迁移全部仓库内博客 frontmatter 和格式测试文章中的分类示例。
- [x] 更新 README；检查分类相关位置不再残留旧枚举。

## Verification
- [x] 检查 13 篇文章的 frontmatter 分别属于三个英文值，且旧分类只在无关自然语言中出现。
- [x] 运行 `npm run build` 验证所有文章（包含生产环境下的草稿校验）和静态生成。
- [x] 验证博客列表三个筛选按钮、筛选及取消筛选结果；检查文章页 JSON-LD 的 `articleSection` 和原有 URL。
- [x] 用导入脚本 `--help` 和 `--dry-run` 检查英文参数与英文源 frontmatter，验证中文和无效值被拒绝，且 dry-run 不写入文件；确认 `--category` 覆盖源值。
