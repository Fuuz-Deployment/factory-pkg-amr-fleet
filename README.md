# Factory Sim AMR Fleet Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **AMR fleet (VDA 5050 over MQTT)**
simulator (`mqtt-amr-fleet`), which is [Part 1, Factory Sim AMR Fleet](https://marketplace.fuuz.com/apps/factory-sim-amr-fleet) and runs in Docker on your own computer.

Ten autonomous mobile robots (VDA 5050 over MQTT) and their fleet manager's REST API. Intralogistics: robot state, missions and fleet KPIs.

The package adds 2 devices, 5 device subscriptions, 4 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim AMR Fleet](https://marketplace.fuuz.com/apps/factory-sim-amr-fleet): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim AMR Fleet@1.2.3.fuuz](Plant%20Sim%20AMR%20Fleet@1.2.3.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **AMR Fleet Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: simsAmrFleetMqtt, simsAmrFleetRest
- Screens: Plant Sim AMR Fleet Dashboard
- Routes: AMR Fleet Dashboard
- Data flows: simsDeviceDashboard, simsNativeSeed, simsAmrFleetMqttLive, simsAmrMissionRequest
- Roles: Plant Simulators
- Device subscriptions: 5

Version 1.2.3. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
