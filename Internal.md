### **Подробное описание `internal/`**  
Директория содержит **ядро логики приложения**, разбитое на изолированные модули. Вот детализация:  

---

#### **1. `internal/monitor/`**  
**Задача:** Сбор данных о дисковых операциях.  

- **`ebpf/`**  
  - Загрузка eBPF-программ в ядро.  
  - Обработка событий (системные вызовы `read/write`).  
  - Пример файла:  
    ```go
    // tracker.go
    type Tracker struct {
        prog *ebpf.Program
    }
    func New() (*Tracker, error) {
        // Загрузка eBPF из .elf-файла
    }
    ```

- **`procfs/`**  
  - Парсинг `/proc/diskstats`, `/sys/block/*/stat`.  
  - Пример:  
    ```go
    // parser.go
    func ReadStats(device string) (DiskStats, error) {
        // Чтение /proc/diskstats
    }
    ```

- **`iouring/`**  
  - Асинхронный мониторинг через `io_uring`.  
  - Пример:  
    ```go
    // monitor.go
    func StartRing() (chan IOEvent, error) {
        // Настройка io_uring
    }
    ```

---

#### **2. `internal/cgroups/`**  
**Задача:** Управление IO-приоритетами процессов.  

- **Основные функции:**  
  - Создание cgroup для процесса.  
  - Установка `io.weight` (пропорциональное распределение IO).  
  - Пример:  
    ```go
    // manager.go
    func SetIOLimit(pid int, weight uint) error {
        // Запись в /sys/fs/cgroup/.../io.weight
    }
    ```

---

#### **3. `internal/api/`**  
**Задача:** Внешние интерфейсы управления.  

- **`rest/`**  
  - HTTP-эндпоинты на Gin/Fiber:  
    ```go
    // server.go
    r.GET("/metrics", func(c *gin.Context) {
        stats := monitor.GetStats()
        c.JSON(200, stats)
    })
    ```

- **`grpc/`**  
  - gRPC-сервис (Protobuf):  
    ```protobuf
    // api.proto
    service DiskMon {
        rpc GetMetrics(MetricsRequest) returns (MetricsResponse);
    }
    ```

---

#### **4. `internal/metrics/`**  
**Задача:** Экспорт метрик для Prometheus.  

- **Пример:**  
  ```go
  // exporter.go
  prometheus.MustRegister(
      prometheus.NewGaugeFunc(
          prometheus.GaugeOpts{
              Name: "disk_latency_ms",
              Help: "Current disk latency",
          },
          func() float64 { return monitor.GetLatency() },
      ),
  )
  ```

---

#### **5. `internal/alerting/`**  
**Задача:** Анализ аномалий (например, высокая задержка).  

- **Пример правила:**  
  ```go
  // engine.go
  func Check() {
      if latency > cfg.Threshold {
          slack.SendAlert("High latency: %dms", latency)
      }
  }
  ```

---

### **Ключевые принципы:**  
1. **Инкапсуляция**: Код вне `internal/` не импортирует эти модули напрямую.  
2. **Тестируемость**: Каждый модуль изолирован (можно мокать зависимости).  
3. **Масштабируемость**: Новые фичи добавляются как подпакеты.  

Пример импорта внутри проекта:  
```go
// cmd/diskmond/main.go
import (
    "github.com/yourname/diskmon/internal/monitor"
    "github.com/yourname/diskmon/internal/api"
)
```

Если нужно углубиться в конкретный модуль — спрашивай!