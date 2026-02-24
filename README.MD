# CircuitVerse Project Structure Guide

> A map of what every key folder and file does, organized top-down.

---

## Root Directory Overview

```
CircuitVerse/
├── app/                    # 🏗️  Rails application (backend + legacy frontend)
├── simulator/              # ⚡ Circuit simulator engine (JavaScript)
├── cv-frontend-vue/        # 🖥️  New Vue.js frontend (replacing ERB views)
├── config/                 # ⚙️  Rails configuration
├── db/                     # 🗄️  Database migrations & schema
├── spec/                   # 🧪 RSpec test suite
├── docs/                   # 📖 Documentation
├── public/                 # 📁 Static files served directly
├── lib/                    # 📚 Custom libraries & Rake tasks
├── bin/                    # 🔧 Rails executables (rails, rake, etc.)
├── vendor/                 # 📦 Third-party vendored code
└── .github/                # 🤖 GitHub Actions CI/CD workflows
```

### Root Config Files

| File                                | Purpose                                                         |
| ----------------------------------- | --------------------------------------------------------------- |
| `Gemfile` / `Gemfile.lock`          | Ruby dependencies (Rails, Devise, Pundit, Redis, Sidekiq, etc.) |
| `package.json` / `yarn.lock`        | JavaScript dependencies (simulator + frontend JS)               |
| `Dockerfile` / `docker-compose.yml` | Docker development environment                                  |
| `Procfile.dev`                      | Foreman process definitions (Rails server + esbuild watcher)    |
| `esbuild.config.js`                 | JavaScript bundler config (bundles `simulator/src/`)            |
| `jest.config.js`                    | JavaScript test runner config                                   |
| `.rubocop.yml`                      | Ruby linter rules                                               |
| `.eslintrc.json`                    | JavaScript linter rules                                         |
| `config.ru`                         | Rack app entry point                                            |
| `SETUP.md`                          | Developer setup instructions                                    |
| `CONTRIBUTING.md`                   | Contribution guidelines                                         |

---

## `app/` — Rails Application

### `app/models/` — Data Layer

| File                               | What It Does                                                                                              |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `user.rb`                          | User accounts — Devise auth, profile, associations with projects/groups/stars                             |
| `project.rb`                       | Circuit projects — belongs to author, has collaborators, tags, stars, access control (`Public`/`Private`) |
| `project_datum.rb`                 | Stores the **circuit JSON data** blob for a project (`belongs_to :project`)                               |
| `collaboration.rb`                 | Join table linking users to projects they can edit                                                        |
| `group.rb`                         | Classroom groups (mentor + students)                                                                      |
| `group_member.rb`                  | User membership in groups (with `mentor` boolean)                                                         |
| `assignment.rb`                    | Homework assignments within groups                                                                        |
| `submission.rb`                    | Student assignment submissions                                                                            |
| `grade.rb`                         | Grades for submissions                                                                                    |
| `star.rb`                          | Project starring/favoriting                                                                               |
| `tag.rb` / `tagging.rb`            | Project tags (many-to-many)                                                                               |
| `featured_circuit.rb`              | Admin-curated featured circuits                                                                           |
| `contest.rb` / `contest_winner.rb` | Circuit design contests                                                                                   |
| `announcement.rb`                  | Site-wide announcements                                                                                   |
| `custom_mail.rb`                   | Admin-sent emails                                                                                         |
| `push_subscription.rb`             | Web push notification subscriptions                                                                       |
| `pending_invitation.rb`            | Group invitations not yet accepted                                                                        |
| `report.rb`                        | User-submitted content reports                                                                            |
| `user_ban.rb`                      | User ban records (moderation)                                                                             |

### `app/controllers/` — Request Handling

| File                              | What It Does                                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `simulator_controller.rb`         | **Most important for the simulator** — `show`, `create`, `update`, `get_data`, `edit` actions for circuit projects |
| `projects_controller.rb`          | CRUD for projects (list, show, edit, destroy, fork)                                                                |
| `collaborations_controller.rb`    | Add/remove collaborators on projects                                                                               |
| `groups_controller.rb`            | CRUD for classroom groups                                                                                          |
| `group_members_controller.rb`     | Add/remove/promote group members                                                                                   |
| `assignments_controller.rb`       | CRUD for assignments                                                                                               |
| `grades_controller.rb`            | Grade assignment submissions                                                                                       |
| `explore_controller.rb`           | Browse/discover public circuits                                                                                    |
| `stars_controller.rb`             | Star/unstar projects                                                                                               |
| `tags_controller.rb`              | Tag management                                                                                                     |
| `about_controller.rb`             | Static about/team pages                                                                                            |
| `search_controller.rb`            | Global search                                                                                                      |
| `featured_circuits_controller.rb` | Admin: feature/unfeature circuits                                                                                  |
| `lti_controller.rb`               | LMS (Learning Management System) integration via LTI protocol                                                      |
| `reports_controller.rb`           | Content reporting                                                                                                  |
| `users/`                          | Devise authentication controllers (sessions, registrations, passwords, OAuth)                                      |
| `admin/`                          | Admin panel controllers                                                                                            |
| `api/v1/`                         | REST API controllers (projects, users, groups, assignments, etc.)                                                  |
| `avo/`                            | Avo admin dashboard resource controllers                                                                           |

