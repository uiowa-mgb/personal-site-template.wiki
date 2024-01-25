When editing be careful to write correctly formatted YAML. In YAML indentation matters. A short intro to YAML can be found [here](https://github.com/uiowa-mgb/personal-site-template/wiki/YAML).

***

# Description

The talks section is the fifth section displayed on the landing page. It's intended to list talks given and context for the talk.

![image](https://github.com/uiowa-mgb/personal-site-template/assets/52646388/04486c4d-0481-4e8e-8ca8-164f2ee9a382)

```YAML
  talks:
    enable: true
    # title: "Custom Name"
    index: false
    items:
      - title: "A talk about triangles"
        info:
          name: "Hermodamas of Samos Conference of champions"
          url: "https://en.wikipedia.org/w/index.php?title=Hermodamas_of_Samos&action=edit&redlink=1"
        date: "590 495BC"
      - title: "A talk about Circles"
        info:
          name: "Hermodamas of Samos Conference of champions"
          url: "https://en.wikipedia.org/w/index.php?title=Hermodamas_of_Samos&action=edit&redlink=1"
        date: "591 BC"
        content: |-
            - Lorem ipsum dolor sit amet consectetur adipisicing elit.
            - Tempora esse, eaque delectus nulla quo doloribus itaque expedita alias natus optio totam maxime nihil excepturi velit a animi laborum hic similique.
        featuredLink:
          enable: true
          name: "Slides"
          url: "https://example.com"
```

***
# Configuration


## Enable

true/false if set to false will hide the talks section.


```YAML
  talks:
    enable: true
```

## title

Optional field that replaces the "talks" title with a custom title for the section.

```YAML
  talks:
    ...
    # title: "Custom Name"
```

## index

true/false controls if the section is indexed for search. No need to change.

```YAML
  talks:
    ...
    index: false
```

## items

A list of talks given. Configure as a valid YAML list.

```YAML
  talks:
    ...
    items:
      - title: "A talk about triangles"
        info:
          name: "Hermodamas of Samos Conference of champions"
          url: "https://en.wikipedia.org/w/index.php?title=Hermodamas_of_Samos&action=edit&redlink=1"
        date: "590 495BC"
      - title: "A talk about Circles"
        info:
          name: "Hermodamas of Samos Conference of champions"
          url: "https://en.wikipedia.org/w/index.php?title=Hermodamas_of_Samos&action=edit&redlink=1"
        date: "591 BC"
        content: |-
            - Lorem ipsum dolor sit amet consectetur adipisicing elit.
            - Tempora esse, eaque delectus nulla quo doloribus itaque expedita alias natus optio totam maxime nihil excepturi velit a animi laborum hic similique.
        featuredLink:
          enable: true
          name: "Slides"
          url: "https://example.com"
```
### List item

The list items have 2 required fields and 4 optional fields

#### Required

##### title

The title of the talks box. Reference image.

```YAML
  talks:
    ...
    items:
      - title: "A talk about Circles"
```



##### info

Contains two fields that describe the info attended.

* name - a string for the name of the info.
* url - a string for the link to the info.

```YAML
  talks:
    ...
    items:
      - ...
        info:
          name: "Hermodamas of Samos Conference of champions"
          url: "https://en.wikipedia.org/w/index.php?title=Hermodamas_of_Samos&action=edit&redlink=1"
```


#### Optional

##### date

A string that lists the dates attended. Reference picture.
```YAML
  talks:
    ...
    items:
      - ...
        date: "591 BC"
```




##### content
A string that lists the contextual info. Reference picture. Note: ```|-``` tells yaml to expect a multi-line string, white space is important here.

```YAML
  talks:
    ...
    items:
      - ...
        content: |-
            - Lorem ipsum dolor sit amet consectetur adipisicing elit.
            - Tempora esse, eaque delectus nulla quo doloribus itaque expedita alias natus optio totam maxime nihil excepturi velit a animi laborum hic similique.
```


##### FeaturedLink

This contains three fields that include a button to link to external resources. Reference picture.

* enable - true/false to show the button
* name - label to display on the button.
* url - the url to navigate to when button is pressed.

```YAML
  talks:
    ...
    items:
        -...
        featuredLink:
          enable: true
          name: "Slides"
          url: "https://example.com"
```

