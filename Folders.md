![Go! Deploy logo](https://github.com/hellgate75/go-deploy/raw/master/images/go-deploy-github-card.png)

# Go! Deploy

**Project Folder Structure Section**

## Project Folder Structure

Following folder structure:

```
[+] <Project Name>
    [+] env
        - deploy-config.yaml|json|xml
        - deploy-config-{env}.yaml|json|xml
        - deploy-envs.yaml|json|xml (user defined)
        - deploy-net.yaml|json|xml
        - deploy-net-{env}.yaml|json|xml
        - deploy-plugins.yaml|json|xml
        - deploy-plugins-{env}.yaml|json|xml
        - deploy-type.yaml|json|xml
        - deploy-type-{env}.yaml|json|xml
        - hosts.yaml|json|xml (user defined)
        - hosts-{env}.yaml|json|xml
        - vars.yaml|json|xml (user defined)
    [+] <certificates folder> (user defined)
        - <client-certificate-name>.pem
        - <client-key-name>.key
    [+] <sub feed folder name> (user defined)
        - <feed-name>.yaml|json|xml
        - <feed-name>.yaml|json|xml
        - <feed-name>.yaml|json|xml
    [+] <steps fragment folder name> (user defined)
        - <step-fragment-name>.yaml|json|xml
        - <step-fragment-name>.yaml|json|xml
        - <step-fragment-name>.yaml|json|xml
    <main-feed-name>.yaml|json|xml
```

Files can be encoded in YAML, JSON and XML file format.

Here reference structures:
* Deploy Config (`deploy-config.yaml|json|xml`) Destination Structure is [DeployConfig](https://github.com/hellgate75/go-deploy/blob/master/types/module/config.go)
* Net Protocol Type (`deploy-net.yaml|json|xml`) Destination Structure is [NetProtocolType ](https://github.com/hellgate75/go-deploy/blob/master/types/module/config.go)
* Deploy Type Destination (`deploy-type.yaml|json|xml`) Structure is [DeployType](https://github.com/hellgate75/go-deploy/blob/master/types/module/config.go)
* Deploy Plugins Type Destination (`deploy-plugins.yaml|json|xml`) Structure is [PluginsConfig](https://github.com/hellgate75/go-deploy/blob/master/types/module/config.go)
* Host Groups (`hosts.yaml|json|xml`) Destination Structure is [HostGroupsConfig](https://github.com/hellgate75/go-deploy/blob/master/types/defaults/defaults.go)
* Variables (`vars.yaml|json|xml`) Destination Structure is [Vars](https://github.com/hellgate75/go-deploy/blob/master/types/defaults/defaults.go)
* Environments (`deploy-envs.yaml|json|xml`) Destination Structure is [Environments](https://github.com/hellgate75/go-deploy/blob/master/types/defaults/defaults.go)



## Navigate the site


Come back to the [Home Page](https://github.com/hellgate75/go-deploy/wiki/Home)
