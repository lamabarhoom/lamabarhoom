![Lama Barhoom — Backend Engineer and Technical Mentor](./github-banner-v3.png)

**Gaza, Palestine** · [LinkedIn](https://www.linkedin.com/in/lamabarhoom/)

I’m Lama. I learned Kotlin as a mentee at ByteBloom Academy. Today, I write backend code for the platform the academy uses, and I mentor developers going through the same program.

That gives me two ways to think about a feature. As a mentor, I want to recognize a student’s progress and explain what they did well. As an engineer, I have to decide what should happen if a mentor awards the same badge twice or runs out of points halfway through the week.

I’m also in my final year of **Smart Systems and Computer Engineering at Al-Aqsa University**. Backend engineering is where I’ve chosen to specialize. Over time, I want to grow into a software architect who can explain the trade-offs behind a design and help a team carry those decisions into code.

## How I got here

**Learning with The Kernels** · October 2025

I trained with [The Kernels](https://github.com/ByteBloom-The-Kernels-Team/ByteBloom_Academy). Four of us built a Kotlin application to track attendance and performance. I worked on the path from a row in a CSV file to the report a mentor sees.

How do you check a performance report when the repository fails? I [built tests with a fake repository](https://github.com/ByteBloom-The-Kernels-Team/ByteBloom_Academy/pull/175) so the same test setup could supply submissions or simulate a failure. That let me test the reporting logic independently of the files.

**Building for ByteBloom** · April 2026

ByteBloom recognized me as one of three distinguished trainees that April. I then joined the development team. I now work on the academy’s production gamification and engagement service using **Kotlin, Ktor, Koin, and Supabase**. My contributions include mentor feedback, duplicate badge checks, weekly point budgets, and how the API reports errors.

The question I keep coming back to is where a rule belongs. A mentor’s weekly limit is a good example. I want that rule to be easy to find and test, even if the way a request reaches the service changes.

**Becoming a technical mentor** · June 2026

When I review a pull request, I want the developer to leave with a reason they can apply to the next one. If a class has too many responsibilities, one useful place to start is asking which parts would change if we replaced the database.

## Wathiqati · My graduation project

**Academic credential verification · Team project in development**

Imagine a university issues a corrected diploma. Someone still has a copy of the original. When an employer checks the old copy, what should they see?

That question is central to **Wathiqati**. Our team is building a way to check the current status of a credential against a blockchain registry. My focus is the application and domain logic behind issuing, verifying, and revoking credentials.

I implemented certificate registration and public status lookups in Solidity. I also wrote tests that follow a credential through multiple reissues and check what happens to each earlier record. One rule those tests protect is that a revoked certificate’s identifier can’t be reused.

I set up a GitHub Actions workflow to deploy the registry to the **Sepolia test network**. The project is still in development, and the team repository is private.

## Code you can explore

### [LogiRoute · CyberHive](https://github.com/Cyber-Hive-Team/CyberHive)

While mentoring this Kotlin Multiplatform logistics team, I [added Konsist tests](https://github.com/Cyber-Hive-Team/CyberHive/pull/204) so a pull request can catch a framework dependency entering the domain layer. I also [built adaptive grids and warning dashboards](https://github.com/Cyber-Hive-Team/CyberHive/pull/232).

### [ByteBloom Ecosystem · The Kernels](https://github.com/ByteBloom-The-Kernels-Team/ByteBloom_Academy)

I [moved CSV operations to coroutines](https://github.com/ByteBloom-The-Kernels-Team/ByteBloom_Academy/pull/202), then [extracted shared error handling and context switching](https://github.com/ByteBloom-The-Kernels-Team/ByteBloom_Academy/pull/205) so each data source could focus on reading its own records.


## What I’m learning next

I’m learning what happens on either side of a backend API.

- **On the infrastructure side**, my [Kubernetes labs with MLOps MENA](https://github.com/lamabarhoom/Kubernetes-Course-Tasks) cover deploying FastAPI and MySQL with Helm, configuring health probes, and managing rollouts with Argo CD.
- **On the client side**, I’m building Flutter apps at Avatar. Working on authentication, offline storage, and local notifications gives me a better sense of what a mobile developer needs from an API.

I’m interested in remote backend engineering opportunities and conversations about Kotlin, software design, and mentoring. [Let’s connect on LinkedIn](https://www.linkedin.com/in/lamabarhoom/).
