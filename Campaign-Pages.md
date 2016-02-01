# Campaign Pages

Campaign pages exist as a collection. They are located in `_campaigns/`. The data for each campaign is managed by it's own file in the folder. Additional campaigns would be added to this folder.

Since campaigns are a collection the data for each campaign is shared across the site. If you update the title here, it will be updated on the campaign tiles. If you add a new celebrity to the campaign data, it is also add here.

## Fields available
Please note: The fields between `#LAYOUT DATA` impacts the design. The next campaign link is determined by the order. The order of the program tiles on the home page are determined by the `order` field. The campaign is has the following fields:
```yaml
# LAYOUT DATA
layout: campaign
body-class: campaign
active: TRUE
campaign-layout: three-up
order: 5
# END LAYOUT DATA

financial_tagline:
  amount: $5.8 MILLION
  text: Builds Momentum

title: "Advancing Science Without Suffering"
description: |
  Millions of animals are used in cosmetic and toxicity tests worldwide, despite growing recognition of flaws inherent in such tests. We’ve already partnered with Procter & Gamble to develop AltTox.org, a site dedicated to advancing non-animal methods of toxicity testing. We can build on that momentum to promote 21st-century science and speed the adoption of alternatives.

image: "/assets/images/campaigns/campaign-science1.jpg"
icon: "/assets/images/icons/icon-chimp.svg"
caption: Science offers promising new approaches to cosmetics and toxicity testing, saving animals from torturous lives in labs.

celebs:
  - image:
    video:
    quote: |
      <em>If every cosmetic tested on rabbits or mice had a photo on the packaging showing these animals with weeping swollen eyes and inflamed skin, <em>I BELIEVE EVERYONE WOULD LEAVE CRUELTY ON THE SHELF.</em>—Paul McCartney<br>Musician, The Beatles

goals:
  - Ban testing cosmetics on animals or enact import/ sales bans of animal-tested cosmetics in three major markets and make progress toward ending mandatory cosmetics animal testing in China.
  - Promote the adoption of animal-testing alternatives in international industry regulations.
  - Accelerate the development of next-generation animal-testing alternatives by steering public and private funding toward non-animal technologies.

donor_story: ""
```