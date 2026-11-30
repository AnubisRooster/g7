# Graph Report - g7  (2026-11-30)

## Corpus Check
- 84 files · ~78,533 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 8 file(s) not represented in the graph (top: (none) 2, .bat 2, .db 1)

## Summary
- 654 nodes · 1324 edges · 71 communities (24 shown, 47 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- react
- utils.ts
- devDependencies
- use-toast.ts
- sidebar.tsx
- lucide-react
- cn()
- package.json
- compilerOptions
- dependencies
- navigation-menu.tsx
- components.json
- next
- form.tsx
- menubar.tsx
- context-menu.tsx
- dropdown-menu.tsx
- sheet.tsx
- chart.tsx
- drawer.tsx
- @prisma/client
- next-themes
- input-otp.tsx
- @radix-ui/react-aspect-ratio
- setup-windows.ps1
- SidebarContextProps
- axios@^1.10.0
- clsx
- cmdk
- date-fns@^4.1.0
- @dnd-kit/sortable@^10.0.0
- @hookform/resolvers@^5.1.1
- input-otp
- @mdxeditor/editor@^3.39.1
- next-auth@^4.24.11
- next-intl@^4.3.4
- @radix-ui/react-alert-dialog
- @radix-ui/react-avatar
- @radix-ui/react-checkbox
- @radix-ui/react-context-menu
- @radix-ui/react-dropdown-menu
- @radix-ui/react-hover-card
- @radix-ui/react-navigation-menu
- @radix-ui/react-progress
- @radix-ui/react-radio-group
- @radix-ui/react-scroll-area
- @radix-ui/react-select
- @radix-ui/react-separator
- @radix-ui/react-slider
- @radix-ui/react-switch
- @radix-ui/react-tabs
- @radix-ui/react-toast
- @radix-ui/react-toggle
- @radix-ui/react-toggle-group
- @radix-ui/react-tooltip
- react-day-picker
- react-markdown@^10.1.0
- react-resizable-panels
- recharts
- sharp@^0.34.3
- tailwind-merge
- tailwindcss-animate
- @tanstack/react-query@^5.82.0
- @tanstack/react-table@^8.21.3
- uuid@^11.1.0
- vaul
- z-ai-web-dev-sdk
- zustand@^5.0.6
- postcss.config.mjs

## God Nodes (most connected - your core abstractions)
1. `cn()` - 232 edges
2. `react` - 50 edges
3. `Home()` - 30 edges
4. `lucide-react` - 23 edges
5. `SessionPage()` - 17 edges
6. `Button()` - 17 edges
7. `compilerOptions` - 17 edges
8. `SocketDemo()` - 10 edges
9. `scripts` - 10 edges
10. `class-variance-authority` - 10 edges

## Surprising Connections (you probably didn't know these)
- `SocketDemo()` --calls--> `Button()`  [EXTRACTED]
  examples/websocket/page.tsx → src/components/ui/button.tsx
- `SocketDemo()` --calls--> `Input()`  [EXTRACTED]
  examples/websocket/page.tsx → src/components/ui/input.tsx
- `SocketDemo()` --calls--> `Card()`  [EXTRACTED]
  examples/websocket/page.tsx → src/components/ui/card.tsx
- `SocketDemo()` --calls--> `CardContent()`  [EXTRACTED]
  examples/websocket/page.tsx → src/components/ui/card.tsx
- `SocketDemo()` --calls--> `CardHeader()`  [EXTRACTED]
  examples/websocket/page.tsx → src/components/ui/card.tsx

## Import Cycles
- None detected.

## Communities (71 total, 47 thin omitted)

### Community 0 - "react"
Cohesion: 0.06
Nodes (43): Message, SocketDemo(), handleKeyPress(), sendMessage(), react, categories, difficulties, experienceLevels (+35 more)

### Community 1 - "utils.ts"
Cohesion: 0.05
Nodes (39): embla-carousel-react@^8.6.0, embla-carousel-react, AlertDialogAction(), AlertDialogCancel(), AlertDialogContent(), AlertDialogDescription(), AlertDialogFooter(), AlertDialogHeader() (+31 more)

### Community 2 - "devDependencies"
Cohesion: 0.05
Nodes (38): compat, __dirname, eslintConfig, __filename, devDependencies, eslint@^9, eslint-config-next@15.3.5, @eslint/eslintrc@^3 (+30 more)

### Community 3 - "use-toast.ts"
Cohesion: 0.09
Nodes (31): geistMono, geistSans, metadata, RootLayout(), Toast, ToastAction, ToastActionElement, ToastClose (+23 more)

### Community 4 - "sidebar.tsx"
Cohesion: 0.08
Nodes (33): Input(), Separator(), SidebarContent(), SidebarContext, SidebarFooter(), SidebarGroup(), SidebarGroupAction(), SidebarGroupContent() (+25 more)

### Community 5 - "lucide-react"
Cohesion: 0.09
Nodes (22): lucide-react, Checkbox(), Command(), CommandDialog(), CommandGroup(), CommandInput(), CommandItem(), CommandList() (+14 more)

### Community 6 - "cn()"
Cohesion: 0.13
Nodes (21): AccordionContent(), AccordionItem(), AccordionTrigger(), Avatar(), AvatarFallback(), AvatarImage(), BreadcrumbEllipsis(), BreadcrumbItem() (+13 more)

### Community 7 - "package.json"
Cohesion: 0.10
Nodes (19): @dnd-kit/core@^6.3.1, prisma@^6.11.1, @radix-ui/react-accordion@^1.2.11, @radix-ui/react-collapsible@^1.1.11, react-dom@^19.0.0, react-hook-form@^7.60.0, @reactuses/core@^6.0.5, socket.io-client@^4.8.1 (+11 more)

### Community 8 - "compilerOptions"
Cohesion: 0.10
Nodes (19): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+11 more)

