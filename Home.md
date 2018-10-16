## 此版本只可用于 qBittorrent
## 在使用之前请在QB-设置-速度 勾选 “对 µTP 协议进行速度限制” 和 “对传送总开销进行速度限制”!

---

Config.json 说明:

webUI: qBittorrent Web 控制页面的地址,

sessionID: 上述控制页面的 cookie value, ![sessionID](https://i.loli.net/2018/10/16/5bc5fd31619fb.png)

diskLimit: 通过本脚本下载的（即分类为BoxHelper）种子总大小上限，单位是GB,

actionAfterLimit: 达到上限之后的措施，第一空填要删除的种子数量，第二空为删除策略,

    可选：slow（上传最慢），add（最早添加），complete（最早完成），active（最早失活），small（最小），large（最大），ratio（分享率最低）

runningCycleInSec: 脚本运行周期，单位是秒,

url: 监听的页面，第一空是页面地址，二三四五空分别为 种子大小下限（GB）、种子大小上限（GB）、种子下载限速（MB/s）、种子上传限速（MB/s）

load: 是否载入在 BoxHelper 运行之前就已经存在的 Free 种，

---

Cookie 说明

BoxHelper 所需要的 Cookie 均可通过Chrome 插件获取。
1. 安装 Chrome 插件：[EditThisCookie](https://chrome.google.com/webstore/detail/editthiscookie/fngmhnnpilhplaeedifhccceomclgfbg)
1. 登陆您的站点，使用插件导出Cookie到粘贴板。
![cookie](https://i.loli.net/2018/10/16/5bc5fef35bab3.png)

---

webUI: qBittorrent Web control url,

sessionID: cookie value of qBittorrent Web control url,

diskLimit: total size in GB that downloaded by BoxHelper, (torrents in BoxHelper catalogue)

actionAfterLimit: actions after reaching limit; the first blank = number of torrents that will be deleted; the second blank = screening criteria:

    Option：slow (upload speed)，add（add time），complete（complete time），active（dead time），small，large，ratio（lowest ratio）

runningCycleInSec: running cycle in seconds,

url: page to listen; blanks: 1⃣️page url，2⃣️lower limit of torrent size（GB）、upper limit of torrent size（GB）、download speed limit（MB/s）、upload speed limit（MB/s）

load: whether load free torrents existed before running BoxHelper

---

The cookies needed by BoxHelper can be obtained by Chrome extension:
1. Install this extension: [EditThisCookie](https://chrome.google.com/webstore/detail/editthiscookie/fngmhnnpilhplaeedifhccceomclgfbg)
1. Log in your website and export cookies to clipboard