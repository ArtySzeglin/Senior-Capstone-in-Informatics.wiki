 **Syntax for a form validation. Maybe something like “Not a Robot” box, and the user would have to click it.**

`function validateForm() {`
    `var x = document.forms["myForm"]["fname"].value;`
    `if (x == "") {`
        `alert("Name must be filled out");`
        `return false;`
    `}`
`}`


 **Automatic HTML form validation Syntax**:

`<form name="myForm" action="/action_page.php" onsubmit="return validateForm()" method="post">`
`Name: <input type="text" name="fname">`
`<input type="submit" value="Submit">`
`</form>`


 **Form “Enctype”, specifies how the form-data should be encoded when submitting it to the server.:**

`<form action="/action_page_binary.asp" method="post" enctype="multipart/form-data">`
  `First name: <input type="text" name="fname"><br>`
  `Last name: <input type="text" name="lname"><br>`
  `<input type="submit" value="Submit">`
`</form>`


**Found a link for HTML Security with some example syntax.**

_https://html5sec.org/_


**This is a website for PHP, with some example syntax as well. It shows an example of an SQL Infection and how to prevent one with different syntax. **


_https://www.acunetix.com/websitesecurity/php-security-1/_

**File Inclusion Vulnerabilities and Defenses Against Them**

A file inclusion vulnerability is a type of vulnerability that is most commonly found to affect web applications that rely on a scripting run time.

_https://www.pivotpointsecurity.com/blog/file-inclusion-vulnerabilities/_


**DOM based Cross-site scripting:**

a type of XSS attack where the JavaScript code embedded in a webpage is modified so unexpected JavaScript is run, allowing the attacker to access cookies or other sensitive data. It does not modify the HTML on the victim webpage like a traditional XSS, but it can be just as damaging.

_https://www.netsparker.com/blog/web-security/dom-based-cross-site-scripting-vulnerability/_

**Buffer overflow:**

Buffer Overflow attack implies the deliberate overflowing of the buffer memory that is reserved for the users input. When an application awaits a users input, it allocates a stack with a memory location where the input data by the user is fed.

**Excessive privileges**:

When users (or applications) are granted database privileges that exceed the requirements of their job function, these privileges may be used to gain access to confidential information. 

**Unauthorized privilege elevation**:

Attackers may take advantage of vulnerabilities in database management software to convert low-level access privileges to high-level access privileges. For example, an attacker might take advantage of a database buffer overflow vulnerability to gain administrative privileges.

**Countermeasure**: 

Privilege elevation exploits can be defeated with a combination of query-level access control and traditional intrusion prevention systems (IPS).

**Platform vulnerabilities**:

Vulnerabilities in underlying operating systems may lead to unauthorized data access and corruption. 

**Countermeasure**:

IPS tools are a good way to identify and/or block attacks designed to exploit known database platform vulnerabilities.


**Database protocol vulnerabilities**:

Vulnerabilities in database protocols may allow unauthorized data access, corruption or availability. For example, the SQL Slammer worm took advantage of a Microsoft SQL Server protocol vulnerability to execute attack code on target database servers.

(More information on Slammer worm source code  https://www.sans.org/security-resources/malwarefaq/ms-sql-exploit)

**Countermeasure**:

Parsing and validating SQL communications to make sure they are not malformed.

**Weak authentication**:

Weak authentication schemes allow attackers to assume the identity of legitimate database users. Specific attack strategies include brute force attacks, social engineering.

**Countermeasure**:

Implementation of passwords or two-factor authentication for the database server.
