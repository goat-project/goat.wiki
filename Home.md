The whole accounting system is responsible for fetching accounting data and exporting them to the required format. 

![goat-diagram](https://github.com/goat-project/goat/blob/master/img/goat-diagram.png)

The accounting system is divided into 2 components:
* Client
* Server

## Client

The accounting client is a command-line tool that connects to a cloud, extracts data, filters them accordingly and then sends them to a server for further processing.

At the moment, the Goat project implemented Goat-one client for [OpenNebula cloud computing platform](https://opennebula.org/). For more information, see [here](https://github.com/goat-project/goat-one).

## Server

The accounting server is a service that is running in the background and waiting for a connection from a compatible client. Once the server receives accounting data, it is transformed into the configured format and writes them to the destination file. Multiple clients can use the server at once.

The Goat server supports 3 structures and all of them are transformed into the specific format. Virtual machines are transformed according to the predefined **template**. The template is specified by the CLI flag before the server starts. The example of a template is [here](https://github.com/goat-project/goat/blob/master/templates/vm.tmpl). Virtual networks are transformed into **JSON** format, and storages are transformed into **XML** format.

### Consumer

The generated files are processed by the **consumer**. It collects data into a central accounting database where it is processed to generate statistical summaries. 

* [APEL](https://wiki.egi.eu/wiki/APEL)
* [Prometheus](https://prometheus.io/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/25423296/163456776-7f95b81a-f1ed-45f7-b7ab-8fa810d529fa.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
  <img alt="Shows an illustrated sun in light mode and a moon with stars in dark mode." src="https://user-images.githubusercontent.com/25423296/163456779-a8556205-d0a5-45e2-ac17-42d089e3c3f8.png">
</picture>
