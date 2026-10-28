Welcome to the BareLoop wiki!


```mermaid
flowchart TD
    A["UART RX 데이터 수신"] --> B["DMA Circular Buffer"]
    B --> C{"IDLE / DMA 이벤트"}
    C --> D["수신 위치 확인"]
    D --> E{"새 데이터 존재?"}
    E -->|Yes| F["Ring Buffer에 저장"]
    E -->|No| B
    F --> G["FreeRTOS Task Notify"]
    G --> H["Parser Task"]
    H --> I["명령어 처리"]
    I --> B
```