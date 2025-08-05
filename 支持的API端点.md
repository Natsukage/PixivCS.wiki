# 支持的API端点

本页面列出了 PixivCS 当前支持的所有 API 方法和对应的端点路径。

## 认证相关

| 方法名 | 端点路径 | 说明 | 需要认证 |
|--------|----------|------|----------|
| `AuthAsync` | `/auth/token` | 用户认证，获取访问令牌 | 否 |

## 用户相关 API

| 方法名 | 端点路径 | 说明 | 需要认证 |
|--------|----------|------|----------|
| `GetUserDetailAsync` | `/v2/user/detail` | 获取用户详细信息 | 是 |
| `GetUserIllustsAsync` | `/v1/user/illusts` | 获取用户插画作品列表 | 是 |
| `GetUserNovelsAsync` | `/v1/user/novels` | 获取用户小说作品列表 | 是 |
| `GetUserBookmarksIllustAsync` | `/v1/user/bookmarks/illust` | 获取用户收藏的插画 | 是 |
| `GetUserBookmarksNovelAsync` | `/v1/user/bookmarks/novel` | 获取用户收藏的小说 | 是 |
| `GetUserRelatedAsync` | `/v1/user/related` | 获取相关用户推荐 | 是 |
| `GetUserRecommendedAsync` | `/v1/user/recommended` | 获取推荐用户 | 是 |
| `GetUserFollowingAsync` | `/v1/user/following` | 获取用户关注列表 | 是 |
| `GetUserFollowerAsync` | `/v1/user/follower` | 获取用户粉丝列表 | 是 |
| `GetUserMyPixivAsync` | `/v1/user/mypixiv` | 获取用户好友列表 | 是 |
| `GetUserListAsync` | `/v2/user/list` | 获取用户列表 | 是 |
| `GetUserBookmarkTagsIllustAsync` | `/v1/user/bookmark-tags/illust` | 获取用户收藏标签 | 是 |
| `AddUserFollowAsync` | `/v1/user/follow/add` | 关注用户 | 是 |
| `DeleteUserFollowAsync` | `/v1/user/follow/delete` | 取消关注用户 | 是 |
| `EditUserAiShowSettingsAsync` | `/v1/user/profile/edit` | 编辑用户 AI 显示设置 | 是 |

## 插画相关 API

| 方法名 | 端点路径 | 说明 | 需要认证 |
|--------|----------|------|----------|
| `GetIllustDetailAsync` | `/v1/illust/detail` | 获取插画详细信息 | 是 |
| `GetIllustCommentsAsync` | `/v3/illust/comments` | 获取插画评论 | 是 |
| `GetIllustRelatedAsync` | `/v2/illust/related` | 获取相关插画推荐 | 是 |
| `GetIllustRecommendedAsync` | `/v1/illust/recommended` | 获取推荐插画 | 是 |
| `GetIllustFollowAsync` | `/v2/illust/follow` | 获取关注用户的插画 | 是 |
| `GetIllustRankingAsync` | `/v1/illust/ranking` | 获取插画排行榜 | 是 |
| `GetIllustNewAsync` | `/v1/illust/new` | 获取最新插画 | 是 |
| `GetIllustBookmarkDetailAsync` | `/v2/illust/bookmark/detail` | 获取插画收藏详情 | 是 |
| `AddIllustBookmarkAsync` | `/v2/illust/bookmark/add` | 收藏插画 | 是 |
| `DeleteIllustBookmarkAsync` | `/v1/illust/bookmark/delete` | 取消收藏插画 | 是 |
| `GetTrendingTagsIllustAsync` | `/v1/trending-tags/illust` | 获取热门插画标签 | 是 |
| `GetUgoiraMetadataAsync` | `/v1/ugoira/metadata` | 获取动图元数据 | 是 |

## 小说相关 API

| 方法名 | 端点路径 | 说明 | 需要认证 |
|--------|----------|------|----------|
| `GetNovelDetailAsync` | `/v2/novel/detail` | 获取小说详细信息 | 是 |
| `GetNovelTextAsync` | `/webview/v2/novel` | 获取小说正文内容 | 是 |
| `GetNovelCommentsAsync` | `/v3/novel/comments` | 获取小说评论 | 是 |
| `GetNovelRecommendedAsync` | `/v1/novel/recommended` | 获取推荐小说 | 是 |
| `GetNovelSeriesAsync` | `/v2/novel/series` | 获取小说系列 | 是 |
| `GetNovelNewAsync` | `/v1/novel/new` | 获取最新小说 | 是 |
| `GetNovelFollowAsync` | `/v1/novel/follow` | 获取关注用户的小说 | 是 |

## 搜索相关 API

| 方法名 | 端点路径 | 说明 | 需要认证 |
|--------|----------|------|----------|
| `SearchIllustAsync` | `/v1/search/illust` | 搜索插画 | 是 |
| `SearchNovelAsync` | `/v1/search/novel` | 搜索小说 | 是 |
| `SearchUserAsync` | `/v1/search/user` | 搜索用户 | 是 |

## 展示相关 API

| 方法名 | 端点路径 | 说明 | 需要认证 |
|--------|----------|------|----------|
| `GetShowcaseArticleAsync` | `/v1/showcase/article` | 获取展示文章 | 是 |

## 分页相关 API

| 方法名 | 端点路径 | 说明 | 需要认证 |
|--------|----------|------|----------|
| `GetNextPageAsync<T>` | 动态（基于 next_url） | 获取下一页数据 | 是 |

## 图片下载 API

| 方法名 | 说明 | 需要认证 |
|--------|------|----------|
| `DownloadImageAsync` | 下载单个图片到内存 | 否 |
| `DownloadImageToFileAsync` | 下载单个图片到文件 | 否 |
| `GetImageStreamAsync` | 获取图片流 | 否 |
| `DownloadImagesAsync` | 批量下载图片 | 否 |
| `DownloadIllustImagesAsync` | 下载插画的所有图片 | 否 |

## 自定义端点访问

| 方法名 | 说明 | 需要认证 |
|--------|------|----------|
| `RequestCallAsync<T>` | 调用自定义端点，返回强类型对象 | 可配置 |
| `RequestCallStringAsync` | 调用自定义端点，返回原始 JSON 字符串 | 可配置 |

## 说明

1. **需要认证**：标记为"是"的 API 必须在调用 `AuthAsync` 成功后才能使用
2. **端点路径**：相对于 Pixiv API 基础 URL (`https://app-api.pixiv.net`)
3. **分页支持**：大多数列表类型的 API 都支持分页，可以使用 `GetNextPageAsync` 获取下一页数据
4. **参数省略**：表格中未列出详细参数，具体参数请参考方法签名或 IntelliSense 提示