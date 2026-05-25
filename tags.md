---
layout: page
title: 文章标签
permalink: /tags/
---

<div class="tags-section">
  <h2>选择标签</h2>
  <div class="tags-list">
    {% for tag in site.tags %}
      {% assign tag_slug = tag[0] | slugify %}
      <button class="tag-button" data-tag="{{ tag_slug }}" data-name="{{ tag[0] }}">
        #{{ tag[0] }}
        <span class="count">({{ tag[1].size }} 篇)</span>
      </button>
    {% endfor %}
  </div>
</div>

<div class="tag-posts-section" id="tagPosts" style="display: none;">
  <h2 id="tagTitle"></h2>
  <p id="tagDescription"></p>
  
  <ul class="post-list" id="tagPostList">
  </ul>
  
  <button id="tagBackButton" class="back-button">返回标签列表</button>
</div>

<script>
// 存储所有标签数据
var allTags = {
{% for tag in site.tags %}
  {% assign tag_slug = tag[0] | slugify %}
  '{{ tag_slug }}': {
    name: '{{ tag[0] }}',
    count: {{ tag[1].size }},
    posts: [
      {% for post in tag[1] %}
        { title: '{{ post.title | replace: "'", "\\'" }}', url: '{{ post.url }}', date: '{{ post.date | date: "%Y-%m-%d" }}' }{% unless forloop.last %},{% endunless %}
      {% endfor %}
    ]
  }{% unless forloop.last %},{% endunless %}
{% endfor %}
};

// 显示指定标签的文章
function showTagPosts(slug) {
  var tag = allTags[slug];
  var tagPostsSection = document.getElementById('tagPosts');
  var tagTitle = document.getElementById('tagTitle');
  var tagDescription = document.getElementById('tagDescription');
  var postList = document.getElementById('tagPostList');
  var tagsSection = document.querySelector('.tags-section');
  
  if (tag) {
    // 更新标题和描述
    tagTitle.textContent = '#' + tag.name;
    tagDescription.textContent = '共 ' + tag.count + ' 篇文章';
    
    // 清空并填充文章列表
    postList.innerHTML = '';
    tag.posts.forEach(function(post) {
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
    
    // 显示文章列表，隐藏标签按钮
    tagsSection.style.display = 'none';
    tagPostsSection.style.display = 'block';
  }
}

document.addEventListener('DOMContentLoaded', function() {
  var tagButtons = document.querySelectorAll('.tag-button');
  var backButton = document.getElementById('tagBackButton');
  var tagsSection = document.querySelector('.tags-section');
  var tagPostsSection = document.getElementById('tagPosts');

  // 检查 URL 中是否有标签参数或锚点
  var hash = window.location.hash.substring(1); // 获取锚点内容（去掉 #）
  var urlParams = new URLSearchParams(window.location.search);
  var tagParam = urlParams.get('tag') || hash;
  
  if (tagParam && allTags[tagParam]) {
    // 如果 URL 中有标签参数，自动显示该标签的文章
    showTagPosts(tagParam);
  }

  // 点击标签按钮
  tagButtons.forEach(function(button) {
    button.addEventListener('click', function() {
      var slug = this.getAttribute('data-tag');
      showTagPosts(slug);
    });
  });

  // 返回按钮
  backButton.addEventListener('click', function() {
    tagPostsSection.style.display = 'none';
    tagsSection.style.display = 'block';
    // 更新 URL，移除标签参数
    history.pushState({}, document.title, window.location.pathname);
  });
});
</script>
