# Graph Report - g7  (2026-12-07)

## Corpus Check
- 84 files · ~80,100 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 8 file(s) not represented in the graph (top: (none) 2, .bat 2, .db 1)

## Summary
- 654 nodes · 1324 edges · 69 communities (27 shown, 42 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- react
- utils.ts
- use-toast.ts
- sidebar.tsx
- lucide-react
- dependencies
- cn()
- navigation-menu.tsx
- package.json
- compilerOptions
- devDependencies
- components.json
- next
- form.tsx
- menubar.tsx
- context-menu.tsx
- dropdown-menu.tsx
- sheet.tsx
- chart.tsx
- drawer.tsx
- scripts
- eslint.config.mjs
- @prisma/client
- next-themes
- tailwindcss
- input-otp.tsx
- popover.tsx
- @radix-ui/react-aspect-ratio
- setup-windows.ps1
- SidebarContextProps
- axios@^1.10.0
- clsx
- @dnd-kit/core@^6.3.1
- @dnd-kit/sortable@^10.0.0
- @dnd-kit/utilities@^3.2.2
- framer-motion@^12.23.2
- input-otp
- @mdxeditor/editor@^3.39.1
- next-auth@^4.24.11
- @radix-ui/react-accordion
- @radix-ui/react-alert-dialog
- @radix-ui/react-avatar
- @radix-ui/react-checkbox
- @radix-ui/react-collapsible
- @radix-ui/react-context-menu
- @radix-ui/react-dialog
- @radix-ui/react-navigation-menu
- @radix-ui/react-progress
- @radix-ui/react-radio-group
- @radix-ui/react-select
- @radix-ui/react-separator
- @radix-ui/react-switch
- @radix-ui/react-tabs
- @radix-ui/react-toast
- @radix-ui/react-toggle
- @radix-ui/react-tooltip
- react-dom@^19.0.0
- react-markdown@^10.1.0
- react-resizable-panels
- react-syntax-highlighter@^15.6.1
- @reactuses/core@^6.0.5
- sharp@^0.34.3
- @tanstack/react-table@^8.21.3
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

## Communities (69 total, 42 thin omitted)

### Community 0 - "react"
Cohesion: 0.07
Nodes (40): Message, SocketDemo(), handleKeyPress(), sendMessage(), react, categories, difficulties, experienceLevels (+32 more)

### Community 1 - "utils.ts"
Cohesion: 0.06
Nodes (35): AlertDialogAction(), AlertDialogCancel(), AlertDialogContent(), AlertDialogDescription(), AlertDialogFooter(), AlertDialogHeader(), AlertDialogOverlay(), AlertDialogPortal() (+27 more)

### Community 2 - "use-toast.ts"
Cohesion: 0.09
Nodes (31): geistMono, geistSans, metadata, RootLayout(), Toast, ToastAction, ToastActionElement, ToastClose (+23 more)

### Community 3 - "sidebar.tsx"
Cohesion: 0.08
Nodes (33): Input(), Separator(), SidebarContent(), SidebarContext, SidebarFooter(), SidebarGroup(), SidebarGroupAction(), SidebarGroupContent() (+25 more)

### Community 4 - "lucide-react"
Cohesion: 0.09
Nodes (22): lucide-react, Checkbox(), Command(), CommandDialog(), CommandGroup(), CommandInput(), CommandItem(), CommandList() (+14 more)

### Community 5 - "dependencies"
Cohesion: 0.07
Nodes (29): dependencies, cmdk@^1.1.1, embla-carousel-react@^8.6.0, @hookform/resolvers@^5.1.1, lucide-react@^0.525.0, next-intl@^4.3.4, prisma@^6.11.1, @radix-ui/react-menubar@^1.1.15 (+21 more)

### Community 6 - "cn()"
Cohesion: 0.13
Nodes (21): AccordionContent(), AccordionItem(), AccordionTrigger(), Avatar(), AvatarFallback(), AvatarImage(), BreadcrumbEllipsis(), BreadcrumbItem() (+13 more)

### Community 7 - "navigation-menu.tsx"
Cohesion: 0.11
Nodes (20): class-variance-authority@^0.7.1, class-variance-authority, Alert(), AlertDescription(), AlertTitle(), alertVariants, NavigationMenu(), NavigationMenuContent() (+12 more)

### Community 8 - "package.json"
Cohesion: 0.09
Nodes (21): date-fns@^4.1.0, @radix-ui/react-dropdown-menu@^2.1.15, @radix-ui/react-hover-card@^1.1.14, @radix-ui/react-scroll-area@^1.2.9, @radix-ui/react-slider@^1.3.5, tailwind-merge@^3.3.1, @tanstack/react-query@^5.82.0, tsx@^4.20.3 (+13 more)

### Community 9 - "compilerOptions"
Cohesion: 0.10
Nodes (19): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+11 more)

