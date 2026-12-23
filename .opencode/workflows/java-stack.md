# Java Stack Rules

Applies to Java 8 and Java 21 projects with Quarkus, Jakarta EE / Java EE, MicroProfile, Liberty, JSP, JSF and PrimeFaces. The rules in the global `~/.config/opencode/AGENTS.md` take priority.

## Identify the project first

Read `pom.xml` (including the parent), `server.xml` or `application.properties`. Record in your document:

- Java version from the build, for example `maven.compiler.release`. Do not guess it from the installed JDK.
- Runtime and version: Quarkus or Liberty, and the enabled Liberty features.
- Namespace: `javax.*` or `jakarta.*`. Use the one the project has and never mix them.
- JSF and PrimeFaces versions, including the PrimeFaces classifier (`jakarta` or none).

Only propose APIs that exist in those versions. A Java, namespace or framework upgrade is a scope change that the human must approve.

- **Java 8:** no `var`, records, text blocks, switch expressions, `List.of`, `Stream.toList`, `String.isBlank` or `java.net.http`.
- **Java 21:** newer language features are allowed where the surrounding code already uses them.

## Build and test

- Use Maven offline, with `-o` directly after `mvn`: `mvn -o compile`, `mvn -o test -Dtest=OrderServiceTest`, `mvn -o -pl module -am test`. Maven without `-o` is blocked. In PowerShell, quote properties: `"-Dtest=OrderServiceTest"`.
- If an artifact is missing offline, stop and list its coordinates. The human gets it from the internal Artifactory.
- Run the affected tests first, then the module's tests once at the end.
- Check the JDK with `mvn -v`. If it does not fit the project, report it. Do not change `JAVA_HOME` or `PATH`.
- **Quarkus tests:** always add `-Dquarkus.devservices.enabled=false`. Dev Services can otherwise pull container images.
- **Tests that start a server or browser** (`@QuarkusTest`, Liberty, Arquillian, Testcontainers, Selenium): ask for confirmation as described in the global `AGENTS.md` before running them, even when Maven itself is allowed. Bind to 127.0.0.1 only. Look for these in the selected tests before you run them.
- Never run `deploy` or `release` goals. Dev modes (`quarkus:dev`, `liberty:dev`) are long-running servers: ask first.

## JSF, PrimeFaces and JSP

- Follow the bean style in use (CDI `@Named` or `@ManagedBean`). Check the scope and import: `@ViewScoped` exists in two packages with different behaviour.
- Beans in view or session scope must be serializable. Keep them small and put no request data in application scope.
- Getters run many times per request. Put no database or service calls in them.
- For AJAX problems check `process`, `update`, `rendered`, naming containers, nested forms, and validation errors that silently skip the action.
- Use PrimeFaces lazy loading for large tables.
- In JSP, use JSTL and EL. Add no new scriptlets.

## Security review

- Output escaping: `escape="false"`, unescaped EL in JSP (use `c:out` or `fn:escapeXml`), and values inserted into JavaScript.
- Authorisation on the server for every action and REST endpoint. `rendered="false"` or a hidden button is not protection.
- CSRF protection and JSF view state settings.
- JPQL, SQL and LDAP built from strings.
- File upload type, size and path checks. XML parsers with external entities enabled.
- MicroProfile: JWT checks, REST client timeouts, no secrets in `microprofile-config.properties`, `application.properties` or `server.xml`.

## Selenium (optional)

Use Selenium only for a few important user journeys that unit or integration tests cannot cover. If the project does not have it, propose it in the plan and let the human approve and provide it.

- Java 8 needs Selenium 4.13 or older. Newer versions need Java 11 or later.
- Selenium Manager and WebDriverManager download drivers, which is forbidden. The human installs the browser driver. Tests must set its path explicitly, for example `-Dwebdriver.chrome.driver=<path>` or `-Dwebdriver.edge.driver=<path>`. If no path is known, do not start the test. As a second safeguard the human sets `SE_OFFLINE=true` and `SE_AVOID_STATS=true`, which stop Selenium Manager from using the network. Do not set them yourself.
- Ask for confirmation as described in the global `AGENTS.md` before every run. It starts a browser and a local listener.
- Use a visible browser by default. Use headless mode only if the human agrees.
- Use an empty browser profile below `temp/`, never the user's own profile. Do not disable browser security features.
- Test only against localhost or an approved intranet host. Never put credentials in tests or commands; ask how the project provides them.
- Close the browser with `quit()` even when a test fails. If a process remains, ask before stopping it.
- PrimeFaces: use explicit waits for AJAX, never fixed sleeps. Select by stable component ids or a test attribute, never by generated ids such as `j_idt42`.
- Save screenshots only below `temp/`, without personal data.
