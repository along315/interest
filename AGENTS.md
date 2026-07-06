# interest

Full-stack demo app: a Vue 2 frontend (`interest-web`) and a Spring Boot backend (`interest-server`).
Frontend and backend are decoupled and communicate over HTTP; the backend also needs MySQL and Redis.

## Cursor Cloud specific instructions

This section captures non-obvious, durable setup/run details discovered while getting the app
running in the Cursor Cloud VM. System tooling (JDK 8, Maven, MySQL, Redis, Node 10 via nvm) and
the seeded MySQL database are provisioned during environment setup and persist in the VM snapshot.
The startup update script only refreshes `interest-web` npm dependencies.

### Services overview

| Service | Dir | Port | Runtime | Notes |
|---|---|---|---|---|
| Backend (Spring Boot) | `interest-server` | 8080 (context path `/interest`) | JDK 8 + Maven | Needs MySQL + Redis |
| Frontend (Vue CLI 3) | `interest-web` | 8088 | Node 10 | Dev server proxies `/interest` → `http://localhost:8080` |
| MySQL | – | 3306 | – | DB `interest`, seeded from `interest-server/src/main/resources/createTable/interest-20190301.sql` |
| Redis | – | 6379 | – | Stores OAuth2 tokens; must be running or backend login fails |

### Backend (interest-server)

- Requires **JDK 8** (`spring-boot 2.1.0` + `spring-security-oauth2` will not run on modern JDKs).
  JDK 8 is installed at `/opt/jdk8`. Always run Maven with `JAVA_HOME=/opt/jdk8` on `PATH`.
- `application.yml` ships with an **empty** datasource username/password (they were filled in
  locally by the original author). Do **not** edit the committed config — override at runtime with
  env vars instead:
  - `SPRING_DATASOURCE_USERNAME=interest`
  - `SPRING_DATASOURCE_PASSWORD=interest`
  (a MySQL user `interest`/`interest` with access to the `interest` DB is created during setup).
- `application.yml` hardcodes Windows-style paths (`D:/interest/file/...`) for logs and image
  storage. On Linux these resolve as **relative** paths, so start the backend from the
  `interest-server` directory (a `D:/interest/file/{log,image,tmp}` tree is created there). This is
  only relevant for logging and image uploads; core browsing/login works regardless.
- Run (dev): from `interest-server`, `JAVA_HOME=/opt/jdk8 SPRING_DATASOURCE_USERNAME=interest SPRING_DATASOURCE_PASSWORD=interest mvn -DskipTests spring-boot:run`
- Tests: `JAVA_HOME=/opt/jdk8 SPRING_DATASOURCE_USERNAME=interest SPRING_DATASOURCE_PASSWORD=interest mvn test`
  (these are integration-style tests that hit MySQL/Redis and even fetch remote images; they mutate
  the DB — that's expected).

### Frontend (interest-web)

- Requires **Node 10** (`node-sass@4.9` has no prebuilt binary for newer Node, and the base VM's
  default `node` is v22). Select it before any npm command: `nvm use 10` (installed via nvm).
- Two dependency fixes are needed and are re-applied by the update script (the committed
  `package-lock.json` is internally inconsistent — do **not** hand-edit it):
  - `vue-template-compiler` must match `vue@2.6.10` (lockfile pins `2.7.16`, causing a
    "Vue packages version mismatch" build error).
  - `regenerator-runtime` is required by `@babel/polyfill` but missing from the resolved tree.
  Both are installed with `npm install --no-save` so committed files stay untouched.
- The app loads `vue`/`iview`/`quill`/`vuex`/`axios`/`vue-router` from the **jsdelivr CDN**
  (see `public/index.html` and the `externals` in `vue.config.js`), so the browser needs internet.
- `npm run lint` runs `vue-cli-service lint` **with auto-fix**, which will rewrite source files.
  The repo has ~145 pre-existing lint errors (e.g. undefined `alter` in `user-page.vue`); linting is
  not part of a working build (`lintOnSave: false`). Use `git checkout -- .` if lint mutates sources.
- Run (dev): from `interest-web` with Node 10 active, `npm run serve` (serves on `:8088`).

### App usage / hello-world

- PC login page: `http://localhost:8088/login`. Seeded admin credentials: **admin / admin**.
- Login uses the OAuth2 password grant to `POST /interest/oauth/token` with basic auth
  `client` / `secret`. After login the app redirects to `/page/home`.
- Admin management console is under `/base` (e.g. `/base/user` lists DB users).
