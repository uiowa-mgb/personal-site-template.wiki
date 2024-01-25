When editing be careful to write correctly formatted YAML. In YAML indentation matters. A short intro to YAML can be found @@@here

***

# Description
The navbar section describes the layout and content of the top navbar/menu. For example if you configure:
```YAML
  navbar:
    align: ms-auto # No need to change
    disableSearch: false
    stickyNavBar:
      enable : true
      showOnScrollUp : true
    menus:
      disableAbout: false
      disableExperience: false
      disableEducation: false
      disableProjects: true
      disableAchievements: true
      disableContact: true
      main:
        - identifier: Publications
          name: Publications
          title: Publications
          url: /publications
        #Dropdown menu
        - identifier: dropdown
          title: Example dropdown menu
          name: Extras
          children:
            - identifier: Blog
              title: Blog
              name: Blog
              url: /blog
            - identifier: "???"
              title: "???"
              name: "???"
              url: /another_section

```
gives
![image](https://github.com/uiowa-mgb/personal-site-template/assets/52646388/45541d2f-bc31-4853-93e3-4eb51b63d68f)

## Subsections

## align

This controls placement of the bar. No need to change it
```YAML
  navbar:
    align: ms-auto # No need to change
```

## disableSearch

Disables the search feature for the page.

```YAML
  navbar:
    ...
    disableSearch: false


```
## stickyNavBar

This subsection controls if the navbar stays at the top of the page or follows the page when scrolling.

```YAML
  navbar:
    ...
    stickyNavBar:
      enable : true
      showOnScrollUp : true
```

### enable
This enables or disables the navbar sticking to the top of the page.

```YAML
  navbar:
    stickyNavBar:
      enable : true
```

### showOnScrollUp
This enables or disables the navbar when scrolling back up to the top of the page.

```YAML
  navbar:
    stickyNavBar:
      ...
      showOnScrollUp : true
```

## menus

This section controls the content of the navbar.
```YAML
  navbar:
      ...
      menus:
        disableAbout: false
        disableExperience: false
        disableEducation: false
        disableProjects: true
        disableAchievements: true
        disableContact: true
        main:
            - identifier: Publications
            name: Publications
            title: Publications
            url: /publications
            #Dropdown menu
            - identifier: dropdown
            title: Example dropdown menu
            name: Extras
            children:
                - identifier: Blog
                title: Blog
                name: Blog
                url: /blog
                - identifier: "???"
                title: "???"
                name: "???"
                url: /another_section

```

### disable< x >

These sections disable landing page sections in the navbar. If set to ```true``` the section will be hidden. Example:

```YAML
        disableAbout: true
```
will hide the about me section of the landing page

![image](https://github.com/uiowa-mgb/personal-site-template/assets/52646388/39d54b1c-4990-4bc7-88e8-65e7f98a9908)


```YAML
  navbar:
      ...
      menus:
        disableAbout: false
        disableExperience: false
        disableEducation: false
        disableProjects: true
        disableAchievements: true
        disableTalks: false
        disableTeaching: false
        disableContact: true
```
### main

This controls the

```YAML
  navbar:
      ...
      menus:
        ...
        main:
          - identifier: Publications
            name: Publications
            title: Publications
            url: /publications
            #Dropdown menu
            - identifier: dropdown
              title: Example dropdown menu
              name: Extras
              children:
                  - identifier: Blog
                  title: Blog
                  name: Blog
                  url: /blog
                  - identifier: "???"
                  title: "???"
                  name: "???"
                  url: /another_section

```


***
# Configuration



![image](https://github.com/uiowa-mgb/personal-site-template/assets/52646388/219ea679-75d6-450e-847a-4bdf4f7d5a91)

![image](https://github.com/uiowa-mgb/personal-site-template/assets/52646388/8252c373-c0f7-49bc-a5b6-6bb3fcf59202)