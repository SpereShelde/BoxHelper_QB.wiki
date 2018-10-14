webUI: qBittorrent Web 控制页面的地址,

sessionID: 上述控制页面的 cookie value,

diskLimit: 通过本脚本下载的（即分类为BoxHelper）种子总大小上限，单位是GB,

actionAfterLimit: 达到上限之后的措施，第一空填要删除的种子数量，第二空为删除策略,

    可选：slow（上传最慢），add（最早添加），complete（最早完成），active（最早失活），small（最小），large（最大），ratio（分享率最低）

runningCycleInSec: 脚本运行周期，单位是秒,

url&speedLimit: 监听的页面，第一空是页面地址，二三四五空分别为 种子大小下限（GB）、种子大小上限（GB）、种子下载限速（MB/s）、种子上传限速（MB/s）

---

webUI: qBittorrent Web control url,

sessionID: cookie value of qBittorrent Web control url,

diskLimit: total size in GB that downloaded by BoxHelper, (torrents in BoxHelper catalogue)

actionAfterLimit: actions after reaching limit; the first blank = number of torrents that will be deleted; the second blank = screening criteria:

    Option：slow (upload speed)，add（add time），complete（complete time），active（dead time），small，large，ratio（lowest ratio）

runningCycleInSec: running cycle in seconds,

url&speedLimit: page to listen; blanks: 1⃣️page url，2⃣️lower limit of torrent size（GB）、upper limit of torrent size（GB）、download speed limit（MB/s）、upload speed limit（MB/s）

