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

# 相關參考
* [在 Docker 容器中裝載 ASP.NET Core](https://docs.microsoft.com/zh-tw/aspnet/core/host-and-deploy/docker/?view=aspnetcore-3.1)
* [ASP.NET Core 的 Docker 映像](https://docs.microsoft.com/zh-tw/aspnet/core/host-and-deploy/docker/building-net-docker-images?view=aspnetcore-3.1)





