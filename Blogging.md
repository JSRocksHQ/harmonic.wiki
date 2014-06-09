Harmonic follow the pattern of others static site generators you may know.  
You must write your posts in [Markdown](http://daringfireball.net/projects/markdown/) format.  

New post:  
```
harmonic new_post "Hello World"
```
![New Post](img/new_post.png)

After running **_new_post_**, the markdown file will be generated in _**/src/posts/**_ folder.  
The markdown file have a header which defines the post metadata.  
Example:  
```markdown
<!--
layout: post
title: hello world
date: 2014-05-17T08:18:47.847Z
comments: true
published: true
keywords: JavaScript, ES6
description: Hello world post
categories: JavaScript, ES6
authorName: Jaydson
-->
```