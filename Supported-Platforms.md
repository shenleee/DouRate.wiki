# Supported Platforms / 支持平台

| Platform / 平台 | Title page / 详情页 | Supported browse cards / 支持的浏览卡片 | Notes / 说明 |
| --- | --- | --- | --- |
| Netflix | Yes / 是 | Home, genres, New & Popular, My List, and other recognised rows / 首页、分类、New & Popular、My List 及其他已识别行 | A reliable detail-page result can be reused by the same Netflix catalog ID. / 可靠详情页结果可由同一 Netflix 条目 ID 复用。 |
| Prime Video | Yes / 是 | Recognised homepage and browse cards / 已识别的首页与浏览卡片 | Card labels vary by region and page layout. / 卡片标签会因地区与页面布局而不同。 |
| Disney+ | Yes / 是 | Recognised homepage and browse cards / 已识别的首页与浏览卡片 | Page structure can vary by locale. / 页面结构可能因地区而不同。 |

## What “supported” means / “支持”代表什么

Support means DouRate has a selector and title-extraction path for the current page structure. It does not guarantee every title receives a score: the provider may not have a reliable match, the card may lack metadata, local IMDb data may be unavailable, or Douban may be paused by a verification/rate-limit response.

“支持”指 DouRate 为当前页面结构提供了选择器和片名提取路径，并不保证每一部作品都有评分。可能的原因包括：来源无法可靠匹配、卡片缺少元数据、IMDb 本地数据不可用，或豆瓣因验证／限流而暂停。

## If a platform changes / 如果平台改版

Refresh once after updating DouRate. If a whole supported page still has no overlays, collect the page URL and a screenshot, then report it in the project’s GitHub Issues with the platform and region. Do not share account credentials, cookies, or payment information.

更新 DouRate 后先刷新一次页面。若支持的平台页面整体没有叠加层，请记录页面 URL、平台和地区，并附截图提交到项目 GitHub Issues。不要提供账号密码、Cookie 或付款信息。
