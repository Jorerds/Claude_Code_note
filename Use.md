# 个人遇到的坑

## 1.模型的配置问题

在初次配置后与claude code对话时，出现了以下的提示错误：

```bash
Please run /login · API Error: 401 invalid access token or token expired
```

这个时候先确认aip-key以及base URL没出错，然后将这段配置放到这个目录文件下：`C:\Users\[你的用户名]\.claude\settings.json`

```json
{
  "env": {
    "ANTHROPIC_API_KEY": "你的API_KEY",
    "ANTHROPIC_BASE_URL": "你的base url",
    "ANTHROPIC_MODEL": "模型名称"
  },
  "hasCompletedOnboarding": true
}
```

这里我用了阿里百炼平台的，所以我的配置如下：

```json
{
  "env": {
    "ANTHROPIC_API_KEY": "我的百炼API_KEY",
    "ANTHROPIC_BASE_URL": "https://dashscope.aliyuncs.com/apps/anthropic",
    "ANTHROPIC_MODEL": "qwen3.5-plus"
  },
  "hasCompletedOnboarding": true
}
```