### Community 9 - "dependencies"
Cohesion: 0.11
Nodes (19): dependencies, @dnd-kit/utilities@^3.2.2, framer-motion@^12.23.2, lucide-react@^0.525.0, @radix-ui/react-dialog@^1.1.14, @radix-ui/react-menubar@^1.1.15, @radix-ui/react-popover@^1.1.14, react@^19.0.0 (+11 more)

### Community 10 - "navigation-menu.tsx"
Cohesion: 0.14
Nodes (16): class-variance-authority@^0.7.1, class-variance-authority, NavigationMenu(), NavigationMenuContent(), NavigationMenuIndicator(), NavigationMenuItem(), NavigationMenuLink(), NavigationMenuList() (+8 more)

### Community 11 - "components.json"
Cohesion: 0.11
Nodes (17): aliases, components, hooks, lib, ui, utils, iconLibrary, rsc (+9 more)

### Community 12 - "next"
Cohesion: 0.15
Nodes (11): nextConfig, next@15.3.5, socket.io@^4.8.1, next, socket.io, createCustomServer(), buildAIPrompt(), extractQuestionsFromText() (+3 more)

### Community 13 - "form.tsx"
Cohesion: 0.16
Nodes (15): @radix-ui/react-label@^2.1.7, @radix-ui/react-slot@^1.2.3, @radix-ui/react-label, @radix-ui/react-slot, FormControl(), FormDescription(), FormFieldContext, FormFieldContextValue (+7 more)

### Community 14 - "menubar.tsx"
Cohesion: 0.12
Nodes (12): Menubar(), MenubarCheckboxItem(), MenubarContent(), MenubarItem(), MenubarLabel(), MenubarPortal(), MenubarRadioItem(), MenubarSeparator() (+4 more)

### Community 15 - "context-menu.tsx"
Cohesion: 0.12
Nodes (9): ContextMenuCheckboxItem(), ContextMenuContent(), ContextMenuItem(), ContextMenuLabel(), ContextMenuRadioItem(), ContextMenuSeparator(), ContextMenuShortcut(), ContextMenuSubContent() (+1 more)

### Community 16 - "dropdown-menu.tsx"
Cohesion: 0.12
Nodes (9): DropdownMenuCheckboxItem(), DropdownMenuContent(), DropdownMenuItem(), DropdownMenuLabel(), DropdownMenuRadioItem(), DropdownMenuSeparator(), DropdownMenuShortcut(), DropdownMenuSubContent() (+1 more)

### Community 18 - "sheet.tsx"
Cohesion: 0.26
Nodes (9): Sheet(), SheetContent(), SheetDescription(), SheetFooter(), SheetHeader(), SheetOverlay(), SheetPortal(), SheetTitle() (+1 more)

