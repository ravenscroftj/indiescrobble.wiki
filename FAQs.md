# IndieScrobble General Questions

## What is IndieScrobble?
IndieScrobble is a tool for <a href="https://indieweb.org/POSSE">POSSEing</a> about your consumption of media via <a href="https://indieweb.org/Micropub">micropub</a> and also backfeeding (<a href="https://indieweb.org/PESOS">PESOSing</a>) content from silos like <a href="https://letterboxd.com/">Letterboxd</a>, <a href="https://trakt.tv/">Trakt</a> and <a href="https://www.last.fm/">Last.FM</a> to your personal website.  It's a tool that can help you to take ownership control of your media reviews and watch history away from third party siloed services.

## Why is it called IndieScrobble?
The site is inspired by [Last.FM](https://www.last.fm/)'s audioscrobbler platform and the indieweb. Naturally it is a portmanteau of these two things (IndieWeb AudioScrobbler).


## How do I sign up for IndieScrobble?
No need to sign up - just sign in with your [IndieAuth](https://indieauth.com/) identity to authenticate you against your website's micropub endpoints. It also uses your IndieAuth [rel-me](https://indieweb.org/rel-me) identity as a way to store a historical record of the posts that you make with the tool.


# Micropub Questions

## What is sent to my server?

IndiePub uses the [Micropub JSON syntax](https://www.w3.org/TR/micropub/#json-syntax) to send a payload to your website's micropub endpoint. 

 - A `summary` property is sent as per the [IndieWeb watch post type definition](https://indieweb.org/watch) which starts with an emoji indicating the type of media watched (📺 for tv show, 🎬 for movie) followed by the word "watched" followed by the media name and the rating provided. ***Coming soon: [I'm planning on letting users customise the summary template](https://github.com/ravenscroftj/indiescrobble/issues/2)***)
 - If the metadata provider has a thumbnail for the media item then a `photo` property is sent containing the URL of the micropub payload which can be displayed on your site (if you're worried about copyright implications of displaying movie posters on your website [see the answer on this below](#is-it-copyright-infringement-to-display-movietv-posters-book-covers-album-covers-on-my-website)).
 - If you provide a `rating` then this is also sent as a property of the post.
 - Finally any `content` provided is passed through transparently from the text input. Therefore if your micropub endpoint supports markdown or HTML you can provide this kind of content when you fill in the form.

**Remember: Indiescrobble will render the exact JSON payload it plans to send to your micropub endpoint on the Preview page so you can always double check it before you click submit***

An illustration of a minimal post can be found below:

```json
{
  "properties": {
    "content": [
      "This movie was ok but not the best I've ever seen"
    ],
    "photo": [
      "https://somesite.com/path/to/movie/thumbnail.jpg"
    ],
    "rating": [
      "3"
    ],
    "summary": [
      "🎬 watched Hello World The Movie (2022) and gave it 3/5"
    ],
  },
  "type": [
    "h-entry"
  ],
  "visibility": [
    "public"
  ]
}
```

## What is `watch-of` and why is it important?

`watch-of` is an unofficial and unsupported extension to the [Micropub](https://micropub.spec.indieweb.org/#) specification that passes additional metadata about the movie being scrobbled back to your website which can then be processed accordingly. 

Micropub servers are supposed to parse and store all information by default so if your server does not explicitly support this property it should just silently parse and store it - it just might not show up on your rendered website. If sending watch-of payloads causes an error then there is an option to disable it via the indiescrobble submission form (and it can be disabled by default in your user profile).

An illustration of the `watch-of` property in context

```json
{
  "type": [
    "h-entry"
  ],
  ...
  "properties": {
    ...
    "watch-of": {
      "properties": {
        "name": [
          "<The Movie Name>"
        ],
        "uid": [
          "<The ID of the media item on the metadata source site e.g. IMDB id>"
        ],
        "url": [
          "<The Canonical ID of the media item on the metadata site e.g. https://www.imdb.com/title/tt6462958>"
        ]
      },
      "type": [
        "h-cite"
      ]
    }
  }
}
```

# Legal/Copyright

## Is IndieScrobble infringing copyright by providing metadata, including thumbnails, for media items?

IndieScrobble is non-profit loss-making open source service that displays freely available metadata hosted by third party metadata providers such as [IMDB](https://www.imdb.com/) and optionally forwards this metadata to users' websites. All use cases of IndieScrobble should be covered by [fair dealing](https://www.gov.uk/guidance/exceptions-to-copyright#criticism-review-and-reporting-current-events). 

## Is it copyright infringement to display movie/tv posters, book covers, album covers on my website?

I am not a lawyer however, it is my understanding that including promotional images from media items in a review is an example of [fair usage](https://splc.org/2019/03/ask-splc-can-we-use-an-image-found-online-to-illustrate-a-movie-review/) or [fair dealing](https://www.gov.uk/guidance/exceptions-to-copyright#criticism-review-and-reporting-current-events) of related promotional material.