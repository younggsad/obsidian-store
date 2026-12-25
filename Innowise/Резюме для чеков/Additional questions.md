---
custom-width: 80
---
---
## Contents

- [[#1 AI in development]]
- [[#2 SEO and SPA]]
- [[#3 Drupal technologies: backend and frontend]]
- [[#4 What projects can be built with each technology]]

---

# 1 AI in development

## How we use AI

In our team AI is a normal working tool, like an IDE or static analysis. But there is no single rule for all projects. How much we use it depends on the client's requirements (NDA, data protection, security policy), the type of project and the risk of the task. We agree on this at the start of the project.

The main principle: AI can write a draft, but a developer owns 100% of the result. Every change is reviewed and tested, no matter who wrote it.

## How much AI, in percent

The numbers are approximate. They show the share of code where AI writes the first draft.

|Situation|Share of AI|What we do|
|---|---|---|
|Strict client: banking, medicine, government, strict NDA|0–10%|No client code or data in cloud tools. AI only for general questions without project details, or an approved private model|
|AI is allowed with limits|20–40%|Approved tools only. Boilerplate, tests, documentation. No secrets or personal data|
|Large legacy system|20–30%|Mostly to understand the code and find the cause of bugs. Changes are small and careful|
|Regular commercial product|40–60%|Features by an approved plan, tests, refactoring, code review support|
|Prototype, MVP, internal tool|70–80%|Fast generation to check an idea. Before production we review and often rewrite parts|

The share also depends on the task:

- **High (70–90%):** boilerplate, CRUD, forms, data fixtures, test drafts, documentation.
- **Medium (30–60%):** business logic, integrations, refactoring.
- **Low (0–20%):** architecture, authentication and access control, payments, complex data migrations. Here AI is a second opinion, not the author.

## Examples from my projects

- **PartnerHub, ERP integration.** AI can draft the API client, the data mapping and PHPUnit tests with mocked responses. The retries, the matching by ERP identifiers and the access rules are my decisions. Real partner data and prices never go into a prompt.
- **PartnerHub, stale prices.** For a bug like this, the assistant helps to list possible causes and find where the price is rendered. I verify the hypothesis in the database and logs, fix the cache tags and contexts and add a test.
- **DrupalJira, Kanban board.** AI helps with the draft of a Playwright test and the boilerplate of the `time_log` entity. I check the access control and the transition rules myself.
- **Live Voting App and other React or Next.js work.** The risk is lower, so AI drafts more: components, API requests and Vitest tests. I still review the whole diff.

## Our workflow

1. **Rules in the repository.** `CLAUDE.md` or `AGENTS.md` describes the architecture, standards, commands and limits.
2. **Plan first.** The assistant reads the code and proposes a plan. I review it before the implementation.
3. **Small steps.** One task, one small diff, one pull request.
4. **Quality gates.** Tests, PHPStan, PHPCS, CI and human code review.
5. **Data protection.** No secrets or private data in prompts. Every new dependency is checked.

## My approach as an experienced developer

I do not only generate code with AI, I also decide where it should not be used. When the tech lead was on vacation and I took over part of the duties, the same rule applied to every pull request: the author must understand and explain the code, no matter who drafted it.

> [!question] How do you use AI in your daily work?
> 
> I use Claude Code and Codex for planning, code, tests, refactoring and bug investigation. How much I use them depends on the project and the client's rules. On a regular product AI can draft about 40–60% of the code, on a strict NDA project it can be close to zero. In every case I review the result and I am responsible for it.

> [!question] What percentage of your code is written by AI?
> 
> There is no fixed number. For boilerplate and tests it can be 70–90%, for business logic 30–60%, and for security or architecture very little. But 100% of the code is reviewed by a developer.

> [!question] What if the client does not allow AI?
> 
> Then we do not use it with their code or data. It is part of the contract and the security policy. Our process works without AI, because the quality comes from design, tests and code review.

> [!question] What are the risks of AI-generated code?
> 
> The code can look correct but contain a subtle bug, an insecure pattern, an invented function or an unnecessary dependency. It can also ignore the architecture of the project. That is why I review every change, run the tests and the static analysis, and keep the tasks small.

> [!question] Can AI replace a developer?
> 
> No. AI speeds up the routine work, but someone must understand the requirements, make architectural decisions, take responsibility for security and quality, and talk to people.

## Useful concepts

- **Prompt and context.** The better and more specific the context, the better the result. Good context means the task, the files, the constraints and the expected result.
- **Context window.** The assistant can hold only a limited amount of text. For a long task it is better to split the work and to keep the instructions short and clear.
- **Tools and MCP.** MCP (Model Context Protocol) is an open standard that lets an AI assistant connect to external tools and data, for example a database, GitHub or a documentation search. The assistant can then do real actions and not only write text.
- **Agent.** An agent is an AI that can plan, use tools (read files, run commands, call APIs) and repeat the steps until the task is done, with a developer watching the result.

## Multi-agent systems

A multi-agent system is a setup where several AI agents work on one goal. Each agent has its own role, its own instructions and often its own context. Usually there is an orchestrator (a main agent) that splits the task, gives parts to other agents and collects the results.

**Common patterns:**

- **Orchestrator and workers.** The main agent splits a big task, and worker agents solve the parts in parallel.
- **Planner, implementer, reviewer.** One agent plans, another writes the code, a third reviews it and runs the tests. The reviewer has a fresh context, so it sees the problems the author does not see.
- **Specialists.** Separate agents for research, tests, documentation, security checks or migrations.
- **Parallel exploration.** Several agents try different solutions, and a human picks the best.

**Benefits:**

- Parallel work, so the task is finished faster.
- A clean and focused context for every agent, so the quality is better.
- An independent review.

**Risks and how I manage them:**

- Agents can change the same files and create conflicts. I give them separate branches or Git worktrees and clear areas of responsibility.
- Mistakes can pass from one agent to another. I use tests and static analysis as a hard gate between the steps.
- It costs more tokens and time to coordinate. So I use several agents only when the task is big enough.
- Unclear tasks produce chaos. Every agent needs a clear goal, clear boundaries and a clear definition of done.
- A human stays in the loop and approves the important actions.

> [!question] What is a multi-agent system and when do you use it?
> 
> It is a system where several AI agents with different roles work on one goal, usually with an orchestrator that distributes the tasks. I use it for large tasks that can be split into independent parts, for example research, implementation and review. For small tasks, one agent is simpler, cheaper and faster.

> [!question] How do you keep several agents from breaking each other's work?
> 
> Each agent works in its own branch or worktree on a clearly defined part of the code. The tests, the static analysis and my own review are the gates before anything is merged.

> [!question] What is the difference between a chatbot and an agent?
> 
> A chatbot answers questions with text. An agent can plan steps, use tools such as the file system, the terminal or an API, check the result and continue until the goal is reached.

---

# 2 SEO and SPA

## What is SEO

SEO means Search Engine Optimization. It is the work of making a website easy to find and understand for search engines like Google, so that the site appears higher in search results and receives more free (organic) traffic.

**What it includes:**

- **Technical SEO.** The site must be crawlable and fast. This means a correct `robots.txt` and `sitemap.xml`, clean URLs, HTTPS, a mobile-friendly design, good Core Web Vitals (loading speed, visual stability, responsiveness), canonical URLs and redirects.
- **On-page SEO.** Useful content, a clear page title and meta description, headings (`h1`, `h2`), image `alt` texts and structured data (Schema.org).
- **Off-page SEO.** Links from other trusted websites.

**What it is for:** more visitors without paying for ads, more trust, and more customers for public websites like blogs, online shops, news sites and company sites.

**SEO in Drupal.** Drupal has a good base for SEO. Common modules are Pathauto (clean URLs), Metatag, Simple XML Sitemap, Redirect and Schema.org Metatag.

**When SEO is not important.** Private systems behind a login, for example DrupalJira or the PartnerHub partner area, do not need SEO, because search engines cannot and should not see them.

## What is SPA

SPA means Single Page Application. The browser loads one HTML page and a JavaScript bundle once. After that, JavaScript changes the content on the screen, and it gets data from an API. The page does not reload completely when the user moves between screens. React, Vue and Angular are common tools for it.

**What it is for:** interactive applications with a smooth, app-like experience, for example dashboards, admin panels, chats, editors and the Live Voting App.

**Advantages:**

- Fast and smooth navigation after the first load.
- A good user experience for complex interactions.
- A clear separation between the frontend and the backend API.

**Disadvantages:**

- The first load can be slow because of the JavaScript bundle.
- SEO can be harder, because with pure client-side rendering the first HTML is almost empty. Modern search engines can run JavaScript, but it is slower and less reliable.
- More complexity: routing, state management, caching and handling of browser history.

## SPA and SEO together

For a public site that needs both a smooth UI and good SEO, we use one of these approaches:

- **SSR (Server-Side Rendering).** The server renders the HTML for each request, so search engines see the full content. Next.js does this.
- **SSG (Static Site Generation).** Pages are generated at build time and served as fast static files. Good for content that changes rarely.
- **Prerendering or hybrid rendering.** Some pages are static, some are rendered on the server, and the rest are client-side.

**MPA** (Multi-Page Application) is the classic model: every navigation loads a new page from the server. Drupal is a classic MPA by default, and it is very good for SEO.

> [!question] What is the difference between SPA and a classic server-rendered site?
> 
> In a classic site, the server returns a full HTML page for every URL. In an SPA, the browser loads one page, and JavaScript updates the content and requests data from an API. An SPA feels faster and more interactive. A server-rendered site is simpler and better for SEO by default.

> [!question] How do you solve the SEO problem of an SPA?
> 
> I use server-side rendering or static generation, for example with Next.js, so the server sends ready HTML with the content. I also add correct meta tags, a sitemap, clean URLs and structured data.

> [!question] Is the Kanban board in DrupalJira an SPA?
> 
> No. It feels like an SPA, but it is a normal Drupal application. When a card moves, an AJAX request updates only the needed block. We kept all the rules on the server, and we did not need a separate API.

> [!question] When would you choose an SPA, and when a server-rendered site?
> 
> I choose an SPA for an interactive application behind a login, such as a dashboard. I choose server rendering for a public site where SEO and the first load matter, for example a blog or an online shop. For both needs together, I choose Next.js or a headless Drupal with a Next.js frontend.

---

# 3 Drupal technologies: backend and frontend

## Backend technologies

Drupal is a PHP framework and a CMS built on Symfony components.

- **PHP and Composer.** The language and the dependency manager. Drupal projects are installed and updated with Composer.
- **Symfony components.** Dependency injection (the service container), the event dispatcher, HTTP kernel and routing, console and others.
- **Services and dependency injection.** Reusable classes registered in `*.services.yml`. They are the best place for business logic.
- **Routing and controllers.** Routes are described in `*.routing.yml`, and controllers return render arrays or responses.
- **Entity API.** Content entities (node, user, media, custom entities like `time_log`) and configuration entities. Entities have storage, access handlers and list builders.
- **Field API.** Fields for entities, with widgets and formatters.
- **Plugin API.** A way to extend Drupal without changing the core: blocks, field types, queue workers and more. Plugins are found by annotations or PHP attributes.
- **Form API.** Safe and structured forms with validation and CSRF protection.
- **Render API and caching.** Render arrays, cache tags, cache contexts and max-age. Together with Internal Page Cache and Dynamic Page Cache they make Drupal fast.
- **Config API and Config Split.** Configuration is stored in YAML files, kept in Git and deployed with `config:import`.
- **Database API and EntityQuery.** Safe queries and the schema definitions for custom tables and indexes.
- **Hooks and event subscribers.** Ways to react to events in the system. In Drupal 11, hooks can also be written as classes with attributes.
- **Access control.** Roles, permissions, route access checks and entity access handlers.
- **Queue API and Batch API.** Background and long-running operations.
- **Migrate API.** Import of data from CSV, databases or other sources.
- **Workflows and Content Moderation.** States and transitions with rules enforced on the server.
- **Views.** A powerful tool to build lists, filters, relationships and dashboards without custom SQL.
- **REST and JSON:API.** Web services for headless architecture and integrations. JSON:API is in core.
- **Drush.** The command line tool: cache rebuild, config import, updates, running cron and queues.
- **Testing and quality.** PHPUnit (unit, kernel and functional tests), PHPStan, PHPCS with the Drupal standards.

## Frontend technologies

- **Twig.** The template engine. It is safe by default, because variables are escaped automatically.
- **Themes.** A theme controls the look of the site. Core includes Olivero (the default front theme) and Claro (the admin theme). A custom theme can be created from a starterkit or as a subtheme.
- **Libraries.** CSS and JavaScript are attached through `*.libraries.yml`, and Drupal can aggregate and minify them.
- **Drupal behaviors and `once()`.** The right place for JavaScript. A behavior runs on page load and after every AJAX update. The `once()` function makes sure that a handler is attached only one time per element.
- **Drupal AJAX.** The Ajax framework can update a part of the page after a server response, for example in forms or on the Kanban board.
- **Single Directory Components (SDC).** Reusable UI components, where the Twig template, the CSS and the JavaScript live in one folder.
- **Layout Builder and Paragraphs.** Flexible page building for editors.
- **Media Library and responsive images.** Convenient media management and images in the right size for every device.
- **Views templates and preprocess functions.** A way to prepare data and to change the HTML of a list or a field.
- **CSS tooling.** Sass or PostCSS and bundlers like Vite or webpack, depending on the project.
- **Headless (decoupled) option.** Drupal works as the backend with JSON:API or REST, and React or Next.js builds the frontend.

> [!question] What is the difference between the Drupal backend and frontend?
> 
> The backend is everything on the server: entities, services, routing, access control, caching, queues and web services. The frontend is what the user sees: Twig templates, the theme, CSS, JavaScript behaviors and AJAX. In Drupal the two are connected through render arrays and the theme layer.

> [!question] Why is `once()` important in Drupal behaviors?
> 
> Behaviors run again after every AJAX response. Without `once()`, handlers are attached again and again to the same element, and one click can send several requests. It is a real bug that I fixed in DrupalJira.

> [!question] What is the difference between a classic and a headless Drupal?
> 
> In classic Drupal, Drupal renders the HTML with Twig. In headless Drupal, it only provides data through JSON:API or REST, and a separate frontend, for example Next.js, renders the pages. Headless gives more freedom for the frontend, but it needs two applications, and we lose some built-in features, like the server-side cache of the rendered page.

---

# 4 What projects can be built with each technology

## Quick overview

|Technology|What it is|Best for|
|---|---|---|
|Drupal|PHP CMS and framework|Content-rich sites, portals, complex roles and workflows|
|Laravel|PHP web framework|Custom web applications, SaaS and APIs|
|Symfony|PHP framework and component set|Large, long-living and enterprise systems|
|React|JavaScript UI library|Interactive interfaces and SPAs|
|Next.js|React framework with SSR and SSG|SEO-friendly sites and full-stack React applications|

## Drupal

Drupal is the best choice when the project is built around content, structured data, users with different roles and approval processes.

- Corporate and multilingual websites.
- B2B and partner portals with private areas and ERP integrations, like PartnerHub.
- Intranets and internal systems with workflows, like DrupalJira.
- Publishing, news and media sites, university and government websites.
- E-commerce with Drupal Commerce.
- A headless content backend for a React or Next.js frontend, or for a mobile app.

**Why:** a powerful entity and field system, roles and permissions, workflows, multilingual support, Views, strong caching and a mature admin interface. We build only the business-specific parts.

**Less suitable:** a very small site, a highly custom real-time application or a project with a very unusual data model, where a lighter framework is faster.

## Laravel

Laravel is a modern and developer-friendly PHP framework with a clean syntax and a rich ecosystem.

- SaaS products and custom web applications.
- REST APIs for mobile and frontend applications.
- Admin panels and CRM systems (for example with Filament or Nova).
- MVPs and startups, because development is fast.
- Applications with queues, scheduled jobs, notifications and real-time features (Horizon, Reverb, Echo).
- Custom e-commerce and marketplaces.

**Why:** Eloquent ORM, Blade, built-in authentication, queues, migrations, testing tools and a big community.

**Compared with Drupal:** Laravel is better when the product is a custom application with its own logic. Drupal is better when the main part is content, editors, permissions and workflows.

## Symfony

Symfony is a mature, flexible PHP framework and a set of reusable components. Many projects, including Drupal and Laravel, use Symfony components.

- Large enterprise applications and complex business systems.
- Long-living projects that need a strict architecture and long-term support.
- Microservices and API platforms (API Platform is built on Symfony).
- Applications with a complex domain, where clean architecture and testability are important.

**Why:** strong architecture, dependency injection, high quality components, stability and long support cycles.

**Note:** The correct spelling is Symfony. Knowing Symfony helps a lot in Drupal, because Drupal's services, events and routing are based on it.

## React

React is a JavaScript library for building user interfaces from components.

- Single Page Applications and interactive dashboards.
- Admin panels and internal tools.
- Data visualization and real-time interfaces, like the result charts in the Live Voting App.
- Complex forms and editors.
- Mobile applications with React Native.
- The frontend of a headless Drupal or any other API.

**Why:** reusable components, a huge ecosystem, a fast interface and good tooling (Vite, TanStack Query, Vitest).

**Limit:** React alone does not give routing, server rendering or SEO. For that we use a framework like Next.js.

## Next.js

Next.js is a React framework with routing, server-side rendering, static generation, API routes and many optimizations.

- Public websites that need good SEO and speed: blogs, marketing sites and online shops.
- Full-stack applications with TypeScript, where one team writes both the frontend and the backend part.
- SaaS products and analytics dashboards.
- AI applications with streaming responses, as in my AI and analytics project.
- A frontend for a headless CMS such as Drupal.

**Why:** SSR and SSG for SEO, file-based routing, good performance by default, and an easy deployment.

## How to choose

- The project is mostly content, editors, roles and approvals: **Drupal**.
- A custom product with its own business logic, and a fast start: **Laravel**.
- A big, complex system with a long life and strict architecture: **Symfony**.
- A highly interactive interface behind a login: **React**.
- A public site that needs SEO, or a full-stack TypeScript product: **Next.js**.
- Often the best solution is a combination, for example Drupal as a backend and Next.js as a frontend.

> [!question] When would you choose Drupal and when Laravel?
> 
> I choose Drupal when the project needs content management, many user roles, workflows, multilingual support and a ready admin interface, like in a B2B portal. I choose Laravel when we build a custom product or an API with its own logic and want a lightweight and fast development process.

> [!question] Why is Symfony important even if you work with Drupal?
> 
> Drupal is built on Symfony components. Dependency injection, event subscribers, routing and the HTTP kernel work in the same way. So knowing Symfony helps me understand Drupal and write modern, clean PHP.

> [!question] When would you use Next.js and not a plain React SPA?
> 
> I use Next.js when the site must be indexed by search engines or must load fast on the first visit, because it can render HTML on the server. For a private dashboard behind a login, a plain React SPA with Vite is often enough.

> [!question] What stack would you choose for a new B2B portal?
> 
> It depends on the requirements. If the portal needs partner accounts, approval workflows, documents, roles and an ERP integration, I would use Drupal. I did exactly this in PartnerHub. If the main part is a custom interactive application, I would consider Laravel for the backend and React or Next.js for the frontend.