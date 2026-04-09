# Web Crawler Basic

This project contains a Jupyter notebook that demonstrates how to:

- Crawl a website from a seed URL (with conservative limits)
- Build a directed web graph from discovered hyperlinks
- Analyze graph structure with NetworkX
- Compare ranking methods (PageRank and HITS)
- Detect and visualize communities in the graph

## Project Files

- `web-crawler.ipynb`: Main notebook with crawler, graph analysis, and visualizations.

## Requirements

Python 3.10+ is recommended.

Install dependencies with:

```bash
pip install requests beautifulsoup4 lxml networkx matplotlib pandas
```

## How To Run

1. Open `web-crawler.ipynb` in VS Code or Jupyter.
2. Run cells from top to bottom.
3. In the configuration section, adjust:
	- `SEED_URL`
	- `MAX_PAGES`
	- `MAX_DEPTH`
	- `REQUEST_DELAY`
4. Execute the crawl and analysis cells.

## What You Get

The notebook produces:

- A crawled edge list and page summary
- A directed NetworkX graph
- Structural metrics (node count, edge count, density, average degrees)
- Top-ranked pages from PageRank
- Top hubs and authorities from HITS
- Community detection output and visualizations

## Notes On Responsible Crawling

- Only crawl sites you are allowed to crawl.
- Respect robots.txt, terms of service, and rate limits.
- Keep page/depth limits small for safe experiments.

## License

This repository currently has no explicit license file.