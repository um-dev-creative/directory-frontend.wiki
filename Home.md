### Directory Frontend Project

**Project Overview:**
The Directory Frontend project is a web application built using Angular, designed to provide a user-friendly interface for managing and navigating through a directory of resources. The project leverages modern web development practices and tools to ensure a responsive and performant user experience.

**Key Features:**
- **Responsive Design:** The application is designed to be fully responsive, ensuring usability across various devices and screen sizes.
- **Reusable Components:** Utilizes Angular's component-based architecture to create reusable and maintainable UI components.
- **Navigation:** Includes a header with navigation links for easy access to different sections of the application.
- **User Authentication:** Features user authentication and profile management.
- **Unit Testing:** Comprehensive unit tests are included to ensure the reliability and functionality of the application.

**Technologies Used:**
- **Angular:** The primary framework used for building the application.
- **TypeScript:** The main programming language used for development.
- **JavaScript:** Used alongside TypeScript for certain functionalities.
- **NPM:** Node Package Manager for managing dependencies.

**Development Setup:**
1. **Start Development Server:**
   ```bash
   ng serve
   ```
   Navigate to `http://localhost:7001/` in your browser. The application will reload automatically on code changes.

2. **Generate New Components:**
   ```bash
   ng generate component component-name
   ```
   Use Angular CLI's scaffolding tools to generate new components, directives, or pipes.

3. **Build the Project:**
   ```bash
   ng build
   ```
   Compiles the project and stores the build artifacts in the `dist/` directory.

4. **Run Unit Tests:**
   ```bash
   ng test
   ```
   Executes unit tests using the Karma test runner.

5. **Run End-to-End Tests:**
   ```bash
   ng e2e
   ```
   Executes end-to-end tests. Note that Angular CLI does not include an end-to-end testing framework by default.

**Quality Assurance:**
- **SonarCloud Integration:** The project is integrated with SonarCloud for continuous code quality and security analysis. The quality gate status can be viewed [here](https://sonarcloud.io/summary/new_code?id=lanmata_directory-frontend).

**Additional Resources:**
- For detailed command references and more information on using Angular CLI, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.