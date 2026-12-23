# Review 2 - rubric mapping (GUI-based project)

| Rubric item | Marks | Where it is |
|---|---|---|
| Servlet implementation | 10 | 11 servlets in `com.library.web`, started by `WebMain` on embedded Tomcat. **Lifecycle:** `LibraryServlet.init()` / `destroy()`, `doGet` / `doPost`. **Form handling:** login, register, borrow, return, add book, notifications, preferences - validated server-side. **Session management:** `HttpSession` user, session id renewed on login, 15-minute timeout, `AuthFilter` (login + role check), `SessionCounter` listener. |
| Code quality & execution | 5 | Packages `model`, `db`, `ui`, `web`, `util`, `exception`; DAOs shared by Swing and web; Javadoc on classes; `PreparedStatement` everywhere; PBKDF2 password hashing (`PasswordUtil`); CSRF tokens and HTML escaping; README with requirements, setup and run steps; web flows tested end-to-end (login, role checks, borrow limit, returns, notifications, CSV). |
| Innovation / extra effort | 2 | Second interface (web) on the same code; real-time alerts for due dates and new arrivals; charts; CSV export; password hashing with automatic upgrade of old passwords; open-sessions counter. |
