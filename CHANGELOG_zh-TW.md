# 變更記錄

0.x 全部都是預覽版本。**目前只在一台 QNAP NAS 上測過**。

哪些項目已經在實機上驗證、哪些還沒有，記錄在 [docs/TESTING_zh-TW.md](docs/TESTING_zh-TW.md)。要判斷某一版能不能採用，那份文件比這一份有用。

## [0.6.5] - 2026-11-29

### 變更

- **Proxmox VE 9.3 的「節點 > SAN」檢視現在會拒絕抹除這個 plugin 的磁碟**，限預設的 `shared` target 模式。plugin 會在 `pvesm add` 與每次 `pvesm set` 時，把 target 的 IQN 寫進 storage 的 `target` 設定，這個檢視就會把這個 storage 列為這些磁碟的擁有者。用較早版本新增的 storage，在下一次 `pvesm set <storeid>` 時才會寫入。**每個節點都要是 0.6.5 以上**：較舊的版本下一次寫入 storage 設定時，會把這個設定移除。`per-volume` 模式沒有辦法告訴這個檢視。
- **Proxmox VE 9.3 的新增與編輯對話框**會把類型顯示為「QNAP (iSCSI)」，每個欄位都有標題，不常更動的欄位移到進階區。較舊的版本會忽略這些設定。
- 新增 10 個單元測試，合計 298 個。

### 文件

- [docs/TESTING_zh-TW.md](docs/TESTING_zh-TW.md) 第 20 項：在真的 NAS 上，SAN 檢視是否會拒絕抹除。

## [0.6.4] - 2026-11-27

### 變更

- **Proxmox VE 9.3**。plugin 現在實作 storage API 17，9.3 每次載入時不再顯示 "implementing an older storage API"。在較舊的版本上，和以前一樣宣告該版支援的版本。
- **匯出磁碟時，宣告的是實際讀取的裝置大小**，不是 NAS 回報的容量。Proxmox VE 9.3 自己的匯入程式會拒絕長度與標頭不同的資料流，所以在 9.3 上把磁碟從這個 storage 搬到 LVM 或 RBD storage 時，只要兩個數字不同就會失敗。
- **匯入磁碟時，資料流比標頭宣告的短或長都會拒絕**，在 9.2 上也一樣。以前資料流太短時，新磁碟的尾端會留著 LUN 原本的內容。
- **`pvesm add` 在 NAS 上建立任何東西之前，會先拒絕 open-iscsi 無法使用的節點**。Proxmox VE 9.3 寫入設定之後才啟用新的 storage，啟用失敗時再撤銷新增，現在這項檢查會先做。
- **匯出磁碟時，節點上的裝置比 LUN 小就拒絕**。在 NAS 上擴充過、節點上的裝置還沒跟上的磁碟，以前會匯出少了尾端的內容。
- 新增 12 個單元測試，合計 288 個。單元測試與模擬器都分別在 Proxmox VE 9.2 與 9.3 上跑過。

### 文件

- **Proxmox VE 9.3 的「節點 > SAN」檢視可能抹除這個 plugin 的磁碟**。它無法判斷第三方 plugin 的磁碟是否使用中，停機中 guest 的磁碟可能被列為未使用。README 與網站都加上說明：在那裡抹除 LUN 之前，先到 NAS 上確認。
- [docs/TESTING_zh-TW.md](docs/TESTING_zh-TW.md) 第 19 項：在 9.3 上把磁碟搬到其他 storage 再搬回來。

## [0.6.3] - 2026-10-03

### 新增

- **QuTS hero h6.0 以上：磁碟操作**。新增 storage（包含 CHAP），以及建立、刪除、掛上與卸除磁碟，現在都可以在 h6 上使用，透過的是 h6 用來處理變更的那套介面。plugin 在 h6 上送出的請求，除了 `pvesm set` 時修改既有 target 的 CHAP 那一個之外，都已經在 h6.0.1 上確認可以運作；那一個 plugin 會讀回結果確認。plugin 本身還沒有在 h6 的 NAS 上實際執行過，見 [docs/TESTING_zh-TW.md](docs/TESTING_zh-TW.md) 的第 18 項。快照、倒回、複製、範本、擴充或改名磁碟、Thick LUN，以及 4096 位元組的磁區大小，在 h6 上尚未支援，會在送出任何請求之前就被拒絕。讀取的部分在每一種韌體上都一樣。

