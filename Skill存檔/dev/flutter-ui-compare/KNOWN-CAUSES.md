# 已知的差異原因

`flutter-ui-compare` 第 7 步用。依症狀查，照「驗算」確認是不是這個原因，再套「修法」。

| 症狀 | 原因 | 驗算 | 修法 |
|---|---|---|---|
| Flutter 文字比網頁寬 3～5%（數字多的更明顯） | Flutter `ThemeData` 沒關 Material 3，TextTheme 帶字距：bodyMedium 0.25、titleSmall／labelLarge 0.1、bodySmall 0.4、bodyLarge 0.5 | 字數 × 字距 ≈ 寬度差 | 網頁對應的文字加同樣的 `letter-spacing` |
| 按鈕裡的文字字型或字寬不對 | 原生 `<button>` 不繼承字型與字距（Chrome 預設 Arial、字距 normal） | 讀 `getComputedStyle(button).fontFamily` | 全站樣式加 `button { font-family: inherit; letter-spacing: inherit }` |
| 固定高度的區塊比 Flutter 高（差值剛好是上下 padding 或框線） | Flutter `Container(height:, padding:)` 的 height 含 padding；網頁元素是 `content-box`（關掉 CSS reset 的專案、antd Modal 內部都是） | 高度差 = padding＋框線 | 該元素加 `box-sizing: border-box` |
| 同一個共用元件，在不同頁面量到的文字位置差 1px（有的頁一致、有的頁差 1） | 置中後的位移落在半像素（例：(46 − 23) / 2 = 11.5），Chrome 依元素在頁面上的位置把半像素進位到上或下 | DOM 讀文字元素的 `getBoundingClientRect().top`，小數是 .5 就是這個原因 | 調整外層高度或內距，讓置中後的位移是整數（b2b-manager 表頭：內容區上方留 1，(45 − 23) / 2 = 11） |
| 多行或單行文字的區塊高度不同 | Flutter 文字行高約 1.5 倍（NotoSansTC）；但 `SLText` 單行文字實測比 1.5 倍矮：15px→21、16px→23.3、18px（`IconLabel`）→27、18px 對話框標題→26、20px→29、22px→31。網頁 `normal` 每行多 2～3px，逐列往下累積 | semantics 樹量 Flutter 文字節點高；網頁讀 `getComputedStyle(文字).lineHeight` | 照實測值給 `line-height`（b2b-manager 儀表板：新交易列距 96→92、卡片標題 30.7→29）；沒實測過的字級才用 1.5 |
| 多行輸入框的第一行文字比 Flutter 高約 20px（左邊也差幾 px） | Flutter 輸入元件的 title 傳空字串仍佔一行高（例：b2b-manager `SLInputTextField(title: '')` 用 16px 字的空 `SLText`），下面再加 TextField 的 `contentPadding` | 讀 widget 原始碼：空 title 一行（字級 × 約 1.45）＋ contentPadding top；實測「框線到第一行字」的距離 | 網頁輸入框的 `padding-top` 補上差值（b2b-manager 工單申請：antd 8.5 → 30.5、左 11 → 18） |
| 輸入框、下拉的文字距左框不同 | Flutter 輸入元件的內距是「框線＋padding＋contentPadding」相加，和 UI 套件預設不同 | 讀 Flutter widget 原始碼把三個值相加 | 調整網頁元件的 `padding-inline-start` |
| 標題列比 Flutter 高幾 px | `inline-flex` 對齊 baseline，放在標題元素裡會多出下伸部空白 | 把 display 改成 `flex` 後重量 | 用 block 層級的 flex |
| hover 時網頁變色、Flutter 不變 | Flutter InkWell 的墨水被父層 `Container(color:)` 蓋住 | 在 Flutter 上真實 hover 截圖 | 以 Flutter 實測為準，網頁不加 hover 底色 |
| 停用的按鈕 Flutter 仍有 tooltip | Flutter `IconButton` 有 tooltip 時停用也會顯示 | 在 Flutter 上 hover 停用的按鈕 | 網頁停用狀態保留 tooltip |
| 下拉選單可見高度差很多 | UI 套件的選單高度上限和 Flutter 元件不同（antd Select 預設 256） | 讀 Flutter 下拉元件的上限 | 設定網頁元件的選單高度 |
| icon 粗細或形狀略有不同 | 兩邊 icon 字型版本不同（例：FontAwesome Pro 對免費版） | 比對兩邊載入的字型檔 | 由使用者決定 |
| icon 後面的文字左右偏移幾 px | Flutter `FaIcon` 的寬度＝字形寬（不是正方形，`font_awesome_flutter/lib/src/fa_icon.dart`）；Pro icon 換成免費 icon 時字形寬不同（例：`solidMemoCircleInfo` 576/512×24＝27、`faFileLines` 384/512×24＝18） | 查兩個 icon 的 viewBox 寬度 ×（icon 大小／512），相減等於偏移量 | 網頁 icon 外包一層，寬度設成 Pro 字形的寬（b2b-manager 是 `IconLabel` 的 `iconWidth`） |
| icon 後面的文字偏 2～5px，且這個 icon 在 Flutter 是 `Icon(FontAwesomeIcons.x)`（不是 `FaIcon`） | Material `Icon` 佔 size×size 的正方形、字形置中，文字固定在 icon 左緣＋size＋間距；網頁的 FontAwesome 寬度是字形寬 | 讀 Flutter 原始碼是 `Icon` 還是 `FaIcon`；Flutter 文字 x − icon 左緣 = size＋間距 | 網頁 icon 外包一層 size×size、置中（b2b-manager 幫助中心卡片表頭：faComments 25 寬、faBookBookmark 17.5 寬，都包成 20×20） |
| 有底色或框線的區塊（例：搜尋符合的項目）Flutter 只包到文字寬，網頁撐滿整列 | Flutter `Column(crossAxisAlignment: start)` 給子元件寬鬆的寬度限制，`Container` 只長到內容寬；網頁的 block 元素預設撐滿 | 讀外層 `Column` 的 `crossAxisAlignment`；量 Flutter 區塊寬 = 內容寬＋左右內距 | 網頁區塊加 `width: fit-content`（`max-width: 100%`）（b2b-manager 幫助中心常見問題） |
| 粗體字筆畫不同 | Flutter 打包了各字重的字型檔，網頁只宣告 Regular、粗體由瀏覽器合成 | 查網頁 `@font-face` 宣告了哪些字重 | 由使用者決定 |
| 日期在某些瀏覽器顯示錯誤 | 後端回 `yyyy-MM-dd HH:mm:ss`（空白分隔），Safari 的 `new Date()` 不接受 | 看實際回應的日期字串 | 解析前轉成 ISO 格式 |
| Flutter 表格的長文字（日期時間、長名稱）換成兩行、第二行被裁掉一半，網頁是一行 | Flutter 儲存格左右各有內距（b2b-manager `DataCellWithTip` 左右 8），加上字距後放不下就換行；列高固定、上下內距又佔掉高度，第二行只剩半截 | 欄寬 − 欄距 − 左右內距，和文字寬比較；看 Flutter 儲存格 widget 的 padding | Flutter 既有問題，由使用者決定照做或維持一行（b2b-manager 帳戶異動紀錄：維持一行） |
| 對話框一打開，裡面第一個下拉或輸入框就是聚焦框線（Flutter 是一般框線） | UI 套件的對話框焦點鎖會把焦點放進第一個可聚焦的元素（antd Modal） | 打開後讀 `document.activeElement` | 關掉焦點鎖（antd 6：`focusable={{ trap: false }}`），焦點留在對話框本身 |
| 某個下拉的選項比網頁高（例：49 對 40），同一頁其他下拉一致 | Flutter 那個下拉自訂了 `optionBuilder`，用 `ListTile`（最小高 48）加分隔線，不走元件預設的選項 | 讀該下拉有沒有傳 `optionBuilder`；量相鄰兩個選項的間距 | 網頁那個下拉單獨設選項最小高，照實測的間距（b2b-manager `SLSelect` 的 `optionHeight`） |
| 一整區（例：左欄的標題、搜尋、總額）比 Flutter 低一截，但區內各元素的間距一致 | Flutter `Align`（`centerLeft` 等）放在高度不限的 `SingleChildScrollView` 裡，只長到內容高，再由 `Stack` 放在左上角：**實際沒有垂直置中** | 看外層是不是 `SingleChildScrollView`／高度不限；Flutter 該區頂端是否等於內容區頂端 | 網頁改成靠上，不照字面做置中（b2b-manager 額度分配：低了 25px） |
| 固定寬的區塊在窄視窗時比 Flutter 寬、整欄往外超出 | Flutter `Container(width: N)` 在 loose constraints 下，可用寬度不足時會被縮到可用寬度 | 窄視窗量 Flutter 該區寬度，小於原始碼寫的 N | 網頁加 `max-width: calc(100% − 外距)`；或依可用寬度改欄數（b2b-manager 額度分配卡片格線 1180 被縮到 1122） |
| icon＋文字的列比 Flutter 矮 1px，往下逐列累積 | Flutter `FaIcon` 的**高**＝FontAwesome 字型行高：size ×（hhea ascent 459＋descent 75）/ unitsPerEm 512 ≈ 1.043 × size（24 → 25.03），不是 size | 讀 FA 字型 hhea（`fa-solid-900.ttf`）；Flutter 兩列的間距比網頁多 1px／列 | 該列外包高 `round(1.043 × size)`、內容靠下對齊（b2b-manager 額度分配卡片「可用額度」列：25） |
| 格線裡的卡片比 Flutter 窄幾 px，越右邊的欄差越多 | 網頁常駐捲軸佔掉內容寬（例：6px），Flutter `Scrollbar` 疊在內容上、不佔寬 | 差值 ≈ 捲軸寬 ÷ 欄數；捲動容器的 `clientWidth` 比外框少捲軸寬 | 捲動區往右多出捲軸寬（`width: calc(100% + 捲軸寬)`）＋`scrollbar-gutter: stable`，內容寬恆為容器寬、捲軸落在外距裡 |
| 在捲動區裡置中的整組內容比 Flutter 高（或偏左）幾 px，只在出現捲軸時 | 同上，捲軸佔空間：內容在「可視區 − 捲軸」裡置中，偏移＝捲軸高（或寬）的一半；Flutter 的捲軸疊在內容上 | 偏移 ≈ 捲軸粗細 ÷ 2；沒有捲軸的狀態（例：側選單收起）兩邊一致 | 若 Flutter 的捲軸因此壓住內容（b2b-manager 儀表板：26 高的水平捲軸軌道壓住「更多資訊」按鈕底部 5px），網頁顯示較好，可接受差異不追平（儀表板差 13px，使用者決定接受）；要追平得隱藏原生捲軸、自己畫疊加捲軸 |
| 文字按鈕比 Flutter 高 2px | 原生 `<button>` 預設上下 padding 1px | 讀 `getComputedStyle(button).paddingBlock` | `padding-block: 0` |
| 固定高的卡片裡，各列（標題、間距）都比原始碼寫的矮一點 | 網頁卡片是固定高的 flex column，內容比卡片高時各子元素被等比壓縮；Flutter `Column` 是超出、不壓縮 | 量各子元素高度：都略小於原始碼值（例：50 → 48、14 → 13.5） | 子元素 `flex-shrink: 0`（Tailwind `*:shrink-0`） |
| 某個區塊（例：表格外框）比 Flutter 高 3～4px，上方元素的間距看起來都對 | 網頁 block 版面上下相鄰的 margin 會合併成較大的那個（例：搜尋列 margin-bottom 20＋卡片 margin 4 → 20）；Flutter `Column` 的間距是相加（24） | 量上方元素底部到區塊頂端的距離，等於兩個 margin 中較大的那個 | 外層改成 `display: flex; flex-direction: column`（flex 不合併 margin）（b2b-manager 發票下載列表：表格上緣差 3px） |
| Flutter 的框線按鈕（只有 icon）比原始碼推的窄，例：約 55 而不是 64 | M3 `FilledButton`／`OutlinedButton` 最小 64×40，但桌面平台預設 `VisualDensity.compact`，最小寬高各減 8 → 56×32；高度再由內容撐開 | 量 Flutter 按鈕寬；看 `styleFrom` 有沒有覆寫 `minimumSize`／`visualDensity` | 網頁最小寬照 56（b2b-manager 發票下載列表的設定捷徑：64 → 56） |
| Flutter 彈出選單（`MenuAnchor`＋`MenuItemButton`）的項目文字比網頁右移 8px、第一項比網頁高 8px | 桌面 `VisualDensity.compact` 下 `MenuItemButton` 自己另有左右 8 的內距（`_scaledPadding` 取 `_kMenuViewPadding`），再加上程式寫的 padding；M3 原始碼的面板上下內距是 8，但實測是 0（第一項貼齊面板頂端、面板高＝項目＋分隔線） | semantics 樹量選單 group 與第一個項目的 top，相同就是 0；項目寬＝程式 padding×2＋16＋內容 | 網頁項目左右內距＝程式寫的值＋8、面板上下內距 0（b2b-manager 帳號選單、司機列表「⋯」選單：28／0。驗證：2026-12-08 staging 司機列表，group 與第一項 top 都是 326.5、面板高 111＝55＋1＋55） |
| 對話框標題以下的元素全部比 Flutter 低約 1～2px | 18px 標題在 Flutter 是 26 高的行盒；網頁沒指定行高時（`normal`）約 27.6，標題下方每一段都往下推 | semantics 樹量 Flutter 標題節點高（26），網頁讀 `getComputedStyle(標題).lineHeight` | 標題加 `line-height: 26px`（b2b-manager 發票的三個下載對話框） |
| 圖表（fl_chart）的 Y 軸刻度、格線和網頁圖表套件整組不同（例：Flutter 0／10000／20000／30000、網頁 0／8000／16000／24000），月份組距也差幾 px | fl_chart 不取「好看的整數」上限：Y 軸上下限＝資料最小（不大於 0）與最大值，刻度間距 `Utils.getEfficientInterval(繪圖區高, 上下限差)`（每格至少 40px、`roundInterval` 取最高位 ≥7.6→10、≥2.6→5、≥1.6→2、其他→1，<1 另有 `_roundIntervalBelowOne`），最上面那格（上限）不標；格線水平只在刻度上、不含上下限，長條圖垂直格線把 X 的 0～1 每 0.05 分一條、和柱子位置無關；`BarChartAlignment.spaceEvenly` 兩端也留同樣間距 | 讀 pub cache 的 fl_chart 原始碼（`utils.dart`、`axis_chart_painter.drawGrid`、`axis_chart_helper.iterateThroughAxis`）照算一次，和 Flutter 標籤位置比對 | 網頁圖表自己算上下限、刻度、格線位置傳給套件；類別軸兩端補「間距的一半」＝ spaceEvenly；刻度標籤用數值換算 y 置中在格線上（b2b-manager 儀表板長條圖，recharts） |
| 一排切換鈕（Flutter `ChoiceChip`／`FilterListWidget`）比網頁寬，每顆多 2px | 原始碼寫的 `chipWidth` 是內容寬，ChoiceChip 左右各再加 1px 框，實際每顆＝chipWidth＋2（80 → 82，3 顆＋外框 padding 2＋框 1 剛好 252） | semantics 樹量每顆的寬與 x 間距 | 網頁每顆寬照實測（82） |
