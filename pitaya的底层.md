# 1 Agent / Conn / PlayerConn / Session / Handler
Acceptor 负责监听端口（TCP 或 TLS），接收客户端连接

net.Conn 是 Go 底层的连接句柄

PlayerConn 对 net.Conn 做封装，存远端地址、ProxyProtocol 信息

Agent / agentImpl：每个玩家一个实例
持有 PlayerConn 和 Session
管理心跳、消息队列、写消息

Session：玩家的状态、唯一 ID、临时变量、路由信息

Handler：业务逻辑处理

调用 Session 信息来处理消息

写回的数据通过 Agent → PlayerConn → net.Conn

                  ┌───────────────┐
                  │  Acceptor     │
                  │ (TCP/TLS Listen) │
                  └───────┬───────┘
                          │ Accept()
                          ▼
                  ┌───────────────┐
                  │  net.Conn     │
                  │ (底层 TCP Socket) │
                  └───────┬───────┘
                          │ 封装
                          ▼
                  ┌───────────────┐
                  │ PlayerConn    │
                  │ - remoteAddr  │
                  │ - proxy info  │
                  └───────┬───────┘
                          │ 挂载
                          ▼
                  ┌───────────────┐
                  │  Agent / agentImpl │
                  │ - PlayerConn      │
                  │ - Session         │
                  │ - 心跳/消息队列    │
                  └───────┬───────┘
                          │ 消息交给
                          ▼
                  ┌───────────────┐
                  │ Handler        │
                  │ - 业务逻辑处理  │
                  │ - Push/Response │
                  └───────┬───────┘
                          │ 写回
                          ▼
                  ┌───────────────┐
                  │ PlayerConn /  │
                  │ net.Conn      │
                  └───────────────┘