This guide provides step-by-step instructions on how to add news content to the Apptainer website. News content should be written in Markdown format and placed in the `src/content/news` directory.

## Prerequisites

- Basic knowledge of Markdown syntax.
- Access to the Apptainer website's GitHub repository.

## Steps

### 1. Create a New Markdown File

- Navigate to the `src/content/news` directory in the repository.
- Create a new Markdown (`.md`) file. The file name you choose will be the slug for your news post. For example, `example-post.md` will have a URL of `https://apptainer.org/news/example-post`.

### 2. Add Frontmatter to the Markdown File

At the top of your Markdown file, you need to include frontmatter in the following format:

```yaml
---
title: "Your News Title"
pubDate: YYYY-MM-DD
description: "Brief description of the news."
---
```

Replace `Your News Title`, `YYYY-MM-DD`, and `Brief description of the news.` with the relevant information.

For example:

```yaml
---
title: "New site is live!"
pubDate: 2021-05-28
description: "A big thank you to Michael Kinder (https://dotslash.studio/) for developing the new Singularity website!"
---
```

### 3. Write Your News Content
- Below the frontmatter, write your news content using Markdown syntax.
- Ensure that your content is clear, concise, and free of typographical errors.

### 4. Review and Commit
- Once you have written your news post, review it for any errors or omissions.
- Commit the changes to the `src/content/news` directory with a clear commit message.

### 5. Create a Pull Request
- Create a pull request for your commit.
- Ensure your pull request has a descriptive title and a brief summary of the changes.

### 6. Await Review and Merge
- Your pull request will be reviewed by the repository maintainers.
- Once approved, your news content will be merged and published on the Apptainer website.

## Additional Resources
- [Markdown Guide](https://www.markdownguide.org/)