---
layout: home
title: 首页
permalink: /
---
{% if site.posts.size > 0 %}
  <h2 style="color: #2c3e50; margin-bottom: 1.5rem; padding-bottom: 0.5rem; border-bottom: 2px solid #3498db;">最新文章</h2>
  <ul class="post-list-home">
    {% for post in site.posts %}
      <li>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        <div class="post-meta">
          <span>{{ post.date | date: "%Y年%m月%d日" }}</span>
          {% if post.categories.size > 0 %}
            <span style="margin-left: 1rem;">
              分类: 
              {% for category in post.categories %}
                <a href="/categories/#{{ category | slugify }}" style="color: #3498db; text-decoration: none;">{{ category }}</a>
                {% unless forloop.last %}, {% endunless %}
              {% endfor %}
            </span>
          {% endif %}
        </div>
        {% if post.tags.size > 0 %}
          <div class="post-tags">
            {% for tag in post.tags %}
              <a href="{{ '/tags/' | relative_url }}#{{ tag | slugify }}" class="tag">#{{ tag }}</a>
            {% endfor %}
          </div>
        {% endif %}
      </li>
    {% endfor %}
  </ul>
{% else %}
  <p style="color: #666; text-align: center; padding: 3rem;">暂无文章</p>
{% endif %}

