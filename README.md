# SSTI-CHECKER-

## 📖 About

SSTI_CHECKER is a powerful GUI tool for detecting and exploiting Server-Side Template Injection (SSTI) vulnerabilities. It supports **15+ template engines** across **6 programming languages** with an intuitive hacker-themed interface.

---

## ✨ Features

- 🔍 **Auto Engine Detection** – Identifies the template engine automatically
- ⚡ **Remote Code Execution (RCE)** – Execute any system command on the target
- 📂 **File Read** – Access sensitive files on the target server
- 🛡️ **WAF Bypass** – Built-in obfuscation techniques to bypass firewalls
- 🖥️ **GUI Interface** – User-friendly hacker-themed interface
- 📦 **Portable** – No Python installation required (EXE/ELF builds)
- 🔄 **GET & POST Support** – Flexible request handling

---

## 🎯 Supported Template Engines

| Language | Template Engines |
| :--- | :--- |
| **Python** | Jinja2, Twig, Django, Tornado, Mako |
| **Java** | FreeMarker, Velocity, Groovy, SpEL, OGNL, Pebble |
| **Ruby** | ERB, HAML, Slim |
| **Node.js** | EJS, PugJS, Handlebars, Nunjucks, Lodash |
| **PHP** | Smarty, Blade, Plates |
| **ASP.NET** | ASP.NET Razor |

---

## 🖼️ Screenshots

<img width="1919" height="990" alt="Screenshot 2026-08-16 222237" src="https://github.com/user-attachments/assets/a066c00d-3c4c-46ab-be4d-5b471e1134fa" />

---

## 🧪 How to Use

Enter the target URL

Add cookies if required

Specify the vulnerable parameter

Click "Detect Engine" to identify the template engine

Enter your command and click "Execute RCE"

View the output

## 📋 Example

URL: https://target.com/product/template

Parameter: template

POST Data: csrf=TOKEN&template={PAYLOAD}&action=preview

Command: whoami

Output: carlos

## ⚠️ Disclaimer

This tool is for educational purposes and authorized penetration testing only. Unauthorized use on systems you do not own or have explicit permission to test is 
illegal.
