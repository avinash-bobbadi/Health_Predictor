# 🏥 Health Predictor & Doctor Appointment System

A full-stack backend project that combines **health prediction using AI/ML** with a **doctor appointment booking system**.
Built using Django REST Framework, this system supports patients and doctors with authentication, scheduling, and prediction services.

---

## 🚀 Features

### 👤 User Management

* User Registration & Login
* Profile Management
* Token-based Authentication

### 🧑‍⚕️ Doctor Module

* Create and manage doctor profiles
* Generate and manage available time slots
* View appointments (daily & upcoming)

### 📅 Appointment System

* Book appointments with doctors
* Cancel appointments
* Track upcoming and past appointments
* Doctor can update appointment status

### 🧠 Health Prediction

* Predict health conditions using ML models
* Store prediction history
* View past prediction details

---

## 🛠️ Tech Stack

* **Backend:** Django, Django REST Framework
* **Database:** MySQL
* **Authentication:** Token Authentication
* **ML Integration:** Scikit-learn (for predictions)
* **API Testing:** Postman

---

## 📂 Project Structure

```
Health_Predictor/
│
├── accounts/        # User authentication & profile
├── doctors/         # Doctor profiles & time slots
├── appointments/    # Booking system
├── predictions/     # ML prediction APIs
├── manage.py
└── Pipfile / requirements
```

---

## 🔑 API Endpoints

### 🔐 Authentication (`/api/accounts/`)

| Method | Endpoint     | Description       |
| ------ | ------------ | ----------------- |
| POST   | `/register/` | Register new user |
| POST   | `/login/`    | Login user        |
| GET    | `/profile/`  | Get user profile  |
| POST   | `/logout/`   | Logout user       |

---

### 🧑‍⚕️ Doctors (`/api/doctors/`)

#### Profile Management

| Method | Endpoint           | Description             |
| ------ | ------------------ | ----------------------- |
| POST   | `/create-profile/` | Create doctor profile   |
| GET    | `/check-profile/`  | Check if profile exists |
| GET    | `/my-profile/`     | Get own profile         |
| PUT    | `/update-profile/` | Update profile          |

#### Slot Management

| Method | Endpoint             | Description          |
| ------ | -------------------- | -------------------- |
| POST   | `/generate-slots/`   | Generate time slots  |
| GET    | `/my-slots/`         | View doctor slots    |
| POST   | `/add-slot/`         | Add single slot      |
| DELETE | `/delete-slot/<id>/` | Delete specific slot |
| DELETE | `/delete-slot/`      | Delete by date       |
| DELETE | `/delete-all-slots/` | Delete all slots     |

#### Public Endpoints

| Method | Endpoint                        | Description      |
| ------ | ------------------------------- | ---------------- |
| GET    | `/list/`                        | List all doctors |
| GET    | `/<id>/`                        | Doctor details   |
| GET    | `/<doctor_id>/available-slots/` | Available slots  |

---

### 📅 Appointments (`/api/appointments/`)

#### Patient

| Method | Endpoint            | Description          |
| ------ | ------------------- | -------------------- |
| POST   | `/book/`            | Book appointment     |
| GET    | `/my-appointments/` | View my appointments |
| DELETE | `/cancel/<id>/`     | Cancel appointment   |

#### Doctor

| Method | Endpoint                      | Description             |
| ------ | ----------------------------- | ----------------------- |
| GET    | `/doctor/appointments/`       | All doctor appointments |
| GET    | `/doctor/today/`              | Today’s appointments    |
| PATCH  | `/doctor/update-status/<id>/` | Update status           |

#### Common

| Method | Endpoint                               | Description           |
| ------ | -------------------------------------- | --------------------- |
| GET    | `/upcoming/`                           | Upcoming appointments |
| GET    | `/<id>/`                               | Appointment details   |
| GET    | `/check-slot/<slot_id>/`               | Slot availability     |
| GET    | `/doctor/<doctor_id>/available-slots/` | Slots for doctor      |

---

### 🧠 Predictions (`/api/predictions/`)

| Method | Endpoint    | Description              |
| ------ | ----------- | ------------------------ |
| POST   | `/predict/` | Predict health condition |
| GET    | `/history/` | Prediction history       |
| GET    | `/<id>/`    | Prediction detail        |

---

## ⚙️ Setup Instructions

Follow these steps to run the project locally.

---

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/avinash-bobbadi/Health_Predictor.git
cd Health_Predictor
```

---

### 2️⃣ Install Pipenv (if not installed)

```bash
pip install pipenv
```

---

### 3️⃣ Create Virtual Environment & Install Dependencies

If `Pipfile` and `Pipfile.lock` are present:

```bash
pipenv install
```

This will:

* Create a virtual environment
* Install all required dependencies automatically

---

### 4️⃣ Activate Virtual Environment

```bash
pipenv shell
```

---

### 5️⃣ Verify Installation (Optional)

```bash
pip list
```

You should see packages like:

* Django
* djangorestframework
* sklearn

---

### 6️⃣ Apply Database Migrations

```bash
python manage.py migrate
```

---

### 7️⃣ Create Superuser (Optional)

```bash
python manage.py createsuperuser
```

---

### 8️⃣ Run Development Server

```bash
python manage.py runserver
```

Server will start at:

```
http://127.0.0.1:8000/
```

---

### 9️⃣ Deactivate Virtual Environment

```bash
exit
```

---

## ⚠️ If Pipfile is NOT Working

You can install manually:

```bash
pip install django djangorestframework scikit-learn mysqlclient
```

---

## 💡 Notes

* Always activate environment using `pipenv shell` before running project
* Do not commit `.venv` or environment folders to GitHub
* Use `pipenv install <package>` to add new dependencies

---
--

## 🔐 Authentication

This project uses **Token Authentication**.
Include token in headers:

```
Authorization: Token <your_token>
```

---

## 📌 Future Improvements

* AI chatbot for health queries
* Video consultation system
* Payment integration
* Recommendation system for doctors

---

## 👨‍💻 Author

**Avinash Bobbadi**

---

## ⭐ Contribution

Feel free to fork this project and contribute!

---
