Adding a blog is relatively simple add a file to the `src/content/blog/` directory.
The file must be in markdown and start with the following.

```markdown
---
title: "Title of blog"
date: 2019-07-18T15:35:00+02:00
image: "images/blog/your_image.png"
description: "Description"
author: "your name"
type: "post"
---
```

After that you simple use markdown for your post. Hugo will automatically convert it to usable html, css and js