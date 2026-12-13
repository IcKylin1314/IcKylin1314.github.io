---
title: QChatGPT
date: 2024-08-10 18:20:13
cover: https://tse3-mm.cn.bing.net/th/id/OIP-C.8fRQEaGygG-tmQoI15DsXwAAAA?w=316&h=180&c=7&r=0&o=5&dpr=1.5&pid=1.7
categories: 技术文档
tags: QChatGPT


---

## 部署QChatGPT

自备注册 一个当作机器人的QQ号

**方法：**

**1.**手动部署（推荐，可以在所有平台上使用）

**2.**Docker部署（仅推荐在Linux上使用）。

本次总结的方案采用手动部署

请使用Python 3.10.1（不包含3.10.0）及以上版本，推荐3.10.9版本，没有Python的需自行安装，参考[此教程](https://qchatgpt.rockchin.top/posts/deploy/qchatgpt/more-details/python.html)

**安装主程序**

1. 克隆此项目（按照下方命令，需要安装 Git） 或 前往[Releaseopen in new window](https://github.com/RockChinQ/QChatGPT/releases)页面下载最新版本的压缩包（推荐）并解压


   git clone https://github.com/RockChinQ/QChatGPT
   cd QChatGPT

项目克隆到本地成功后可以使用电脑自带的cmd，保险起见管理员身份运行

2. 安装依赖


   pip3 install -r requirements.txt

或者使用清华源

    pip3 install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple some-package


3.  运行一次主程序，生成配置文件

python main.py 也是可以的

    python3 main.py


> 如果输入上面的指令无反应，并且你确认你已经装了python，则可以尝试使用`python main.py`，总之`python`是你启动的python的命令，可以使用 `python --version` 查看你的python版本。下同。

提示如下信息


      ___   ___ _         _    ___ ___ _____
     / _ \ / __| |_  __ _| |_ / __| _ \_   _|
    | (_) | (__| ' \/ _` |  _| (_ |  _/ | |
     \__\_\___|_||_\__,_|\__|\___|_|   |_|
    
    ⭐️开源地址: https://github.com/RockChinQ/QChatGPT
    📖文档地址: https://q.rkcn.top
    
    以下文件不存在，已自动生成，请按需修改配置文件后重启：
    - plugins/__init__.py
    - plugins/plugins.json
    - data/config/command.json
    - data/config/pipeline.json
    - data/config/platform.json
    - data/config/provider.json
    - data/config/system.json
    - data/config/sensitive-words.json
    - data/scenario/default.json


接下来请查看[部署消息平台](https://qchatgpt.rockchin.top/posts/deploy/platforms/)页。

## 部署消息平台

本次方案采用aiocqhttp中的Lagrange

**介绍**

**.可选的平台适配器**

QChatGPT 需要一个中间程序，处理 QQ 等 IM 的协议（大部分是逆向工程）。  
以下平台任选，也可以配置多个，QChatGPT支持同时接入一个或多个平台：

**推荐**

*   aiocqhttp（QQ）：[aiocqhttp适配器教程](https://qchatgpt.rockchin.top/posts/deploy/platforms/aiocqhttp/)

*   QQ官方API（QQ群、QQ频道）：[QQ 官方 API 部署教程](https://qchatgpt.rockchin.top/posts/deploy/platforms/official.html)

**不推荐**

以前流行的框架，现在长期不再维护或被腾讯严重围追堵截，不推荐使用：

*   Mirai（QQ）：[Mirai部署教程](https://qchatgpt.rockchin.top/posts/deploy/platforms/mirai.html) (使用旧版协议，风控严重)

*   go-cqhttp（QQ）：[go-cqhttp部署教程](https://qchatgpt.rockchin.top/posts/deploy/platforms/gocq.html)（使用旧版协议，[官方停止维护open in new window](https://github.com/Mrs4s/go-cqhttp?tab=readme-ov-file#%E9%87%8D%E8%A6%81%E4%BF%A1%E6%81%AF)）

aiocqhttp适配器系列教程

[**OneBot 11** **协议**](https://qchatgpt.rockchin.top/#onebot-11-%E5%8D%8F%E8%AE%AE)

OneBot 是用于接入多种消息平台的标准化协议，详细介绍：[https://onebot.dev/open in new window](https://onebot.dev/)

以下消息框架可以通过 OneBot 11 协议接入，需选择使用`aiocqhttp`作为适配器，修改`data/platform.json`配置文件，在`platform-adapters`字段中添加以下内容（如果已经有aiocqhttp的适配器，可以直接将其enable改为true）：

    {
        "adapter": "aiocqhttp",
        "enable": true,
        "host": "0.0.0.0",
        "port": 8080,
        "access-token": ""
    }


## Lagrange介绍

Lagrange 是一个 QQNT 协议逆向工程框架，比 Shamrock 或 Mirai 更加轻便，在目前也较为稳定。通过 OneBot 11 协议接入，需选择使用`aiocqhttp`作为适配器，填写配置时可参考 Shamrock 的方式。

可选平台（需要.NET 8 or 7支持）：

*   Mac OS 也可使用

*   Linux Ubuntu 22.04，Debian 12应该都可以

*   Windows 10,11,Server2019及以上

### 环境配置

安装.NET 8运行时，[点击直达微软官网下载](https://dotnet.microsoft.com/zh-cn/download/dotnet/thank-you/runtime-desktop-8.0.4-windows-x64-installer)

### 部署步骤

以下仅提供 Windows 上的大致步骤，详细步骤或其他平台请参考 [Lagrange官方文档](https://lagrangedev.github.io/Lagrange.Doc/Lagrange.OneBot/)

进入官方文档后点击 快速部署&配置 再点击nightly选择你电脑兼容的.zip文件下载

解压你所下载的zip，打开到有Lagrange.OneBot.exe的目录，在此目录下打开cmd命令提示符，输入

    .\Lagrange.OneBot


这个过程要在2分钟内完成，失败请删除运行产生的all文件，再重新运行

运行一次，如果输出了一个二维码，即可直接用机器人号扫码登录（若二维码显示不清楚，可以到lagrange的data目录下寻找图片文件）。

若无法登录，请检查是否正常填写了lagrange配置文件appsettings.json中的签名地址 SignServerUrl ，签名地址请到lagrange文档中寻找。

## [修改配置](https://qchatgpt.rockchin.top/posts/deploy/platforms/aiocqhttp/lagrange.html#%E4%BF%AE%E6%94%B9%E9%85%8D%E7%BD%AE)

需要配置 Lagrange 以让其连接上 QChatGPT，请编辑 Lagrange 的配置文件 appsettings.json，确保 Implementations 中的连接配置符合下图内容：

保留这一个就可以了

![image](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/yBRq1Mv8N84yqdv1/img/ba784a25-4250-44d3-85e4-e1125dad3762.png)

配置连接

其中 Type 必须为 `ReverseWebSocket`;  
Host 为 QChatGPT 运行的主机 IP，若在同一主机上，可以写 `127.0.0.1`;  
Suffix 必须为 `/ws`

### 填写配置信息

**provider.json**

修改此配置文件以设置所连接的 AI 提供商的相关信息，目前支持 `openai(GPT)`, `anthropic(claude)`, `moonshot(月之暗面)` 三种接口及对应模型。

> 如果你没有OpenAI API Key，你可以[在此获取open in new window](https://ai.lazyshare.top/)

以下仅讲解启用 OpenAI 接口的方式，具体设置方法请查看 [配置详解模块的`provider.json` 页](https://qchatgpt.rockchin.top/posts/config/provider.html)。

编辑 `data/provider.json`，在`keys`\->`openai`中添加你的 OpenAI API Key，例如：

        "keys": {
            "openai": [
                "sk-AAAAAAAAAAAABBBBBBBBBBBBCCCCCCCCCCCCCDDDDDDDDD"
            ],
            "anthropic": [],
            "moonshot": [],
            "deepseek": []
        },


如果你使用的是中转站，或者其他兼容 OpenAI 格式的平台，请将`requester`\->`openai-chat-completions`\->`base-url`设置为你的中转站地址。例如：

地址后记得加`/v1`。

切记不要用需要“科学”上网的api接口地址，可能会被拦截

            "openai-chat-completions": {
                "base-url": "https://api.example.com/v1",
                "args": {},
                "timeout": 120
            },


最后，将`model`改为你想要使用的模型，例如：

        "model": "gpt-4o",


[**system.json**](https://qchatgpt.rockchin.top/posts/deploy/config.html#system-json)

在 `data/system.json` 中修改 `admin-sessions`，添加 `person_你的QQ号` 把你设置为管理员，例如：

        "admin-sessions": [
            "person_1010553892"
        ],

然后分别依次在Qchat和Lagrange文件中含有main.py文件的目录中打开cmd，运行python main.py,接下来就可以@机器人 聊天了
