\# 🤖 Smart Email Assistant



An AI-powered email writing assistant that helps users generate professional email replies directly from their workflow.



The project combines a \*\*Spring Boot backend\*\*, \*\*React frontend\*\*, \*\*Google Gemini API\*\*, and a \*\*Chrome Extension\*\* to provide AI-assisted email generation.



\---



\## 📌 Overview



Writing professional emails can be time-consuming, especially when responding to messages that require the right tone and wording.



\*\*Smart Email Assistant\*\* simplifies this process by allowing users to provide an email and generate an AI-powered response based on the selected tone.



The application consists of three main components:



\* \*\*React Frontend\*\* — User interface for generating email responses

\* \*\*Spring Boot Backend\*\* — REST API that processes requests and communicates with the Gemini API

\* \*\*Chrome Extension\*\* — Integrates the AI assistant directly into Gmail



\---



\## ✨ Features



\* 🤖 AI-powered email response generation

\* 📧 Generate replies based on existing email content

\* 🎯 Select different email tones

\* ⚡ Fast communication between frontend and backend

\* 🌐 Gmail integration through a Chrome Extension

\* 🔐 API key stored using environment configuration

\* 📱 Responsive React-based user interface

\* 🧩 Modular architecture with separate frontend, backend, and extension components



\---



\## 🏗️ Project Architecture



```text

&#x20;                   ┌──────────────────────┐

&#x20;                   │        Gmail         │

&#x20;                   │                      │

&#x20;                   │  Email / Reply Box   │

&#x20;                   └──────────┬───────────┘

&#x20;                              │

&#x20;                              ▼

&#x20;                   ┌──────────────────────┐

&#x20;                   │   Chrome Extension   │

&#x20;                   │                      │

&#x20;                   │ content.js           │

&#x20;                   │ manifest.json        │

&#x20;                   └──────────┬───────────┘

&#x20;                              │

&#x20;                              │ HTTP Request

&#x20;                              ▼

&#x20;                   ┌──────────────────────┐

&#x20;                   │    Spring Boot      │

&#x20;                   │      Backend        │

&#x20;                   │                      │

&#x20;                   │ REST Controller      │

&#x20;                   │ Service Layer        │

&#x20;                   │ WebClient            │

&#x20;                   └──────────┬───────────┘

&#x20;                              │

&#x20;                              │ API Request

&#x20;                              ▼

&#x20;                   ┌──────────────────────┐

&#x20;                   │    Google Gemini    │

&#x20;                   │       API           │

&#x20;                   │                      │

&#x20;                   │  AI Email Generation│

&#x20;                   └──────────┬───────────┘

&#x20;                              │

&#x20;                              │ Generated Response

&#x20;                              ▼

&#x20;                   ┌──────────────────────┐

&#x20;                   │    Spring Boot      │

&#x20;                   │      Backend        │

&#x20;                   └──────────┬───────────┘

&#x20;                              │

&#x20;                              ▼

&#x20;                   ┌──────────────────────┐

&#x20;                   │    React Frontend   │

&#x20;                   │                      │

&#x20;                   │ Generated Email      │

&#x20;                   └──────────────────────┘

```



\---



\## 🛠️ Technologies Used



\### Backend



\* Java

\* Spring Boot

\* Spring WebFlux

\* Spring WebClient

\* REST API

\* Maven



\### Frontend



\* React

\* JavaScript

\* HTML5

\* CSS3

\* Vite



\### AI



\* Google Gemini API



\### Browser Extension



\* JavaScript

\* Chrome Extension APIs

\* Manifest V3



\### Development Tools



\* IntelliJ IDEA

\* VS Code

\* Git

\* GitHub

\* Postman



\---



\## 📂 Project Structure



```text

Smart-Email-Assistant/

│

├── Email-Ext/

│   ├── content.css

│   ├── content.js

│   └── manifest.json

│

├── email-writer/

│   ├── src/

│   │   ├── main/

│   │   │   ├── java/

│   │   │   │   └── com/

│   │   │   │       └── email/

│   │   │   │           └── email\_writer/

│   │   │   │               ├── EmailGeneratorController.java

│   │   │   │               ├── EmailGeneratorService.java

│   │   │   │               ├── EmailRequest.java

│   │   │   │               ├── EmailWriterApplication.java

│   │   │   │               └── WebClientConfig.java

│   │   │   │

│   │   │   └── resources/

│   │   │       ├── static/

│   │   │       ├── templates/

│   │   │       └── application.properties

│   │   │

│   │   └── test/

│   │

│   ├── pom.xml

│   └── mvnw

│

├── email-writer-react/

│   ├── public/

│   ├── src/

│   │   ├── assets/

│   │   ├── App.jsx

│   │   ├── App.css

│   │   ├── index.css

│   │   └── main.jsx

│   ├── package.json

│   └── vite.config.js

│

├── .gitignore

└── README.md

```



> `application.properties` is intentionally excluded from GitHub because it contains environment-specific configuration and API credentials.



\---



\# 🚀 Getting Started



\## Prerequisites



Make sure you have the following installed:



\* Java 17 or later

\* Maven

\* Node.js and npm

\* Google Gemini API key

\* Google Chrome



Check your installations:



```bash

java -version

mvn -version

node -v

npm -v

```



\---



\# ⚙️ Backend Setup



\### 1. Clone the repository



