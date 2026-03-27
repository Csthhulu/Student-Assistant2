#Student-Assistant2
================================================================

A Spring Boot web application that pulls upcoming assignments from Canvas
(Instructure), records habit and work events in a local SQLite database, and
exposes a dashboard plus AI chat powered by Google Gemini to help prioritize
and plan.


WHAT THIS PROGRAM DOES
----------------------

Dashboard     Fetches upcoming Canvas assignments (when configured), shows a
              habit summary, and a short coaching message (heuristic text, or
              Gemini when an API key is set).

Assignments   Lists upcoming coursework from Canvas, sorted by due date.

Habits        Records events (e.g. work logged, submitted) tied to assignments;
              data is stored locally and influences displayed habit scoring on
              assignments.

Chat          Sends the conversation (and optionally Canvas context) to Gemini
              for replies when GEMINI_API_KEY is configured.

Health        Reports whether the API is up and whether Canvas environment
              variables are configured.

Default URL after startup: http://localhost:8765
Health check (JSON):       http://localhost:8765/health


TECHNOLOGIES AND THIRD-PARTY COMPONENTS
---------------------------------------

This application uses (libraries, frameworks, and services):

- Java (JDK) 21 — required to compile and run
- Spring Boot 3.3.6 (parent POM)
- spring-boot-starter-web — REST API + embedded web server
- spring-boot-starter-jdbc — database access
- spring-boot-starter-validation — request validation
- SQLite JDBC (org.xerial) 3.47.1.0 — embedded SQLite database
- spring-boot-starter-test — tests only (test scope)
- Apache Maven — build tool; resolves and caches dependencies
- External APIs (optional at runtime): Instructure Canvas REST API; Google
  Gemini (Generative Language API)

All Java library versions are declared in pom.xml; Maven downloads them
automatically.


REQUIREMENTS (TOOL VERSIONS)
----------------------------

1. JDK 21 — Verify: java -version (must show major version 21).
2. Apache Maven 3.9+ (3.6+ usually works) — Verify: mvn -version (should use
   Java 21).

Operating system: Windows, macOS, or Linux.


VIRTUAL ENVIRONMENT / DEPENDENCY INSTALLATION (JAVA + MAVEN)
-------------------------------------------------------------

This project is not a Python app; there is no venv. Isolation and reproducibility:

- Runtime: Java Virtual Machine (JVM) — use JDK 21.
- Dependencies: Declared in pom.xml. Maven downloads JARs into your local cache
  (typically ~/.m2/repository on Linux/macOS, or %USERPROFILE%\.m2\repository
  on Windows). No manual download of dependency JARs is required.

Install / refresh all dependencies and compile (project must build for scoring):

  mvn clean verify

To compile and package without running tests:

  mvn clean package -DskipTests

Successful build output: target/student-assistant-0.1.0.jar

If mvn clean verify completes with BUILD SUCCESS, the project compiles and is
packaged correctly.


CONFIGURATION (ENVIRONMENT VARIABLES)
-------------------------------------

The app reads optional settings from the environment (see
src/main/resources/application.yml).

CANVAS_BASE_URL       Optional* — Canvas instance URL, e.g.
                      https://your-school.instructure.com
CANVAS_ACCESS_TOKEN   Optional* — Personal access token for Canvas API
GEMINI_API_KEY        Optional* — Google AI Studio / Gemini API key
GEMINI_MODEL          Optional — model id override (default in application.yml)

* If Canvas variables are missing, the server still starts; Canvas-specific
  features are limited. If GEMINI_API_KEY is missing, chat uses a fallback
  message instead of the LLM.

Example: Copy .env.example to .env, fill in values, and load them in your shell,
or configure the same variables in your IDE run configuration.

Security: Do not commit API keys or tokens. .gitignore includes .env.


LOCAL DATA (SQLITE)
-------------------

Habit data is stored in an SQLite file (path from application.yml):

- Linux / macOS: ~/.student-assistant/habits.sqlite3
- Windows:       %USERPROFILE%\.student-assistant\habits.sqlite3

The directory/file is created when needed.


HOW TO RUN
----------

Option A — Maven (typical for development)

  mvn spring-boot:run

Option B — Run the packaged JAR

After a successful mvn package:

  java -jar target/student-assistant-0.1.0.jar

Then open http://localhost:8765 in a browser.

Change port: Edit server.port in src/main/resources/application.yml (default
8765).


API OVERVIEW (REST, JSON)
-------------------------

GET  /health           Liveness + canvas_configured flag
GET  /assignments      Upcoming assignments from Canvas
GET  /dashboard        Assignments, habit summary, coach text
POST /chat             Chat: messages + optional Canvas context
POST /habits/event     Record a habit event (validated JSON body)

Request/response shapes match the DTOs and controller under
src/main/java/com/studentassistant/.


TROUBLESHOOTING
---------------

Build fails          JDK 21 installed; JAVA_HOME points to JDK 21;
                     mvn -version shows Java 21
Port already in use  Another process on 8765, or change server.port
Canvas errors        CANVAS_BASE_URL and CANVAS_ACCESS_TOKEN correct and token
                     valid
Chat not using AI    GEMINI_API_KEY set; restart the application


PROJECT LAYOUT (BRIEF)
----------------------

pom.xml                         Maven build, Java 21, dependencies
src/main/java/...               Application code (web API, Canvas, habits,
                                Gemini)
src/main/resources/application.yml   Server port, datasource, env-backed settings
src/main/resources/static/    Web UI (HTML, CSS, JS)


LICENSE
-------

(Add your course-required or personal license text here if applicable.)
