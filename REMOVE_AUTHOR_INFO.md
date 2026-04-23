# 去除原作者个人信息方法论

> 本文档记录从 ACGTI 项目中系统化去除原作者个人信息、版权声明及 GitHub 相关展示的完整方法论，供后续同步最新代码时复用。

---

## 一、清理范围定义

### 需要去除的内容

| 类别 | 说明 |
|:-----|:-----|
| 作者实名 | 姓名（如 "Li Tianxing"、"李天行"） |
| 作者网名 | GitHub 用户名（如 "tianxingleo"）、个人网站域名 |
| 版权归属 | Copyright 行中原作者姓名 |
| 个人链接 | 小黑盒、B站、小红书、GitHub 个人主页等社交链接 |
| 赞助/打赏 | 微信/支付宝收款码、赞助页面二维码、FUNDING.yml |
| 鸣谢信息 | 第三方贡献者的个人网站链接（如 saurlax.com） |
| GitHub 展示 | 导航栏 Star 按钮、首页/关于页/结果页/赞助页的 GitHub CTA 区块、社区讨论区块、分享海报中的 GitHub 链接 |
| 页脚导航 | 底部的首页/测试/角色/关于/赞助等快捷链接 |
| README | 原作者署名、Star History、贡献者图、时间线中的个人博客链接 |

### 需要保留的内容

- 项目名称 "ACGTI"
- Apache License 2.0 协议文本（版权归属改为 "ACGTI Project"）
- 功能性代码逻辑
- 角色数据、题目数据
- 国际化框架和翻译键结构（值可清空）

---

## 二、按文件逐一操作清单

### 2.1 根目录文件

| 文件 | 操作 |
|:-----|:-----|
| `LICENSE` | 将末尾 `Copyright XXXX 原作者名` 改为 `Copyright XXXX ACGTI Project` |
| `NOTICE` | 重写为简洁的三行：项目名 + 版权 + 许可证声明，去除原作者、原仓库链接 |
| `README.md` | 精简为基本说明（项目介绍 + 本地开发 + 开源协议），去除作者署名、Star History、贡献者图、时间线、赞助二维码、个人链接 |
| `.github/FUNDING.yml` | 清空赞助链接：`custom: []` |

### 2.2 核心组件 `src/App.vue`

1. **删除 `authorSocialLinks` 数组**的内容（小黑盒/B站/小红书/GitHub），保留空数组 `[]`
2. **导航栏 `<nav>`**：
   - 删除 GitHub Star 按钮（含 GitHub SVG 图标的 `<a>` 标签）
   - 删除社区讨论链接（`/discussions` 外链）
   - 删除赞助链接（`to="/sponsor"`）
3. **页脚 `<footer>`**：
   - 删除整个 `footer-content` 区域（测试/项目/提醒/状态/开源等栏目）
   - 删除 `footer-social` 区域（首页/测试/角色/关于/赞助快捷链接）
   - 删除作者社交链接区块 `author-social-section`
   - 删除 saurlax/SoWiEee 等鸣谢信息
   - 仅保留 `footer-bottom` 中的版权行 + 备案号

### 2.3 首页 `src/pages/HomePage.vue`

1. 删除 **GitHub Star CTA 区块**（含 `ossTitle`、`ossCopy`、GitHub 链接按钮、Issue 链接）
2. 删除 **Community Discussion 区块**（含社区卡片、`/discussions` 链接）
3. JSON-LD 中 `url` 和 `target` 改为本地地址或删除

### 2.4 首页 Hero `src/components/home/HeroSection.vue`

1. 删除 Hero 区的 GitHub Star 按钮（`hero-button-alt`），仅保留"开始测试"按钮

### 2.5 关于页 `src/pages/AboutPage.vue`

1. JSON-LD `author` 字段：`Person` → `Organization`，去除个人 name/url
2. 删除 GitHub Star 按钮（`.github-btn`）
3. 删除 GitHub Issue 反馈链接
4. `url` 字段去除原个人域名

### 2.6 结果页 `src/pages/ResultPage.vue`

1. 删除结果操作区的 GitHub Star 按钮
2. 删除 Discussion 讨论区块（`discussion-section`）
3. 删除侧边栏的开源项目卡片（`project-card`，含 GitHub 链接和 Issue 链接）

### 2.7 赞助页 `src/pages/SponsorPage.vue`

