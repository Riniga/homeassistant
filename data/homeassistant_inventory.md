# Home Assistant Inventory

Denna katalog innehåller export av Home Assistant-konfigurationen.

## Areas

* [areas.csv](areas.csv) – Förenklad lista över alla områden (rum och ytor).
* [areas.json](areas.json) – Fullständig information om områden.

## Devices

* [devices.csv](devices.csv) – Förenklad lista över alla enheter.
* [devices.json](devices.json) – Fullständig information om enheter.

## Entities

* [entities.csv](entities.csv) – Förenklad lista över alla entiteter och deras egenskaper.
* [entity_registry.json](entity_registry.json) – Fullständig registrering av entiteter inklusive kopplingar till enheter och områden.

## Relationer

Home Assistant organiserar information enligt:

```text
Area
 └─ Device
     └─ Entity
```

Exempel:

```text
Tvättstuga
 └─ Temperaturgivare
     └─ sensor.tvattstuga_temperatur
```

## Sammanfattning

Ögonblicksbild från exporten **2026-12-22**. Avsnittet är skrivet för hand och uppdateras inte av `scripts/export_inventory.py`. Kör exporten och uppdatera avsnittet när enheter läggs till, tas bort eller flyttas.

### Siffror

| | Antal |
| --- | --- |
| Områden | 19 (markplan 9, källare 7, vind 1, utan våning 2) |
| Enheter | 253, varav 81 nätverksklienter från UniFi och 35 tjänster (appar, HACS, backup) |
| Entiteter | 1160, varav 624 aktiva och 536 avstängda |
| Automationer | 15 |
| Scener | 2 (`scene.julbelysning` = Tänd skymningsbelysning, `scene.slack_julbelysning_duplicera` = Släck skymningsbelysning) |

De flesta avstängda entiteterna kommer från mobilappar (303 av 355) och UniFi (135 av 236).

### System och enheter

Hur enheterna når Home Assistant. Nätverksklienter, högtalare och tjänster är utelämnade. Lokalt och moln avser integrationens typ enligt Home Assistant och är inte testat i det här hemmet.

```mermaid
flowchart LR
    HA[Home Assistant<br/>Raspberry Pi 4]

    subgraph LOKALT[Lokalt, fungerar utan internet]
        Z2M[Zigbee2MQTT + Mosquitto<br/>SONOFF Dongle Max, kanal 11]
        HUE[Hue Bridge]
        PLEJD[Plejd GWY-01<br/>via HomeKit]
        UNIFI[UniFi<br/>Cloud Gateway Ultra]
        MEDIA[Cast, Sonos, webOS,<br/>Music Assistant]
    end

    subgraph MOLN[Moln, kräver internet]
        TELLDUS[Telldus Live<br/>TellStick ZNet Lite v2]
        VERISURE[Verisure<br/>VBox]
        OVRIGT[Netatmo, Gardena, Sure Petcare,<br/>Volvo, Yale, Roborock, Adax,<br/>Met, Spotify]
    end

    HA --> Z2M & HUE & PLEJD & UNIFI & MEDIA
    HA --> TELLDUS & VERISURE & OVRIGT

    Z2M --> ZB1[Vardagsrum.Outlet.Skänklampa]
    Z2M --> ZB2[Kattrum.Outlet.Badrumsfläkt]
    Z2M --> ZB3[Vardagsrum.Sensor.Klimat]
    Z2M --> ZB4[Källarhall.BinarySensor.Rök]

    TELLDUS --> TZW[Z-Wave: Aeotec MultiSensor 6<br/>Sovrum, Matkällare]
    TELLDUS --> T433[433 MHz: LED Matkällare, Fontän,<br/>klimatgivare Felix rum, Tvättstuga, Vind,<br/>Switch.02, cleveriq04]

    VERISURE --> V1[4 uttag, 5 skaksensorer,<br/>2 rökdetektorer, 3 kameror, VoiceBox]

    HUE --> H1[Hall, Kontor, Ute:<br/>3 rum, 4 lampor, 1 dimmer]
    PLEJD --> P1[Skenbelysning Kök,<br/>dimrar TV-rum, Tvättstuga]
```

### Automationer och scener

Vad som styr vad. Alla automationer finns i `automations.yaml` och båda scenerna i `scenes.yaml`.

