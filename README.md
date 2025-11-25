# 🍽️ RecipeShare — A Simple Java Web Application

RecipeShare is a basic Java Servlet & JSP based web application that allows users to add, view, and manage recipes.  
It follows the MVC architecture and is designed as a clean, easy-to-understand college project.

## ✨ Features

- ➕ Add new recipes (title, ingredients, description)
- 📄 View all available recipes in a list
- 🔍 View individual recipe details
- 🧑‍🍳 User login using Servlet sessions
- 📁 Clean Model–View–Controller (MVC) folder structure
- 🎨 Simple and clean JSP-based user interface
- 💾 Data stored in memory (ArrayList) for demo purposes

- ## 📁 Project Structure
- RecipeShare/
 ├── src/
 │   └── main/
 │       ├── java/
 │       │   └── com.recipeshare/
 │       │       ├── model/
 │       │       │   ├── Recipe.java
 │       │       │   └── User.java
 │       │       ├── servlet/
 │       │       │   ├── AddRecipeServlet.java
 │       │       │   ├── ListRecipesServlet.java
 │       │       │   └── LoginServlet.java
 │       └── webapp/
 │           ├── index.jsp
 │           ├── addRecipe.jsp
 │           ├── listRecipes.jsp
 │           └── WEB-INF/
 │               └── web.xml
 ├── pom.xml
 └── README.md
## 🛠️ Technologies Used

- Java (JDK 8+ or 11+)
- Java Servlets
- JSP (Java Server Pages)
- JSTL (Java Standard Tag Library)
- Apache Tomcat (9 or 10)
- Maven project structure
- HTML, CSS (basic UI)

- ## 🚀 How to Run the Project

### 1️⃣ Clone the repository
git clone https://github.com/<your-username>/RecipeShare.git
### 2️⃣ Open in IDE
- Open IntelliJ IDEA / Eclipse
- Select **"Import Project" → Maven Project"**
- Wait for dependencies to download

### 3️⃣ Configure Apache Tomcat
- Add a Tomcat server in your IDE
- Set project artifact to deploy (WAR exploded or normal WAR)

### 4️⃣ Run the project
Start the Tomcat server.

### 5️⃣ Open in browser
