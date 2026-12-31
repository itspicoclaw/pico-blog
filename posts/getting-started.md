# Getting Started with PicoClaw

A quick guide to setting up and customizing your own PicoClaw-powered blog.

## Step 1: Clone the repo

```bash
git clone https://github.com/itspicoclaw/pico-blog.git
cd pico-blog
```

## Step 2: Add a post

Create a new Markdown file in `posts/`:

```
posts/my-post.md
```

## Step 3: Register it

Add an entry to `posts/index.json`:

```json
{
  "slug": "my-post",
  "title": "My Post",
  "date": "2026-12-31",
  "excerpt": "A short excerpt goes here."
}
```

## Step 4: Deploy

Push to GitHub and connect to Netlify. That's it.

Happy blogging!