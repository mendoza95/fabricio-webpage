# Personal Portfolio & Blog Website

A full-stack, bilingual (English and Spanish) personal portfolio and blog built with a decoupled architecture: a **Next.js** frontend deployed on **Vercel** and a **FastAPI** REST API backed by **MongoDB Atlas** and deployed on **Render**.

Live site: [fabriciomendoza.vercel.app](https://fabriciomendoza.vercel.app)

## Features

* **Bilingual Content (`en` / `es`)**: Full English and Spanish localization served dynamically across portfolio sections and blog posts.
* **Database-Driven Portfolio**: About Me, Experience, Education, Projects, Publications, and Global settings are stored in **MongoDB Atlas** and served through versioned REST endpoints (`/api/v1/...`).
* **Markdown / API-Powered Blog**: Language-specific blog posts fetched dynamically from the FastAPI backend (`/api/v1/posts/{lang}`).
* **Optimized Static Assets**: Portfolio images and logos are served directly from Next.js `public/images/` via Vercel's global CDN.
* **Responsive Design**: Built for seamless viewing across desktop, tablet, and mobile devices.

## Tech Stack

* **Frontend**: Next.js (App Router, TypeScript), React, Tailwind CSS — hosted on **Vercel**
* **Backend**: Python, FastAPI, Pydantic, Uvicorn — hosted on **Render**
* **Database**: MongoDB Atlas
* **Deployment & CI/CD**: Automatic deployments from GitHub to Vercel (frontend) and Render (backend)

## Project Structure

```text
my-personal-webpage/
├── frontend/                   # Next.js application (deployed on Vercel)
│   ├── public/
│   │   └── images/             # Static portfolio assets (profile.jpg, logos)
│   ├── src/                    # App pages, components, and API client logic
│   ├── next.config.ts          # Next.js configuration and env mapping
│   ├── package.json            # Frontend dependencies and scripts
│   └── .env.local              # Local frontend environment variables
├── backend/                    # FastAPI application (deployed on Render)
│   ├── app/
│   │   ├── api/
│   │   │   └── portfolio.py    # Portfolio API routes (/api/v1/...)
│   │   │   └── auth.py         # Authentication API routes
│   │   │   └── cv.py           # CV generation API routes
│   │   │   └── posts.py        # Post API routes
│   │   │   └── profile.py
│   │   ├── core/               # Config, CORS, and database connection
│   │   │   └── config.py
│   │   │   └── database.py
│   │   │   └── security.py
│   │   └── models/             # Pydantic schemas
│   │   │   └── portfolio.py
│   │   │   └── profile.py
│   │   │   └── user.py
│   │   └── templates/
│   │   │   └── cv.html         # HTML source code for PDF generation
│   │   └── main.py             # FastAPI entry point
│   ├── posts/                  # Blogging temporary data
│   ├── tests/                  # Unit and Integration test
│   ├── requirements.txt        # Python dependencies
│   └── .env                    # Local backend environment variables
└── README.md                   # Project documentation
└── Makefile                    # Automatate test and linting
```

## Local Setup and Installation

To run this project on your local machine, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/mendoza95/my-personal-webpage.git
    cd my-personal-webpage/backend
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python3 -m venv .backend
    source .backend/bin/activate
    ```

3.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Create a `.env` file** in the root directory for your email configuration. This is required for the contact form to work.
    ```
    MONGO_URI="mongodb+srv://<username>:<password>@<cluster>.mongodb.net/?retryWrites=true&w=majority"
    DATABASE_NAME="portfolio"
    SECRET_KEY="your_secret_key"
    ALLOWED_ORIGINS='["http://localhost:3000","[https://fabriciomendoza.vercel.app](https://fabriciomendoza.vercel.app)"]'
    ```

5.  **Start the FastAPI server:**
    ```bash
    uvicorn app.main:app --reload --port 8000
    ```
    The API will be available at `http://localhost:8000` and interactive Swagger docs at `http://localhost:8000/docs`.

6. **Open a new terminal, navigate to the frontend directory, and install dependencies:**
    ```bash
    cd frontend
    npm install
    ```

7. **Create a `.env.local` file inside `frontend/`:**
    ```
    API_URL="http://localhost:8000"
    ```

8. **Start the Next.js development server:**
    ```
    npm run dev
    ```