# 🚀 FastAPI Social Media Application

A simple social media application built using **FastAPI and Streamlit**, featuring user authentication, media uploads, and a social feed.

Users can register, log in, upload images or videos with captions, view posts in the feed, and delete their own posts.

## ✨ Features

- **User Authentication:** Registration and JWT-based login.
- **User Management:** User profile and authentication management.
- **Media Upload:** Upload images and videos.
- **Cloud Storage:** ImageKit integration for media storage.
- **Social Feed:** View uploaded posts with captions and user details.
- **Post Management:** Delete your own posts.
- **API Documentation:** Interactive Swagger UI.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.11+ | Programming language |
| FastAPI | Backend REST API |
| Streamlit | Frontend UI |
| FastAPI Users | Authentication and user management |
| SQLAlchemy | Database ORM |
| SQLite | Database |
| ImageKit | Cloud media storage |
| Uvicorn | ASGI server |
| UV | Python package management |

## 📂 Project Structure

```text
FastAPI-demo-project/
│
├── app/
│   ├── app.py
│   ├── db.py
│   ├── schemas.py
│   ├── users.py
│   └── images.py
│
├── src/
│   └── fastapi/
│
├── frontend.py
├── main.py
├── pyproject.toml
├── uv.lock
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/saurdfsafd/FastAPI-demo-project.git
cd FastAPI-demo-project
```

### 2. Install UV

```bash
pip install uv
```

### 3. Create virtual environment

```bash
uv venv
```

Activate the environment:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
uv sync
```

### 5. Configure environment variables

Create a `.env` file in the project root and configure the credentials required by your application.

```env
IMAGEKIT_PUBLIC_KEY=your_public_key
IMAGEKIT_PRIVATE_KEY=your_private_key
IMAGEKIT_URL_ENDPOINT=your_url_endpoint
```

Add any database or authentication settings required by your configuration.

**Important:** Never commit your actual credentials or `.env` file.

## ▶️ Run the Application

### Start FastAPI Backend

```bash
uv run python main.py
```

Backend URL:

http://127.0.0.1:8000

### Start Streamlit Frontend

Open another terminal:

```bash
uv run streamlit run frontend.py
```

Frontend URL:

http://localhost:8501

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/jwt/login` | User login |
| POST | `/upload` | Upload image/video |
| GET | `/feed` | Retrieve social feed |
| DELETE | `/posts/{post_id}` | Delete a post |
| GET | `/users/me` | Retrieve current user |

Additional authentication endpoints are available for password reset and email verification.

## 📖 API Documentation

FastAPI automatically generates interactive API documentation.

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## 🔒 Security

- JWT-based authentication.
- Protected API endpoints.
- User-specific post deletion permissions.
- Environment-based credential management.

## 👨‍💻 Author

**Saurabh Mohole**

GitHub: [@saurdfsafd](https://github.com/saurdfsafd)

---

⭐ If you find this project useful, consider giving the repository a star!
