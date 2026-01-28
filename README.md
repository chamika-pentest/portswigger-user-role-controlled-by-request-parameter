# portswigger-user-role-controlled-by-request-parameter
Professional security lab write-up for the PortSwigger Web Security Academy lab "User Role Controlled by Request Parameter", demonstrating Broken Access Control via client-side cookie manipulation.


# Lab Documentation – User Role Controlled by Request Parameter

## 📌 Lab Information
- **Lab Name:** User Role Controlled by Request Parameter  
- **Difficulty Level:** Apprentice  
- **Platform:** PortSwigger Web Security Academy  
- **Category:** Access Control Vulnerabilities  
- **Status:** Solved  

---

## 🎯 Objective
The objective of this lab is to exploit a forgeable role-identifying cookie to gain unauthorized access to the admin panel and delete the user **carlos**.

---

## 🧪 Lab Description
The application relies on a **client-side cookie** to determine whether a user has administrative privileges.  
By modifying this cookie, an attacker can escalate privileges and access restricted admin functionality.

---

## 🛠 Tools Used
- Web Browser (Chrome / Firefox)
- Browser Developer Tools (Inspect → Application → Cookies)
- Burp Suite (optional)

---

## 🔐 Test Credentials
- **Username:** wiener  
- **Password:** peter  

---

## ⚙️ Methodology & Steps

### Step 1: Attempt to Access Admin Panel
- Navigate directly to:


/admin

- Access is denied.

📸 *Screenshot: Access denied message*

---

### Step 2: Log In as a Normal User
- Log in using:


wiener : peter


📸 *Screenshot: Successful login*

---

### Step 3: Inspect Cookies
- Open **Developer Tools**
- Go to **Application → Cookies**
- Observe:


Admin = false


📸 *Screenshot: Cookie value before modification*

---

### Step 4: Modify Admin Cookie
- Change:


Admin=false → Admin=true

- Refresh the page

📸 *Screenshot: Modified cookie value*

---

### Step 5: Access Admin Panel
- Navigate again to:


/admin

- Admin panel is now accessible.

📸 *Screenshot: Admin panel access*

---

### Step 6: Delete User carlos
- Locate user **carlos**
- Click **Delete**

📸 *Screenshot: User deletion*

---

### Step 7: Lab Completion
- Lab completion message is displayed.

📸 *Screenshot: Lab solved confirmation*

---

## 🚨 Vulnerability Identified
**User Role Controlled by Client-Side Parameter**

- **Vulnerability Type:** Broken Access Control  
- **OWASP Top 10:** A01 – Broken Access Control  

### Explanation
The application trusts a client-side cookie to determine authorization.  
Since cookies are fully controllable by users, this allows **privilege escalation**.

---

## 💥 Impact
- Privilege escalation (user → admin)
- Unauthorized access to sensitive functionality
- Account deletion
- Potential full system compromise

---

## 🛡 Mitigation & Recommendations
- Enforce **server-side authorization checks**
- Never trust client-side parameters
- Use secure, server-validated session tokens
- Implement **Role-Based Access Control (RBAC)**

---

## 📘 Key Learning Outcomes
- Client-side data must never control authorization
- Cookies can be easily manipulated
- Access control must always be validated server-side

---

## ✅ Conclusion
This lab highlights the severe risks of trusting client-side request parameters for access control.  
Proper server-side validation is essential to prevent privilege escalation attacks.

---

## 📚 References
- PortSwigger Web Security Academy – Access Control Vulnerabilities  
- OWASP Top 10 – Broken Access Control  

---

## 👤 Author
- **Name:** Chamika Jayasooriya  
- **Field:** Cybersecurity / Penetration Testing  
