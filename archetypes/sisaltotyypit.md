---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
plural: "{{ replace .File.ContentBaseName "-" " " | title }}"
url: "/{{ .File.ContentBaseName }}/"
menu: true
weight: 100
listing: list
item_template: default
show_used_product: false
empty: "Ei kohteita."
outputs:
  - HTML
  - RSS
---

