---
layout: page
title: 文章分类
permalink: /categories/
---

<div class="categories-section">
  <h2>选择分类</h2>
  <div class="categories-list">
    {% for category in site.categories %}
      {% assign cat_slug = category[0] | slugify %}
      <button class="category-button" data-category="{{ cat_slug }}" data-name="{{ category[0] }}">
        {{ category[0] }}
        <span class="count">({{ category[1].size }} 篇)</span>
      </button>
    {% endfor %}
  </div>
</div>

<div class="category-posts-section" id="categoryPosts" style="display: none;">
  <h2 id="categoryTitle"></h2>
  <p id="categoryDescription"></p>
  
  <ul class="post-list" id="postList">
  </ul>
  
  <button id="backButton" class="back-button">返回分类列表</button>
</div>

<script>
// 存储所有分类数据
var allCategories = {
{% for category in site.categories %}
  {% assign cat_slug = category[0] | slugify %}
  '{{ cat_slug }}': {
    name: '{{ category[0] }}',
    count: {{ category[1].size }},
    posts: [
      {% for post in category[1] %}
        { title: '{{ post.title | replace: "'", "\\'" }}', url: '{{ post.url }}', date: '{{ post.date | date: "%Y-%m-%d" }}' }{% unless forloop.last %},{% endunless %}
      {% endfor %}
    ]
  }{% unless forloop.last %},{% endunless %}
{% endfor %}
};

document.addEventListener('DOMContentLoaded', function() {
  var categoryButtons = document.querySelectorAll('.category-button');
  var categoryPostsSection = document.getElementById('categoryPosts');
  var categoryTitle = document.getElementById('categoryTitle');
  var categoryDescription = document.getElementById('categoryDescription');
  var postList = document.getElementById('postList');
  var backButton = document.getElementById('backButton');
  var categoriesSection = document.querySelector('.categories-section');

  // 点击分类按钮
  categoryButtons.forEach(function(button) {
    button.addEventListener('click', function() {
      var slug = this.getAttribute('data-category');
      var category = allCategories[slug];
      
      if (category) {
        // 更新标题和描述
        categoryTitle.textContent = category.name;
        categoryDescription.textContent = '共 ' + category.count + ' 篇文章';
        
        // 清空并填充文章列表
        postList.innerHTML = '';
        category.posts.forEach(function(post) {
          var li = document.createElement('li');
          var a = document.createElement('a');
          a.href = post.url;
          a.textContent = post.title;
          var time = document.createElement('time');
          time.textContent = post.date;
          li.appendChild(a);
          li.appendChild(time);
          postList.appendChild(li);
        });
        
        // 显示文章列表，隐藏分类按钮
        categoriesSection.style.display = 'none';
        categoryPostsSection.style.display = 'block';
      }
    });
  });

  // 返回按钮
  backButton.addEventListener('click', function() {
    categoryPostsSection.style.display = 'none';
    categoriesSection.style.display = 'block';
  });
});
</script>

