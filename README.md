# Competitive Research — Claude Code Skill

A Claude Code skill that runs a full competitive research sprint in one command. Drop it into any project and go.

## What it does

Given a product category (and optional competitor list), it automatically:

1. Discovers 4–6 competitors via web search
2. Pulls App Store metadata and ratings from the iTunes API
3. Downloads hi-res screenshots for every competitor
4. Writes a per-competitor markdown analysis report
5. Writes a competitive landscape summary
6. Generates a self-contained interactive HTML dashboard with cards, feature matrix, screenshot galleries, lightbox, deep-dives, and strategic position

Everything outputs to `research/[category-slug]/` in your project.

## Install

Copy the `competitive-research/` folder into your project's `.claude/skills/` directory:

```
your-project/
└── .claude/
    └── skills/
        └── competitive-research/
            └── SKILL.md
```

No other setup required. The skill uses no external dependencies beyond Python's `requests` library (for screenshot downloads) and Claude's built-in web tools.

## Usage

In Claude Code:

```
/competitive-research pool billiards apps
```

With a specific competitor list:

```
/competitive-research wishlist apps --competitors "Giftster, Giftful, Wishlists, Elfster, Cupla"
```

## Output structure

```
research/
└── [category-slug]/
    ├── index.html                  ← interactive dashboard (open in browser)
    ├── competitive-landscape.md    ← summary across all competitors
    ├── [competitor]-analysis.md    ← one file per competitor
    └── screenshots/
        └── [AppName]/
            ├── [AppName]-icon.png
            ├── [AppName]-iphone-01.jpg
            └── ...
```

## Dashboard features

- Dark theme, fully self-contained HTML (no server needed)
- Competitor cards — click any card to open its App Store page
- Feature comparison matrix with color-coded cells
- Screenshot galleries with lightbox viewer
- Collapsible competitor deep-dives (accordion)
- Strategic position card
- UX patterns reference table
- Consistent section spacing throughout
