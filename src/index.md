---
title: Refreshing Words
layout: page.njk
excerpt: Words by Wanda Cato Brett
feature_image: /assets/images/uploads/thought-catalog-505eectW54k-unsplash.webp
---

_"Words Create Worlds." ~ Rabbi Abraham Joshua Heschel_

<ul>
{% for post in collections.post | reverse %}
  <li>
    <a href="{{ post.url }}">{{ post.data.title }}</a>
    <small>{{ post.date | readableDate }}</small>
  </li>
{% endfor %}
</ul>
