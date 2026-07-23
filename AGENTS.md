# PROJECT KNOWLEDGE BASE

**Generated:** 2026-02-15
**Language:** Typst (typesetting)
**Type:** Academic thesis/course-report template

## OVERVIEW

Guangdong University of Technology (广东工业大学) Typst template supporting two formats: undergraduate thesis (本科毕业论文) and course-design report (课程设计报告). Template defines formatting via `template.typ`; `main.typ` compiles to PDF.

## STRUCTURE

```
./
├── main.typ          # Entry point: imports template + includes chapters
├── template.typ      # Core: styles, fonts, #thesis() / #course-report() functions
├── chapters/         # Content chapters (1-5, appendix) + cover components
├── metadata/         # Centralized document metadata (common.typ)
├── images/           # Cover logos/banners (thesis/, course/ subdirs)
└── README.md         # User documentation
```

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| Entry point | `main.typ` | Selects template mode (thesis vs course-report), includes chapters |
| Styling & layout | `template.typ` | Fonts, margins, headings, page numbering, header/footer |
| Cover pages | `chapters/0-thesis-cover.typ`, `chapters/0-course-report.typ` | Template functions import these components |
| Chapter content | `chapters/1-*.typ` through `chapters/appendix.typ` | Standard Typst markup |
| Metadata schema | `metadata/common.typ` | Dictionary with all thesis/course fields |
| Images | `images/thesis/`, `images/course/` | `.webp` cover assets |

## CODE MAP

| Symbol | Type | Location | Role |
|--------|------|----------|------|
| `#thesis()` | function | `template.typ:128` | Main template for undergraduate thesis |
| `#course-report()` | function | `template.typ:195` | Template for course-design report |
| `configure-fonts()` | function | `template.typ:21` | Font configuration (local vs system) |
| `code_block()` | component | `template.typ:223` | Code listing with caption |
| `metadata` | dict | `metadata/common.typ` | Document metadata passed to template |

## CONVENTIONS

- **Imports**: `#import "file.typ": symbol1, symbol2` (module-scoped)
- **Includes**: `#include "chapters/X.typ"` for content composition
- **Chapter naming**: `N-name.typ` (1-introduction, 2-related, etc.)
- **Fonts**: Configured via `configure-fonts(...)`; defaults to SimSun/SimHei/Times New Roman/Arial
- **Page layout**: A4, margins 30/25/30/20mm (top/bottom/left/right), 1.5 line spacing
- **Headings**: Levels 1-4 all use Arial+Heiti, sizes 16/16/16/14pt; level 1 forces page break

## ANTI-PATTERNS (THIS PROJECT)

- None explicitly documented; avoid editing `template.typ` unless necessary
- Do not modify cover image paths without updating defaults or providing `--input` args

## COMMANDS

```bash
# Compile to PDF
typst compile main.typ

# Use custom cover images
typst compile --input logo-image=/path/logo.png --input banner-image=/path/banner.png main.typ
```

## NOTES

- **Two modes**: Switch between `#thesis()` and `#course-report()` by commenting/uncommenting in `main.typ`
- **Metadata**: Edit `metadata/common.typ` to set document fields; changes propagate automatically
- **Images**: Cover images are `.webp` (from Word template extraction); replace with PNG/JPG if needed
- **Output**: `main.pdf` generated in root; existing `.pdf` files (e.g., `本科—正文.pdf`) are reference artifacts
- **Customization**: Template is heavily opinionated for GDUT format; deviating requires editing `template.typ`
