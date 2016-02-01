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

## Fields available
The homepage has the following fields:

```yaml
# LAYOUT DATA
layout: default
body-class: index
# END LAYOUT DATA

victories:
  - title: "115,851"
    text: Animals cared for by The HSUS and affiliates this year through cruelty interventions, spay/neuter and vaccination programs, sanctuaries, wildlife rehabilitation and more
  - title: "58,239"
    text: "Pets spayed or neutered as part of World Spay Day"
  - title: "2.9+ <small>MILLION</small>"
    text: "Messages that our supporters sent to government and corporate decision-makers"
  - title: "139"
    text: "State and local laws, regulations and ordinances passed to help animals"
  - title: "1.4 <small>MILLION</small>"
    text: "U.S. farm animals spared the misery of factory farms and slaughter plants as a result of our meat-reduction campaign"

event:
    header: "Event Header"
    body: |
      Lorem ipsum dolor sit amet, consectetur adipisicing elit. Eius adipisci, sed libero. Iste asperiores suscipit,
      consequatur debitis animi impedit numquam facilis iusto porro labore dolorem, maxime magni incidunt. Delectus, est!
    url:
    link-text: "Attend an Event"

book:
  image-url: /assets/images/book/book-cover1.jpg
  image-alt: Book Cover: The Humane Economy: How Innovators and Enlightened Consumers Are Transforming the Lives of Animals By Wayne Pacelle
  url: http://www.humanesociety.org/about/events/humane-economy/?credit=web_vanity_humane-economy
  link-text: "The Humane Economy: How Innovators and Enlightened Consumers Are Transforming the Lives of Animals"
  author: <strong>By</strong> Wayne Pacelle
  blurb: "<em>The Humane Economy: How Innovators and Enlightened Consumers Are Transforming the Lives of Animals</em> describes a revolution in American business and public policy that is changing forever how we treat animals and conduct commerce. Wayne Pacelle, president and CEO of the nation’s most powerful animal protection organization, tells the story from the frontlines, in a book that speaks to both mind and heart."
  cta-link: Purchase the Book
```

