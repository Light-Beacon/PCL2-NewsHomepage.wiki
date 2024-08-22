# 新闻主页 API
## API 使用说明
为了方便广大主页创作者或其它开发者，新闻主页推出新闻主页 API 来方便各位获取一些新闻主页的资源。

你可以使用轮询来访问新闻主页 API，但访问频率不得超过 6qph。

## API 列表
### 版本信息
#### 最新版本信息
##### 简介
返回最新快照版本（如有）和最新正式版本的卡片相关信息，可用于构建 `MyButton` 等控件展示新版本信息并获取新闻主页对应的版本详情主页链接

```
GET: https://news.bugjump.net/apis/versions/latest
```

当最新版本为正式版本时不会返回快照版本。

##### 可选参数
|参数名称|参数类型|参数位置|参数描述|
|---|---|---|---|
|`ascii`|bool|query|强制将返回内容中非 ascii 字符（如中文字符）转义|

##### 返回
返回内容为 Json 格式（`application/json`）

|字段|描述|
|---|---|
|`snapshot`|最新快照/预发布/发布候选版信息|
|`release`|最新正式版信息|
|`version-id`|版本名称|
|`title`|卡片标题（默认与版本名称相同）|
|`homepage-json-link`|页面 json 链接。使用 PCL 的 `MyButton` 等控件的 `EventData` 设为该链接，点击后进入会该版本的详情页面|
|`version-type`|版本类型（中文）|
|`intro`|版本修改内容简介|
|`version-image-link`|新闻主页中该版本使用的头图地址|
|`server-jar`|官方服务端下载地址|
|`translator`|该版本介绍翻译者（们）|
|`official-link`|官网更新日志链接|
|`wiki-link`|中文 Minecraft Wiki 上该版本页面链接|

##### 示例
发送请求：
```
GET: https://news.bugjump.net/apis/versions/latest
```

示例响应：
```json
{
    "snapshot": {
        "version-type": "快照版",
        "intro": "收纳袋三行 削弱红石随机性 红石左路优先 数据包版本50",
        "version-image-link": "https://image.stapxs.cn/i/2024/08/21/24w34a-1170x500-1.jpg",
        "server-jar": "https://piston-data.mojang.com/v1/objects/ff16e26392a5ced7cfe52ffdc5461cd646b9b65d/server.jar",
        "translator": "最亮的信标",
        "official-link": "https://minecraft.net/article/minecraft-snapshot-24w34a",
        "wiki-link": "https://zh.minecraft.wiki/w/24w34a",
        "version-id": "24w34a",
        "title": "24w34a",
        "homepage-json-link": "https://news.bugjump.net/VersionDetail.json?ver=24w34a"
    },
    "release": {
        "version-type": "正式版",
        "intro": "增加了索西语与白俄罗斯语",
        "version-image-link": "https://image.stapxs.cn/i/2024/08/08/1.21.1_1170x500-1.jpg",
        "server-jar": "https://piston-data.mojang.com/v1/objects/59353fb40c36d304f2035d51e7d6e6baa98dc05c/server.jar",
        "translator": "最亮的信标",
        "official-link": "https://minecraft.net/article/minecraft-java-edition-1-21-1",
        "wiki-link": "https://zh.minecraft.wiki/w/Java版1.21.1",
        "version-id": "1.21.1",
        "title": "1.21.1",
        "homepage-json-link": "https://news.bugjump.net/VersionDetail.json?ver=1.21.1"
    }
}
```

## 可能出现的错误
### 503
```json
{
    "code": "503",
    "info": "Service Temporarily Unavailable",
    "detail": "Request Limit May Reached"
}
```
你的访问频率过高，服务器拒绝响应你的请求