### 變更

- 0.6.1 會在 `pvesm add` 時直接拒絕 QuTS hero h6.0 以上，現在不再拒絕，改為說明在 h6 上哪些可以用、哪些還不行，`pve-qnap-api-probe` 也會顯示同樣的內容。
- NAS 在 storage 已經存在的情況下升級到 h6 之後，上述操作都可以繼續使用。升級之前建立的快照，就無法再從 Proxmox VE 倒回。
- 套件新增相依 `libjson-perl`，每一台 Proxmox VE 節點本來就已經安裝。
- 文件改為說明這個 plugin 目前只在一台 QNAP NAS 上測過。
- 新增 29 個單元測試，合計 276 個。模擬的 NAS 現在會模擬 h6 的介面，並且和實機一樣，在 h6 上拒絕所有舊式的寫入。

## [0.6.2] - 2026-10-02

### 修正

- **QTS 上的倒回會在 60 秒時被中止**。在 QTS 上，倒回需要的時間取決於 NAS 把磁碟寫回去要多久。plugin 原本是在叢集的 storage 鎖裡執行倒回，而 Proxmox VE 會在 60 秒後中止鎖內的動作：工作失敗、guest 仍然鎖定，NAS 卻還在繼續寫入那顆磁碟。現在只有在記錄「有倒回正在執行」的那一瞬間持有鎖。等待倒回完成的時間和以前一樣，最長 30 分鐘。
- **一次只執行一個倒回或複製，被拒絕時會說明原因**。這段期間在同一台 NAS 上從任何節點啟動的第二個，都會被拒絕，訊息會說明正在執行的是什麼、在哪個節點、從什麼時候開始。

### 變更

- **在 QTS 上，plugin 不再提供連結複製與從快照複製**。在 QTS 上複製會把整顆磁碟複製一份，而 Proxmox VE 執行儲存端複製時同樣有 60 秒的限制，那是 Proxmox VE 自己的鎖，plugin 無法避開。現在在 QTS 上對範本執行 `qm clone`，會在開始之前就被拒絕，訊息是「Linked clone feature is not supported」。請加上 `--full 1`，由 Proxmox VE 自己複製資料。QTS 上的快照與倒回沒有改變，QuTS hero 上的所有操作也沒有改變，那裡的複製是即時的。
- 在 QTS 上建立的範本不再自己保留一個快照，因為在 QTS 上不會有東西依附它。
- NAS 是 QTS 時，`pvesm add` 會提示這一點，`pve-qnap-api-probe` 也會顯示。
- [docs/TESTING_zh-TW.md](docs/TESTING_zh-TW.md) 新增一項：在 QTS 上倒回需要多久，合計 17 項。
- 新增 27 個單元測試，合計 247 個。模擬的 NAS 現在會像 Proxmox VE 一樣，在 60 秒後中止 storage 鎖內的動作，而一個需要 65 秒的倒回可以通過。

## [0.6.1] - 2026-10-02

第一份實機回報。那台 NAS 的韌體是 QuTS hero h6.0.1，這個 plugin 在上面無法使用。

### 修正

- **新增 storage 時會直接拒絕 QuTS hero h6.0 以上**。在 h6.0.1 上，NAS 拒絕為這個 plugin 建立 target 與 LUN，但 plugin 讀取的部分都還有回應。0.6.0 在 `pvesm add` 時只回報「-1 (the NAS reported an unspecified error)」。現在會在送出 NAS 會拒絕的呼叫之前就拒絕，訊息裡會寫出韌體版本。`pve-qnap-api-probe` 也會顯示同樣的結論。
- **NAS 在 storage 已經存在的情況下升級到 h6 時，錯誤訊息會說明原因**。storage 仍然會回報容量、列出磁碟，但建立或刪除磁碟都會被 NAS 拒絕。這些錯誤訊息現在除了代碼之外，也會寫出韌體版本。

