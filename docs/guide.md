# Writing Your Own llms.txt

This guide walks you through authoring and hosting an `llms.txt` file for your website. LLM-powered agents and crawlers can fetch this file to discover key documentation endpoints, tutorials, and resources.

## 1. Host at the Root

Place your `llms.txt` at the root of your domain so it’s easily found:

```
https://your-domain.com/llms.txt
```

## 2. File Format

The [llms.txt proposal](https://llmstxt.org/) uses Markdown. Start with a single H1 containing the project name. This is the only required section.

You can add a short summary as a blockquote, then a paragraph explaining how to use the project. Group related links under H2 headings. For each link, use a Markdown list item with a descriptive label and an absolute URL. Add a short note after the link when it helps readers choose between resources.

## 3. Minimal Example

```markdown
# MyProject

> Analytics tools for developers.

## Documentation

- [API reference](https://example.com/docs/api/)
- [First query](https://example.com/tutorials/first-query/)
```

## 4. Optional Full Documentation

If you need to expose larger content (full docs or extended guides), host an optional file:

```
https://your-domain.com/llms-full.txt
```

This file can contain complete reference docs or aggregated tutorials.

## 5. Testing & Validation

Use the provided scraper to verify correct hosting and syntax:

```bash
pip install playwright aiohttp aiofiles
playwright install
python3 scraper.py
```

Successful fetches are saved under `websites/<your_domain>/` and indexed in `_metadata.json`.

Check one path through the documentation as well. For example, open [B2B Influencers’ llms.txt](https://b2binfluencer.marketing/llms.txt), follow **Search API**, and fetch the first result’s `markdown_url`. Check that the response is Markdown and that its heading identifies the same creator as the JSON record. This catches stale examples even when the index itself returns HTTP 200.

## 6. Best Practices

- Keep `llms.txt` concise (under 50 KB)
- Use absolute URLs for clarity
- Organize links into logical sections (e.g., APIs, Tutorials, Blog)
- Update regularly to reflect documentation changes
- Test with different User-Agent headers to ensure accessibility

## 7. Advanced Tips

- Group endpoints by version or functionality
- Add a comment header with a version or date
- Use caching headers to control freshness (e.g., `Cache-Control`)

---

Happy authoring! If you have suggestions, feel free to open an issue or PR.
