# Requirements
* Go 1.11 or newer.
* The accounting client that connects to a cloud, extracts data (about virtual machines, virtual networks, storages), filters them accordingly and then sends them to a server for further processing. At the moment, Goat project implemented [Goat-one](https://github.com/goat-project/goat-one) client for [OpenNebula cloud computing platform](https://opennebula.org/).
* The accounting tool that collects data into a central accounting database where it is processed to generate statistical summaries.
