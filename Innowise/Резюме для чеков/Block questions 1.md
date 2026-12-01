---
custom-width: 80
---
---
## Contents

- [[#How to use this note]]
- [[#Block 1 About you and behavioral questions]]
- [[#Block 2 Engineering practices]]
- [[#Block 3 Architecture and databases]]
- [[#Block 4 Case tasks]]
- [[#Block 5 Senior-level questions]]
- [[#Answer structure and rules]]

---
# Block 1 About you and behavioral questions

## Q1 Introduce yourself

> [!question] Tell me about yourself, your background and your recent projects.
> 
> I'm Evgeniy, a Software Engineer with 5 years of experience. I started working during my studies at the University of Warsaw, so by graduation I already had about two years of production experience. My main stack is PHP and Drupal, with TypeScript, React and Node.js as a second one, so I can take a feature from the database schema to the user interface.
> 
> My latest big project is DrupalJira, an internal Jira-like system on Drupal 11 and PHP 8.4, for a team of about six people. I owned the backend design of the Kanban board, the `time_log` entity, the task lifecycle on Workflows and Content Moderation, and the statistics service. I also took care of the engineering side: the quality gates (PHPCS, PHPStan, GrumPHP, PHPUnit, Playwright), the Docker image and the deployment to AWS.
> 
> What I value in my work is that business rules live on the server, that the code is covered by tests at the right level, and that a release is a boring event. When the tech lead was on vacation, I acted as a tech lead: I ran sprint planning, kept the review queue moving and coordinated a production hotfix.

## Q2 The hardest technical problem

> [!question] Tell me about a complex situation you faced and how you solved it.
> 
> **Situation.** The Kanban board became slow when a project grew. It rendered 50 cards, and the page needed [about 400] database queries and [3.2 s] to load. Nothing was wrong in one place, because every card was rendered correctly. The problem was the total.
> 
> **Diagnosis.** I did not start with a fix. I measured with Webprofiler and Devel, and I saw that the assignee, the status and the attachments were loaded separately for every card, which is a classic N+1 problem. Also, a part of the queries came from a Views block that ignored the cache.
> 
> **Decision.** I considered three options: a full cache of the page, a rewrite of the board in React with a separate API, or a fix of the data loading. I chose the third, because it was the smallest change with the biggest effect, and it did not add a second rendering stack. I used EntityQuery to get the IDs, `loadMultiple()` for batch loading, bulk preloading of users, and render cache with correct cache tags and contexts, so only the changed card is invalidated.
> 
> **Result.** [About 25 queries and 0.6 s]. But the most important part came after the fix. I added a kernel test that fails if the board needs more than a fixed number of queries for 50 cards. So the performance did not depend on someone's memory, and the regression was caught in CI.
> 
> **Lesson.** Measure first, choose the smallest change, and protect the result with an automated check.

## Q3 A failure

> [!question] Tell me about a time when something you built did not work as you wanted.
> 
> **Situation.** After the first version of the Kanban board went to staging, QA reported that after several card moves one click sent two or three status change requests. I had not seen it, because during development I tested one move at a time.
> 
> **Cause.** A Drupal behavior runs after every AJAX response, so my handlers were attached again and again to the same elements. It was my mistake: I treated a behavior as code that runs once.
> 
> **Fix.** I found it in the Network tab, where the number of requests grew with each move. I used `once()` from Drupal core, added `detach` for cleanup and wrote a Playwright test that moves several cards in a row and checks that exactly one request is sent per action. Because the server also checks the current status before the transition, the damage was limited: the extra requests did not break the data.
> 
> **What I changed in the process.** I added a point to our review checklist: every new behavior must be idempotent. I also described the pattern in a short note for the team, so the mistake was not repeated by someone else. Defence in depth helped here: the server did not trust the client.

> [!tip] A planning failure (extra, if asked) If they ask about an estimation mistake, you can use this example, but adjust it to a real case: "[I estimated the import of legacy tasks from CSV by the number of rows, but the real problem was the data quality: missing users and inconsistent statuses. The import took [twice] longer than I said. I told the analyst early, when I saw the first sample, and we cut the scope. Since then, I make a short spike with real data before I give an estimate, and I give a range, not one number.]"

## Q4 Growth and staying up to date

> [!question] How do you follow news about frameworks and packages?
> 
> I separate what I must know from what I want to know. What I must know are the changes in my own stack: Drupal change records and release notes, deprecations before a major version, the PHP release notes and Symfony changes, because Drupal is built on them. For major upgrades, such as Drupal 10 to 11, I use automated tools like `upgrade_status`, PHPStan and Rector, so the upgrade is a series of small safe steps and not a big project.
> 
> What I want to know I try on a small scope first. For example, I use AI coding assistants like Claude Code and Codex every day. My rule is that the assistant writes a draft, and I take responsibility for the result: I review every change, and I verify it with tests and static analysis. For me, a new tool is good when I can prove that it does not lower the quality.

> [!tip] Adjust it Replace the sources with those you really follow (newsletters, Drupal Slack, conferences, and so on).

---

# Block 2 Engineering practices

## Q5 Testing strategy

> [!question] Before we ship to staging or production, we need to pass tests. What is your experience with testing?
> 
> I think about tests as a pyramid, and I choose the level by the risk and the cost.
> 
> - **Unit tests (PHPUnit)** for services with pure logic, for example the status change service and the statistics calculation. They are fast, and I have many of them.
> - **Kernel tests** for things that need a real Drupal container: the `time_log` entity, access handlers and the workflow transitions. They are slower, but they test what really matters in Drupal, which is the integration of entities, config and services.
> - **Playwright end-to-end tests** only for the critical user journeys, for example moving several cards, or the rule that a task cannot be moved to "Done" without a review. They are the slowest and the most fragile, so I keep them few.
> - **PHPStan and PHPCS** as the first gate, because the cheapest bug is the one found before the tests start.
> 
> In GitHub Actions, everything runs on every pull request, and the merge is blocked if something fails. I pay attention to the quality of the test suite itself: I do not accept flaky tests, because after a few of them the team stops trusting the CI. I fix or delete them. I also agreed the test scenarios with QA before the work started, and I automated the critical ones, so QA could spend time on exploratory testing and not on regression.

## Q6 Mocks and coverage

> [!question] Why do you mock something in a test?
> 
> I mock to control a dependency that I do not own or that is slow and unstable, such as email, an external API or the system clock. I try not to mock things that I own. If I mock too much, the test checks my mock and not my code, and it breaks on every refactoring. Because our services use dependency injection, I can replace a boundary with a test double without touching the code. When the behavior depends on real entities or config, I choose a kernel test instead of a heavy mock. I also use test data to check the negative paths: a transition that is not allowed, an empty value, a user without access.

> [!question] What level of code coverage is adequate?
> 
> I use coverage as a map and not as a goal. A number like 80% is a reasonable guide for a project, but it says nothing about quality. I prefer risk-based coverage: the money, the access and the business rules must be covered strongly. In DrupalJira, these are the workflow transitions, access handlers and `time_log` calculations. A getter does not need a test. If I want to check the quality of the tests, and not only the quantity, I can use mutation testing on the critical module, which shows whether a test really fails when the code is broken.

## Q7 Design patterns

> [!question] What design patterns do you know and use?
> 
> I use patterns to solve a real problem, and not to show that I know them. In DrupalJira, the architecture has five layers: presentation, application services, domain, data access and cross-cutting concerns. The rule is that a controller only receives a request and renders a response, and all business logic lives in services.
> 
> - **Dependency injection** makes services testable and replaceable.
> - **Event subscribers (Observer)** let us react to events without a hard link between modules.
> - **Plugins (Strategy)** allow us to add a new behavior without changing core code.
> - **Data access layer** hides storage: controllers never write SQL directly.
> 
> The best proof that the layers work is a real case: when we needed a JSON:API endpoint, I replaced the controller and the service stayed the same. I also remember that a pattern has a cost. If I add an abstraction, there should be at least two real cases for it.

## Q8 Documenting an API

> [!question] What is your process for documenting an API?
> 
> My principle is that documentation must live as close to the code as possible, because separate documents become outdated. Public services have docblocks with the parameters and the return values. For headless parts, JSON:API describes resources in a standard way. For custom endpoints, I would keep an OpenAPI description in the repository and check it in CI, so a change in the contract is visible in the pull request. For decisions I write short ADRs: the context, the options, the decision and the consequences. A new developer does not only see what the code does, but also why. I also treat the pull request description as documentation, because it is searchable and tied to the change.

## Q9 Code quality in a team

> [!question] How do you make sure everyone in a team writes code with the same quality and follows the standards?
> 
> I use the rule "automate the boring part, discuss the important part".
> 
> 1. **Automation.** PHPCS, PHPStan and GrumPHP check style and errors before a commit, and the CI repeats them on every pull request. Nobody spends review time on spaces or naming.
> 2. **Small pull requests.** I keep them small, so a review takes minutes and not hours, and the feedback is better.
> 3. **Review as a conversation.** In a review, I look at the design first (is the logic in the right layer, is it testable, is it safe), then at details. I explain the reason for a comment, and I separate "must fix" from "suggestion".
> 4. **Shared decisions.** If a decision affects the architecture, such as a new entity or service, I describe it before coding and discuss it with the tech lead. Debatable decisions are written down in an ADR.
> 5. **Definition of done.** A task is done when it has tests, passes the CI and is described in the ticket.
> 
> When I was acting as a tech lead, I also watched the review queue, because a pull request that waits for days is a hidden cost for the whole team.

## Q10 Deployment process

> [!question] What is your process for deploying an application?
> 
> The goal was a release that is boring and reversible.
> 
> **Pipeline.** Locally we used DDEV, and the Drupal configuration was in Git (config sync). On every pull request, GitHub Actions ran PHPCS, PHPStan, PHPUnit and Playwright. After a merge to main, the CI built one Docker image (PHP-FPM and Nginx), tagged it with the commit SHA and pushed it to ECR using OIDC, so we had no static AWS keys.
> 
> **Runtime.** ECS Fargate behind an ALB, in at least two availability zones, MariaDB on RDS (Multi-AZ), Redis on ElastiCache, files on S3 through `s3fs` and CloudFront, secrets in Secrets Manager. The containers are stateless, so any of them can be replaced.
> 
> **Release.** First, a separate one-off task runs `drush deploy` (updatedb, config:import, cache:rebuild), and then the service is updated. I did it as a separate task on purpose: if every container ran the migration on start, they would run it at the same time, and a failed migration would stop the release before users are affected. Staging was deployed automatically and production required a manual approval. Production had an RDS snapshot before migrations. If new tasks failed the health check, the ECS circuit breaker rolled the release back by itself.
> 
> **Database changes.** I follow the "expand and contract" rule: a release first adds a column or a field in a backward-compatible way, and only a later release removes the old one. This way the old and new code can work with the same database during the rollout, and a rollback is safe.
> 
> **My part.** I wrote and maintained the Dockerfile and the workflows, set up the `drush deploy` step and the smoke test on staging, and moved the settings to environment variables. The networking and permissions were set together with a DevOps engineer.

---

# Block 3 Architecture and databases

## Q11 Monolith, microservices and serverless

> [!question] What is the difference between monolithic, serverless and microservices architecture?
> 
> I see them as different answers to the question "what is the cost of change and the cost of operation".
> 
> **Monolith.** One deployable unit. It has the lowest operational cost, simple transactions and simple debugging. Its risk is that the code becomes a "big ball of mud" if the boundaries are not kept. DrupalJira is a **modular monolith**: one application, but with clear layers and modules with their own responsibility.
> 
> **Microservices.** Independent services with their own deployment and data. They give independent scaling and releases for independent teams, but the price is high: network failures, distributed transactions, versioning of contracts and much more monitoring. I would choose them when the team and the load really require it, because the architecture follows the structure of the organization. For a team of six people, they would be a cost without a benefit.
> 
> **Serverless.** We run a function and the provider manages the infrastructure. It is great for spiky and event-driven work, for example a handler of a webhook or an image processing job. The limits are cold starts, execution time and harder local debugging.
> 
> My default is a well-structured monolith with managed services around it (RDS, ElastiCache, S3). If one part has a different load profile, such as video processing, I extract only this part, and the main application stays the same.

## Q12 Polymorphic relations

> [!question] Do you know what a polymorphic relation is in an ORM (for example in Laravel Eloquent)?
> 
> My main framework is Drupal and not Laravel, but the concept is general. A polymorphic relation lets one record point to records of different types. The relation stores two values, the type of the target and its ID. A typical example is comments that can belong to a post or to a video.
> 
> The trade-off is important. The database cannot enforce a foreign key for such a relation, because the target table is not fixed. So integrity must be checked by the application, and queries are harder to optimize.
> 
> In Drupal, the equivalent is an entity reference to a target type that can vary, for example through the Dynamic Entity Reference contrib module. In DrupalJira, I did not use it. `time_log` has normal references to a task and a user, which keeps integrity and indexes simple. I would use a polymorphic relation only when the same thing, such as comments or attachments, must really be attached to several types, and I would accept the loss of the foreign key.

## Q13 Database design: normalization and denormalization

> [!question] How did you design the database for time tracking, and what trade-offs did you make?
> 
> **Normalization.** `time_log` is a separate entity with references to the task and the user. It is not an array inside the task. One task has many time records, which makes reports by user, by period and by project simple.
> 
> **Denormalization.** Calculating `SUM(minutes)` for all records on every card render is expensive. So the task stores an aggregated "minutes spent" field, and a service updates it when a `time_log` is saved or deleted. The trade-off is that the data can drift, for example after a failed save or a manual change in the database. I handled this with a drush command that recalculates the value from the source of truth, and with a consistency test.
> 
> **Indexes.** The main queries were "tasks of a project by status" and "time records by task and by user for a period". I added composite indexes, for example `(task_id, logged_at)`, in the schema of the entity, and I checked the plans with `EXPLAIN`. My rule is that an index must serve a real query, because every index slows down writes.

---

# Block 4 Case tasks

> [!tip] How to answer a case task Do not start with a solution. Spend the first 30 seconds on questions (the load, the limits, what is allowed to be lost) and say your assumptions aloud. Then give the simplest working design, then the failure modes and the trade-offs. This is what separates a Senior answer.

## Q14 Migrating a legacy PHP 5.6 application to a modern framework

> [!question] We need to migrate a legacy pure PHP 5.6 application to a modern framework such as Laravel 10 with PHP 8. How do we start?
> 
> **Questions first.** How big is the application? Is it still developed? Can we have downtime? Are there tests? What is the business risk? The answers define the strategy.
> 
> **Strategy: no big bang.** A full rewrite usually takes longer than planned, and the business receives no value until the end. I would use the **strangler fig** approach. The new application is placed next to the old one, and a proxy or a router sends some routes to the new code. Feature by feature, the old code is replaced.
> 
> **Steps.**
> 
> 1. **Safety net.** Before the first change I add characterization tests for the critical behavior and run PHPStan, so I know what the old code really does. Without this, we do not know whether the new code behaves the same.
> 2. **Raise the version step by step.** PHP 5.6 to 7.x to 8.x with automated refactoring tools and static analysis, because the new framework needs a modern PHP anyway.
> 3. **Data.** I design the new schema with the framework migrations and write import scripts. I have real experience here: in DrupalJira, I imported legacy tasks from CSV with the Migrate API. The lessons were that the data quality is the main risk, that the import must be repeatable (idempotent) and that a large import must run in batches.
> 4. **Parallel period.** While the old system is still changing, the migration scripts must be kept up to date, and I run them regularly on a copy of production, so the final cutover is not the first run.
> 5. **Cutover.** A rehearsal on staging, a final data migration, a smoke test and a rollback plan. I keep the old system available for a time.
> 
> **Risk.** The biggest risk is hidden business logic in the old code. That is why I start with tests and with talking to the people who use the system.

## Q15 A request that takes two minutes

> [!question] An API compresses a video. The request takes exactly two minutes and we cannot make it faster. How do you improve the user experience on the backend?
> 
> I move the work out of the HTTP request and make the API asynchronous. A request that lives for two minutes holds a worker, can be cut by a proxy or a load balancer timeout, and is lost if the client disconnects.
> 
> **Design.**
> 
> 1. `POST /videos` validates the input, stores the file reference and creates a **job** with the status `pending`. It returns `202 Accepted` with a job ID in less than a second.
> 2. A worker takes the job from a queue (in Drupal, the Queue API, and for a larger load a dedicated broker such as SQS or Redis) and calls the external service. The job has a clear state machine: `pending`, `processing`, `done`, `failed`.
> 3. The client learns the result by polling `GET /videos/{id}`, or the server calls a webhook, or sends a push notification or email with the link.
> 
> **Reliability.** The job must be **idempotent**, so a retry does not create two videos. I use an idempotency key from the client. Retries have a limit and a growing delay, and jobs that still fail go to a dead-letter queue and raise an alert. I also limit the number of parallel jobs, so a burst of uploads does not overload the external service (backpressure).
> 
> This is the same pattern I used in DrupalJira for the statistics recalculation and imports, and for email: if the dependency fails, the operation goes to a queue and is retried, so the user does not see an error.

## Q16 Diagnosing a performance problem

> [!question] The application is a success, many new users arrived and it became slow. How do you find the bottleneck?
> 
> I follow a method and do not guess.
> 
> 1. **Define the problem.** Slow for whom, where and since when? I look at the latency percentiles (p95 and p99, not the average), the error rate and the saturation of CPU, memory, database and connections. A recent release is the first suspect.
> 2. **Locate the layer.** Is the time spent in the web server, in PHP, in the database, in Redis or in an external call? The profiler (Webprofiler and Devel, or a profiler like XHProf or Blackfire) shows slow code and the number of queries.
> 3. **Fix the biggest cause first.** The Pareto rule works well: a few endpoints produce most of the load. In DrupalJira, the biggest cause was N+1 queries on the board.
> 4. **Choose the tool for the cause.**
>     - Database: the slow query log and `EXPLAIN`, then an index for a real query.
>     - Repeated reads: render cache with cache tags and Redis, with correct invalidation.
>     - Heavy work: Queue and Batch API.
>     - Capacity: stateless containers behind a load balancer, with sessions and cache in Redis and files in S3, and a read replica for read-heavy loads.
> 5. **Verify and protect.** I repeat the measurement, and where it makes sense, I add a guard test or an alert so that the problem does not come back. A load test shows the next limit.

## Q17 Monitoring in production

> [!question] The application is in production and we are working on new features. How do you know that everything works?
> 
> I design monitoring around the symptoms that a user feels, and not around every possible cause. I use the "golden signals": latency, traffic, errors and saturation. An alert should mean "someone must act", otherwise people get used to ignoring it.
> 
> In DrupalJira:
> 
> - **Health.** Health checks on the ALB and ECS restart unhealthy containers. The circuit breaker rolls back a release that fails the check.
> - **Logs and alerts.** Logs go to CloudWatch with alerts on errors and on important metrics.
> - **Background work.** Cron and queues run as separate EventBridge tasks, so a failed background job is visible separately and does not hide behind a healthy website.
> - **Data safety.** Backups with restore tests, because a backup that was never restored is only a hope.
> - **After an incident,** I write a short post-mortem without blame and add an alert or a test, so the same problem is not found by a user the second time.

## Q18 A leaderboard for one million active players

> [!question] We need a top 10 leaderboard for a game with one million active users who create new records all the time. What is your strategy?
> 
> **Questions first.** How fresh must it be: a second or a minute? How many score updates per second? Is the score only growing? These answers change the design.
> 
> **Design.** The database stays the **source of truth**, and the ranking is a separate read model in **Redis sorted sets**. Adding a score and reading the top N are fast, `O(log N)` operations. A relational query like `ORDER BY score DESC LIMIT 10` over millions of rows on every request would not scale.
> 
> **Reducing the load.**
> 
> - Most players will never enter the top 10. So the write path first compares the new score with the current tenth place and touches the ranking only when it is higher.
> - The top 10 is read by many clients, so I cache the result for a short time (for example one second). One recalculation serves thousands of readers.
> - If the writes are very frequent, I batch them or take them from a queue, instead of writing on every event.
> 
> **Failure modes.** If Redis loses data, I rebuild the ranking from the database. I would also periodically compare the two, because a denormalized copy can drift. I know this trade-off from DrupalJira, where the task stores an aggregated "minutes spent" field, with a recalculation command and a consistency test.
> 
> **Real-time updates.** If clients must see changes immediately, I push updates through WebSocket with throttling (not on every score, but at most once per interval).

> [!tip] Be honest You have not built a game leaderboard. One sentence is enough: "I have not built exactly this, but the closest experience I have is the aggregated counters, caching and Redis in DrupalJira, and this is how I would approach it."

## Q19 Real-time chat

> [!question] We need to create a real-time text chat between players in an online game. What is necessary?
> 
> **Questions first.** How many users per room? Do we need history? Is a lost message acceptable? Are there private messages?
> 
> **Transport.** HTTP is request-response, so for messages in both directions I use **WebSocket**. SSE is simpler, but it is one-directional. For a Drupal-based system, I would put the chat in a **separate service**, for example in Node.js, and not in PHP-FPM, because PHP is not designed for thousands of long-living connections. Drupal remains the owner of users and permissions.
> 
> **Core pieces.**
> 
> - **Authentication** on the connection: the service checks a short-lived token that the main application issues.
> - **Rooms or channels** and validation of every message, plus rate limiting against spam and abuse.
> - **Scaling.** One instance is not enough, so I use a shared broker, such as **Redis pub/sub**, which delivers a message to the clients connected to other instances. We already used Redis in DrupalJira.
> - **Reliability.** The client reconnects automatically and asks for the missed messages after the last ID it saw.
> - **History.** If it is needed, messages are stored asynchronously through a queue, so the database does not slow the chat down.
> 
> **Moderation.** In a game, this is important: a report function, a filter and a way to mute a user.

> [!tip] Be honest DrupalJira updated the board through AJAX and did not need real-time communication. Say it directly and show the design.

## Q20 A secure payment system

> [!question] We need to add a payment gateway. How do we protect sensitive user data and follow the laws?
> 
> **The main idea: reduce what we are responsible for.** I would not store or even touch card data. With a hosted checkout or tokenization from a provider like Stripe or PayPal, the card goes directly to the provider, and we store only a token and the payment status. This reduces our PCI DSS scope to a minimum.
> 
> **How I would build it, with the patterns from DrupalJira.**
> 
> - **Payment as a state machine.** `created`, `pending`, `paid`, `failed`, `refunded`. In Drupal, I would use Workflows, so the allowed transitions are enforced on the server and nobody can mark an order as paid by a direct request, in the same way as nobody could move a task to "Done" without a review.
> - **Webhooks.** The result comes from the provider through a webhook. I verify its signature, process it **idempotently** (by the event ID, because providers deliver at least once) and put the heavy part in a queue with retries.
> - **Reconciliation.** Webhooks can be lost, so a scheduled job compares our payments with the provider's list and fixes the differences.
> - **Security.** HTTPS everywhere, secrets in AWS Secrets Manager and not in the code or config, strict access handlers on payment data, no sensitive data in logs, and an audit trail of status changes.
> 
> If the business forced us to store card data, I would first challenge this requirement, because it is expensive. Then we would need a full PCI DSS process, encryption at rest and in transit, and key management.

> [!tip] Note The standard for payment cards is **PCI DSS**. HIPAA is for health data, so do not mix them.

## Q21 A personalized recommendation system

> [!question] We are building an e-commerce platform. How would you create a personalized "recommended for you" section?
> 
> **Principle: start with the simplest thing that gives value, and measure.**
> 
> 1. **Baseline.** For a new user, show popular products. For a known user, use content-based recommendations: categories and tags of what they viewed or bought. Add "bought together" from order data. This works in days, and it creates the data and the baseline.
> 2. **Architecture.** I never calculate recommendations while the page renders. A background job (Queue or Batch API) prepares them, and the result is stored and cached per user, with a fallback to popular products if it is not ready. This is the same pattern I used for the statistics service in DrupalJira.
> 3. **Better models.** Later I can use collaborative filtering or embeddings with a vector search, or an AI model. But only after the baseline is measured.
> 4. **Measurement.** I define the metrics (click-through rate, conversion, revenue per session) and run an A/B test, so I can prove that the complex solution beats the simple one.
> 5. **Care points.** Cold start for new users and products, privacy (consent and the right to delete data) and not showing the same items again and again.

## Q22 A SaaS database strategy

> [!question] For a SaaS application, what is better: one database for all tenants or a separate database for each tenant?
> 
> There is no universal answer. I decide by isolation requirements, the number and size of tenants, and the operational cost.
> 
> ||Shared database (`tenant_id`)|Database per tenant|
> |---|---|---|
> |Cost|Low|High|
> |Isolation|Logical, a bug can leak data|Strong|
> |Migrations|One|One per tenant|
> |Backup and restore of one customer|Hard|Easy|
> |Noisy neighbor|Possible|Isolated|
> |Fits|Many small tenants|Few large or regulated tenants|
> 
> **My recommendation.** For a new product with ordinary data, start with a shared database. I would make the tenant isolation a **single mechanism** and not a convention: in Drupal, access handlers and query access, and in PostgreSQL, row-level security. This way, a forgotten filter in one query cannot leak data. For customers with strict privacy requirements, such as law firms that must not share data even by mistake, I would use separate databases, or a **hybrid** model, where the application can route a tenant to its own database. The cost I accept is the more complex migrations and monitoring.

> [!tip] Be honest You have not built a multi-tenant system. In DrupalJira, the data of projects was separated by access control in one database. Say it in one sentence and show the reasoning.

## Q23 Users cannot pay: how do you find the problem?

> [!question] Sales are low because users try to pay but something fails. How do you find out what is happening?
> 
> I work from the symptom to the cause, and I start with data and not with guesses.
> 
> 1. **Scope.** When did it start? Does it affect everyone or a group (a country, a browser, a card type)? A start that matches a release points to a change.
> 2. **Funnel.** How many users start a payment, how many reach the provider, how many return and how many finish? The step with a drop shows where to look.
> 3. **Trace one payment.** With a correlation ID in every log line, I follow a payment through the application, the queue and the webhook. I check the logs in CloudWatch and the error monitoring.
> 4. **The provider side.** The provider dashboard and the webhook delivery log. Typical causes are a failed signature check, a timeout, an expired key or a changed API version.
> 5. **Background jobs.** Failed or stuck jobs in the queue and in the dead-letter queue.
> 6. **Reproduce** with a test payment in staging, and carefully in production with my own account.
> 7. **Stabilize first, investigate second.** If a release caused it, I roll back first. For customers, I communicate what is affected and when it will be fixed. I did this during an urgent production bug: I reproduced it, prepared a hotfix, agreed the release with QA and informed the business.
> 
> **After the fix.** An alert on the payment failure rate, a test for this case, and a short post-mortem. The goal is to learn about the next problem from an alert and not from the sales report.

---

# Block 5 Senior-level questions

## Q24 Technical debt

> [!question] How do you work with technical debt?
> 
> I see debt as a loan: sometimes it is a good decision, but it has interest. I do not ask for a "refactoring sprint", because the business does not understand it. I connect the debt to a cost: "this module causes [about a third] of our bugs", or "every change here takes three times longer".
> 
> My practice is to make the debt visible (a label in the tracker and a short description of the cost), to pay it together with the feature that touches this area (the "boy scout rule"), and to reserve a small constant share of each sprint, for example [10–15%]. I also avoid creating new debt silently: if we take a shortcut on purpose, I write it in the ticket and in the code with the reason. In DrupalJira, an example was the denormalized "minutes spent" field. It was a conscious decision, and I added a recalculation command and a consistency test to control its risk.

## Q25 A disagreement

> [!question] Tell me about a disagreement with a colleague or a tech lead and how you solved it.
> 
> A typical case was the choice of the technology for the board. A colleague suggested React with a separate API, and I preferred Drupal AJAX with server-side rendering. [I did not argue by opinion. I wrote down the criteria: maintenance cost, access control and cache, the time to deliver and the need for a second stack. Then we compared the options on these criteria in a short call.] We chose standard Drupal, because cache, access control and rendering worked out of the box, and we did not need a separate API. I wrote the decision in a short ADR, including when we would reconsider it, for example if the board required a much richer interaction. The result was not only a decision but also a shared understanding, so nobody felt that someone "lost".
> 
> My principle is to disagree and then commit. After the decision, I support it fully.

## Q26 Acting as a tech lead

> [!question] Tell me about a time when you took responsibility beyond your role.
> 
> When the tech lead was on vacation, I took over a part of their duties. I ran sprint planning and cleared the code review queue so that pull requests did not stall. I discussed priorities with the product owner. Some requests did not fit into the sprint, so I explained what we could do now, what we should postpone and why, and I did not just say "no".
> 
> When an urgent production bug appeared, I coordinated the work: I reproduced the bug, prepared a hotfix, agreed the release with QA and told the business what would be fixed and when. After the tech lead came back, I wrote a short summary of the decisions I had made, so they knew the context and could change anything they disagreed with. I learned that a lead's main work is not the code, but the communication and the removal of blockers.

## Q27 Mentoring and reviews

> [!question] How do you help less experienced colleagues?
> 
> Mainly through code reviews and pairing. In a review, I explain the reason behind a comment, and I give a link or an example, so the person learns a principle and not only fixes one line. I separate "must fix" from "nice to have", and I praise good solutions, because people repeat what is noticed. For a complex part, I prefer a short pairing session to a long thread of comments. I also write down repeating mistakes as a checklist or an ADR, so the knowledge stays in the team, and not only in my head.

## Q28 Using AI tools

> [!question] What is your attitude toward AI tools in development?
> 
> I use Claude Code and Codex every day, and they make me faster in routine work: boilerplate, tests, refactoring and exploring unfamiliar code. But my rule is that **I am responsible for every line**, regardless of who wrote the first draft. I read the result as I would read a pull request from a junior developer, and I verify it with tests, PHPStan and PHPCS. I give the assistant a clear context and small tasks, and I do not give it decisions about architecture and security without review. I do not paste secrets or private data into a tool. The tests and the static analysis in the CI are what make this safe, so I would not use AI in a project without them.

---

# Answer structure and rules

> [!question] How do I structure an answer to a behavioral question?
> 
> Use **Situation, Decision, Result, Lesson**, in about two minutes. Say what the problem was, what options you considered, why you chose one, how you measured the result and what you changed in the process. A good answer always has a number, a trade-off and a lesson.

> [!question] What if the interviewer asks about something I have not done?
> 
> Say it in one short sentence, then show the closest real experience and your way of thinking. For example: "I have not built a game leaderboard, but in DrupalJira I worked with caching, Redis and aggregated counters, and this is how I would approach it." This is stronger than pretending. A Senior engineer is not the one who knows everything, but the one who reasons well when they do not know.

> [!question] How do I structure an answer to a case task?
> 
> Ask questions about the load, limits and priorities. Say your assumptions. Give the simplest working design. Then explain how it scales, how it fails and what the trade-offs are. At the end, say how you would measure it and how you would roll it out.

---