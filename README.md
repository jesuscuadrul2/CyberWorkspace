# 🛠️ Cyberworkshop & Drybox: Nodo de Automatización Eléctrica y Gestión Climática Edge con ESPHome

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![ESPHome](https://img.shields.io/badge/ESPHome-%232D3748.svg?style=for-the-badge&logo=esphome&logoColor=white)
![Home Assistant](https://img.shields.io/badge/home%20assistant-%2341BDF5.svg?style=for-the-badge&logo=home-assistant&logoColor=white)
![YAML](https://img.shields.io/badge/yaml-%23ffffff.svg?style=for-the-badge&logo=yaml&logoColor=black)

Este repositorio contiene la arquitectura de hardware y el firmware de configuración unificada para el **Ecosistema Cyberworkshop**. Utilizando un único microcontrolador ESP32-WROOM integrado de forma nativa a **Home Assistant** mediante el protocolo **ESPHome API**, el sistema gestiona simultáneamente el control de potencia del laboratorio de electrónica y el lazo de control climático de circuito cerrado para una cámara de secado de filamentos (Drybox).

## ✨ Características Principales

* **🔌 Control de Cargas AC/DC Multi-Canal:** Gestión digital de 6 canales independientes para actuadores de Corriente Alterna (Iluminación, cargadores, fuentes de laboratorio) y Corriente Continua (Extractores, lámpara UV).
* **🌀 Lazo de Control Local Invariante (Drybox):** Algoritmo de control automatizado en el *edge* para el acondicionamiento térmico y deshumidificación de un frigobar reciclado (capacidad para 8 kg de filamento 3D), manteniendo una humedad relativa estable del ~20%.
* **📉 Histéresis Dinámica Antirruido:** Lazo de control local parametrizado con un rango muerto de 5% (Disparo a >30.0% HR, paro a <25.0% HR) para mitigar el desgaste mecánico y el fenómeno de conmutación oscilatoria rápida (*chattering*).
* **📱 Acceso Táctil NFC e Integración IoT:** Disparadores de automatización vinculados a tarjetas NFC que permiten encender el laboratorio completo mediante aproximación del smartphone, interactuando con alertas móviles *push* directas en caso de degradación de la sílica reactivable (>40% HR).

## 📐 Diseño de Hardware y Etapa de Potencia

El circuito electrónico fue diseñado bajo estrictas normas de aislamiento y supresión de ruido eléctrico transitorio para garantizar estabilidad continua 24/7.

### 🛡️ 1. Protecciones Críticas en GPIOs
Las bobinas de los relés mecánicos demandan corrientes que exceden los límites máximos de los pines digitales del microcontrolador. 
* **Etapa de Activación:** Se acoplaron transistores BJT **2N2222A** operando en zona de saturación para actuar como interruptores de corriente hacia las bobinas.
* **Protección contra Transitorios Inductivos:** Se soldaron **diodos rectificadores en antiparalelo (Flyback)** en paralelo a las bobinas de cada relé. Esto disipa de forma segura las corrientes de retorno y picos de alta tensión generados por el colapso del campo magnético de la inductancia al desenergizarse, blindando al ESP32 contra reinicios abruptos o fallas destructivas.

### ⚡ 2. Red de Alimentación Desacoplada
Para evitar caídas de tensión bruscas (*brownouts*) causadas por la conmutación de cargas inductivas, el sistema desacopla galvánicamente las líneas eléctricas utilizando **tres fuentes independientes**:
* **Línea de Control Lógica:** Fuente dedicada de **5V DC** regulada exclusivamente para el ESP32-WROOM y sensores.
* **Línea de Conmutación:** Fuente de **12V DC** dedicada al circuito de potencia de los relés.
* **Línea de Carga de Alta Potencia:** Un regulador de conmutación *step-down* independiente capaz de entregar **5V @ 3A**, dimensionado específicamente para soportar el consumo pico de **2A** de la lámpara UV de curado.

---

## 📡 Mapeo de Entradas/Salidas y Hardware de Campo

| Componente / Carga | Pin GPIO | Plataforma | Tipo de Carga / Protocolo |
| :--- | :---: | :--- | :--- |
| **Taller - Foco** | `GPIO 19` | `switch.gpio` | Actuador / Corriente Alterna (AC) |
| **Taller - Cargador** | `GPIO 18` | `switch.gpio` | Actuador / Corriente Alterna (AC) |
| **Taller - Fuente DC** | `GPIO 32` | `switch.gpio` | Actuador / Corriente Alterna (AC) |
| **Taller - Auxiliar AC** | `GPIO 33` | `switch.gpio` | Actuador / Corriente Alterna (AC) |
| **Taller - Extractor** | `GPIO 27` | `switch.gpio` | Actuador / Corriente Continua (DC) |
| **Taller - Lámpara UV** | `GPIO 14` | `switch.gpio` | Actuador / Corriente Continua (DC) |
| **Sensor AM2301A (DHT22)** | `GPIO 4` | `sensor.dht` | Bus Digital / Sensor Clima Drybox |

---

## 📐 Diseño de Hardware y Diagrama Eléctrico
La arquitectura completa de la fuente de poder lineal en cascada, el sistema de regulación térmica y el aislamiento por transistores 2N2222A está documentada en el siguiente esquema:

👉 **[Ver Diagrama Eléctrico y Análisis Térmico detallado](./docs/hardware-schematic.md)**

## 💻 Firmware: Lógica de Control Edge (ESPHome Snippet)

El siguiente fragmento de configuración demuestra cómo la lógica del lazo de control se ejecuta directamente en el microcontrolador de forma local y autónoma, sin depender de la conectividad de red para proteger los materiales:

```yaml
sensor:
  - platform: dht
    pin: 4 
    model: AM2302 
    temperature:
      name: "Taller - Temperatura Drybox"
    humidity:
      name: "Taller - Humedad Drybox"
      id: humedad_drybox
      
      on_value_range:
        # Control Umbral Alto: Activación del forzado de secado
        - above: 30.0
          then:
            - switch.turn_on: relay_extractor
            
        # Control Umbral Bajo: Apagado por histéresis (Evita Chattering)
        - below: 25.0
          then:
            - switch.turn_off: relay_extractor

        # Notificación Push Crítica vía Home Assistant Core API
        - above: 40.0
          then:
            - homeassistant.service:
                service: notify.notify
                data:
                  title: "⚠️ Alerta Drybox Taller"
                  message: "La humedad superó el 40%. Revisa sellos o reactiva la sílica."


