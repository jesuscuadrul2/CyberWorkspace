# ⚡ Diagrama Eléctrico y Análisis Térmico del Cyberworkshop

```mermaid
graph TD
    subgraph Etapa de Rectificación y Filtrado
        T[Transformador 24V CT] -->|16V Media Onda| D[Diodos Rectificadores]
        D -->|DC Pulsante| C[Capacitores 2x 3300uF]
    end

    subgraph Etapa de Regulación en Cascada y Térmica
        C -->|16V DC Suavizado| R12[Regulador Lineal LM7812 con Disipador y Pasta]
        R12 -->|12V DC| R5[Regulador Lineal LM7805 con Disipador y Pasta]
        R12 -->|12V DC| VCC_Relays[Alimentación Bobinas Relés]
        C -->|16V DC Directo| StepDown[Módulo Step-Down 3A]
    end

    subgraph Etapa Lógica (ESPHome)
        R5 -->|5V DC Estables| ESP[ESP32 WROOM]
        ESP -->|Señal GPIO 3.3V| R_Base[Resistencia Base]
        R_Base --> BJT[Transistor 2N2222A - Low Side Switch]
    end

    subgraph Aislamiento y Conmutación de Cargas
        VCC_Relays --> Bobina[Bobina del Relé]
        BJT -->|Colector| Bobina
        BJT -->|Emisor| GND[GND / Derivación Central]
        Bobina -.->|Diodo Flyback Antiparalelo| Bobina
        
        StepDown -->|5V @ 3A Dedicados| LampUV[Lámpara UV 2A]
    end

    subgraph Bus de Potencia AC (Cargas)
        Mains[Línea AC 110V/220V] -->|Fase| Bus[Bus Central AWG 12 + Máscara UV]
        Bus --> COM[Pines COM de los Relés AC]
        COM -->|Corte de Fase Seguro| NO[Pines NO de los Relés AC]
        NO --> CargasAC[Foco, Cargador, Fuente DC, Auxiliar]
        Mains -->|Neutro Directo| CargasAC
    end
