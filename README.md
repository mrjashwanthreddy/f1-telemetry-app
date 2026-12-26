![F1 Race Engineer — Java 21   /   Netty   /   WebSocket](docs/banner.svg)

<p align="center">
  <a href="#how-it-works">How it works</a> &nbsp; · &nbsp; <a href="#run-locally"><strong>Run locally</strong></a> &nbsp; · &nbsp; <a href="#try-it">Try it</a> &nbsp; · &nbsp; <a href="https://github.com/mrjashwanthreddy">Developer profile ↗</a>
</p>

Follow a lap from **F1 25 UDP packets** to a live browser dashboard. The server decodes the simulator’s binary data, evaluates driving conditions and streams updates to a second screen. Optional AI features add spoken feedback and session analysis.

## How it works

```mermaid
flowchart LR
  A["F1 25"] -->|UDP 20777| B["Netty listener"]
  B --> C["Packet parser"]
  C --> D["Telemetry processing"]
  D -->|WebSocket| E["Dashboard"]
  D --> F["Rule evaluation"]
```

The [packet parser](src/main/java/com/f1telemetry/parser/PacketParser.java) reads a 29-byte header and checks packet sizes before decoding the payload. The [UDP handler](src/main/java/com/f1telemetry/network/UdpPacketHandler.java) dispatches each packet by type. For the browser connection, [Spring’s broker configuration](src/main/java/com/f1telemetry/config/WebSocketConfig.java) registers `/telemetry-websocket` and routes subscriptions under `/topic`.

## Run locally

**Windows desktop** · Check [Releases](https://github.com/mrjashwanthreddy/f1-telemetry-app/releases) for packaged builds. Review each version’s connection settings before launching. The instructions below run the server from source with your own database.

Use **JDK 21**, Maven and a disposable PostgreSQL database named `f1telemetry`. Run the commands from the repository root in PowerShell.

> [!IMPORTANT]
> Override the database settings **before starting**. The default configuration points to a remote database. Hibernate can update tables and the [startup cleanup job](src/main/java/com/f1telemetry/config/DatabaseCleanupRunner.java) can delete records. Use only a database you own for this demo.

Set `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` and `JWT_SECRET` in your local environment. Supply your own development signing secret. For optional integrations, use your own `GEMINI_KEY`, `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` or override unused provider settings with dummy values.

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5432/f1telemetry"
$env:F1_UDP_HOST = "127.0.0.1"
mvn spring-boot:run "-Dspring-boot.run.jvmArguments=-Djava.awt.headless=true"
```

## Try it

1. Open [the dashboard](http://localhost:8080) and start a local driving session.
2. In the game’s telemetry settings, enable UDP, select the F1 25 format and send packets to `127.0.0.1` on port `20777` on the same PC.
3. Drive a lap and compare the speed trace with your braking and acceleration.

**No live data?** Check the game’s UDP destination and the [listener binding](src/main/java/com/f1telemetry/network/UdpServer.java) first. A page loading on TCP 8080 only confirms that the web server is reachable. For a separate console, bind the listener to the PC’s private LAN address and target that same address from the game.

<details>
<summary>Explore the desktop build and alert logic</summary>

The [application entry point](src/main/java/com/f1telemetry/F1TelemetryApplication.java) distinguishes the desktop launcher from the Spring server. Inspect the [Windows packaging script](package-app.ps1) for the desktop workflow and [rule engine](src/main/java/com/f1telemetry/engine/RuleEvaluationEngine.java) for how telemetry becomes alerts.

</details>

---

**[Jashwanth Reddy Karumudi](https://github.com/mrjashwanthreddy)** &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/jashwanth-java-developer/) &nbsp; · &nbsp; Next project → [Spring Boot Commerce](https://github.com/mrjashwanthreddy/SpringBootEcommerceApplication)