### Community 19 - "chart.tsx"
Cohesion: 0.27
Nodes (10): ChartConfig, ChartContainer(), ChartContext, ChartContextProps, ChartLegendContent(), ChartStyle(), ChartTooltipContent(), getPayloadConfigFromPayload() (+2 more)

### Community 20 - "drawer.tsx"
Cohesion: 0.22
Nodes (7): DrawerContent(), DrawerDescription(), DrawerFooter(), DrawerHeader(), DrawerOverlay(), DrawerPortal(), DrawerTitle()

### Community 21 - "@prisma/client"
Cohesion: 0.25
Nodes (5): @prisma/client@^6.11.1, prisma, @prisma/client, db, globalForPrisma

### Community 22 - "next-themes"
Cohesion: 0.33
Nodes (4): next-themes@^0.4.6, sonner@^2.0.6, next-themes, sonner

### Community 23 - "input-otp.tsx"
Cohesion: 0.40
Nodes (3): InputOTP(), InputOTPGroup(), InputOTPSlot()

### Community 25 - "setup-windows.ps1"
Cohesion: 0.83
Nodes (3): Install-Chocolatey(), Install-ChocoPackage(), Test-Command()

## Knowledge Gaps
- **47 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `cn()` connect `cn()` to `react`, `utils.ts`, `use-toast.ts`, `sidebar.tsx`, `lucide-react`, `navigation-menu.tsx`, `form.tsx`, `menubar.tsx`, `context-menu.tsx`, `dropdown-menu.tsx`, `sheet.tsx`, `chart.tsx`, `drawer.tsx`, `input-otp.tsx`?**
  _High betweenness centrality (0.327) - this node is a cross-community bridge._
- **Should `react` be split into smaller, more focused modules?**
  _Cohesion score 0.0639386189258312 - nodes in this community are weakly interconnected._
- **Why does `react` connect `react` to `utils.ts`, `use-toast.ts`, `sidebar.tsx`, `lucide-react`, `cn()`, `package.json`, `dependencies`, `navigation-menu.tsx`, `form.tsx`, `menubar.tsx`, `context-menu.tsx`, `dropdown-menu.tsx`, `sheet.tsx`, `chart.tsx`, `drawer.tsx`, `input-otp.tsx`?**
  _High betweenness centrality (0.162) - this node is a cross-community bridge._
- **Should `utils.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.050816696914700546 - nodes in this community are weakly interconnected._
- **Why does `dependencies` connect `dependencies` to `utils.ts`, `package.json`, `navigation-menu.tsx`, `next`, `form.tsx`, `@prisma/client`, `next-themes`, `@radix-ui/react-aspect-ratio`, `axios@^1.10.0`, `clsx`, `cmdk`, `date-fns@^4.1.0`, `@dnd-kit/sortable@^10.0.0`, `@hookform/resolvers@^5.1.1`, `input-otp`, `@mdxeditor/editor@^3.39.1`, `next-auth@^4.24.11`, `next-intl@^4.3.4`, `@radix-ui/react-alert-dialog`, `@radix-ui/react-avatar`, `@radix-ui/react-checkbox`, `@radix-ui/react-context-menu`, `@radix-ui/react-dropdown-menu`, `@radix-ui/react-hover-card`, `@radix-ui/react-navigation-menu`, `@radix-ui/react-progress`, `@radix-ui/react-radio-group`, `@radix-ui/react-scroll-area`, `@radix-ui/react-select`, `@radix-ui/react-separator`, `@radix-ui/react-slider`, `@radix-ui/react-switch`, `@radix-ui/react-tabs`, `@radix-ui/react-toast`, `@radix-ui/react-toggle`, `@radix-ui/react-toggle-group`, `@radix-ui/react-tooltip`, `react-day-picker`, `react-markdown@^10.1.0`, `react-resizable-panels`, `recharts`, `sharp@^0.34.3`, `tailwind-merge`, `tailwindcss-animate`, `@tanstack/react-query@^5.82.0`, `@tanstack/react-table@^8.21.3`, `uuid@^11.1.0`, `vaul`, `z-ai-web-dev-sdk`, `zustand@^5.0.6`?**
  _High betweenness centrality (0.089) - this node is a cross-community bridge._
- **Should `devDependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.04645760743321719 - nodes in this community are weakly interconnected._
- **Should `use-toast.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.09103840682788052 - nodes in this community are weakly interconnected._