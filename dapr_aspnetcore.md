簡介關於Demo使用的Dapr與Docker Compose設置結合的Asp.net Core Microservices範例。

# (一)關於Dapr、Docker Compose
簡介關於Demo使用的Dapr與Docker Compose設置。 <br/>
在Docker Compose配置內，每一個Web Api都會搭配一個跟它對應的Dapr App容器服務作為一個組合，在Web Api之間互相溝通皆透過各自對應的Dapr App作為兩方之間代理溝通橋梁。

## Dapr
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


# (二)專案建置

## 導入NLog

## 導入Dapr .NET SDK

# (三)Dapr Pub/Sub實作

## 發佈訊息

## 訂閱主題