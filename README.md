@startuml
!theme plain

package "Client" {
  [React Client App] as Client
}

package "Backend System" {
  [API Gateway] as Gateway
  
  node "Services" {
    [Users Service] as UsersSvc
    [Projects Service] as ProjectsSvc
    [Notifications Service] as NotifSvc
  }
  
  queue "Message Broker" as Broker
  database "Database" as DB
}

interface "REST/GraphQL API" as ApiHttp
interface "WebSocket API" as ApiWs
interface "Publish/Subscribe" as PubSub
interface "Data Access" as DataAccess

Client -up- ApiHttp
Gateway -- ApiHttp

Gateway --> UsersSvc
Gateway --> ProjectsSvc

UsersSvc -- DataAccess
ProjectsSvc -- DataAccess
DB -- DataAccess

ProjectsSvc --|> PubSub
NotifSvc --() PubSub
Broker -- PubSub

NotifSvc -- ApiWs
Client -up- ApiWs

@enduml
