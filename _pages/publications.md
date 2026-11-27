---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

For my complete and up-to-date bibliography, see [INSPIRE-HEP](https://inspirehep.net/authors/2182375) and [ORCID](https://orcid.org/0000-0003-0234-2277).

Below is a selected bibliography. Journal references are listed separately from preprints; preprints are not represented as published articles.

{% include base_path %}

## Journal articles and earlier work

{% for post in site.publications reversed %}
  {% unless post.preprint %}
    {% include archive-single.html %}
  {% endunless %}
{% endfor %}

## Preprints

{% for post in site.publications reversed %}
  {% if post.preprint %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}
