![Go! Deploy logo](https://github.com/hellgate75/go-deploy/raw/master/images/go-deploy-github-card.png)

# Go! Deploy

**Feeds Structure Section**


## Feeds

[Feed](https://github.com/hellgate75/go-deploy/blob/master/types/generic/config.go) is like a worksheet that contains other steps, more imported steps (fragment steps [files->OptionSet](https://github.com/hellgate75/go-deploy/blob/master/types/generic/config.go) or even into any step one or more Feeds.

The Feed collects executable units named [steps](https://github.com/hellgate75/go-deploy/blob/master/types/module/config.go)


## How does the Feed hierarchy works?

Feed structure is hierarchical and accordignly to the declared steps you can import
other steps and feeds, as step sub components. 

See below image for details: 

![Go! Deploy Feed Structure](https://github.com/hellgate75/go-deploy/raw/master/images/feed-structure.png)



## Navigate the site


Come back to the [Home Page](https://github.com/hellgate75/go-deploy/wiki/Home)
s
