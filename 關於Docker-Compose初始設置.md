環境操作都是在Windows 10底下進行，操作指令以Windows環境指令執行。 <br/>

# 前置作業

### Step 1. 安裝Docker
Docker Desktop for Windows <br/>
https://hub.docker.com/editions/community/docker-ce-desktop-windows

### Step 2. 將專案加入支援Docker Compose容器協調
依據以下教學內容設置 <br/>
https://docs.microsoft.com/zh-tw/visualstudio/containers/tutorial-multicontainer?view=vs-2019#add-code-to-call-the-web-api
> Target OS --> `Linux`

### Step 3. 更改Visual Studio 2019目標
將偵錯目標從專案名稱改為-->`Docker Compose`，啟動專案偵錯進行初次建置。
![](https://github.com/s123600g/jyu.demo.dapr/blob/main/wiki_images/docker/docker_vs_build.jpg)
![](https://github.com/s123600g/jyu.demo.dapr/blob/main/wiki_images/docker/docker_vs_run.jpg)

# docker-compose
專案內會有以下檔案
* `docker-compose.yml`
  - 用來設置定義容器基本服務。
* `docker-compose.override.yml`
  - 用來擴充docker-compose.yml內基本服務設置。
* `launchSettings.json`
  - 管理VS去偵錯Docker Compose設定。
  - 控制哪些服務在VS運行Debug情況下進行啟動載入偵錯模式，哪些服務進行啟動載入不偵錯控制。
  - 控制VS運行Debug情況下預設服務是哪一個專案、預設動作、預設開啟位址。

基本服務：
* `rabbitmq`
* `redis`
* `zipkin`
* `dapr-placement`

專案服務：
* `dapr_aspnetcore`
  - 公告訊息處理服務
* `dapr_aspnetcore-dapr`
  - 作為dapr_aspnetcore服務Dapr Sidecar，透過此Dapr來接收另一端API請求。
* `MainWebApi`
  - 模擬另一端對外API，用來跟公告訊息處理服務做請求。
* `MainWebApi-dapr`
  - 作為MainWebApi服務Dapr Sidecar，透過此Dapr來跟dapr_aspnetcore-dapr做溝通。


# 相關參考
* [在 Docker 容器中裝載 ASP.NET Core](https://docs.microsoft.com/zh-tw/aspnet/core/host-and-deploy/docker/?view=aspnetcore-3.1)
* [ASP.NET Core 的 Docker 映像](https://docs.microsoft.com/zh-tw/aspnet/core/host-and-deploy/docker/building-net-docker-images?view=aspnetcore-3.1)
* [管理 Docker Compose 的啟動設定檔](https://docs.microsoft.com/zh-tw/visualstudio/containers/launch-profiles?view=vs-2019)




