# Graph Report - D:/Downloads/h5-nextjs-frontend-main/h5-nextjs-frontend-main  (2026-08-15)

## Corpus Check
- Large corpus: 78 files ╖ ~1,041,882 words. Semantic extraction will be expensive (many Claude tokens). Consider running on a subfolder.

## Summary
- 203 nodes · 216 edges · 18 communities (15 shown, 3 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- External Dependencies
- Pages and Events
- Home and Chat UI
- Compiler Config and Loaders
- Dev Dependencies
- Mess Menu
- Backend API
- Global Layouts
- NPM Scripts
- TSConfig Paths
- Contact Page
- Root Layout
- Next.js Config
- PostCSS Config
- Tailwind Config TS

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 16 edges
2. `MainLayout()` - 9 edges
3. `query_endpoint()` - 5 edges
4. `scripts` - 5 edges
5. `include` - 5 edges
6. `EventCard()` - 4 edges
7. `initialize_collection()` - 4 edges
8. `lib` - 4 edges
9. `QueryRequest` - 3 edges
10. `get_embedding()` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (18 total, 3 thin omitted)

### Community 0 - "External Dependencies"
Cohesion: 0.05
Nodes (41): class-variance-authority, clsx, framer-motion, gsap, lucide-react, next, dependencies, class-variance-authority (+33 more)

### Community 1 - "Pages and Events"
Cohesion: 0.11
Nodes (11): EventCard(), EventCardProps, MainLayout(), culturalEvents, faqData, FAQItem, inter, images (+3 more)

### Community 2 - "Home and Chat UI"
Cohesion: 0.11
Nodes (12): cards, CardsSection(), H5ChatButton(), exampleQuestions, H5ChatDialog(), inter, Message, roboto_mono (+4 more)

### Community 3 - "Compiler Config and Loaders"
Cohesion: 0.09
Nodes (20): dom, dom.iterable, esnext, three, compilerOptions, allowJs, esModuleInterop, incremental (+12 more)

### Community 4 - "Dev Dependencies"
Cohesion: 0.10
Nodes (21): autoprefixer, eslint, eslint-config-next, devDependencies, autoprefixer, eslint, eslint-config-next, postcss (+13 more)

### Community 5 - "Mess Menu"
Cohesion: 0.14
Nodes (7): DAYS, DayType, fadeIn, fadeInUp, MEALS, MealType, menuData

### Community 6 - "Backend API"
Cohesion: 0.29
Nodes (10): BaseModel, chunk_text(), get_embedding(), get_final_response(), initialize_collection(), query_endpoint(), QueryRequest, startup_event() (+2 more)

### Community 7 - "Global Layouts"
Cohesion: 0.24
Nodes (6): BackgroundSlider(), BackgroundSliderProps, backgroundImages, LoadingScene(), spaceGrotesk, syne

### Community 8 - "NPM Scripts"
Cohesion: 0.22
Nodes (8): name, private, scripts, build, dev, lint, start, version

### Community 9 - "TSConfig Paths"
Cohesion: 0.25
Nodes (7): next-env.d.ts, .next/types/**/*.ts, node_modules, **/*.ts, **/*.tsx, exclude, include

### Community 10 - "Contact Page"
Cohesion: 0.29
Nodes (3): inter, TeamMember, teamMembers

### Community 11 - "Root Layout"
Cohesion: 0.40
Nodes (3): bebasNeue, carroisGothic, metadata

## Knowledge Gaps
- **95 isolated node(s):** `BackgroundSliderProps`, `cards`, `EventCardProps`, `inter`, `roboto_mono` (+90 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `dependencies` connect `External Dependencies` to `NPM Scripts`?**
  _High betweenness centrality (0.097) - this node is a cross-community bridge._
- **Why does `devDependencies` connect `Dev Dependencies` to `NPM Scripts`?**
  _High betweenness centrality (0.058) - this node is a cross-community bridge._
- **Why does `MainLayout()` connect `Pages and Events` to `Home and Chat UI`, `Contact Page`, `Mess Menu`?**
  _High betweenness centrality (0.024) - this node is a cross-community bridge._
- **What connects `BackgroundSliderProps`, `cards`, `EventCardProps` to the rest of the system?**
  _95 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `External Dependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.04878048780487805 - nodes in this community are weakly interconnected._
- **Should `Pages and Events` be split into smaller, more focused modules?**
  _Cohesion score 0.1067193675889328 - nodes in this community are weakly interconnected._
- **Should `Home and Chat UI` be split into smaller, more focused modules?**
  _Cohesion score 0.10822510822510822 - nodes in this community are weakly interconnected._