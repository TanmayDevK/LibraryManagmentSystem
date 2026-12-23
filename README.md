# Online Library Management System

A library application in Java with **two interfaces on one database**:

| Interface | Technology | Start class |
|---|---|---|
| Desktop app | Java Swing | `com.library.Main` |
| Web app | Java Servlets on embedded Tomcat | `com.library.WebMain` |

Two roles: **Librarian** and **Member**. Both interfaces share the same model, DAO and database code.

## Features
**Librarian:** add / edit / delete books | create / edit / remove members | issue and return books |
send notifications (announcement, due date, new arrival) | inventory report with charts | CSV export of loans (web)

**Member:** search books | borrow / return (max 3 at a time, 14-day loan) | borrowing history |
search history | due-date, new-arrival and announcement alerts with preferences | profile update

## Requirements
- Java 17 or newer (JDK)
- MySQL 8.x running on `localhost:3306`
- Maven (built into IntelliJ IDEA) - downloads the MySQL driver and Tomcat automatically

## Setup
1. **Database.** From this folder run: `mysql -u root -p < schema.sql`
   (already have an older database? run `mysql -u root -p library_db < update_schema.sql` instead).
2. **Connection.** Open `src/com/library/db/DBConnection.java` and set `USER` and `PASSWORD` to your MySQL login.
3. **Open the project.** In IntelliJ: File > Open > choose `pom.xml` > Open as Project. Wait for Maven to finish.

## How to run
- **Desktop app:** run `src/com/library/Main.java`.
- **Web app:** run `src/com/library/WebMain.java`, then open <http://localhost:8080> in a browser.
  (Use a different port with the `PORT` environment variable.)

**Demo logins:** librarian `admin` / `admin123`. Members register themselves (login screen or `/register`) or the librarian creates them.

## Servlet design (web app)
| Servlet | URL | Purpose |
|---|---|---|
| `LoginServlet` | `/login` | login form, starts the session |
| `RegisterServlet` | `/register` | member sign-up |
| `LogoutServlet` | `/logout` | ends the session |
| `BooksServlet` / `BorrowServlet` | `/books`, `/borrow` | search, search history, borrow |
| `MyLoansServlet` / `ReturnServlet` | `/myloans`, `/return` | history and returns |
| `NotificationsServlet` | `/notifications` | inbox and alert preferences |
| `AdminServlet` / `ExportServlet` | `/admin`, `/admin/export` | librarian dashboard, CSV download |

- **Lifecycle:** `LibraryServlet.init()` / `destroy()` log creation and shutdown; `doGet` / `doPost` handle requests.
- **Session management:** `HttpSession` holds the user; the id is renewed on login; 15-minute idle timeout; `AuthFilter` checks login and role; `SessionCounter` (a `HttpSessionListener`) counts open sessions.
- **Form handling:** every form is validated on the server, POST forms carry a CSRF token, output is HTML-escaped.

## Project structure
```
src/com/library/
  Main.java, WebMain.java
  model/      Book, User (abstract), Librarian, Member, LoanRecord, Notification, NotificationPrefs, SearchEntry
  db/         DBConnection, DbLock, CrudDAO, Searchable, BookDAO, UserDAO, TransactionDAO, NotificationDAO, SearchHistoryDAO
  exception/  LibraryException, BookNotAvailableException, BorrowLimitExceededException
  util/       PasswordUtil (PBKDF2 hashing), OverdueMonitor, NotificationMonitor (background threads)
  ui/         Swing windows and panels
  web/        servlets, AuthFilter, SessionCounter, Html helper
```
See `REVIEW1.md` and `REVIEW2.md` for how the code maps to the marking rubrics.
