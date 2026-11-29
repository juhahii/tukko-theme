---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
plural: "{{ replace .File.ContentBaseName "-" " " | title }}"
url: "/{{ .File.ContentBaseName }}/"
menu: true
weight: 100
listing: list
show_page_listing: false
page_listing_view: list
page_listing_title: ""
item_template: default
show_used_product: false
empty: "Ei kohteita."
outputs:
  - HTML
  - RSS
---