```mermaid
flowchart LR
    subgraph IN[Utlösare]
        TID[Tid och sol]
        MRO[binary_sensor.matkallare_binarysensor_rorelse_telldus]
        FUKT[sensor.absolut_fuktighet_tvattstuga<br/>sensor.absolut_fuktighet_ute<br/>mallsensorer]
        ROK[binary_sensor.kallarhall_binarysensor_rok_zigbee_rok]
        TEST[binary_sensor.kallarhall_binarysensor_rok_zigbee_test]
    end

    subgraph AUT[Automationer]
        A1[Rörelse / Ingen rörelse i matkällaren]
        A2[Tvättstuga ventilation]
        A3[Larm Rök i källarhallen]
        A4[Test Rök i källarhallen]
        A5[7 timers: morgon, natt,<br/>soluppgång, solnedgång]
        A6[Starta / Stäng av fontänen]
        A7[Temperaturplan Felix rum]
    end

    subgraph UT[Mål]
        LED[switch.matkallare_outlet_ledbelysning_telldus]
        FLAKT[switch.kattrum_outlet_badrumsflakt_zigbee]
        MOB[notify.rickard, notify.rickard_2]
        SCEN[Scener: skymningsbelysning]
        TRAD[Enhet Utomhus.Outlet.Trädbelysning.Verisure<br/>via device_id]
        TERM[climate.termostat, Adax]
    end

    MRO --> A1 --> LED
    FUKT --> A2 --> FLAKT
    ROK --> A3 --> MOB
    TEST --> A4 --> MOB
    TID --> A5 --> SCEN
    TID --> A6 --> TRAD
    TID --> A7 --> TERM

    SCEN --> S1[light.hall, Hue]
    SCEN --> S2[switch.altanen, switch.granen,<br/>switch.groventre, Verisure]
    SCEN --> S3[switch.vardagsrum_outlet_skanklampa_zigbee]
```

### Enheter per område

Bara styrbara enheter och sensorer. Nätverksutrustning, högtalare och telefoner är utelämnade.

| Område | Enheter |
| --- | --- |
| Groventre | Ytterdörr skaksensor, Fönsterlampa uttag (Verisure). Ytterdörrens lås (Yale). Kattlucka (Sure Petcare) |
| Hall | Ytterdörr skaksensor, Röstenhet (Verisure). Byrålampa (Hue). Dammsugare och docka (Roborock) |
| Kontor | Hubbar: Telldus, Sure Petcare, Hue Bridge, Plejd. Kontorslampa (Hue). Skrivare |
| Kök | VBox, skaksensor Mediaskåp (Verisure). Skenbelysning (Plejd). Sonos |
| TV-rum | Altandörr skaksensor, Rök, Myslampa uttag, Kamera (Verisure). Klimat (Netatmo). Taklampa dimmer (Plejd). TV |
| Vardagsrum | Skänklampa (Zigbee). Altandörr skaksensor, Kamera (Verisure) |
| Utomhus | Trädbelysning uttag (Verisure). Fontän (Telldus). 2 lampor (Hue). Väder, regn och vind (Netatmo). Gräsklippare (Gardena). Bil (Volvo). Sol, väderprognos |
| Felix rum | Klimat (Telldus). Element (Adax) |
| Källarhall | Kamera (Verisure). Rökdetektorn (Zigbee) saknar område, se nedan |
| Matkällare | LED uttag (Verisure, ersatt av Telldus). Telldus-enheterna saknar område, se nedan |
| Tvättstuga | Rök (Verisure). Klimat (Telldus). Taklampa dimmer (Plejd) |
| Vind | Klimat (Telldus) |
| Förrådet, Sovrum, Krypgrunden, Leos rum, Kattrum, Källare | Inga styrbara enheter. Källare har två högtalare |

### Avvikelser att känna till

* **Nya enheter saknar område:** Badrumsfläkten, klimatsensorn och rökdetektorn (Zigbee) samt multisensorerna, rörelsesensorerna och LED-uttaget i Sovrum och Matkällare (Telldus). Skänklampan har område.
* **Gamla rester:** Verisure-uttaget `Matkällare.Outlet.Ledbelysning.Verisure` finns kvar men styrs inte av någon automation. Det finns två enheter som heter `Zigbee2MQTT Bridge`, varav en kommer från ConBee II. `cleveriq02` är avstängd. UniFi har kvar klienter för SmartThings-hubbarna och kylen.
* **Fontän och trädbelysning:** fontänautomationerna styr Verisure-enheten `Utomhus.Outlet.Trädbelysning.Verisure` via `device_id`, och skymningsscenerna styr samma enhet som `switch.altanen`. Samtidigt finns `Utomhus.Switch.Fontän.Telldus`.
* **Plejd två gånger:** HACS-integrationen Plejd har 2 enheter med alla 6 entiteter avstängda. Lamporna styrs i stället via HomeKit.
* **HACS utan enheter:** Midea (två integrationer) och Sigenergy är installerade men har inga entiteter.
* **Avviker från namnstandarden** `Rum.Typ.Funktion.System`: bland annat Plejd-dimrarna, `felix.climate.radiator.adax`, `Utomhus.Car.VolovC40` (stavfel), `Switch.02.Telldus` och `cleveriq04`.

### Ändrat sedan förra exporten (2026-12-19)

* **Borttaget:** SmartThings-integrationen med två hubbar, kylen och frysen, och 19 entiteter.
* **Tillagt:** entiteter för automationerna Larm och Test Rök i källarhallen, samt nya UniFi-klienter.
* **Uppdaterat:** Supervisor 2026.12.4, Music Assistant 2.11.0.
