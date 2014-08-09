All main pages like `index.html` are built from content blocks. Content block is a modular piece of information you can include into any page. [Learn more about Jekyll templating engine.](http://jekyllrb.com/docs/templates/)

For instance here is how `index.html` looks like:

```` 
    ---
    layout: index
    permalink: /
    ---
    
     {% include hero.html %}
     {% include about.html %}
     {% include statistic.html %}
     {% include latest-news.html %}
     {% include rockstar-speakers.html %}
     {% include location-map.html %}    
     {% include venue.html %}
     {% include twitter-feed.html %}
     {% include partners.html %}
     {% include subscribe.html %}
     {% include buy-tickets.html %}
```` 


### Available content blocks

##### Included into each template
* `head.html` - `<head>...</head>` of pages
* `navigation.html` - menu navigation bar
* `analytics.html`- Google Analytics tracking code
* `footer.html` - last section of your page

##### Could be used anywhere
* `about.html` - information about event
* `blog.html` - list of all blog posts
* `buy-tickets.html` - tables with information about tickets on event
* `direction-details.html` - block with information about hotels and how to get to the event
* `disqus-comments.html` - with this content block you can add comments to any page, by default included into blog posts
* `find-way.html`- Google I/O like find your way block
* `hero.html` - welcome header with typeout text and event date
* `latest-news.html` - latest two news from blog
* `location-map.html` - map with event location and basic information in block
* `organizers.html` - logos of organizations or communities involved into organization rendered from `/data/organizers.yml`
* `partners.html` - logos of partners or sponsors rendered from `/data/partners.yml`
* `post.html` - post template for blog
* `rockstar-speakers.html` - all speakers marked as rockstars from `/data/speakers.yml`. **Note**, only 4 of rockstar speakers are selected to be displayed on each page refresh 
* `speaker-list.html` - list of speakers **with** session details (lily-effect)
* `speaker-list-2.html` - list of speakers **without** session details (zoe-effect)
* `statistic.html` - basic information about your event in numbers
* `subscribe.html` - subscribe form
* `team.html` - info about team members rendered from `/data/team.yml`
* `top-header` - top part of page with title of page (there included `navigation.html`)
* `twitter-feed.html` - showing tweets parsed from remote `.json`
* `venue.html` - information about event place
