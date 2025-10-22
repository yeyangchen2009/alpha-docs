
| 在线工具 | 
|----------|
| <a href="../html/bass.html">B站字幕转文字稿</a>  |
| <a href="../html/merge.html">文件合并</a>  |
| <a href="../html/split.html">MarkDown拆分</a>  |


## git

```sh

git remote -v

git push origin main
git push github main
git push gitee main


powershell

git add .

git commit -m "更新xxx"

git push origin main

## 一次性

git add .; git commit -m "更新 xxx"; git push origin main

```

## Claude Code 安装及网络配置

[Claude Code要求什么网络才能访问?](https://linux.do/t/topic/761257)

![](../img/ClaudeCode/sp20251022_102021_402.png)

安装命令
`npm install -g @anthropic-ai/claude-code  --registry=https://registry.npmmirror.com`

![](../img/ClaudeCode/sp20251022_103357_646.png)

终端不遵循系统代理，需要单独给终端配置代理，或者使用代理软件的TUN模式（虚拟网卡路由模式）。

终端配置的话，在claude配置目录下找到或新建配置文件

Win11 路径：
`C:\Users\<YourUsername>\.claude\settings.json`

![](../img/ClaudeCode/sp20251022_151430_548.jpg)
![](../img/ClaudeCode/sp20251022_151439_331.jpg)
![](../img/ClaudeCode/sp20251022_151751_352.png)

端口是代理软件的端口，127.0.0.1可以换成本机ip或者局域网内任何安装代理软件的电脑ip

```json
{
  "env": {
	"HTTP_PROXY": "http://127.0.0.1:7890",
	"HTTPS_PROXY": "http://127.0.0.1:7890"
  }
}
```

