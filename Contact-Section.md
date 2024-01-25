
When editing be careful to write correctly formatted YAML. In YAML indentation matters. A short intro to YAML can be found [here](https://github.com/uiowa-mgb/personal-site-template/wiki/YAML).

***

# Description

The teaching section is the final section displayed on the landing page. It's intended to close out the page and a link to start an email.

![image](https://github.com/uiowa-mgb/personal-site-template/assets/52646388/4b84c6b4-e223-4bc1-bcda-197c51ed34ca)


```YAML
  contact:
    enable: true
    # title: "Custom Name"
    # content: My inbox is always open. Whether you have a question or just want to say hi, I'll try my best to get back to you!
    email: Pythagoras@mathgradboard.com
    btnName: Mail me

```

***
# Configuration


## Enable

true/false if set to false will hide the contact section.


```YAML
  contact:
    enable: true
```

## title

Optional field that replaces the "contact" title with a custom title for the section.

```YAML
  contact:
    ...
    # title: "Custom Name"
```


## content
A string that lists the contextual info. Reference picture. Note: ```|-``` tells yaml to expect a multi-line string, white space is important here.

```YAML
  contact:
    ...
    # content: My inbox is always open. Whether you have a question or just want to say hi, I'll try my best to get back to you!
```

## email

The email that the button will start a mailto with.

```YAML
  contact:
    ...
    email: Pythagoras@mathgradboard.com

```
## btnName

The label that the button will display. reference image.

```YAML
  contact:
    ...
    btnName: Mail me

```