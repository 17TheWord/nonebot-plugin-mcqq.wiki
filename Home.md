# 首页

## 环境

- `Python-3.10` 及以上

## 适配器支持

- `onebot v11`
  - 群聊
- `qq`
  - Bot 涉及的命令请自行报备
  - 频道
    - 互通消息涉及到主动推送，将占用一个主动推送子频道名额
  - 群聊
    - 因主动消息能力问题，关闭主动推送
    - 因权限问题，使用命令与发送消息至服务器必须 `@机器人`

## 关于Rcon

> [!TIP]
> Rcon 相关配置已被移动至对接的 [`鹊桥`](https://github.com/17TheWord/QueQiao)，节省额外端口占用

## 其他

- 支持 [`ChatImage`](https://github.com/kitUIN/ChatImage)

  - 将 nonebot 端配置项 `mc_qq_chat_image_enable` 设为 `true` 即可
  - `Spigot` 仅需客户端安装 `MOD` 即可，~~`Fabric` 与 `Forge` 可能需要服务端也安装 MOD~~。

- [常见问题](https://github.com/17TheWord/nonebot-plugin-mcqq/wiki/6.%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)
