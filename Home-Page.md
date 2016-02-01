# Home Page
Most of the content for the home page can be edited in `index.html`. The exceptions are copy and data that is shared across the site. For example, the campaign data is edited through a campaign. Please see the [Campaigns](https://github.com/hsus/changing-lives/wiki/Campaign-Pages) section for more information. The copy for the footer is located at `_data/shared.yml`.

## Frontmatter
The frontmatter for the homepage has fields for the following:
- victories
- events
- book

All other data is part of shared resources or campaigns. If you wanted to edit the event section, you would edit the following fields at the top of the page:

```yaml
event:
    header: Event Header
    body: |
      Lorem ipsum dolor sit amet, consectetur adipisicing elit. Eius adipisci, sed libero. Iste asperiores suscipit,
      consequatur debitis animi impedit numquam facilis iusto porro labore dolorem, maxime magni incidunt. Delectus, est!
    url:
    link-text: Attend an Event
```

## Letters
The Presidents letter and the intro are both inside `index.html`. 


