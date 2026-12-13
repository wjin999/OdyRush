# OdyRush

Grand Cinema Sunshine 池袋 IMAX 12 号厅的 Tampermonkey 选座脚本。在座位页自动选择 1–6 人连座，勾选利用规约后进入票种选择页；票种和付款由用户手动完成。

## 功能

- 按 12 号厅座位布局自动选择 1–6 人同排连座，不跨过道
- 选座区域可设为中央区域或全场，可选择是否允许 Premium Class / Grand Class
- 选座完成后自动勾选利用规约并点击“次へ”
- 支持 Ctrl+点击购票链接多开后台标签：同场次标签排队执行，失败时由下一个接替，成功后不再重复
- 可自动关闭由脚本打开的后台失败标签（购票错误、访问拥堵、Cookie 受限）

## 环境要求

- Chrome
- Tampermonkey

## 安装

1. 在 Chrome 安装 [Tampermonkey](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)。
2. 打开 `chrome://extensions`，进入 Tampermonkey 的 **详细信息**，开启 **允许用户脚本**。旧版 Chrome 没有该选项时，按 [Tampermonkey FAQ](https://www.tampermonkey.net/faq.php?locale=en&q=Q209) 开启开发者模式。
3. 打开 [OdyRush.user.js](https://raw.githubusercontent.com/wjin999/OdyRush/main/OdyRush.user.js)，在 Tampermonkey 页面点击 **安装**。

如果链接只显示源码：复制全部代码，在 Tampermonkey 中选择 **添加新脚本**，粘贴后保存。更新时重新打开安装链接即可。

## 使用

1. 打开（或刷新）[池袋影院场次页](https://www.cinemasunshine.co.jp/theater/gdcs/#schedule)，在右上角的 OdyRush 面板中设置选座条件。
2. 找到目标电影的 IMAX 12 号厅场次。需要会员登录时，提前登录。
3. 开放购票后，按住 `Ctrl` 左键点击该场次的购票链接，可连续点击以打开多个后台标签。场次页保持在前台。
4. 脚本在座位页自动选座、勾选利用规约并点击“次へ”。成功的标签标题前会加上 `✅ 已进入下一步`。
5. 切换到该标签，核对场次、座位和价格，手动选择票种并付款。

关闭 **自动选座** 时，在座位页点击面板中的 **自动分析并选座**。运行中可点击 **停止**；停止后已选中的座位不会自动取消。

## 设置

设置自动保存，场次页和购票页共用。

| 设置 | 选项 | 默认 | 说明 |
| --- | --- | --- | --- |
| 人数 | 1–6 | 2 | 同排连续座位 |
| 选座区域 | 中央区域 / 全场 | 中央区域 | 中央区域：G–R 排的中央座块；全场：不限区域，包括 A–F 排和左右座块 |
| 高级座位 | 关闭 / 开启 | 关闭 | 开启后允许选择需加价的 Premium Class（G、N 排中央）和 Grand Class（R 排中央） |
| 自动选座 | 开启 / 关闭 | 开启 | 进入座位页后自动执行 |
| 失败标签 | 自动关闭 / 保留 | 自动关闭 | 是否自动关闭由脚本打开的后台失败标签 |

## 选座规则

- 只选同一排、座号连续、同一座块且同一等级的座位，不跨过道。
- 已售、已选和特殊座位（如亲子座）不会被选中。
- 以 M 排中央为最佳位置，按所在排和偏离中轴的程度计算扣分，选择扣分最低的一组。全部空座时，2 人选择 M20、M21。
- 中央区域内没有符合条件的连座时停止，不会自动扩大到全场。

评分是经验规则，不是官方座位评级。区域范围、评分公式和实现细节见 [docs/selection-rules.md](docs/selection-rules.md)。

## 多标签与失败处理

- 同一场次同一时间只有一个标签执行选座，其余标签排队。前一个失败、停止或被关闭后，由下一个接替；任一标签成功后，其余标签 15 分钟内不再选座。不同场次互不影响。
- 无法识别场次编号时不会自动执行，可手动点击 **自动分析并选座**。
- 购票错误、访问拥堵和 Cookie 受限页面的标签标题会改为 `❌ 购票错误`、`❌ 访问拥堵`、`❌ Cookie 受限`。
- 只有通过 Ctrl+点击打开且处于后台的失败标签才会被自动关闭。前台标签，以及加载中、登录和验证码页面不会被关闭。

## 限制

- 仅支持 Grand Cinema Sunshine 池袋 IMAX 12 号厅。座位表 30 秒内未加载完成或不符合该厅布局时停止。
- 出现验证码或页面提示、目标座位已被占用、页面已有选中座位时停止，需要手动处理。
- 只读取和点击当前页面上的元素，不绕过拥堵页面、验证码或登录，不自动付款。
- 依赖网站当前的页面结构，网站改版后可能失效。

## 开发

需要 Node.js 18 或更高版本，无第三方依赖。

```bash
npm test                      # 运行测试
node --check OdyRush.user.js  # 语法检查
```

测试使用合成的 12 号厅座位表和模拟的浏览器、Tampermonkey、Web Locks 环境，未在真实购票网站上做端到端验证。

发布新版本时，同步修改 `OdyRush.user.js` 中的 `@version` 和 `VERSION`，以及 `package.json` 中的 `version`。Tampermonkey 根据 `@version` 判断是否有更新。

目录结构：

```
OdyRush.user.js          用户脚本
docs/selection-rules.md  选座规则与实现说明
test/                    测试
```
