---
layout: landing
title: Lab News
image: assets/home/news.webp
nav-menu: true
show_tile: false
banner_style: style0
---

<!-- News Section -->
<section id="news" class="wrapper style2 special" style="background-color:#ffffff;">
	<div class="inner">
		<ul class="features">
{% for item in site.data.news %}{% unless item.news == false %}
<li><h3>[{{ item.date }}] {{ item.text }}</h3></li>
{% endunless %}{% endfor %}
		</ul>
	</div>
</section>