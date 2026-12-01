---
custom-width: 80
---

## Contents

- [[#Block 1 About you and behavioral questions]]
- [[#Block 2 Engineering practices]]
- [[#Block 3 Architecture and databases]]
- [[#Block 4 Case tasks]]
- [[#How to answer when there is no direct experience]]

---

# Block 1 About you and behavioral questions

## Q1 Introduce yourself and your background

> [!question] Tell me about yourself, your background and your recent projects.
> 
> I'm Evgeniy, a Software Engineer with 5 years of hands-on experience. I started working during my studies at the University of Warsaw, where I earned a bachelor's degree in computer science. My main backend stack is PHP and Drupal, which I have been working with for several years. On the frontend and in Node.js I use TypeScript, React, Next.js and Express.
> 
> My main domains are project management, workflow automation, analytics, AI and real-time polling. My latest projects are DrupalJira, an internal Jira-like system on Drupal 11 and PHP 8.4, and Live Voting App, a polling application with real-time results. I can take a feature from the database schema to the user interface, and I have also acted as a tech lead while the lead was on vacation.

## Q2 A challenging situation

> [!question] Tell me about a complex situation you faced and how you solved it.
> 
> On DrupalJira, the Kanban board became slow. It rendered 50 cards, and for every card the assignee, the status and the attachments were loaded separately, so one page produced hundreds of database queries. This is the classic N+1 problem.
> 
> Finding it was the hard part, because the code looked fine. I found it with Webprofiler and Devel, which show the query counter. To fix it, I used EntityQuery to get the IDs and then `loadMultiple()` to load the entities in one batch, and I preloaded related entities such as users in bulk. I also used Views with relationships instead of loops and cached the result with cache tags.
> 
> After this, we had dozens of queries instead of hundreds (use your own numbers if you measured them). The lesson is that you never put a query inside a loop, and that you should measure before you optimize.

## Q3 A time you failed

> [!question] Tell me about a time when something you built did not work as you wanted.
> 
> In Live Voting App, I implemented duplicate vote protection, and it looked correct. During a load test, two simultaneous requests from the same session sometimes both passed the check "has not voted yet", and the vote was stored twice. A check in the application code does not protect against a race condition.
> 
> I moved the guarantee into the database. I added a unique index on `(poll_id, session_id)` and handled the uniqueness violation as "already voted". I also counted votes inside a transaction. The lesson is that invariants must be enforced by the database and not only by the application, and that load tests find problems that code review does not.

> [!tip] Another failure story 
> The interviewer in the transcript asked about an estimation failure. If you are asked about a time management or planning mistake, use a real case of yours. A good structure is: what I promised, what really happened, what I changed (for example, estimating with a buffer and splitting a task into smaller tickets).

## Q4 How you stay up to date

> [!question] How do you follow news about frameworks and packages?
> 
> I follow the release notes and change records of the tools I use every day, such as Drupal, Symfony and PHP, and the news of the React and Node.js ecosystem. I also try new tools on small side tasks before I bring them into a project. For example, I actively use AI coding assistants like Claude Code and Codex, and I always verify the results with tests and static analysis. For me, a new tool is useful only when I can prove with tests that it does not lower quality.

> [!tip] Adjust it This answer is not from your project files. Replace the sources with the ones you really use (newsletters, YouTube, Drupal Slack, and so on).

---

# Block 2 Engineering practices

## Q5 Testing experience

> [!question] Before we ship to staging or production, we need to pass tests. What is your experience with testing?
> 
> I use several levels of tests, and I write them together with the feature.
> 
> - **Unit tests** for services, with PHPUnit on the backend and Vitest on the frontend.
> - **Kernel tests** for Drupal entities and their rules.
> - **API and integration tests** with Supertest in the Express project, and React Testing Library with MSW mocks on the frontend.
> - **End-to-end tests** with Playwright for user scenarios, for example moving several cards on the Kanban board.
> - **Static analysis and code style** with PHPStan and PHPCS, so we catch errors before review.
> 
> All of this runs in GitHub Actions on every pull request. We also had a QA engineer who tested on staging. I discussed the test scenarios with QA before the work started, and I automated the critical ones. I prefer automated tests, because manual testing makes the team depend on a person and does not scale.

## Q6 Mocks and coverage

> [!question] Why do you mock something in a test?
> 
> I mock a dependency to isolate the code that I test and to make the test fast and stable. A test should not depend on the network, on email delivery or on a third-party service. In the Live Voting App, the frontend worked with MSW mocks based on the agreed Zod contract, so my colleague did not wait for my endpoints. I also use test data to check invalid input. For example, if a function validates data, I send incorrect values and make sure the validation rejects them.

> [!question] What level of code coverage is adequate?
> 
> I do not chase 100%, because it costs too much time and can give a false feeling of safety. A good target is around 80%, and the most critical logic must be covered first. In DrupalJira, these are the workflow transitions, the `time_log` calculations and access rules. In Live Voting App, it is the duplicate vote protection. A high percentage with weak tests is worse than a lower percentage with tests that check real behavior.

## Q7 Design patterns

> [!question] What design patterns do you know and use?
> 
> The one I use most is **MVC**, where the controller handles the request, the model works with data and the view renders the result. In both of my projects I also split the code into layers, so business logic lives in services and not in controllers.
> 
> Other patterns I use regularly:
> 
> - **Dependency injection**, which is the foundation of Drupal services and Symfony.
> - **Observer**, in the form of event subscribers.
> - **Plugin architecture**, which is similar to Strategy, for pluggable logic without changing core.
> - **Data access layer** with entity storage and Prisma.
> 
> The practical benefit is that I can replace a controller, for example to add a JSON:API endpoint, and the service stays the same.

## Q8 Documenting an API

> [!question] What is your process for documenting an API?
> 
> I use the code and the contract as the main documentation. In Live Voting App, the API contract is described in Zod schemas that are shared between the frontend and the backend, so it cannot become outdated. In the PHP code, I write docblocks for public methods and services. For decisions I write a short note in the README or in an ADR, which explains why we chose something, for example WebSocket or SSE. A new developer reads the contract and the ADR, and that is usually enough to start.

## Q9 Code quality in a team

> [!question] How do you make sure everyone in a team writes code with the same quality and follows the standards?
> 
> I rely on automation first and on people second.
> 
> 1. Everyone works through Git, with a branch per task and small pull requests, so reviews are fast.
> 2. The standards are checked by tools, so nobody argues about style. On PHP we use PHPCS, PHPStan and GrumPHP, and on JavaScript we use ESLint, Prettier and Husky pre-commit hooks.
> 3. The CI runs all the checks and tests on every pull request, and a merge is not possible if they fail.
> 4. Every pull request needs a review by at least one colleague. When I was an acting tech lead, I cleared the review queue so that pull requests did not stall.
> 5. Debatable architecture decisions are discussed in a short call and written down in the README or in an ADR.

## Q10 Deployment process

> [!question] What is your process for deploying an application?
> 
> In DrupalJira, we worked locally in DDEV, and the Drupal configuration was stored in Git. On every pull request, GitHub Actions ran PHPCS, PHPStan, PHPUnit and Playwright. After a merge to main, the CI built a Docker image (PHP-FPM and Nginx, tagged with the commit SHA) and pushed it to ECR using OIDC, so we had no static keys.
> 
> The release had two steps. First, a one-off `drush deploy` task ran (updatedb, config:import, cache:rebuild). Then we updated the ECS Fargate service. Staging was deployed automatically, and production needed a manual approval. Production had an RDS snapshot before the migrations. If the new tasks failed the health check, the circuit breaker rolled the release back automatically.
> 
> I wrote and maintained the Dockerfile and the GitHub Actions workflows, and I created the AWS resources together with a DevOps engineer or the tech lead.

---

# Block 3 Architecture and databases

## Q11 Monolith, microservices and serverless

> [!question] What is the difference between monolithic, serverless and microservices architecture?
> 
> A **monolith** is one deployable application. It is simple to develop, test and deploy, and a well-layered monolith is often the best start. DrupalJira is a good example. It is one application, but it is split into layers and services inside.
> 
> **Microservices** are small independent services, each with its own deployment and often its own data. They help when teams or parts of the system need to scale and release independently, but they add complexity: network calls, distributed data and monitoring.
> 
> **Serverless** means we write a function and the cloud runs it, so we do not manage servers or the operating system. It is good for spiky and event-driven workloads, but it has limits such as cold starts and execution time.
> 
> My approach is to start with a simple monolith and to use managed services, such as RDS, ElastiCache and S3, instead of running them myself. Then I split out a part only when there is a real reason.

## Q12 Polymorphic relations

> [!question] Do you know what a polymorphic relation is in an ORM (for example in Laravel Eloquent)?
> 
> My main framework is Drupal and not Laravel, so I will explain the idea. A polymorphic relation is when one record can point to records of different types. It is stored as a pair: the type of the target and its ID. A typical example is a comment that can belong to a post or to a video.
> 
> In Drupal, a similar idea is a reference to an entity where the target entity type is stored together with the ID. In my projects, I mostly used normal entity references, for example `time_log` references a task and a user. I would use the polymorphic approach when the same data, such as comments or attachments, must be attached to several entity types.

> [!tip] Note from the transcript The candidate in the transcript answered this question with PHP multiple inheritance, which is not related to the topic. If you do not know a term, it is better to say it honestly and explain the closest idea you know.

---

# Block 4 Case tasks

## Q13 Migrating a legacy PHP 5.6 application to a modern framework

> [!question] We need to migrate a legacy pure PHP 5.6 application to a modern framework such as Laravel 10 with PHP 8. How do we start?
> 
> I would not rewrite everything at once. My plan is this:
> 
> 1. **Analysis.** I check the code, the database and the integrations, and I find the most critical features.
> 2. **Safety net.** Before changes, I add tests for the critical behavior and run PHPStan, so I can see what breaks.
> 3. **New structure.** I create the new application with a proper database schema, using the framework migrations.
> 4. **Data migration.** I write import scripts. I have experience with this, because in DrupalJira I imported legacy tasks from CSV files with the Migrate API.
> 5. **Gradual move.** I move the application feature by feature, so the old and the new part work together, and I keep the migration scripts up to date while the old system is still developed.
> 6. **Cutover.** I run the final data migration, test on staging, and keep a rollback plan.
> 
> The main idea is that the migration is a project of small safe steps and not a big bang.

## Q14 A request that takes two minutes

> [!question] An API compresses a video. The request takes exactly two minutes and we cannot make it faster. How do you improve the user experience on the backend?
> 
> I would stop doing the work inside the HTTP request and make it asynchronous.
> 
> - The API validates the request, saves a job with the status `pending` and immediately returns `202 Accepted` with a job ID.
> - A background worker takes the job from a queue and calls the external compression service. In Drupal this is the Queue API, and in Node.js it can be a queue on Redis.
> - The client learns about the result in one of several ways: it polls a status endpoint, or the server pushes the update through WebSocket, as I did for live results in Live Voting App, or sends a push notification or email with the link.
> 
> I also make the job idempotent and add retries with a limit, so a failure of the external service does not lose the video. This way the user can continue to use the app, and the web server is not blocked for two minutes.

## Q15 Diagnosing a performance problem

> [!question] The application is a success, many new users arrived and it became slow. How do you find the bottleneck?
> 
> First I measure and do not guess. I look at the metrics (CPU, memory, latency, error rate) and find which endpoints are slow. Then I go deeper:
> 
> - **Application.** I use profiling tools, such as Webprofiler and Devel in Drupal, to find slow code and a growing number of queries (N+1).
> - **Database.** I check the slow query log and `EXPLAIN`, and I add an index only for a real query.
> - **Caching.** I use render cache with cache tags and Redis, and I invalidate only when the data changes.
> - **Heavy work.** I move it to a queue (Queue and Batch API), so no request is blocked.
> - **Scaling.** Because the containers are stateless, with sessions and cache in Redis and files in S3, I can add instances behind a load balancer.
> 
> Finally, I repeat the measurement to check that the change really helped, and I use a load test to find the next limit.

## Q16 Monitoring in production

> [!question] The application is in production and we are working on new features. How do you know that everything works?
> 
> I set up monitoring and alerts, so the system tells us about a problem before a user does. On AWS, we had logs in CloudWatch and alerts on the important metrics: CPU, memory, errors and failed health checks. ECS restarted unhealthy containers, and the circuit breaker rolled back a bad release. We also had error monitoring and a health check endpoint. For the data, we had backups and we tested the restore. The alerts must be useful, so I tune them to avoid noise. If everything sends an alert, nobody reads them.

## Q17 A leaderboard for one million active players

> [!question] We need a top 10 leaderboard for a game with one million active users who create new records all the time. What is your strategy?
> 
> I would not calculate the top 10 from the whole table on every request. I would keep the ranking in **Redis sorted sets**, where adding a score and reading the top 10 are fast operations. The main database stays the source of truth, and it can be restored from there.
> 
> To reduce the load:
> 
> - Most scores will not enter the top 10, so I first compare a new score with the current tenth place and write to the ranking only if it is higher.
> - I cache the top 10 for a short time, for example one second, so thousands of readers do not hit Redis or the database.
> - I push changes to clients over WebSocket in batches with a small interval, and not for every score. I used the same throttling idea for live results in Live Voting App, together with aggregated counters instead of `COUNT(*)`.

> [!tip] Be honest You have not built a game leaderboard, but the live results of Live Voting App are a close example of the same problem: many writes, fast reads and real-time updates.

## Q18 Real-time chat

> [!question] We need to create a real-time text chat between players in an online game. What is necessary?
> 
> HTTP is stateless and the server cannot send data by itself, so I would use **WebSocket**. In Live Voting App, I implemented live results over WebSocket, and the main pieces are the same.
> 
> - A WebSocket server, for example in Node.js, with rooms or channels for each chat.
> - Authentication when the connection is opened, validation of every message, and rate limiting against spam.
> - To scale to several instances, a shared broker such as **Redis pub/sub**, so a message reaches the clients that are connected to other instances.
> - Automatic reconnect on the client.
> - If we need history, a queue and a database to store messages asynchronously, so storage does not slow the chat down. If we do not need history, we can skip it.
> 
> For one-direction updates, SSE is a simpler option, and I discussed this choice (WebSocket or SSE) with my colleague on the voting project. For a chat, where messages go in both directions, WebSocket is the better fit.

## Q19 A secure payment system

> [!question] We need to add a payment gateway. How do we protect sensitive user data and follow the laws?
> 
> The safest way is not to touch card data at all. I would use a payment provider such as Stripe or PayPal, with a hosted checkout page or tokenization. The card number goes directly to the provider, and our system only stores a token and the payment status. Then our scope of compliance (PCI DSS) is much smaller.
> 
> On our side:
> 
> - The provider notifies us about the result through a **webhook**. I verify the signature of the webhook and process it idempotently, so a repeated event does not charge or activate twice.
> - Everything works over HTTPS, and secrets are stored in a secret manager, for example AWS Secrets Manager, and not in the code.
> - I never write sensitive data to logs.
> - I apply the same security basics as in Live Voting App: Helmet, secure cookies with `HttpOnly`, `Secure` and `SameSite`, CORS, rate limiting and unified validation.
> 
> If we had to store card data ourselves, which I would avoid, we would need to follow PCI DSS, encrypt the data at rest and in transit, and store as little as possible.

> [!tip] Note from the transcript The candidate in the transcript mentioned HIPAA for card data. HIPAA is for health data. The standard for payment cards is PCI DSS, and it is better to name the right one.

## Q20 A personalized recommendation system

> [!question] We are building an e-commerce platform. How would you create a personalized "recommended for you" section?
> 
> I would start simple and improve step by step.
> 
> 1. **Simple version.** Products have categories and tags, and we recommend products that are similar to what the user viewed or bought, and what other users often bought together. If we do not have data about the user, we show popular products.
> 2. **Performance.** I do not calculate recommendations during page rendering. A background job (Queue or Batch API) calculates them, and I store the result in Redis or the database and cache it per user. This is the same approach I used for the statistics service in DrupalJira.
> 3. **Better quality.** Later we can use embeddings or an AI model to find similar products. I have worked on AI projects, but I would measure the result with a metric, such as click rate, and compare it with the simple version before I keep the complex one.

## Q21 A SaaS database strategy

> [!question] For a SaaS application, what is better: one database for all tenants or a separate database for each tenant?
> 
> It depends on the data sensitivity, the number of tenants and the budget.
> 
> - **One shared database with a `tenant_id` column.** It is cheaper and simpler to operate and migrate, and it is good for many small tenants. The risk is data leaks if one query forgets the tenant filter, so I would enforce it in one place, for example in the data access layer or with row-level security in PostgreSQL.
> - **A database for each tenant.** It gives strong isolation, easier backup and restore for a single customer, and a simple way to measure the size of each customer. It costs more and migrations must run on every database.
> 
> For a product that is just starting and has not very sensitive data, I would begin with the shared database. If customers are companies with strict privacy requirements, I would choose separate databases or a hybrid model, where large or sensitive customers get their own database.

> [!tip] Be honest You have not built a multi-tenant system, so say it in one sentence and show the reasoning. In DrupalJira, projects were separated by access control inside one database.

## Q22 Users cannot pay: how do you find the problem?

> [!question] Sales are low because users try to pay but something fails. How do you find out what is happening?
> 
> I would go from facts to causes.
> 
> 1. **Measure.** I look at the payment funnel: how many users start a payment, how many reach the provider and how many finish. This shows the step where we lose them.
> 2. **Logs and errors.** I check the application logs and the error monitoring for the payment flow. A request ID in each log line helps to follow one payment from the beginning to the end.
> 3. **The provider side.** I check the provider dashboard and the webhook delivery log. A common cause is a failed or rejected webhook, for example because of a wrong signature check or a timeout.
> 4. **Reproduce.** I make a test payment in staging and in production with my own account, and I check different cases: cards, countries and browsers.
> 5. **Recent changes.** I check whether the problem started after a release, and if yes, I roll back first and investigate after that.
> 
> After the fix, I add an alert on the payment failure rate and a test for this case, so we learn about the next problem from the alert and not from the lack of sales.

---

# How to answer when there is no direct experience

> [!question] What if the interviewer asks about something you have not done?
> 
> I say it in one short sentence, and then I show the closest experience and the way I would think. For example: "I have not built a game leaderboard, but in Live Voting App I solved a similar problem of many writes and real-time updates, and this is how I would approach it." This is more convincing than pretending, and it is better than answering a different question, as the candidate in the transcript did with polymorphic relations and HIPAA.

> [!question] How do you structure an answer to a case task?
> 
> I use this order: clarify the requirements and limits, give the simplest working solution, then explain how it scales and what the risks are, and finally name the trade-offs. If I can, I connect it to a real example from DrupalJira or Live Voting App.

---