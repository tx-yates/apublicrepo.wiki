<p align="center">
  <img src='https://static.wixstatic.com/media/8fd555_3967646fc44e41d5b0ea20cb6b37f661~mv2.png/v1/crop/x_0,y_1,w_1708,h_422/fill/w_170,h_42,al_c,q_95/8fd555_3967646fc44e41d5b0ea20cb6b37f661~mv2.webp'
       alt='nubix.io'
  />
</p>

Building your first app can be a daunting task. This page is intended to help you find the critical information you need to get started.

# Pipelines
Pipelines are the basic unit of development within Nubix and are created using the Nubix Orchestration Hub. Pipelines are created using both pre-packaged components Nubix calls Tiny Services as well as custom code. Custom code is written in Lua (a popular language for embedded development).

Typically, a pipeline will read a piece of data from a sensor, do some operations on that data, then perform an action based on the results and/or store the results. For example, a simple pipeline would consist of stages:
- Read from a sensor. For example, get readings from an ADXL345 accelerometer.
- Compute a value. For example, compute the magnitude of the movement from the sensor readings.
- Take an action. For example, turn on a warning LED if the magnitude exceeds a threshold value.
- Store the data. For example, send all events with a magnitude over a specified threshold to a cloud server.

Using the metricsBatch describes how to read and process data from a sensor.

<table>
  <tr>
    <th># Tiny Containers</th>
    <th># Tiny Services</th>
    <th># Advanced Concepts</th>
  </tr>
  <tr>
    <td>link TC 1</td>
    <td>link TS 1</td>
    <td>link AC 1</td>
  </tr>
  <tr>
    <td>link TC 2</td>
    <td>link TS 2</td>
    <td>link AC 2</td>
  </tr>
  <tr>
    <td>link TC 3</td>
    <td>link TS 3</td>
    <td>link AC 3</td>
  </tr>
</table>

# Tiny Containers
Tiny containers are the way application logic is deployed in Nubix. A tiny container is a set of pipelines. There is no code involved in creating a tiny container -- they are configured within the Nubix Orchestration Hub. It is a simple process consisting of creating and naming a container in the UI, then specifying which pipelines to include in the container.

Tiny containers are then deployed to Nubix container-runtimes via the Orchestration Hub. The process of setting up a container-runtime is platform specific. See the links in the sidebar for the Raspberry Pi, Beaglebone Black or different flavors of Linux for how to deploy a Nubix container-runtime.

# Essentials
- Getting started with Raspberry Pi
- Pipeline data model
- Using the metricsBatch
# Tiny Services
- Using GPIO
- Data management using local storage
# Advanced Features
- Build your own I²C component driver
- Using attached InfluxDB
- Using attached Redis
- Using I²C
