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

```YAML
  navbar:
 
    disableSearch: false


```


***
# Configuration 



![image](https://github.com/uiowa-mgb/personal-site-template/assets/52646388/219ea679-75d6-450e-847a-4bdf4f7d5a91)
