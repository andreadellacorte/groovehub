---
layout: home
title: groovebook
---

# groovebook

A shared commons for [groove](https://github.com/andreadellacorte/groove) workflow learnings.

Browse learnings by topic below, or [contribute your own](https://github.com/andreadellacorte/groovebook/blob/main/CONTRIBUTING.md).

## Browse by topic

{% assign learned_files = site.static_files | where_exp: "file", "file.path contains '/learned/'" | where_exp: "file", "file.extname == '.md'" %}
{% if learned_files.size > 0 %}
{% for file in learned_files %}
- [{{ file.basename | replace: '-', ' ' | capitalize }}]({{ file.path | relative_url }})
{% endfor %}
{% else %}
*No learnings yet — [be the first to contribute](https://github.com/andreadellacorte/groovebook/blob/main/CONTRIBUTING.md).*
{% endif %}

## Contributing

If you use groove, run `/groove-groovebook-publish` after a compound session to share what you learned.

[View on GitHub](https://github.com/andreadellacorte/groovebook) · [Open a PR](https://github.com/andreadellacorte/groovebook/compare)
