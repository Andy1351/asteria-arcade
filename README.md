# ASTERIA 星辰娛樂

原創彈珠台《流星軌跡》和拉霸機《星頁奇譚》。純靜態 HTML、Canvas 和 JavaScript，使用免費虛擬代幣。瀏覽器只在本機儲存進度，不需後端。換網域、瀏覽器或清除網站資料會有不同存檔。遊戲沒有付費、提領或帳號系統。

## Cloudflare Pages

在 Workers & Pages 選 Create application，進入 Pages 的 Drag and drop your files。上傳網站壓縮檔，最外層需含 index.html、Rin.png、Shiori.png、RinBGM.wav、ShioriBGM.wav。部署後用 Safari 開啟 pages.dev 網址。直接上傳建立的專案若要改為 Git 自動部署，請另建 Git 整合專案。

## GitHub Pages

將專案解壓後的檔案放在 main 分支根目錄。進入 Settings → Pages → Deploy from a branch，選 main、/(root)，儲存後從 Pages 頁面取得網址。使用相對路徑，可部署在儲存庫子目錄。公開部署後，訪客可取得前端和圖音素材。noindex 僅用於搜尋引擎提示。

## 操作

- 凜的彈珠機可按住旋鈕連發，上下拖曳調力，或空白鍵單發。65% 的進口率最高。特寫時按 PUSH。
- 栞的拉霸機按拉桿啟動，點三個 STOP 或按鍵盤 1、2、3，順序不限。
- 手機第一次請先點「聲音 關」開啟配樂。演出試看不耗幣。瀏覽器需允許 JavaScript。
- 給 Claude 維護時，機率、演出及狀態機都在 index.html。保留檔名大小寫，替換圖片維持 2×2 圖集。維護後測試連發、停輪、重整結算、聲音與收藏。