### `app/policies/` — Authorization (Pundit)

| File                     | What It Does                                                                                             |
| ------------------------ | -------------------------------------------------------------------------------------------------------- |
| `project_policy.rb`      | **Key file** — `edit_access?`, `view_access?`, `check_edit_access?` determine who can edit/view circuits |
| `group_policy.rb`        | Who can manage groups                                                                                    |
| `assignment_policy.rb`   | Who can create/grade assignments                                                                         |
| `group_member_policy.rb` | Who can promote/demote/remove members                                                                    |
| `application_policy.rb`  | Base policy (deny by default)                                                                            |

### `app/views/` — ERB Templates

| Directory      | What It Renders                                                       |
| -------------- | --------------------------------------------------------------------- |
| `simulator/`   | **Simulator pages** — `edit.html.erb` is the main circuit editor view |
| `projects/`    | Project listing, detail, fork pages                                   |
| `groups/`      | Group management pages                                                |
| `users/`       | Profile, settings, sign-in/sign-up (Devise)                           |
| `layouts/`     | Main layout templates (navbar, footer, head)                          |
| `assignments/` | Assignment create/edit/show                                           |
| `explore/`     | Circuit discovery/browse page                                         |
| `shared/`      | Reusable partials                                                     |

### `app/channels/` — ActionCable (WebSockets)

| File                              | What It Does                                         |
| --------------------------------- | ---------------------------------------------------- |
| `application_cable/connection.rb` | Base WebSocket connection (authentication goes here) |
| `application_cable/channel.rb`    | Base channel class                                   |

### Other `app/` Directories

| Directory        | Purpose                                                               |
| ---------------- | --------------------------------------------------------------------- |
| `assets/`        | Stylesheets (SCSS), images, legacy JS                                 |
| `javascript/`    | Modern JS entry points bundled by esbuild                             |
| `jobs/`          | Sidekiq background jobs                                               |
| `mailers/`       | Email sending (assignment notifications, group invites, user welcome) |
| `serializers/`   | API response serialization (JSON:API format)                          |
| `services/`      | Service objects (business logic extracted from controllers)           |
| `helpers/`       | View helpers (shared template logic)                                  |
| `decorators/`    | Presenter/decorator pattern objects                                   |
| `components/`    | ViewComponent UI components                                           |
| `uploaders/`     | CarrierWave file upload configs                                       |
| `notifications/` | Noticed notification classes                                          |

---

## `simulator/` — Circuit Simulator Engine

This is the **heart of CircuitVerse** — a pure JavaScript circuit simulator that runs in the browser.

### `simulator/src/` — Core Files

