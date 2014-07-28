All main pages like `index.html` are built from content blocks. Content block is a modular piece of information you can include into any page. [Learn more about Jekyll templating engine.](http://jekyllrb.com/docs/templates/)

For instance here is how `index.html` looks like:

```` 
    ---
    layout: index
    permalink: /
    ---
    
     {% include hero.html %}
     {% include about.html %}
     {% include statistics.html %}
     {% include latest-news.html %}
     {% include rockstar-speakers.html %}
     {% include location-map.html %}    
     {% include venue.html %}
     {% include twitter-feed.html %}
     {% include sponsors.html %}
     {% include subscribe.html %}
     {% include buy-tickets.html %}
```` 


### Available content blocks

##### Included into each template
* `navigation.html` - menu navigation bar
* `analytics.html`- Google Analytics tracking code
* `footer.html`

##### Could be used anywhere
* `hero.html` - welcome header with typeout text and event date
* `about.html` - information about event
* `statistics.html`
* `latest-news.html` - latest two news from blog
* `blog.html` - list of all blog posts
* `rockstar-speakers.html` - all speakers marked as rockstars from `/data/speakers.yml`. **Note**, only 4 of rockstar speakers are selected to be displayed on each page refresh .
* `location-map.html`
* `venue.html`
* `twitter-feed.html`
* `sponsors.html`
* `subscribe.html`
* `buy-tickets.html`
* `disqus-comments.html` - with this content block you can add comments to any page, by default included into blog posts.
* `find-way.html`- Google I/O like find your way block
* `organizers.html` - logos of organizations or communities involved into organization
* `team.html` - info about team members rendered from `/data/team.yml`.
* `direction-details.html` - block with information about hotels and how to get to event
* `speaker-list.html` - list of speakers **with** session details
* `speaker-list-2.html` - list of speakers **without** session details
