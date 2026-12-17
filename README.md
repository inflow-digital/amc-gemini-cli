# AMC for Gemini CLI

透過 [AMC](https://inflow.com.tw/app/amc) 瀏覽已配對電腦上的授權資料夾，搜尋及讀取檔案。需要 AMC 帳戶、已連線的 AMC Host，以及支援遠端 MCP OAuth 的 Gemini CLI。

## 安裝與使用

1. 在 AMC Host 配對電腦，先只授權一個含測試檔的資料夾。
2. 執行 `gemini extensions install https://github.com/inflow-digital/amc-gemini-cli`，檢查套件權限後確認安裝。
3. 重新啟動 Gemini CLI，在 `/mcp` 查看 `amc`，依提示完成 AMC OAuth 授權。若未連線，使用 `/mcp auth amc`。
4. 試問「列出 AMC 已配對的裝置」，再指定裝置及資料夾，例如「列出測試資料夾的檔案，讀取其中的 README.md」。

## 權限與資料

此擴充套件在 Gemini CLI 只選用 `remote_devices`、`amc_list_directory`、`amc_read_file`、`amc_start_search`、`amc_get_more_search_results`。這是用戶端篩選；裝置與路徑授權由 AMC 控制。工具結果會交給 Gemini，請只選擇適合提供給模型的內容。

執行 `gemini extensions uninstall amc` 移除套件。若要停止裝置存取，請另在 AMC 撤銷授權或解除配對。

[隱私權](https://inflow.com.tw/app/amc/privacy) · [服務條款](https://inflow.com.tw/app/amc/terms) · [支援](https://inflow.com.tw/app/amc/support)