```bash

git clone https://github.com/samriddhi-dubey/Smart-Email-Assistant.git

```



Navigate into the project:



```bash

cd Smart-Email-Assistant

```



\### 2. Configure the Gemini API



Navigate to:



```text

email-writer/src/main/resources/

```



Create:



```text

application.properties

```



Add your API configuration.



Example:



```properties

gemini.api.key=YOUR\_GEMINI\_API\_KEY

```



\*\*Do not commit your actual API key to GitHub.\*\*



The project's `.gitignore` already excludes:



```text

\*\*/application.properties

```



\---



\## ▶️ Run the Spring Boot Backend



Navigate to the backend:



```bash

cd email-writer

```



Run:



```bash

./mvnw spring-boot:run

```



On Windows PowerShell:



```powershell

.\\mvnw.cmd spring-boot:run

```



The backend should start on the configured Spring Boot port.



\---



\# 🎨 Frontend Setup



Open a new terminal.



Navigate to:



```bash

cd email-writer-react

```



Install dependencies:



```bash

npm install

```



Start the development server:



```bash

npm run dev

```



Vite will provide a local development URL in the terminal.



Open that URL in your browser.



\---



\# 🧩 Chrome Extension Setup



The Chrome extension allows the assistant to work directly with Gmail.



\### 1. Open Chrome Extensions



Open:



```text

chrome://extensions/

```



\### 2. Enable Developer Mode



Turn on:



\*\*Developer mode\*\*



\### 3. Load the extension



Click:



\*\*Load unpacked\*\*



Select:



```text

Smart-Email-Assistant/Email-Ext

```



The extension should now appear in your installed extensions.



\---



\# 📧 Using the Extension



1\. Open Gmail.

2\. Open an existing email or compose a reply.

3\. Use the Smart Email Assistant interface.

4\. Enter or select the required email information.

5\. Select the desired tone.

6\. Generate the response.

7\. Review the generated email.

8\. Insert or copy the response into Gmail.



\---



\# 🔄 Application Flow



The basic workflow is:



```text

User

&#x20; │

&#x20; ▼

Gmail

&#x20; │

&#x20; ▼

Chrome Extension

&#x20; │

&#x20; ▼

Spring Boot REST API

&#x20; │

&#x20; ▼

EmailGeneratorService

&#x20; │

&#x20; ▼

Google Gemini API

&#x20; │

&#x20; ▼

AI Generated Email

&#x20; │

&#x20; ▼

Chrome Extension / React UI

&#x20; │

&#x20; ▼

User

```



\---



\# 🔌 Backend API



The Spring Boot application exposes an API endpoint for generating email responses.



\### Request



The backend accepts email information such as:



```json

{

&#x20; "emailContent": "Could you please send me the project report?",

&#x20; "tone": "professional"

}

```



\### Response



The API returns the AI-generated email response.



Example:



```text

Subject: Project Report



Hi,



Certainly. I will send the project report shortly.



Best regards

```



> The exact request/response structure may depend on the current implementation in the backend.



\---



\# 🧠 AI Prompt Generation



The backend constructs a prompt using the user's email content and selected tone before sending it to the Gemini API.



This allows the application to generate responses that are appropriate for different communication styles.



Example tones include:



\* Professional

\* Friendly

\* Casual

\* Formal



\---



\# 🔐 Security



API credentials should never be hardcoded into source code or committed to GitHub.



This project uses local configuration for sensitive values.



Example:



```properties

gemini.api.key=${GEMINI\_API\_KEY}

```



You can configure the environment variable locally:



\### Windows PowerShell



```powershell

$env:GEMINI\_API\_KEY="YOUR\_API\_KEY"

```



Then start the Spring Boot application.



\### Important



Never commit:



```text

application.properties

.env

API keys

access tokens

passwords

```



The repository's `.gitignore` is configured to exclude sensitive configuration files.



\---



\# 🧪 Testing



The backend includes a test structure under:



```text

email-writer/src/test/

```



Run backend tests using:



```bash

./mvnw test

```



On Windows:



```powershell

.\\mvnw.cmd test

```



\---



\# 🛣️ Future Improvements



Possible improvements for future versions include:



\* \[ ] Gmail OAuth integration

\* \[ ] User authentication

\* \[ ] Save generated email history

\* \[ ] More customizable AI tones

\* \[ ] Email summarization

\* \[ ] Grammar and spelling correction

\* \[ ] Multiple AI model support

\* \[ ] Improved Gmail UI integration

\* \[ ] Deployment to a cloud platform

\* \[ ] Automated CI/CD pipeline

\* \[ ] Unit and integration test coverage



\---



\# 📈 Learning Outcomes



This project demonstrates practical experience with:



\* Building REST APIs using Spring Boot

\* Reactive HTTP communication using WebClient

\* Integrating a Generative AI API

\* Building React applications

\* Connecting frontend applications with backend services

\* Developing Chrome Extensions

\* Working with asynchronous API requests

\* Managing API credentials securely

\* Using Git and GitHub for version control

\* Structuring a multi-component full-stack application



\---



\# 👩‍💻 Author



\*\*Samriddhi Dubey\*\*



B.Tech — Computer Science \& Engineering



GitHub: \[@samriddhi-dubey](https://github.com/samriddhi-dubey)



\---



\# ⭐ Support



If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.