### 變更

- **文件不再寫「任何 QuTS hero」**。這個 plugin 針對的是 QuTS hero h5.x。[docs/SUPPORTED-QNAP-OS_zh-TW.md](docs/SUPPORTED-QNAP-OS_zh-TW.md) 把 h6.0 以上列為不支援，並提醒使用中的 NAS 不要升級。h6.0.1 那次執行回答了什麼、沒有回答什麼，記錄在 [docs/TESTING_zh-TW.md](docs/TESTING_zh-TW.md)。
- 被拒絕的呼叫，訊息結尾現在有句點。有依訊息文字做比對的程式需要一併調整。
- 中文文件的 storage pool 一律寫成「儲存集區」。
- 針對上述修正新增 13 個單元測試，合計 220 個。

## [0.6.0] - 2026-10-01

### 修正

- **新增帶有 CHAP 的 storage 會被拒絕**。`pvesm add` 同時帶 `qnap-chap-username` 與 `qnap-chap-password` 時，會回報「沒有 CHAP 密碼」。密碼要等所有檢查都通過之後才會寫入憑證儲存區，而建立 target 時讀取的卻是儲存區裡的值，當時還不存在。現在建立 target 時使用的是剛才輸入的密碼。沒有設定 CHAP 的 storage 不受影響。
- **韌體正常讀取 POST 內容時，plugin 仍然送出 GET**。為了因應忽略 POST 內容的韌體，plugin 有一個改用 GET 的機制，但它在任何沒有 `<result>` 的回應之後都會啟動，而有兩種正常的回應本來就沒有 `<result>`。所以這兩種回應之後都會多送一個 GET，工作階段的 `sid` 會出現在 URL 上。現在只有剛取得的工作階段仍然不被承認時才會改用 GET，而且含有密碼的呼叫絕不會改用 GET。
- **有複製磁碟依賴的快照**。在 QuTS hero 上，如果有磁碟是從某個快照複製出來的，那個快照在該磁碟存在期間無法刪除。現在被拒絕時，訊息會引用 NAS 的回應，並說明可能的原因。

### 新增

- **[docs/LIMITS_zh-TW.md](docs/LIMITS_zh-TW.md)**：QNAP 公布的 LUN、target 與快照數量上限，每個數字都附出處，並說明一台 NAS 可以放幾顆虛擬磁碟。
- **文件網站會依瀏覽器的語言顯示**。網址帶有 `?lang=zh` 或 `?lang=en` 時仍以網址為準。沒有帶的時候，瀏覽器設定為中文就顯示中文頁面。
- **模擬的 NAS**。plugin 已經對模擬的 QTS 與模擬的 QuTS hero 跑過新增 storage、配置、快照、複製、倒回、擴充、範本、連結複製、改名、刪除與移除 storage。模擬的 NAS 會拒絕預期中 NAS 應該拒絕的操作。上面兩個問題就是這樣發現的。這不能取代實機測試。
- 針對上述修正新增 11 個單元測試，合計 207 個。

### 變更

- **訊息不再使用破折號**。操作與失敗原因之間現在以冒號分隔。有依訊息文字做比對的程式需要一併調整。
- plugin 寫入的 multipath 設定檔，註解也做了同樣的修改，所以內容與 0.1.0 不同。有 `qnapsan` storage 的節點會在下一次啟用時重寫這個檔案，並重新載入 multipathd 一次。

## [0.1.0] - 2026-10-01

第一個版本。已實作並通過單元測試，**但尚未在實機上執行過**。

### 新增

