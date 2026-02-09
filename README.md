# Hello Servlet Project - Implementation Guide

## Project Overview

A simple servlet application that displays "Hello Michel Daher Geha" in a web browser, demonstrating basic servlet functionality and deployment.

---

## Software & Versions Used

| Software                | Version                            | Purpose                              |
| ----------------------- | ---------------------------------- | ------------------------------------ |
| **Apache Tomcat**       | 11.0.18                            | Servlet container/web server         |
| **Java JDK**            | 11 or higher recommended           | Java Development Kit for compilation |
| **Jakarta Servlet API** | 6.0+ (included in Tomcat 11)       | Servlet programming interface        |
| **IDE/Editor**          | VS Code or IntelliJ IDEA Community | Code editor                          |

---

## Project Structure

```
project/
│
├── HelloServlet.java          # Source code
├── README.md                  # This file
│
└── deployment/
    └── servletAssignment/
        ├── WEB-INF/
        │   └── classes/
        │       └── HelloServlet.class
        └── index.html
```

---

## Implementation Steps

### Step 1: Create the Servlet

**File:** `HelloServlet.java`

```java
import java.io.PrintWriter;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.*;

@WebServlet("/hello")
public class HelloServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws java.io.IOException {
        resp.setContentType("text/html");
        PrintWriter out = resp.getWriter();
        out.println("<!DOCTYPE html>");
        out.println("<html>");
        out.println("<head><title>Hello Servlet</title></head>");
        out.println("<body>");
        out.println("<h1>Hello Michel Daher Geha</h1>");
        out.println("</body>");
        out.println("</html>");
    }
}
```

**Key Points:**

- Uses `jakarta.servlet.*` (required for Tomcat 10+)
- `@WebServlet("/hello")` annotation maps the servlet to `/hello` URL
- `doGet()` method handles HTTP GET requests
- Outputs HTML content with proper structure

---

### Step 2: Compile the Servlet

**Command Line Compilation:**

```bash
# Windows
javac -cp "C:\tomcat\apache-tomcat-11.0.18\lib\servlet-api.jar" HelloServlet.java

# Linux/Mac
javac -cp /path/to/tomcat/lib/servlet-api.jar HelloServlet.java
```

---

### Step 3: Deploy the Servlet

**Deployment Steps:**

1. **Create directory structure in Tomcat webapps:**

   ```
   C:\tomcat\apache-tomcat-11.0.18\webapps\servletAssignment\WEB-INF\classes\
   ```

2. **Copy the compiled class:**
   - Copy `HelloServlet.class` to `webapps/servletAssignment/WEB-INF/classes/`

3. **Start Tomcat:**

   ```bash
   # Windows
   C:\tomcat\apache-tomcat-11.0.18\bin\startup.bat

   # Linux/Mac
   /path/to/tomcat/bin/startup.sh
   ```

4. **Verify Tomcat is running:**
   - Open browser: `http://localhost:8080`
   - You should see Tomcat welcome page

5. **Test the servlet:**
   - Navigate to: `http://localhost:8080/servletAssignment/hello`
   - You should see: "Hello Michel Daher Geha"

---

### Step 4: Create HTML Page with Link

**File:** `index.html` (save in `webapps/servletAssignment/`)

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Servlet Test Page</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        max-width: 600px;
        margin: 50px auto;
        padding: 20px;
        background-color: #f5f5f5;
      }
      h1 {
        color: #333;
      }
      a {
        display: inline-block;
        padding: 10px 20px;
        background-color: #007bff;
        color: white;
        text-decoration: none;
        border-radius: 5px;
        margin-top: 20px;
      }
      a:hover {
        background-color: #0056b3;
      }
    </style>
  </head>
  <body>
    <h1>Welcome to My Servlet Application</h1>
    <p>This is a simple servlet demonstration project.</p>
    <p><a href="hello">Click here to see the Hello Servlet</a></p>
  </body>
</html>
```

**Deploy:**

- Save this file directly in `webapps/servletAssignment/` (NOT in WEB-INF)

---

### Step 5: Final Testing

**Test Sequence:**

1. **Access the home page:**
   - URL: `http://localhost:8080/servletAssignment/`
   - Expected: HTML page with welcome message and link