1. 删除 GitHub Star 按钮

### 2.8 分享海报 `src/components/SharePoster.vue`

1. 删除页脚中的 GitHub 链接文字和原域名文字

### 2.9 SEO / 分享工具

| 文件 | 操作 |
|:-----|:-----|
| `src/composables/useSeo.ts` | `SITE_URL` 改为目标地址 |
| `src/composables/useShare.ts` | `siteUrl` 改为目标地址 |
| `index.html` | `<link rel="canonical">` 改为目标地址 |

### 2.10 国际化 `src/i18n/messages.ts`

> 此文件内容最多，但大部分文案引用的 UI 组件已被删除，不会显示。关键处理：

1. **搜索并替换**所有 `tianxingleo` → 目标用户名
2. **搜索并替换**所有 `acgti.tianxingleo.top` → 目标地址
3. **搜索并替换**所有 `tianxingleo.top` → 目标地址
4. **清空** `saurlaxCreditBefore` 和 `saurlaxCreditAfter` 的值为空字符串（四语言）
5. `shareFooterProject` 中的 GitHub 链接更新
6. FAQ 条目中的原官网地址更新

---

## 三、批量替换命令参考

```bash
# 在项目根目录执行

# 1. 替换所有原作者 GitHub 用户名（按需调整目标）
find src/ -type f \( -name '*.vue' -o -name '*.ts' \) -exec sed -i 's|tianxingleo/ACGTI|xvfeiran/ACGTI|g' {} +

# 2. 替换所有原域名
find src/ -type f \( -name '*.vue' -o -name '*.ts' \) -exec sed -i 's|acgti\.tianxingleo\.top|github.com/xvfeiran/ACGTI|g' {} +

# 3. 替换个人博客域名
find src/ -type f \( -name '*.vue' -o -name '*.ts' \) -exec sed -i 's|tianxingleo\.top|github.com/xvfeiran/ACGTI|g' {} +

# 4. 清空 saurlax 鸣谢（四语言）
sed -i "s|saurlaxCreditBefore: '特别鸣谢 '|saurlaxCreditBefore: ''|g" src/i18n/messages.ts
sed -i "s|saurlaxCreditAfter: ' 提供 GPT-5.4 Token 支持'|saurlaxCreditAfter: ''|g" src/i18n/messages.ts
# 繁中/英文/日文类似处理
```

---

## 四、验证清单

完成所有修改后，执行以下验证：

```bash
# 1. 搜索残留的原作者引用
grep -rn 'tianxingleo\|Li Tianxing\|李天行' src/ --include='*.vue' --include='*.ts' --include='*.json'

# 2. 搜索残留的 GitHub 可见链接（排除 canonical 等不可见标签）
grep -rn 'href="https://github' src/pages/ src/components/ src/App.vue --include='*.vue'

# 3. 搜索残留的社交链接
grep -rn 'xiaoheihe\|b23\.tv\|xhslink' src/ --include='*.vue' --include='*.ts'

# 4. 搜索残留的 saurlax 链接
grep -rn 'saurlax\.com' src/ --include='*.vue' --include='*.ts'

# 5. 启动开发服务器，抓取首页 HTML 检查可见文字
npm run dev -- --host 0.0.0.0 --port 8085
curl -s http://localhost:8085/ | python3 -c "
import sys, re
html = sys.stdin.read()
matches = re.findall(r'[^<>]*(?:github|GitHub|Star|原作者名|原域名)[^<>]*', html)
for m in matches:
    m = m.strip()
    if m and len(m) < 200:
        print(repr(m))
"
```

---

## 五、注意事项

1. **不要删除翻译键本身**，只清空或替换值，避免 TypeScript 报错
2. **保留 `.github/` 工作流文件**（CI/CD 配置），只修改 FUNDING.yml
3. **保留 `socialIcons.ts`** 数据文件（删除引用即可，文件本身不影响页面）
4. **每次同步新代码后**，按本文档第二章的清单逐一检查，重点关注意新增的 Vue 组件和 i18n 条目
5. **备案号**位于 `src/App.vue` 的 `footer-bottom` 中，格式：
   ```html
   <a href="https://beian.miit.gov.cn/" target="_blank" rel="noopener noreferrer" style="color: inherit; text-decoration: none;">湘ICP备2026014578号</a>
   ```