- **storage 類型 `qnapsan`**。一顆虛擬機磁碟就是 QNAP NAS 上的一個 thin LUN，透過 iSCSI 連接，所以 NAS 自己的快照、複製與容量統計，作用的單位就是管理者實際管理的單位。沒有 LVM 層，也不會把一顆大型 LUN 在本機切割。
- **Proxmox VE 會向 storage 要求的每一種磁碟操作**，虛擬機與容器都支援：配置、刪除、列表、擴充、快照、刪除快照、倒回、範本、連結複製、完整複製、匯出與匯入、改名，以及節點間遷移。縮小磁碟會被明確拒絕。
- **QTS 與 QuTS hero**。plugin 會偵測連接的是哪一種。在 QuTS hero 上，連結複製與範本共用區塊，會立即完成。在 QTS 上，同一個操作會實際複製資料。回報舊版 Storage Manager 的韌體會在 `pvesm add` 時被拒絕，訊息裡會寫出版本。
- **容量無條件進位到整數 GiB**，這是 NAS 配置的單位。`volume_size_info` 回報的是 NAS 上實際的大小，不是要求的大小。調整容量之後的數字如果與要求的不同，會明確告知。
- **CHAP 與雙向 CHAP**。CHAP 是這個 plugin 所依賴的存取控制。只有帳號沒有密碼會被拒絕，不會寫入。沒有設定 CHAP 就新增 storage 會提出警告。
- **複製與倒回會在整個叢集內依序執行**，使用的是 Proxmox VE 自己的 storage 鎖，因為 NAS 上同一時間只能進行一個。
- **LUN 數量上限是向 NAS 讀取的**。一顆虛擬機磁碟就是一個 LUN，所以接近上限時 plugin 會提出警告，到達上限時拒絕配置，並說明增加空間沒有幫助。
- **憑證存放在 `/etc/pve/priv/storage/<id>.qnap`**，不會寫入 `storage.cfg`。每一個呼叫都是 POST，所以憑證不會出現在 URL 裡。登入被拒絕時只嘗試一次，在設定改變之前不再重試，所以密碼錯誤不會讓節點被 NAS 封鎖。
- **多重路徑**。為 QNAP LUN 寫入設定檔，`no_path_retry` 一定是數字，不使用 `queue`。每一個裝置在使用之前都會與核心回報的 WWID 比對，而且一次只清除一個指定的 map。
- **NAS 上已經有這個 storage 前綴的 LUN 時，`pvesm add` 會提出警告**。如果另一個 Proxmox VE 叢集在同一台 NAS 上用了相同的 storage 名稱，兩邊的磁碟名稱會完全重疊。
- **`pve-qnap-api-probe`**：唯讀工具，印出機型、韌體、是 QTS 還是 QuTS hero、LUN 與 target 的數量上限、儲存集區，以及節點安裝了哪些工具。
- **`pve-qnap-reap`**：回報節點為已經用不到的 LUN 保留的 multipath map，加上 `--remove` 才會清除。預設只回報。
- **英文與繁體中文文件**：[docs/TESTING_zh-TW.md](docs/TESTING_zh-TW.md)（全部十六項待驗證事項與第一次上機的步驟）、[docs/SUPPORTED-QNAP-OS_zh-TW.md](docs/SUPPORTED-QNAP-OS_zh-TW.md)、[docs/QNAP-ACCOUNT_zh-TW.md](docs/QNAP-ACCOUNT_zh-TW.md)。
- **196 個單元測試與建置檢查**：不得有節點層級的 multipath 清除、URL 裡不得有憑證、外部指令一律經過工具路徑解析、每一個呼叫的函式都必須存在，以及 `t/07-api-scope.t`。它列出 plugin 呼叫的每一個 QNAP API，原始碼只要多出一個不在清單上的呼叫，測試就會失敗。

### 尚未驗證

- **所有與 NAS 溝通的部分**。有三個問題必須先在實機上得到答案：NAS 回報的 `LUNNAA` 是否等於核心的 WWID、QNAP LUN 回報的 SCSI vendor 字串是什麼、`authLogin.cgi` 是否接受 POST。任何一題的答案與預期不同，要改的都是設計，不是修一個 bug。
- 面向節點的部分（multipath 處理、iSCSI node 管理、有時間上限的外部指令執行、WWID 追蹤）是從相關專案移植過來的，已經在別的儲存設備上量測過。
