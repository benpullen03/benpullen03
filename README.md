# Ben Pullen

Final-year Computer Science student at Liverpool Hope University (graduating June 2026), specialising in machine learning. I build production-shaped applications across the stack — Android, backend services, ML pipelines, and performance-engineered front-end — and care most about the architectural decisions that come *before* the code: layering, data flow, where the boundaries are, what's tested and what isn't.

Currently open to graduate **software engineering** and **ML engineering** roles in the UK.

## About

This GitHub account is new — my earlier projects lived on an account tied to my university email that I no longer use. The repositories below are the rebuild: fresh history, intentional scope, with READMEs that try to be honest about both what works and what doesn't. They were originally academic projects; they have been re-presented as engineering artefacts.

My academic specialism is machine learning, with a focus on its application to medicine — my final-year dissertation is in this space, and a paper from earlier ML-in-medicine work is under peer review. I read the [Refactoring](https://martinfowler.com/books/refactoring.html), [Clean Architecture](https://www.amazon.co.uk/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164), and [DDIA](https://www.amazon.co.uk/Designing-Data-Intensive-Applications-Reliable-Maintainable/dp/1449373321) school of software-design writing and try to bring that discipline to whatever I'm building.

## Featured projects

The four public-facing portfolio repositories are currently private during a polish pass. Links resolve to 404 until I flip them. **If you're a recruiter or hiring manager, please ask and I'll grant read access immediately** — `benpullen07@gmail.com`.

### healthguard — final-year dissertation
*Private — available on request* · [github.com/benpullen03/healthguard](https://github.com/benpullen03/healthguard)

Offline-first Android health app talking to a FastAPI microservice that serves *two* tuned scikit-learn risk classifiers — coronary heart disease (UCI Cleveland) and type-2 diabetes (Pima Indians) — behind a single `ModelService` and a shared, condition-aware safety/explanation layer. **114 backend tests**, Dockerised, with a cross-dataset comparative evaluation as a first-class output. Kotlin · Jetpack Compose · Hilt · Room · WorkManager · FastAPI · scikit-learn · Docker. This is also the paper that is currently under review for publishing.

### sim-engine — multi-agent simulation engine
*Private — available on request* · [github.com/benpullen03/sim-engine](https://github.com/benpullen03/sim-engine)

Browser-based engine running thousands of autonomous agents in real time, with a uniform spatial-hashing grid for neighbour queries (intrusive linked lists over `Int32Array` head/next, no per-step allocations), a fixed-timestep integrator with a frame-time accumulator, and a binary WebSocket multiplayer protocol with keyframes + delta frames + `bufferedAmount`-based backpressure. Vanilla JavaScript · HTML5 Canvas · D3.js · Web Workers · Node `ws`.

### ai-robot-navigation — comparative RL / classical / ML study
*Private — available on request* · [github.com/benpullen03/ai-robot-navigation](https://github.com/benpullen03/ai-robot-navigation)

Five families of approach run through one shared GridWorld harness — tabular Q-Learning and SARSA (with curriculum and state-abstraction variants), classical baselines (A*, greedy Manhattan, random), supervised k-NN over episode features, and unsupervised k-Means + PCA + t-SNE for trajectory analysis. The evaluation isn't anecdotal — every method writes into the same `outputs/data/` and `outputs/plots/` directories, so the comparison is a CSV join. Python · NumPy · scikit-learn · matplotlib · NetLogo bridge.

### careconnect — Clean Architecture Android app
*Private — available on request* · [github.com/benpullen03/careconnect](https://github.com/benpullen03/careconnect)

Single Android app with role-gated UI for two distinct actors, designed around intermittent connectivity and GDPR Article 9 obligations. Offline-first with a row-level `syncStatus` column, `SyncWorker` with per-queue exception isolation, `EncryptedSharedPreferences`-backed bearer token, accessibility-first typography (16/18 sp defaults, high-contrast palette, grouped TalkBack semantics), and backup-rules excluding the database from cloud sync. Kotlin · Jetpack Compose · Hilt · Room · WorkManager · Retrofit · DataStore.

### PipeIsoClean — private commercial work
*Private — closed source*

A commercial AutoCAD Plant 3D plugin. Skills exercised: **C# / .NET Framework 4.8**, AutoCAD .NET API, MEP CAD-domain modelling, ObjectARX/`AcDbDatabase` work, post-processing of fabricator-targeted DWG drawings, packaging & deployment of plugins to a Windows desktop runtime. Product details are confidential.

## Skills

**Languages.** Kotlin, Python, JavaScript (ES2020+), C# (.NET 4.8 + .NET 8), C++, Java; SQL.

**Frameworks & libraries.** Jetpack Compose, Hilt, Room, WorkManager, Retrofit, DataStore (Android); FastAPI, Pydantic v2, scikit-learn, pandas, NumPy, matplotlib, pytest (Python); React fundamentals; AutoCAD .NET API.

**Architecture & patterns.** Clean Architecture / layered (UI → Domain → Data); MVVM; offline-first with sync-status state machines; dependency injection (Hilt, manual); repository pattern; pluggable strategies via small interfaces (e.g. `AIEngine`, `ConnectivityObserver`).

**Tools & infra.** Git, GitHub Actions (familiar with), Docker / docker-compose, Gradle (Kotlin DSL), Android Studio, Visual Studio, IntelliJ; basic Linux shell.

**ML — applied.** Tabular pipelines (`Pipeline` + `GridSearchCV`), supervised classification, tabular RL (Q-Learning, SARSA, curriculum, state abstraction), unsupervised analysis (k-Means, PCA, t-SNE), classical planning baselines (A*).

I'm honest about the gaps too: I haven't shipped to production at scale, I don't have hands-on cloud experience beyond Docker on a laptop, and I haven't done deep-learning model training at meaningful size. Those are the things I want to learn on the job.

## Currently learning

- Production-grade ML serving (model versioning, drift, observability) — the dissertation backend is the first cut, the next pass is the mature one.
- Cloud fundamentals (AWS / GCP) at the level a junior backend engineer would actually use.
- Deeper Kotlin coroutines / `Flow` patterns beyond what the apps above already exercise.

## Contact

- **Email:** benpullen07@gmail.com
- **GitHub:** [benpullen03](https://github.com/benpullen03)