2. **Click the link:**
   - Should navigate to: `http://localhost:8080/servletAssignment/hello`
   - Expected: Page displaying "Hello Michel Daher Geha"

3. **Direct servlet access:**
   - URL: `http://localhost:8080/servletAssignment/hello`
   - Expected: Same result as clicking the link

---

## IDE Setup (Optional)

### VS Code Setup

1. **Install Extensions:**
   - Extension Pack for Java (by Microsoft)
   - Tomcat for Java

2. **Configure Classpath:**

   Create `.vscode/settings.json`:

   ```json
   {
     "java.project.referencedLibraries": [
       "C:/tomcat/apache-tomcat-11.0.18/lib/servlet-api.jar"
     ]
   }
   ```

### IntelliJ IDEA Community Setup

1. **Create new Java project**
2. **Add Framework Support:**
   - Right-click project → Add Framework Support → Web Application
3. **Add Library:**
   - File → Project Structure → Libraries → + → Java
   - Select `servlet-api.jar` from Tomcat lib folder
4. **Build:**
   - Build → Build Project (automatic compilation)

---

---

## Testing Checklist

- [ ] Java JDK installed and `javac` command works
- [ ] Apache Tomcat 11.0.18 downloaded and extracted
- [ ] `HelloServlet.java` created with correct imports
- [ ] Servlet compiled successfully (`.class` file created)
- [ ] Directory structure created in Tomcat webapps
- [ ] `HelloServlet.class` copied to `WEB-INF/classes/`
- [ ] Tomcat started successfully
- [ ] `http://localhost:8080` shows Tomcat page
- [ ] `http://localhost:8080/servletAssignment/hello` displays servlet output
- [ ] `index.html` created and placed in `servletAssignment/` directory
- [ ] `http://localhost:8080/servletAssignment/` shows HTML page
- [ ] Link in HTML page navigates to servlet correctly

---

## Screenshots Documentation

### Screenshot 1: Project Structure

- Show the directory tree in your file explorer
- Highlight `HelloServlet.java`, `HelloServlet.class`, and `index.html`

### Screenshot 2: Compilation Command

- Terminal/Command Prompt showing the `javac` command
- Successful compilation (no errors)

### Screenshot 3: Tomcat Running

- Browser showing `http://localhost:8080`
- Tomcat welcome page

### Screenshot 4: Servlet Output

- Browser showing `http://localhost:8080/servletAssignment/hello`
- Displaying "Hello Michel Daher Geha"

### Screenshot 5: HTML Page

- Browser showing `http://localhost:8080/servletAssignment/`
- HTML page with link visible

### Screenshot 6: HTML Link Click

- Result after clicking the link
- Shows navigation to servlet

---

## File Locations Reference

| File            | Location                                                                     |
| --------------- | ---------------------------------------------------------------------------- |
| Source Code     | Your project directory                                                       |
| Compiled Class  | `C:\tomcat\apache-tomcat-11.0.18\webapps\servletAssignment\WEB-INF\classes\` |
| HTML Page       | `C:\tomcat\apache-tomcat-11.0.18\webapps\servletAssignment\`                 |
| Servlet API JAR | `C:\tomcat\apache-tomcat-11.0.18\lib\servlet-api.jar`                        |
| Tomcat Logs     | `C:\tomcat\apache-tomcat-11.0.18\logs\`                                      |

---

## Additional Resources

- **Apache Tomcat Documentation:** https://tomcat.apache.org/tomcat-11.0-doc/
- **Jakarta Servlet Specification:** https://jakarta.ee/specifications/servlet/
- **Java Servlet Tutorial:** https://docs.oracle.com/javaee/7/tutorial/servlets.htm

---

## Author

**Michel Daher Geha**

## Date

February 2026

---

## Notes

- This project uses Jakarta EE 9+ namespace (`jakarta.*`) instead of legacy Java EE (`javax.*`)
- Tomcat 11 requires Java 11 or higher
- The `@WebServlet` annotation eliminates the need for `web.xml` configuration
- For production applications, consider using build tools like Maven or Gradle
