# GitHub 工单

安装并已认证 `gh` 时使用它；它处理认证、速率
限制和 JSON。退回使用 curl 调用公开 API，再退回为人类伙伴
自行打开的 URL。

## 搜索

```bash
gh search issues --repo obra/superpowers --limit 10 "<terms>" \
  --json number,state,title --jq '.[] | "\(.number)\t\(.state)\t\(.title)"'
```

无 `gh`（未认证，每分钟 10 次请求）：

```bash
curl -s -H "Accept: application/vnd.github+json" \
  "https://api.github.com/search/issues?q=repo:obra/superpowers+is:issue+<url-encoded terms>&per_page=10" \
  | jq -r '.items[] | "\(.number)\t\(.state)\t\(.title)"'
```

无 curl 时，交出 `https://github.com/obra/superpowers/issues?q=<terms>`。

## 提交

把填写好的 `templates/issue.md` 写入工作区，展示确切
文本。批准后：

```bash
gh issue create --repo obra/superpowers --title "<title>" --body-file <path> \
  --label bug --label automated-issue-report
```

提交者没有推送权限时，GitHub 会悄悄丢弃标签，因此
标签仅对协作者生效；模板页脚仍会把工单标记为 skill-filed。
`gh` 无法附加文件：工单创建后，把打包件路径交给人类伙伴，
由其通过浏览器附加。

无 `gh` 时，交出 `bug_report.md` 模板的预填链接，
该模板对任何提交者都会打上 `bug` 标签：

```
https://github.com/obra/superpowers/issues/new?template=bug_report.md&title=<url-encoded title>&body=<url-encoded body>
```

GitHub 拒绝超过约 8000 字符的 URL；超过后，只发送
带标题的链接，并告知人类伙伴从文件中粘贴正文。
