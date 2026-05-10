# Claude_Code安装记录

这里采用了`终端`的安装方式，在安装之前需要将一下前置软件装一下：

1. git

2. Node

## 下面是Claude_Code正式的安装步骤：

### 1.在windows系统下打开PowerShell终端，执行以下命令：

```bash
irm https://claude.ai/install.ps1 | iex
```

> 注意，此方法需要在挂VPN代理的情况下才能使用

在确认网络畅通的情况下执行命令的过程中可能会遇到以下的安装报错：

```bash
× Installation failed

Failed to fetch version from https://downloads.claude.ai/claude-code-releases/latest: ECONNREFUSED

```

这时候只需要配置一下临时代理即可：

```bash
# 设置临时代理（仅当前窗口有效）
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
$env:HTTP_PROXY = "http://127.0.0.1:7890"
```

最后重新执行一下命令即可

### 2.下载安装完成后，如果不能直接在终端执行`Claude`命令，则需要配置一下环境变量

手动将安装目录添加到`PATH`环境变量即可

### 3.国内绕过校验设置

即便安装完成Claude Code也是无法直接使用，因为它有着校验机制导致国内无法使用，所以需要用到修改配置的方式，来绕过这个校验

#### 修改配置文件

找到C盘下，Claude的json配置文件。路径：`C:\Users\[你的用户名]\.claude.json`，添加以下代码：

```json
"hasCompletedOnboarding":true
```

添加配置完成后，重新启动终端执行`claude`命令即可正常启动。不过这个时候依然无法使用，因为Claude自带的大模型价格比较昂贵（土豪随意），大部分都是接入国产的大模型。

### 4.大模型接入（Claude氪金玩家请忽略）

1. 在你想要使用的大模型供应商的配置页面中找到相应的aip-key等设置，如果没有则创建即可

2. 修改环境变量
   
   + 设置Key：`setx ANTHROPIC_API_KEY "[你的aip-key]"`
   
   + 设置URL：`setx ANTHROPIC_BASE_URL "[你的模型供应商的Base URL]"`
   
   + 设置模型：`setx ANTHROPIC_MODEL "[你的模型]"`

3. 查看参数是否设置成功
   
   + `echo %ANTHROPIC_API_KEY%`
   
   + `echo %ANTHROPIC_BASE_URL%`
   
   + `echo %ANTHROPIC_MODEL%`

此时已经正式接入了大模型，可以进行正常使用了！
