# ⚡ Diagrama Eléctrico y Análisis Térmico del Cyberworkshop

```mermaid
graph TD
    subgraph Etapa_Rectificacion [Etapa de Rectificacion y Filtrado]
        T[Transformador 24V CT] -->|16V Media Onda| D[Diodos Rectificadores]
        D -->|DC Pulsante| C[Capacitores 2x 3300uF]
    end

    subgraph Etapa_Regulacion [Etapa de Regulacion y Termica]
        C -->|16V DC Suavizado| R12[Regulador LM7812 con Disipador]
        R12 -->|12V DC| R5[Regulador LM7805 con Disipador]
        R12 -->|12V DC| VCC_Relays[Alimentacion Bobinas Relés]
        C -->|16V DC Directo| StepDown[Modulo Step-Down 3A]
    end

    subgraph Etapa_Logica [Etapa Logica ESPHome]
        R5 -->|5V DC Estables| ESP[ESP32 WROOM]
        ESP -->|Senal GPIO 3.3V| R_Base[Resistencia Base]
        R_Base --> BJT[Transistor 2N2222A Low Side Switch]
    end

    subgraph Aislamiento_Cargas [Aislamiento y Conmutacion]
        VCC_Relays --> Bobina[Bobina del Rele]
        BJT -->|Colector| Bobina
        BJT -->|Emisor| GND[GND / Derivacion Central]
        Bobina -.->|Diodo Flyback Antiparalelo| Bobina
        StepDown -->|5V @ 3A Dedicados| LampUV[Lampara UV 2A]
    end

    subgraph Bus_AC [Bus de Potencia AC]
        Mains[Linea AC] -->|Fase| Bus[Bus Central AWG 12]
        Bus --> COM[Pines COM Relés AC]
        COM -->|Corte de Fase Seguro| NO[Pines NO Relés AC]
        NO --> CargasAC[Foco, Cargador, Fuente DC, Auxiliar]
        Mains -->|Neutro Directo| CargasAC
    end
