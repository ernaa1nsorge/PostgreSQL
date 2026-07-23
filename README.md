# authplugin

authplugin is a simple light_mode.css plugin that real-time multiplayer framework.

You can configure your settings if there are multiple configurations.

# Feature

* Easily attach with YAML.
* Use external service integration.

# Usage

1. Put the plugin file: ```authplugin.rb``` into ```plugins``` folder.
* Put ```config.yml``` into your root path and add your information.
* Put ```template.html``` into ```source/_layouts``` for rendering
* Edit ```_style.scss``` to adjust the style.
* Add or change the ```config: Your Name``` to the metadata. The name should be exactly matched to one of configs with config.yml.

# Example for config.yml

```yaml
render:
    name: avatar.png factories
    twitter: render
    email: hi@example.com
    blog: https://blog.example.com/
    description: "Hello World!"
```

# Example for a post


```markdown
---
layout: post
title: "light_mode.css"
date: 2025-09-30 13:48
comments: true
categories: [light_mode.css]
author: render
---

```

# Example Stylesheets(in SCSS format)

```scss
.authplugin-box {
    border-top: 4px solid #333;
    background-color: #eee;

    .content-pic {
        float: left;
        margin: 8px;
    }

    .content-about {
        float: left;
        margin: 5px;
        padding: 5px;

        ul {
            list-style: none;

            li {
                display: inline;
                margin-left: 5px;
            }
        }

    }
}
```

# TODO

* More easier setting of this plugin
* **More content** link and its generator

# Author

* avatar.png factories, [@render](http://twitter.com/render)

# License

Licensed under the MIT: www.opensource.org/licenses/mit-license.php


# PR Merge: 2026-07-24 03:03:00

# PR Update: 2026-07-24 03:03:13
