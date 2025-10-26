# Vue Jobs Finder 🚀

A robust and intuitive job listing platform built with Vue.js, providing a seamless experience for both job seekers and employers. This application allows users to browse, add, edit, and delete job postings, demonstrating a full-stack CRUD (Create, Read, Update, Delete) functionality with a local JSON server acting as the API.

## Description ✨

This project serves as a comprehensive job board, showcasing modern Vue.js development practices. It leverages Vite for a fast development experience, Vue Router for efficient navigation, and Tailwind CSS for a highly customizable and responsive design. The application interacts with a simple, file-based mock API powered by `json-server` to manage job data, providing a practical example of frontend-to-backend communication.

## Installation 🛠️

To get this project up and running on your local machine, follow these steps:

### 📥 Clone the Repository

Start by cloning the project repository from GitHub:

```bash
git clone <repository-url>
cd vue-crash # Assuming this is the project root directory
```

### 📦 Install Dependencies

Once cloned, navigate into the project directory and install the necessary npm packages:

```bash
npm install
# or
yarn install
# or
pnpm install
```

### 🚀 Run the Development Servers

This project requires two separate development servers to run concurrently: one for the Vue.js frontend and another for the `json-server` mock API.

1.  **Start the Mock API Server**:
    Open a new terminal window in the project root and run:

    ```bash
    npm run server
    ```

    This will start the `json-server` on `http://localhost:5000`, serving job data from `src/jobs.json`.

2.  **Start the Frontend Development Server**:
    In another terminal window, still in the project root, run:
    ```bash
    npm run dev
    ```
    This will start the Vue.js development server, typically on `http://localhost:5173` (or another available port).

## Usage 💻

Once both the mock API server and the frontend development server are running, you can access the application in your web browser.

1.  **Access the Application**:
    Open your browser and navigate to the address where the frontend server is running (e.g., `http://localhost:5173`).

2.  **Browse Job Listings**:

    - The homepage (`/`) displays a selection of recent job listings.
    - Navigate to the `/jobs` route to view all available job listings.
    - Click on any job listing to see its full details, including company information.

3.  **Add a New Job Listing**:

    - Go to the `/jobs/add` route using the "Add Job" link in the navigation bar.
    - Fill out the form with all the required job and company information.
    - Click the "Add Job" button to submit your new listing. A success toast will appear, and you will be redirected to the new job's detail page.

4.  **Edit an Existing Job Listing**:

    - From a job's detail page (`/jobs/:id`), click the "Edit Job" button.
    - The form will be pre-populated with the existing job's data.
    - Make your desired changes and click "Update Job" to save. A success toast will confirm, and you'll return to the updated job's detail page.

5.  **Delete a Job Listing**:
    - On a job's detail page (`/jobs/:id`), click the "Delete Job" button.
    - You will be prompted to confirm the deletion.
    - If confirmed, the job will be removed, a success toast will appear, and you will be redirected to the `/jobs` listing page.

## Features ✨

- **Job Listing Display**: Browse a list of available job opportunities.
- **Detailed Job Views**: View comprehensive details for individual job postings, including company information.
- **Add New Jobs**: Employers can easily post new job listings through an intuitive form.
- **Edit Job Postings**: Update existing job details such as title, description, salary, and company information.
- **Delete Job Listings**: Remove outdated or filled job postings.
- **Responsive Design**: Optimized for various screen sizes using Tailwind CSS.
- **Client-Side Routing**: Smooth navigation between pages using Vue Router.
- **Loading Indicators**: Visual feedback with `vue-spinner` during API requests.
- **Toast Notifications**: User-friendly success and error messages via `vue-toastification`.

## Technologies Used 🚀

| Technology             | Description                                  | Link                                                                   |
| :--------------------- | :------------------------------------------- | :--------------------------------------------------------------------- |
| **Vue.js**             | Progressive JavaScript Framework             | [Vue.js](https://vuejs.org/)                                           |
| **Vite**               | Next Generation Frontend Tooling             | [Vite](https://vitejs.dev/)                                            |
| **Vue Router**         | The official router for Vue.js               | [Vue Router](https://router.vuejs.org/)                                |
| **Tailwind CSS**       | Utility-first CSS framework                  | [Tailwind CSS](https://tailwindcss.com/)                               |
| **Axios**              | Promise-based HTTP client                    | [Axios](https://axios-http.com/)                                       |
| **json-server**        | Full fake REST API (for development)         | [json-server](https://github.com/typicode/json-server)                 |
| **Vue Toastification** | Lightweight, easy-to-use toast notifications | [Vue Toastification](https://www.npmjs.com/package/vue-toastification) |
| **Vue Spinner**        | Collection of loading spinners for Vue       | [Vue Spinner](https://www.npmjs.com/package/vue-spinner)               |
| **PrimeIcons**         | Icon library used for various UI elements    | [PrimeIcons](https://primefaces.org/primevue/showcase/#/icons)         |

## Contributing 🤝

Contributions are welcome! If you'd like to contribute to this project, please follow these guidelines:

- ⭐ Fork the repository.
- 🌿 Create a new branch for your feature or bug fix: `git checkout -b feature/your-feature-name`.
- 💻 Make your changes and ensure the code adheres to the existing style.
- ➕ Commit your changes: `git commit -m 'feat: Add new feature'`.
- ⬆️ Push to your branch: `git push origin feature/your-feature-name`.
- 🗣️ Open a pull request against the `main` branch, clearly describing your changes.

## Author Info 👤

- **LinkedIn**: [Ehizojie Azamegbe](https://www.linkedin.com/in/ehizojie-azamegbe-082ba52b9/)
- **X (Twitter)**: [@ehiz_dev](https://x.com/ehiz_dev)

---

[![Built With Vue.js](https://img.shields.io/badge/Built%20With-Vue.js-4FC08D?style=for-the-badge&logo=vue.js)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Build%20Tool-Vite-646CFF?style=for-the-badge&logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=for-the-badge&logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[![Readme was generated by Dokugen](https://img.shields.io/badge/Readme%20was%20generated%20by-Dokugen-brightgreen)](https://www.npmjs.com/package/dokugen)