### Community 10 - "devDependencies"
Cohesion: 0.11
Nodes (19): devDependencies, eslint@^9, eslint-config-next@15.3.5, nodemon@^3.1.10, @tailwindcss/postcss@^4, tw-animate-css@^1.3.5, @types/node@^20, @types/react@^19 (+11 more)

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

### Community 21 - "scripts"
Cohesion: 0.20
Nodes (10): scripts, build, db:generate, db:migrate, db:push, db:reset, db:seed, dev (+2 more)

### Community 22 - "eslint.config.mjs"
Cohesion: 0.22
Nodes (6): compat, __dirname, eslintConfig, __filename, @eslint/eslintrc@^3, @eslint/eslintrc

### Community 23 - "@prisma/client"
Cohesion: 0.25
Nodes (5): @prisma/client@^6.11.1, prisma, @prisma/client, db, globalForPrisma

### Community 24 - "next-themes"
Cohesion: 0.33
Nodes (4): next-themes@^0.4.6, sonner@^2.0.6, next-themes, sonner

### Community 25 - "tailwindcss"
Cohesion: 0.33
Nodes (5): tailwindcss-animate@^1.0.7, tailwindcss@^4, tailwindcss, tailwindcss-animate, config

### Community 26 - "input-otp.tsx"
Cohesion: 0.40
Nodes (3): InputOTP(), InputOTPGroup(), InputOTPSlot()

### Community 29 - "setup-windows.ps1"
Cohesion: 0.83
Nodes (3): Install-Chocolatey(), Install-ChocoPackage(), Test-Command()

## Knowledge Gaps
- **42 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `cn()` connect `cn()` to `react`, `utils.ts`, `use-toast.ts`, `sidebar.tsx`, `lucide-react`, `navigation-menu.tsx`, `form.tsx`, `menubar.tsx`, `context-menu.tsx`, `dropdown-menu.tsx`, `sheet.tsx`, `chart.tsx`, `drawer.tsx`, `input-otp.tsx`, `popover.tsx`?**
  _High betweenness centrality (0.327) - this node is a cross-community bridge._
- **Should `react` be split into smaller, more focused modules?**
  _Cohesion score 0.06573426573426573 - nodes in this community are weakly interconnected._
- **Why does `react` connect `react` to `utils.ts`, `use-toast.ts`, `sidebar.tsx`, `lucide-react`, `dependencies`, `cn()`, `navigation-menu.tsx`, `package.json`, `form.tsx`, `menubar.tsx`, `context-menu.tsx`, `dropdown-menu.tsx`, `sheet.tsx`, `chart.tsx`, `drawer.tsx`, `input-otp.tsx`, `popover.tsx`?**
  _High betweenness centrality (0.162) - this node is a cross-community bridge._
- **Should `utils.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.06377551020408163 - nodes in this community are weakly interconnected._
- **Why does `dependencies` connect `dependencies` to `navigation-menu.tsx`, `package.json`, `next`, `form.tsx`, `@prisma/client`, `next-themes`, `tailwindcss`, `@radix-ui/react-aspect-ratio`, `axios@^1.10.0`, `clsx`, `@dnd-kit/core@^6.3.1`, `@dnd-kit/sortable@^10.0.0`, `@dnd-kit/utilities@^3.2.2`, `framer-motion@^12.23.2`, `input-otp`, `@mdxeditor/editor@^3.39.1`, `next-auth@^4.24.11`, `@radix-ui/react-accordion`, `@radix-ui/react-alert-dialog`, `@radix-ui/react-avatar`, `@radix-ui/react-checkbox`, `@radix-ui/react-collapsible`, `@radix-ui/react-context-menu`, `@radix-ui/react-dialog`, `@radix-ui/react-navigation-menu`, `@radix-ui/react-progress`, `@radix-ui/react-radio-group`, `@radix-ui/react-select`, `@radix-ui/react-separator`, `@radix-ui/react-switch`, `@radix-ui/react-tabs`, `@radix-ui/react-toast`, `@radix-ui/react-toggle`, `@radix-ui/react-tooltip`, `react-dom@^19.0.0`, `react-markdown@^10.1.0`, `react-resizable-panels`, `react-syntax-highlighter@^15.6.1`, `@reactuses/core@^6.0.5`, `sharp@^0.34.3`, `@tanstack/react-table@^8.21.3`, `vaul`, `z-ai-web-dev-sdk`, `zustand@^5.0.6`?**
  _High betweenness centrality (0.089) - this node is a cross-community bridge._
- **Should `use-toast.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.09103840682788052 - nodes in this community are weakly interconnected._
- **Should `sidebar.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.08108108108108109 - nodes in this community are weakly interconnected._