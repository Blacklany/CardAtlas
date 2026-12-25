# CardAtlas

Apple App Store 礼品卡销售渠道目录（iOS，Flutter）。收集全区域正规渠道：官方授权 + 老牌转售，33 个地区、150 个渠道（数据日期见 `assets/data.json`）。

## 免责声明

**本应用仅收集整理公开的礼品卡销售渠道信息供参考，不销售、不代购、不推荐任何商家，不对交易结果负责。** 购买前请自行核实商家资质与卡种，谨防黑卡与诈骗，低价离谱的渠道请勿购买。

> ⚠️ 黑卡警告：正规渠道基本原价或溢价，长期 7 折以下极大概率是盗刷黑卡，拒付后 Apple 可封兑换账号。

分级仅为信息整理，不构成推荐：

- **A 档**：官方 / 授权零售，原价。
- **B 档**：老牌转售，溢价 8%–25% 常见，小额谨慎。
- **待核实**：有疑点或投诉，默认折叠。

注意卡种分化：部分地区（如港区、菲区）Apple Store 礼品卡（买硬件）与 App Store Card（充余额）不能互换；韩/新/马/泰等地区官方无账户余额，市面转售码不要买来付订阅。

## 功能

- 按地区浏览渠道，地区页含注意事项、A/B 分级、待核实折叠
- 搜索、收藏、最近浏览
- 优惠活动页（以商家页面为准）
- 自定义站点（本地保存，标注未经核实）、默认渠道可删除、一键恢复默认
- 报告错误（复制文本）
- 跳转商家前弹免责提示；渠道链接无推荐/联盟参数

## 数据远程更新与巡检

- App 启动时拉取本仓库 `assets/data.json` 最新版（`raw.githubusercontent.com/Blacklany/CardAtlas/main/assets/data.json`），缓存后使用；拉取失败回退内置数据。改数据不用发新版。
- 每日巡检渠道链接可达性，确认失效的标记/修正并同步数据；每周调研新站与优惠，新站核实后才收录（骗子站/黑卡站不收）。
- 地区归属铁律：每个渠道出现在哪个地区，必须有页面证据；无依据宁可不收。

## 安装

Release 提供未签名 IPA（`CardAtlas-unsigned-v1.0.0.ipa`），需用自有证书/签名工具（如 LCSign）签名后安装。Bundle ID `com.black.giftcardatlas`，最低 iOS 15.0。

## 构建

Flutter 3.50.3，`flutter build ios --release --no-codesign`。仓库含 GitHub Actions workflow（`macos-26-intel`）构建未签名 IPA 并发布 Release。

## 许可

MIT（见 LICENSE）。国旗图标来自 flag-icons（MIT，见 `assets/flags/LICENSE.txt`）。

本项目与 Apple Inc. 无关。Apple、App Store 为 Apple Inc. 商标。
