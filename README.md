# Clover Cloud Runtime

[![MIT license](https://img.shields.io/github/license/eteriall/clover_cloud_runtime)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://github.com/eteriall/clover_cloud_runtime/actions/workflows/build.yaml)

### Software service for drone programming.
## http://alpha.coex-cloud.ru

<img width="1680" alt="Screenshot taken on February 16, 2022 at 20:02:55" src="https://user-images.githubusercontent.com/57683566/154317387-83aa605d-06ab-418b-98a7-dd4084815c7d.png">


Clover Cloud Runtime is part of the COEX-Cloud project, a cloud service for simulating quadcopter behavior and programming them in the cloud.

* `http://<ip_address>:8000` – Blockly.
*  `http://<ip_address>:591` – Visual Studio code.
* `http://<ip_address>:8080` – Clover's web tools.
* `http://<ip_address>:57575` – Terminal.
* `http://<ip_address>:7070` – Gazebo web.



<img src="https://user-images.githubusercontent.com/57683566/154319227-1a41ed9e-b7d9-484f-82ed-3586fbb76b19.png" width="600px">

Three systemd services are running on the VM at the same time:
- CLOVER-CLOUD-APP - Clover Cloud Runtime. Port 80.
- CLOVER-CLOUD - Docker container with ROS, Gazebo, and an internal code-server for editing flight-control code. Exposed ports: 7070, 57575, 8080, 591, 8000.
- CODE-SERVER - External VS Code instance for testing new features and editing the source code of all services. Any tester can get access, but after release access will be restricted. This service also provides access to the VM console with root privileges. Port 5000.
