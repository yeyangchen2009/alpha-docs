## Claude Code 安装及网络配置

[Claude Code 要求什么网络才能访问?](https://linux.do/t/topic/761257)

![](https://raw.githubusercontent.com/yeyangchen2009/img_bed/master/ClaudeCode/sp20251022_102021_402.png)

安装命令
`npm install -g @anthropic-ai/claude-code  --registry=https://registry.npmmirror.com`

![](https://raw.githubusercontent.com/yeyangchen2009/img_bed/master/ClaudeCode/sp20251022_103357_646.png)

终端不遵循系统代理，需要单独给终端配置代理，或者使用代理软件的 TUN 模式（虚拟网卡路由模式）。

终端配置的话，在 claude 配置目录下找到或新建配置文件

Win11 路径：
`C:\Users\<YourUsername>\.claude\settings.json`

![](https://raw.githubusercontent.com/yeyangchen2009/img_bed/master/ClaudeCode/sp20251022_151430_548.jpg)
![](https://raw.githubusercontent.com/yeyangchen2009/img_bed/master/ClaudeCode/sp20251022_151439_331.jpg)
![](https://raw.githubusercontent.com/yeyangchen2009/img_bed/master/ClaudeCode/sp20251022_151751_352.png)

端口是代理软件的端口，127.0.0.1 可以换成本机 ip 或者局域网内任何安装代理软件的电脑 ip

```json
{
  "env": {
    "HTTP_PROXY": "http://127.0.0.1:7890",
    "HTTPS_PROXY": "http://127.0.0.1:7890"
  }
}
```

## 首次登录跳过官网认证

[ClaudeCode&智谱 GLM-4.5 环境配置指南](https://blog.51cto.com/u_11884324/14219481)

**使用命令提示符**  
打开命令提示符（无需管理员），并执行以下命令。请确保将 `"刚才复制的GLM_API_Key"` 替换为真实的 API Key。模型种类可选`glm-4.5`和`glm-4.5-air`，自己根据需求替换即可，air 会轻量快速一些。个人建议全部配成最强的`glm-4.5`，如下：

```sh
setx ANTHROPIC_AUTH_TOKEN "复制的GLM_API_Key"
setx ANTHROPIC_BASE_URL "https://open.bigmodel.cn/api/anthropic"
setx ANTHROPIC_MODEL "glm-4.5"
setx ANTHROPIC_SMALL_FAST_MODEL "glm-4.5"
```

注意：setx 命令设置的是永久环境变量，但只对新打开的命令行窗口生效。当前窗口需要关闭后重开才能读取到新变量。

![](https://raw.githubusercontent.com/yeyangchen2009/img_bed/master/ClaudeCode/sp20251023_130411_177.png)

**首次启动**：在首次运行时，程序会提示您选择登录方式。请选择 **“Anthropic Console account”**。

由于我们通过环境变量注入了 API Key，这里选择‘Anthropic Console account’，程序会自动从环境变量中读取密钥信息，从而跳过官方的登录流程。

![](https://raw.githubusercontent.com/yeyangchen2009/img_bed/master/ClaudeCode/sp20251022_164508_371.jpg)

进入到安全提示页面，直接回车
提示你是否要信任当前工作目录，选择 Yes 即可
登录成功，会显示如下界面。可以看到`API Base URL`是我们刚才配置好的。
完成以上步骤后，就可以开始使用由智谱`GLM-4.5`驱动的`Claude Code`了。

![](https://raw.githubusercontent.com/yeyangchen2009/img_bed/master/ClaudeCode/sp20251022_163759_400.png)
