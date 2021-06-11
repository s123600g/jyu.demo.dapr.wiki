簡介關於Demo使用的Dapr與Docker Compose設置。 <br/>
在Docker Compose配置內，每個Web Api服務都會搭配一個跟它對應的Dapr App服務作為一個組合，在容器環境下Web Api之間互相溝通皆透過各自對應的Dapr App作為兩方之間代理溝通橋梁。 <br/>
環境操作都是在Windows 10底下進行，操作指令以Windows環境指令執行。 <br/>

這裡完成後會跟關於[關於Docker Compose初始設置](https://github.com/s123600g/jyu.demo.dapr/wiki/%E9%97%9C%E6%96%BCDocker-Compose%E5%88%9D%E5%A7%8B%E8%A8%AD%E7%BD%AE)Wiki內後面步驟會有關連。

# Dapr
此Demo實作Dapr以下元件區塊
* 服務調用(Service invocation)
  - Sidecar結構運行Dapr apps，每個Dapr app之間以app-id作為互相溝通連結參考。
  - https://docs.dapr.io/concepts/overview/#sidecar-architecture
  - https://docs.dapr.io/developing-applications/building-blocks/service-invocation/service-invocation-overview/#service-invocation
* 狀態管理 (State management)
  - 需要搭配Redis作為狀態紀錄暫存區。
  - https://redis.io/
* 發佈/訂閱 (Publish & subscribe)
  - 需要搭配代理Message Queue處理，這裡使用rabbitmq。
  - 當Dapr發佈訊息時，會將訊息丟置rabbitmq內，每一筆訊息都會有一個主題(Topic)。
  - 訂閱者會去訂閱主題，Dapr發現訂閱主題內容異動時，便會去呼叫有訂閱此主題的API。
  - https://www.rabbitmq.com/
  - https://kucw.github.io/blog/2020/11/rabbitmq/
  - https://ithelp.ithome.com.tw/articles/10239223

## Step 1. Install the Dapr CLI
> Install the Dapr CLI <br/>
> https://docs.dapr.io/getting-started/install-dapr-cli/

* Windows
```shell=
powershell -Command "iwr -useb https://raw.githubusercontent.com/dapr/cli/master/install/install.ps1 | iex"
```

安裝完畢後執行以下指令確認有安裝完成
```shell=
dapr
```
![](https://github.com/s123600g/jyu.demo.dapr/blob/main/wiki_images/dapr/dapr_command_start.PNG)

## Step 2. Initialize Dapr for environment by CLI
> Initialize Dapr in your local environment <br/>
> https://docs.dapr.io/getting-started/install-dapr-selfhost/

剛安裝好Dapr需要運行初始化配置，目的是為了取得基本環境下配置檔案，Dapr配置檔內容是Yaml格式。 <br/>
在Windows下會存放在User目錄底下`.dapr/`，可以在檔案總管位置輸入以下位置
```
%userprofile%/.dapr/
```
在`.dapr/`內檔案結構如下
* `bin/`
* `components/` -> 在Docker Compose配置Dapr Service主要會用到。
  - https://docs.dapr.io/operations/components/component-schema/
  - 放置各種類型元件配置檔，在Dapr CLI預設初始化情況下，只會產出以下元件，此範例也只會使用預設產出的元件。
  - `pubsub.yaml` -> Dapr的發佈/訂閱 (Publish & subscribe)元件配置檔案。
     - https://docs.dapr.io/operations/components/setup-pubsub/
  - `statestore.yaml` --> Dapr的發佈/訂閱 (Publish & subscribe)元件配置檔案。
     - https://docs.dapr.io/operations/components/setup-state-store/
* `config.yaml` -> Dapr app主配置檔，在Docker Compose配置Dapr Service主要會用到。
  - https://docs.dapr.io/operations/configuration/configuration-overview/
  - 在Dapr CLI預設初始化情況下產製出來。

### Component
  - `kind` -> 宣告此配置檔類型，**Component**代表這是元件配置檔案
  - `metadata` -> 宣告此元件基本描述資料。
    - `name` -> 命名元件的名稱，這裡跟Dapr的app-id是不一樣的，每個元件都有自己的名稱依據此設置。
    - `namespace` -> 命名元件的作用域名稱，如果Host環境內有設置`NAMESPACE`還境變數，依據此環境變數的值載入有符合的作用域名稱元件。
      - https://docs.dapr.io/operations/components/component-scopes/#namespaces
    - `spec` -> 宣告此元件各項資源配置。
      - `type` -> 配置元件的類型，主項有`state`、'pubsub'，子項就是使用的資源，格視為`主項.子項`。
        - `state.redis` -> 配置狀態紀錄儲存體是用Redis。
        -  `pubsub.rabbitmq` -> 配置message queue代理處理是用Rabbitmq。
      - `version` -> 配置元件版本號。
      - `metadata` -> 配置元件類型下必要的資源參數設置，還有其他自訂參數配置。
        - `name` -> 資源參數名稱
        - `value` -> 資源參數內容

### Configuration
- `kind` -> 宣告此配置檔類型，**Configuration**代表這是Dapr App主體配置檔。
- `metadata` -> 宣告此配置檔基本描述資料。
   - `name` -> 命名配置檔名稱，這裡跟Dapr的app-id是不一樣的。
- `spec` -> 宣告此配置檔各項資源配置。
  - https://docs.dapr.io/operations/configuration/configuration-overview/#sidecar-configuration-settings

### 預設Yaml配置內容
**config.yaml**
```yaml=
apiVersion: dapr.io/v1alpha1
kind: Configuration
metadata:
  name: daprConfig
spec:
  tracing:
    samplingRate: "1"
    zipkin:
      endpointAddress: http://zipkin:9411/api/v2/spans

```
- `kind` -> 宣告此配置檔類型，**Configuration**代表這是Dapr App主體配置檔。
- `metadata` -> 宣告此配置檔基本描述資料。
   - `name` -> 命名配置檔名稱，這裡跟Dapr的app-id是不一樣的。
- `spec` -> 宣告此配置檔各項資源配置。
   - `tracing` -> 配置Dapr app追蹤每一個請求流程過程記錄，凡走過必定會留下痕跡，這裡配置如何保存痕跡設定。
      - https://docs.dapr.io/operations/configuration/configuration-overview/#tracing
      - `samplingRate` -> 設置追蹤採樣每個流程節點頻率，內容值是0 ~ 1之間，如果設置為0代表不追蹤任何流程節點。
         - https://docs.dapr.io/developing-applications/building-blocks/observability/tracing-overview/#configuration
      - `zipkin` -> 預設採用`zipkin`作為保存每個流程節點過程紀錄。
        - https://zipkin.io/
        - `endpointAddress` -> zipkin服務位址。

**pubsub.yaml**
```
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: pubsub
  # namespace: default
spec:
  type: pubsub.rabbitmq
  version: v1
  metadata:
  - name: host
    value: "amqp://rabbitmq:5672"
  - name: durable
    value: true
```
- `metadata`
   - `name` -> 預設命名元件名稱為**pubsub**
   - `namespace` -> 預設不命名作用域。
- `spec`
   - `type` -> 設置元件使用的資源為**rabbitmq**，`pubsub.rabbitmq`。
   - `version` -> 預設元件版本號為**v1**。
   - `metadata` -> 設置使用的資源參數配置。
      - `name: host` -> 設置存放rabbitmq連結位址參數名稱。
        - `value: "amqp://rabbitmq:5672"` -> 存放rabbitmq連結位址，使用預設rabbitmq容器開放的Port**5672**。


**statestore.yaml**
```
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.redis
  version: v1
  metadata:
  - name: redisHost
    value: redis:6379
  - name: redisPassword
    value: ""
  - name: actorStateStore
    value: "true"
```
- `metadata`
   - `name` -> 預設命名元件名稱為**statestore**
   - `namespace` -> 預設不命名作用域。
- `spec`
   - `type` -> 設置元件使用的資源為**Redis**，`state.redis`。
   - `version` -> 預設元件版本號為**v1**。
   - `metadata` -> 設置使用的資源參數配置。
      - `name: redisHost` -> 設置存放Redis連結位址參數名稱。
         - `value: redis:6379` -> 存放Redis連結位址，使用預設Redis容器開放的Port**6379**。
      - `name: redisPassword` -> 設置存放Redis連結設置密碼參數名稱。
         - `value: ""` -> 預設Redis沒有設置任何密碼，所以預設值是空值。

## Final
當Dapr initialize之後，可以在Docker容器服務中看到以下三個服務
* `dapr_placement`
* `dapr_zipkin`
* `dapr_redis`

![](https://github.com/s123600g/jyu.demo.dapr/blob/main/wiki_images/dapr/dapr_init_docker.PNG)

> 可以透過Docker Desktop 或在終端機下`docker ps -a`來檢視 <br/>
> 到這裡可以去玩玩官方的教學，從Use the Dapr API開始。 <br/>
> https://docs.dapr.io/getting-started/get-started-api/