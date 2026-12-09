# 3W Control

Plataforma IoT industrial para monitorear y operar a distancia cámaras frigoríficas de conservación de fruta. Lee los PLC de cada planta, centraliza la telemetría en tiempo real, dispara alertas y permite ajustar consignas desde una app de escritorio y móvil.

Construida para **3W S.R.L.**, empresa de refrigeración industrial y atmósfera controlada del Alto Valle de Río Negro y Neuquén, que instala y mantiene las salas de frío de varios frigoríficos de la zona. Está en producción.

> Este repositorio es una vitrina: el código pertenece al proyecto y no se publica. Acá están el problema, la arquitectura y las decisiones técnicas.

## El problema

Una cámara de fruta en atmósfera controlada guarda la cosecha de meses. Si la temperatura se va de rango, el glicol deja de circular o un compresor se detiene, el daño puede ser grande y silencioso.

Antes de este sistema:

- Cada planta tenía sus PLC y paneles HMI, pero la información quedaba encerrada en la planta.
- Una falla se descubría cuando alguien la veía en el panel o cuando el técnico llegaba a la planta.
- Cambiar una consigna implicaba viajar o llamar a alguien que estuviera en la sala de máquinas.
- Cada planta tenía otra marca de PLC, otro integrador y otro protocolo, así que no había una vista común.

## Qué se construyó

Un sistema de punta a punta, desde el PLC hasta la pantalla del técnico:

- **Gateways en planta.** Una Raspberry Pi por planta habla Modbus con los PLC (TCP o serie RS-485, según la instalación) o levanta los exportes CSV del SCADA, normaliza los datos y los publica al backend por WebSocket.
- **Backend central en tiempo real.** Recibe los snapshots de todas las plantas, guarda el estado actual y el histórico por minuto, evalúa las alertas y reenvía los datos a las apps conectadas.
- **App multiplataforma.** Escritorio (Windows, macOS y Linux), iOS, Android y web, con una sola base de código. Recorre planta → cámara → variable, grafica en vivo y en histórico, y escribe consignas al PLC.
- **Motor de alertas.** Umbrales del PLC y definidos por software, alarmas propias del PLC, análisis de tendencia para avisar antes de que una variable cruce el límite, y avisos por push y por mail.
- **Escritura segura al PLC.** Cada cambio de consigna viaja app → backend → gateway → PLC, se valida contra el mapa de la planta, se habilita por planta y queda auditado con el usuario que lo hizo.
- **Funciones de operación.** Tratamientos de carga de fruta por cámara, órdenes de trabajo del service con fotos y exportación a PDF, histórico de configuración y panel de indicadores.
- **Capa de IA, en validación.** Un asistente que responde preguntas sobre la planta con herramientas de solo lectura sobre los datos y una base de conocimiento armada a partir de los programas de los PLC, evaluado contra un set de casos propio. Todavía no está habilitado para los operarios.

## Arquitectura

```mermaid
flowchart TB
    subgraph planta["Planta (una por frigorífico)"]
        plc["PLC de cámaras, sala de máquinas,<br/>compresores y atmósfera controlada"]
        scada["SCADA / HMI<br/>exporte CSV por FTP"]
        pub["Gateway en Raspberry Pi<br/>publisher Node.js"]
        plc -- "Modbus TCP o serie" --> pub
        scada -- "FTP / CSV" --> pub
    end

    subgraph central["Servidor central"]
        be["live-backend<br/>Node · Express · Socket.IO"]
        db[("PostgreSQL + TimescaleDB<br/>estado actual · histórico por minuto<br/>auditoría · configuración")]
        alert["Motor de alertas<br/>umbrales · tendencia · alarmas del PLC"]
        ai["Asistente IA<br/>Claude · herramientas de solo lectura"]
        be <--> db
        be --> alert
        be <--> ai
    end

    subgraph usuarios["Usuarios"]
        app["App 3W Control<br/>React Native · Electron · Expo"]
        notif["Push y mail"]
    end

    pub -- "WebSocket: snapshots" --> be
    be -- "WebSocket: escritura de consignas" --> pub
    pub -- "escritura validada" --> plc
    be <-->|"WebSocket + REST, JWT y RBAC"| app
    alert --> notif
```

Flujo de lectura: PLC → gateway → backend → base y app. Flujo de escritura: app → backend → gateway → PLC → confirmación de vuelta en la app. Todo viaja con el mismo formato de snapshot (valores, consignas, calidad de la lectura, marca de dato viejo), venga de Modbus en vivo o de un CSV histórico.

## Stack

| Capa | Tecnología |
|---|---|
| Gateways | Node.js, `modbus-serial` (TCP y RTU/ASCII serie), `basic-ftp`, `socket.io-client`, PM2, Tailscale |
| Backend | Node.js, Express, Socket.IO, JWT, bcrypt, helmet, rate limiting, pino |
| Datos | PostgreSQL + TimescaleDB (hypertables para la telemetría por minuto), tablas append-only para auditoría y configuración |
| App | React Native + React Native Web, Expo, Electron con auto-update, Chart.js, jsPDF |
| Notificaciones | Expo Push (APNs / FCM) y mail |
| IA | API de Anthropic (Claude), herramientas de consulta sobre la base, set de evaluación propio |
| Operación | nginx, systemd, backup diario con restauración documentada |

## Lo técnicamente difícil

- **Cada planta es distinta.** PLC Mitsubishi y Delta, Modbus TCP y Modbus serie ASCII sobre un mismo cable compartido por muchos equipos, paneles con su propia memoria y exportes CSV de SCADA. Todo converge a un único formato de snapshot, y el origen de cada dato queda marcado para no duplicar el histórico.
- **Mapas de variables generados, no escritos a mano.** Los mapas de registros de cada planta se generan leyendo los proyectos originales del PLC y del panel HMI, con validadores que fallan si una variable no cruza. Así una planta nueva se suma sin transcribir cientos de direcciones.
- **Escribir al PLC sin sorpresas.** El orden de bytes de los flotantes cambia según la marca, y algunos PLC solo aceptan una escritura si reciben además una señal de confirmación; sin ella, descartan el valor sin avisar. La escritura se habilita planta por planta y cada cambio queda en un registro que no se puede editar ni borrar.
- **Alertas que no saturan.** Anti-rebote, histéresis, severidad graduada y supresión cuando una cámara está apagada a propósito, para que el aviso que llega sea uno que hay que atender.
- **Migración sin perder historia.** El backend pasó de MongoDB a PostgreSQL + TimescaleDB con el sistema en producción y sin perder el histórico.
- **Multi-planta con aislamiento.** Control de acceso por rol y por planta, aplicado tanto en la API REST como en los canales de WebSocket: cada usuario ve solo lo que le corresponde.

## Qué cambió para la operación

- Las fallas se ven cuando pasan, no cuando alguien llega a la planta.
- Muchas correcciones se hacen a distancia, sin viajar.
- El técnico tiene en el celular el mismo dato que el panel de la sala de máquinas, con su historial.
- Cada cambio de consigna queda registrado con quién lo hizo y cuándo.
- Sumar una planta nueva pasó a ser un procedimiento documentado, no un desarrollo a medida.

## Mi rol

Diseñé, construí y opero el sistema completo: el relevamiento de cada planta, los gateways, el backend, la base de datos, la app, el motor de alertas, la capa de IA, el deploy y el soporte. Lo hice solo, trabajando junto al equipo técnico de 3W, que conoce la refrigeración y valida cada cambio contra la planta real.

Faustino Watschinger · [FW Labs](https://fwlabsllc.com)
