# Session 5 – Basic Testing Types in Software Testing

## 1. **Manual Testing**
- Performed **by a real person** without using any tools.
- Tester interacts directly with the application (desktop, web, or mobile) and checks functionality **with their own hands**.
- No programming knowledge required.
- The tester is often called a **Software Tester**.
- **Example:** Checking an application’s features by clicking buttons, filling forms, and verifying results.

---

## 2. **Automation Testing**
- Performed using **automation tools** instead of a person.
- Requires writing scripts using a **programming language** and running them through an automation tool.
- The automation tool executes the tests **as per written instructions**.
- Common tools: **Selenium**, **UFT**, etc.
- **Example:** Writing a Selenium script to automatically log in and verify user details.

**Comparison:**
| Feature           | Manual Testing        | Automation Testing     |
|-------------------|-----------------------|------------------------|
| Performed by      | Human tester          | Automation tool        |
| Tools used        | None                  | Required               |
| Coding knowledge  | Not required          | Required               |
| Speed             | Slower                | Faster (once scripted) |

---

## 3. **Testing Based on Application Type**
### a. **Desktop Application Testing**
- Applications run **locally** on a machine, not in a browser.
- Examples: **MS Paint**, **Skype**, **Eclipse IDE**.
- **Testing Goal:** Ensure proper functionality on targeted OS and configurations.

### b. **Web Application Testing**
- Applications run inside a **web browser**.
- Examples: **Facebook**, **Amazon**, **Online banking portals**.
- **Testing Goal:** Check functionality, compatibility with browsers, and responsiveness.

### c. **Mobile Application Testing**
- Applications run on **mobile devices or tablets**.
- Examples: **WhatsApp**, **Google Pay**.
- **Testing Goal:** Validate compatibility across different devices, OS versions, and screen sizes.

---

## 4. **Testing Based on Application Layers**
Applications can be divided into **three layers**:
1. **UI Layer** – What the user sees.
2. **Business Logic Layer** – The code that processes input and generates results.
3. **Database Layer** – Where data is stored.

### a. **UI Testing**
- Focus: Checking **visual correctness** and **user interface defects**.
- Common Defects: Misalignment, wrong colors, overlapping elements, spelling mistakes.
- **Example:** Button text overlapping with an icon.

### b. **API Testing**
- Focus: Testing **business logic** without using the UI.
- Uses **API calls** (request/response) to verify functionality.
- Performed using tools like **Postman** or **cURL**.
- **Example:** Sending a login request via API and verifying the JSON/XML response.

### c. **Database Testing**
- Focus: Ensuring **data integrity** and **accuracy** in the database.
- Performed using **SQL queries**.
- **Example:** Verifying that the details entered during registration are stored correctly in the database.

---

## 5. **Functional vs Non-Functional Testing**

### **Functional Testing**
- Checks if the **application’s functionality** works as expected.
- Can be done at **UI**, **API**, or **Database** level.
- **Example:** Verifying if the login process accepts valid credentials and rejects invalid ones.

### **Non-Functional Testing**
Focuses on **quality attributes** rather than functionality.

#### a. **Performance Testing**
- Checks **speed**, **load handling**, and **scalability**.
- Types:
  - **Load Testing** – How the system behaves under expected user load.
  - **Stress Testing** – How the system behaves under extreme load.
- **Example:** Ensuring Amazon works smoothly during a sale with millions of users.

#### b. **Security Testing**
- Identifies **vulnerabilities** and prevents **hacking attempts**.
- **Example:** Preventing SQL Injection that allows unauthorized login.

---

## **Summary Table**
| Category                  | Subtype                     | Purpose |
|---------------------------|-----------------------------|---------|
| Execution Approach        | Manual Testing              | Human-driven, no tools |
|                           | Automation Testing          | Tool-driven, scripted |
| Application Type          | Desktop App Testing         | Local apps |
|                           | Web App Testing             | Browser apps |
|                           | Mobile App Testing          | Mobile devices |
| Application Layer         | UI Testing                  | Visual defects |
|                           | API Testing                 | Business logic |
|                           | Database Testing            | Data storage accuracy |
| Functional/Non-Functional | Functional Testing          | Application works as expected |
|                           | Performance Testing         | Speed & load |
|                           | Security Testing            | Vulnerability prevention |

---
**Key Takeaway:**  
Understanding these basic types—Manual, Automation, Application-based, Layer-based, Functional, and Non-Functional—is crucial to mastering software testing and applying the right approach for different situations.
