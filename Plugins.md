![Go! Deploy logo](https://github.com/hellgate75/go-deploy/raw/master/images/go-deploy-github-card.png)

# Go! Deploy

**Plugins Development Section**


## Plugins Development

Following available plugin categories:
* Client Module Plugins - Implements Custom Client Components for deploying step's sctions on the target server (or unit)
* Deploy Command Module Plugins - Implements Custom Commands used in feeds and/or feed fragments
* Client Commands Module Plugins - Implements features for required  provided or custom Client Commands plugins injection, used and managed by any of the Client components.



## Plugins

In linux system it's possible to write new features using the current client ones or developing new features. It refers to a Go-Language Build-In technology.
Please read following documntation: [Go Language Plugin Package](https://golang.org/pkg/plugin/)



## Client Module Plugins

In order to develop a client module plugin please follow provided instructions:

Plugin(s) have own interfaces, available in plug-in operations, as follow:

For client(s) plugins (definition of custom clients), you can :
* Develop Proxy Function interface as described and with same name of function [proxy.getModules()](https://github.com/hellgate75/go-deploy/blob/master/modules/proxy/proxy.go)
* Develop Client Wrapper as described in the interface [ConnectionHandler](https://github.com/hellgate75/go-deploy/blob/master/net/generic/interfaces.go)

An example of this kind of plugin is available in following repositories:
* [Go! Deploy Client Modules](https://githib.com/hellgate75/go-deploy-clients)

Buil-in clients:
* SSH Protocol
* Go! TLS/TCP Client Protocol



## Deploy Command Module Plugins

In order to develop a deploy command module plugin please follow provided instructions:

Plugin(s) have own interfaces, available in plug-in operations, as follow:
* Develop Proxy Function interface [GetModulesMap](https://github.com/hellgate75/go-deploy-modules/blob/master/modules/stub.go)
* Develop a Discovery Function and allocating a map of string (unique plugin name) and [ProxyStub](https://github.com/hellgate75/go-deploy/blob/master/modules/meta/meta.go) that contains the discovery function, providing the command [Converter](https://github.com/hellgate75/go-deploy/blob/master/modules/meta/meta.go) component. Converter interface is used to parse the code from the [Feed](https://github.com/hellgate75/go-deploy/blob/master/types/generic/config.go) file and provifing a runnable element implementing [StepRunnable](https://github.com/hellgate75/go-deploy/blob/master/types/threadas/pool.go) interface, filled with parsed data.

An example of this kind of plugin is available in following repositories:
* [Go-Deploy Client Modules](https://github.com/hellgate75/go-deploy-clients)



## Client Command Module Plugins

Please refer to instructions for available clients:
* [Go! TLS/TCP Client](https://githib.com/hellgate75/go-tcp-client)



## Enable plugins injection

You can configure plugin(s) availability, file extension and base folder via command line start-up command or configuration file for any of the available plugin engines/proxies.



## Navigate the site


Come back to the [Home Page](https://github.com/hellgate75/go-deploy/wiki/Home)
