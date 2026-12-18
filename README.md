# DukanDaar – Smart Inventory & Business Management System

A web-based inventory management application with a machine learning component designed to help businesses monitor inventory-related information, analyse financial indicators, and identify potential stock and financial risks.

## 1. Project Overview

**DukanDaar** is a full-stack web application that combines inventory management, backend data processing, and machine learning-based risk prediction.

The project includes three main components:

- **Frontend:** Provides the user interface for interacting with the application.
- **Backend:** Handles application logic, API requests, and database operations.
- **ML Server:** Provides machine learning-based predictions through a separate Python API.

The application includes a risk prediction component that uses business-related inputs such as delay velocity and current debt to estimate potential risk.

## 2. Features and Functionality

### Inventory and Business Management
- Web-based interface for accessing application functionality.
- Backend support for handling and processing application data.
- MongoDB-based data storage.

### Machine Learning-Based Risk Analysis
- Predicts potential business risk using input parameters.
- Uses delay velocity and current debt as prediction inputs.
- Provides risk-related outputs through a dedicated ML API.
- Includes forecasting-related functionality for understanding potential deficits and margins.
- Supports restocking-related estimates and days-related calculations.

### Application Architecture
- Frontend, backend, and machine learning components are maintained separately.
- The backend communicates with the database and ML service.
- The ML service exposes prediction functionality through FastAPI.

## 3. Technologies Used

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript |
| UI and Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Machine Learning API | Python, FastAPI |
| ML Libraries | Scikit-learn, Pydantic |
| API Communication | Axios, REST APIs |
| Authentication | JWT, bcryptjs |
| Deployment | Vercel, Render |
| AI Development Assistance | Code0 |

## 4. Application Architecture

DukanDaar follows a separated frontend, backend, and ML-service architecture.

```mermaid
flowchart TD
    A[User] --> B[React + Vite Frontend]
    B --> C[Express.js Backend]
    C <--> D[(MongoDB Atlas)]
    C --> E[Python ML Server]
    E --> F[FastAPI]
    F --> G[ML Prediction Logic]
    G --> E
    E --> C
    C --> B
    B --> A
```

### Component Responsibilities

**Frontend**
- Built using React and Vite.
- Handles the user interface and user interactions.
- Communicates with backend APIs using Axios.

**Backend**
- Built using Node.js and Express.js.
- Handles application requests and business logic.
- Manages database operations through MongoDB and Mongoose.
- Communicates with the machine learning service when predictions are required.

**Machine Learning Server**
- Developed using Python and FastAPI.
- Exposes prediction endpoints.
- Processes the supplied business-related inputs and returns prediction results.

## 5. Project Directory Structure

```text
DukanDaar/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── ...
│
├── ml-server/
│   ├── requirements.txt
│   └── ...
│
└── .gitignore
```

*The directory structure above shows the main project components. Individual source files and subdirectories may vary.*

## 6. Setup and Installation

### Prerequisites

Install the following before running the project:

- Node.js and npm
- Python 3
- MongoDB Atlas account or an accessible MongoDB instance
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/rohanshinde5/DukanDaar.git
```

Navigate to the project directory:

```bash
cd DukanDaar
```

### Step 2: Setup the Frontend

```bash
cd frontend
npm install
```

Configure the frontend environment variables required by the application, including the backend API URL.

### Step 3: Setup the Backend

Open another terminal:

```bash
cd backend
npm install
```

Configure the required environment variables in a `.env` file. These should include the MongoDB connection string and any authentication or service configuration required by the backend source code.

### Step 4: Setup the Machine Learning Server

Open another terminal:

```bash
cd ml-server
```

Create and activate a Python virtual environment:

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Configure the ML service URL in the backend according to the application's environment configuration.

## 7. Running the Application

Run each component in a separate terminal.

### Terminal 1 – Frontend

```bash
cd frontend
npm run dev
```

The Vite development server will display the local frontend URL in the terminal.

### Terminal 2 – Backend

```bash
cd backend
npm run dev
```

The Express server will start using the configured server settings.

### Terminal 3 – Machine Learning Server

Start the FastAPI application using its configured Uvicorn entry point.

For example, if the application entry point is `main.py` and the FastAPI instance is named `app`:

```bash
uvicorn main:app --reload
```

Make sure the backend is configured to communicate with the running ML server.

**Note:** Environment variable names, server ports, and the FastAPI entry-point module should be taken from the actual source configuration.

## 8. Screenshots and Demonstration

The following section can be used to showcase the application's interface and functionality.

Add screenshots to a `screenshots/` directory in the repository and reference them below.

### Application Screenshots

<!-- Replace the placeholders with actual screenshots from the application. -->

| Application Interface | Screenshot |
|---|---|
| Dashboard | Add dashboard screenshot |
| Inventory Management | Add inventory screenshot |
| Risk Prediction | Add prediction screenshot |
| Forecasting | Add forecasting screenshot |

### Live Application

**Live Demo:** https://dukan-daar.vercel.app/

**GitHub Repository:** https://github.com/rohanshinde5/DukanDaar

## 9. AI Development Experience – Code0

Code0 was used as an AI-assisted development tool during the development of DukanDaar.

It supported the development workflow by helping with coding-related tasks, understanding implementation approaches, exploring solutions to technical problems, and improving development efficiency.

AI assistance was used as a supporting resource alongside manual development, testing, debugging, and integration of the different application components.

### Tasks Supported by Code0

The following are the development activities to document where Code0 was used:

1. **Frontend Development:** Assistance with understanding and implementing React components and frontend functionality.

2. **Backend Development:** Support in exploring Express.js implementation approaches and handling API-related development tasks.

3. **Debugging and Error Resolution:** Assistance in understanding error messages, identifying possible causes, and exploring solutions to development issues.

4. **API Integration:** Support in understanding communication between the frontend, backend, and the separate machine learning service.

5. **Code Improvement:** Assistance with reviewing existing code, understanding implementation alternatives, and refining code during development.

Code0 was used as a development assistant. The implementation, integration, testing, and final decisions remained part of the development process.

## 10. Future Improvements

Potential areas for further development include:

- Improving inventory analysis and reporting.
- Enhancing forecasting functionality.
- Expanding machine learning prediction capabilities.
- Adding more detailed business analytics.
- Improving application usability and performance.

## 11. Author

**Rohan Shinde**

B.E. Information Technology

GitHub: https://github.com/rohanshinde5

---

*DukanDaar is a software development project combining full-stack web development with machine learning-based business risk analysis.*
