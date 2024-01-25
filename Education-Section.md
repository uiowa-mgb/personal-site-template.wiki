When editing be careful to write correctly formatted YAML. In YAML indentation matters. A short intro to YAML can be found @@@here

***

# Description

The education section is the third section displayed on the landing page. 

![image](https://github.com/uiowa-mgb/personal-site-template/assets/52646388/13fe7ea9-4b13-4d5d-90dc-16563fed5856)

```YAML
  education:
    enable: true
    # title: "Custom Name"
    index: false
    items:
      - title: "tellus sit amet pulvinar"
        school:
          name: "Hermodamas of Samos"
          url: "https://en.wikipedia.org/w/index.php?title=Hermodamas_of_Samos&action=edit&redlink=1"
        date: "595 BC - 590 BC"
      - title: "Quisque consectetur"
        school:
          name: "Pherecydes of Syros"
          url: "https://en.wikipedia.org/wiki/Pherecydes_of_Syros"
        date: "595 BC - 590 BC"
        GPA: "3.9 out of 5.0"
        content: |-
          In dolor dolor, eleifend at leo a, viverra convallis risus. Aliquam eu leo
          diam. Vivamus at urna dignissim, venenatis dolor ut, laoreet elit.
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
        featuredLink:
          enable: true
          name: "My academic record"
          url: "https://example.com"
```

***
# Configuration