| File                                                 | What It Does                                                                                                                                          |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app.js`                                             | **Entry point** — initializes the simulator, sets up global state, starts the engine                                                                  |
| `engine.js`                                          | **Simulation loop** — `play()` runs event-driven simulation, `scheduleUpdate()` throttles rendering, `renderCanvas()` draws everything                |
| `circuit.js`                                         | **`Scope` class** — represents one circuit tab. Manages all elements, wires, nodes. `newCircuit()`, `switchCircuit()`, `deleteCurrentCircuit()`       |
| `circuitElement.js`                                  | **`CircuitElement` base class** — parent of all gates/components. Handles `x,y` position, `drag()`, `update()`, `saveObject()`, `delete()`, `draw()`  |
| `node.js`                                            | **`Node` class** — connection points on elements. Types: INPUT(0), OUTPUT(1), INTERMEDIATE(2). Handles `connect()`, `disconnect()`, value propagation |
| `wire.js`                                            | **`Wire` class** — connects two `Node`s. Handles drawing, click detection, deletion                                                                   |
| `listeners.js`                                       | **All user input** — mouse click, drag, scroll/zoom, touch events, keyboard shortcuts on the canvas                                                   |
| `ux.js`                                              | **UI interactions** — context menus, property panels, element dialogs, toolbar actions, `deleteSelected()`                                            |
| `simulationArea.js`                                  | **Global state singleton** — mouse position, selection state, zoom, canvas reference, clock state                                                     |
| `combinationalAnalysis.js`                           | **Truth table → circuit synthesis** — dialog UI, `BooleanMinimize`, `drawCombinationalAnalysis()` generates circuits                                  |
| `quinMcCluskey.js`                                   | **Quine-McCluskey algorithm** — Boolean function minimization (prime implicants, essential prime implicants)                                          |
| `canvasApi.js`                                       | **Drawing utilities** — `drawLine()`, `drawCircle()`, `fillText()`, `rect2()`, coordinate transforms                                                  |
| `subcircuit.js`                                      | Subcircuit handling — loading and rendering circuits used inside other circuits                                                                       |
| `layoutMode.js`                                      | Subcircuit layout editor — positioning elements within a subcircuit's visual layout                                                                   |
| `modules.js`                                         | Module registry — dynamic lookup of component classes by name                                                                                         |
| `moduleSetup.js`                                     | Module initialization — registers all component types on startup                                                                                      |
| `embed.js` / `embedListeners.js`                     | Embed mode — read-only circuit viewer for external websites                                                                                           |
| `minimap.js`                                         | Canvas minimap overlay                                                                                                                                |
| `plotArea.js`                                        | Timing diagram / waveform viewer                                                                                                                      |
| `testbench.js` / `testCreator.js`                    | Circuit testing framework — automated test creation and execution                                                                                     |
| `tutorials.js`                                       | In-app tutorial system                                                                                                                                |
| `setup.js`                                           | DOM setup and event binding on page load                                                                                                              |
| `utils.js`                                           | Utility functions (ID generation, parsing, sanitization)                                                                                              |
| `events.js`                                          | Custom event system                                                                                                                                   |
| `eventQueue.js`                                      | Simulation event queue (priority queue for propagation delays)                                                                                        |
| `contention.js`                                      | Bus contention detection (multiple drivers on same wire)                                                                                              |
| `backgroundArea.js`                                  | Canvas background rendering                                                                                                                           |
| `arrayHelpers.js`                                    | Array utility extensions                                                                                                                              |
| `Verilog2CV.js` / `verilog.js` / `VerilogClasses.js` | Verilog-to-circuit conversion                                                                                                                         |
| `canvas2svg.js`                                      | Export canvas as SVG                                                                                                                                  |

### `simulator/src/modules/` — Circuit Components (49 files)

**Logic gates:**
| File | Component |
|------|-----------|
| `AndGate.js` | AND gate (variable inputs) |
| `OrGate.js` | OR gate (variable inputs) |
| `NotGate.js` | NOT gate / inverter |
| `NandGate.js` | NAND gate |
| `NorGate.js` | NOR gate |
| `XorGate.js` | XOR gate |
| `XnorGate.js` | XNOR gate |
| `Buffer.js` | Buffer |
| `TriState.js` | Tri-state buffer |
| `ControlledInverter.js` | Controlled inverter |

**I/O:**
| File | Component |
|------|-----------|
| `Input.js` | Input pin (user-toggleable) |
| `Output.js` | Output pin (display value) |
| `Button.js` | Push button (momentary) |
| `ConstantVal.js` | Constant value source |
| `Power.js` | Power (VCC) |
| `Ground.js` | Ground (GND) |
| `Stepper.js` | Step input |

**Displays:**
| File | Component |
|------|-----------|
| `DigitalLed.js` | Single LED |
| `VariableLed.js` | Variable brightness LED |
| `RGBLed.js` | RGB LED |
| `RGBLedMatrix.js` | LED matrix display |
| `SquareRGBLed.js` | Square RGB LED |
| `SevenSegDisplay.js` | 7-segment display |
| `SixteenSegDisplay.js` | 16-segment display |
| `HexDisplay.js` | Hexadecimal display |

**Arithmetic & Data:**
| File | Component |
|------|-----------|
| `Adder.js` | Binary adder |
| `ALU.js` | Arithmetic Logic Unit |
| `Multiplexer.js` | MUX |
| `Demultiplexer.js` | DEMUX |
| `Decoder.js` | Decoder |
| `PriorityEncoder.js` | Priority encoder |
| `BitSelector.js` | Bit selector |
| `Splitter.js` | Bus splitter/combiner |
| `MSB.js` / `LSB.js` | Most/Least significant bit detector |
| `TwoComplement.js` | Two's complement |
| `Counter.js` | Binary counter |
| `Random.js` | Random number generator |

**Annotations:**
| File | Component |
|------|-----------|
| `Text.js` | Text label |
| `Rectangle.js` | Rectangle annotation |
| `Arrow.js` | Arrow annotation |
| `ImageAnnotation.js` | Image annotation |
| `Flag.js` | Flag marker |
| `Tunnel.js` | Wire tunnel (named connections) |

### `simulator/src/sequential/` — Sequential Components (12 files)

| File            | Component                    |
| --------------- | ---------------------------- |
| `DflipFlop.js`  | D flip-flop (edge-triggered) |
| `JKflipFlop.js` | JK flip-flop                 |
| `SRflipFlop.js` | SR flip-flop                 |
| `TflipFlop.js`  | T flip-flop                  |
| `Dlatch.js`     | D latch (level-triggered)    |
| `Clock.js`      | Clock signal generator       |
| `RAM.js`        | Random Access Memory         |
| `Rom.js`        | Read-Only Memory             |
| `EEPROM.js`     | Electrically Erasable ROM    |
| `Keyboard.js`   | Keyboard input               |
| `TTY.js`        | TTY terminal output          |
| `verilogRAM.js` | Verilog-compatible RAM       |

### `simulator/src/data/` — Save/Load System

| File               | What It Does                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------- |
| `save.js`          | `generateSaveData()` — serializes entire project to JSON. `save()` — POSTs to server        |
| `load.js`          | `load()` — deserializes JSON → reconstructs all circuits via `loadScope()` + `loadModule()` |
| `project.js`       | Project metadata management (name, ID, access type)                                         |
| `backupCircuit.js` | Auto-backup to undo stack (`scheduleBackup()`)                                              |
| `undo.js`          | Undo — restores previous backup state                                                       |
| `redo.js`          | Redo — restores next backup state                                                           |
| `saveImage.js`     | Export circuit as PNG image                                                                 |

### Other `simulator/src/` Directories

| Directory        | Purpose                                   |
| ---------------- | ----------------------------------------- |
| `css/`           | Simulator stylesheets (55 CSS files)      |
| `hotkey_binder/` | Keyboard shortcut system                  |
| `themer/`        | Color theme management (dark/light modes) |
| `i18n/`          | Internationalization (translation files)  |
| `img/`           | Simulator icons and images                |
| `testbench/`     | Testbench framework modules               |
| `layout/`        | Subcircuit layout helpers                 |
| `file/`          | File import/export utilities              |
| `doc/`           | Internal documentation / diagrams         |

---

## `cv-frontend-vue/` — Vue.js Frontend (In Progress)

This is the **new frontend** being built to eventually replace the ERB views + jQuery UI. It's a separate app with its own `package.json`.

| Path              | Purpose                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------- |
| `src/App.vue`     | Root Vue component                                                                           |
| `src/main.ts`     | Vue app entry point (creates app, mounts plugins)                                            |
| `src/router/`     | Vue Router setup (page routing)                                                              |
| `src/store/`      | Pinia/Vuex stores (state management, 14 files)                                               |
| `src/components/` | Vue components (71 files — navbar, sidebar, dialogs, etc.)                                   |
| `src/pages/`      | Page-level Vue components                                                                    |
| `src/simulator/`  | **Simulator ported to Vue** (225 files — same logic as `simulator/src/` but adapted for Vue) |
| `src/styles/`     | SCSS/CSS files (59 files)                                                                    |
| `src/plugins/`    | Vue plugins (Vuetify, i18n)                                                                  |
| `src/assets/`     | Static assets (icons, images)                                                                |
| `src/locales/`    | Translation files                                                                            |
| `src-tauri/`      | **Tauri desktop app** config (Rust-based, for native desktop builds)                         |
| `vite.config.ts`  | Vite bundler config                                                                          |

---

## `config/` — Rails Configuration

| File                          | What It Does                                                                            |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| `routes.rb`                   | **All URL routes** — maps URLs to controllers (simulators, projects, groups, API, etc.) |
| `database.yml`                | Database connection settings (PostgreSQL)                                               |
| `cable.yml`                   | ActionCable (WebSocket) config — Redis adapter                                          |
| `application.rb`              | Main Rails app config (middleware, generators, etc.)                                    |
| `puma.rb`                     | Puma web server config (threads, workers, ports)                                        |
| `sidekiq.yml`                 | Sidekiq background job config                                                           |
| `storage.yml`                 | Active Storage config (file uploads — local/S3)                                         |
| `secrets.yml`                 | Secret keys (use ENV vars in production)                                                |
| `sitemap.rb`                  | SEO sitemap generator config                                                            |
| `deploy.yml`                  | Deployment config                                                                       |
| `environments/development.rb` | Dev-specific settings (caching, mailer, ActionCable)                                    |
| `environments/production.rb`  | Prod-specific settings                                                                  |
| `environments/test.rb`        | Test-specific settings                                                                  |
| `initializers/`               | Startup scripts (Devise, Pundit, Sidekiq, CORS, etc.)                                   |
| `locales/`                    | I18n translation YAML files (414 locale files!)                                         |

---

## `db/` — Database

| Path               | What It Does                                                                 |
| ------------------ | ---------------------------------------------------------------------------- |
| `schema.rb`        | **Current database schema** — the source of truth for all tables and columns |
| `seeds.rb`         | Seed data for development (sample users, projects)                           |
| `migrate/`         | **109 migration files** — chronological database changes                     |
| `data_migrations/` | Data-only migrations (backfilling, transforming existing records)            |

### Key Tables (from `schema.rb`)

| Table               | Purpose                                                               |
| ------------------- | --------------------------------------------------------------------- |
| `users`             | User accounts (email, password, name, admin flag, provider for OAuth) |
| `projects`          | Circuit projects (name, author_id, access_type, assignment_id)        |
| `project_data`      | **Circuit JSON blob** — `data` column stores the full circuit state   |
| `collaborations`    | User ↔ Project join table (grants edit access)                        |
| `groups`            | Classroom groups (name, mentor_id)                                    |
| `group_members`     | User ↔ Group membership (with mentor boolean)                         |
| `assignments`       | Homework (group_id, deadline, restrictions)                           |
| `submissions`       | Student submissions for assignments                                   |
| `grades`            | Grades on submissions                                                 |
| `stars`             | User ↔ Project favorites                                              |
| `tags` / `taggings` | Project tags                                                          |
| `featured_circuits` | Admin-curated circuits                                                |

---

## `spec/` — Tests (RSpec)

```
spec/
├── controllers/        # Controller tests (request specs)
├── models/             # Model unit tests
├── policies/           # Pundit policy tests
├── requests/           # API request specs
├── system/             # Capybara browser tests
├── helpers/            # Helper tests
├── mailers/            # Mailer tests
├── factories/          # FactoryBot test data factories
├── support/            # Test helpers and shared contexts
├── fixtures/           # Test fixture files
└── rails_helper.rb     # RSpec config
```

---

## `.github/` — CI/CD

| Key Files                  | Purpose                                                        |
| -------------------------- | -------------------------------------------------------------- |
| `workflows/`               | GitHub Actions — CI tests (RSpec, ESLint, RuboCop), deployment |
| `ISSUE_TEMPLATE/`          | Issue templates (bug report, feature request)                  |
| `PULL_REQUEST_TEMPLATE.md` | PR template                                                    |
| `CODEOWNERS`               | Defines code ownership for review routing                      |

---

## Quick Reference: "Where do I find...?"

| I want to...                              | Look at                                                                              |
| ----------------------------------------- | ------------------------------------------------------------------------------------ |
| Understand how circuits are saved/loaded  | `simulator/src/data/save.js` and `load.js`                                           |
| Add a new circuit component               | Create file in `simulator/src/modules/`, register in `moduleSetup.js`                |
| Change how a gate works                   | `simulator/src/modules/[GateName].js` → `resolve()` method                           |
| Modify the simulator UI (menus, panels)   | `simulator/src/ux.js` and `app/views/simulator/edit.html.erb`                        |
| Change who can edit a project             | `app/policies/project_policy.rb` → `check_edit_access?`                              |
| Add a new API endpoint                    | `app/controllers/api/v1/`, then add route in `config/routes.rb`                      |
| Add a new database table                  | `rails generate migration CreateTableName`, then edit the migration in `db/migrate/` |
| Run the simulator engine loop             | `simulator/src/engine.js` → `scheduleUpdate()` → `play()` → `renderCanvas()`         |
| Handle user input on canvas               | `simulator/src/listeners.js`                                                         |
| Change the combinational analysis feature | `simulator/src/combinationalAnalysis.js`                                             |
| Work on the Vue frontend                  | `cv-frontend-vue/src/`                                                               |
| Add a test                                | `spec/models/`, `spec/controllers/`, or `spec/system/`                               |
| Configure ActionCable (WebSockets)        | `config/cable.yml` + `app/channels/`                                                 |
