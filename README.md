# RentNest – Online Rental Booking Platform

A local full-stack rental booking project built with **React + Vite**, **Python Flask**, **MySQL**, and **Razorpay**. The Flask backend follows the `ecom037` pattern: route handlers are declared with `@app.route()`, MySQL is accessed from Flask, and login state is stored in Flask server-side sessions.

## What is included

- Tenant and property-owner registration/login with hashed passwords and email OTP verification before account creation.
- Server-side Flask session, `/auth/me` session check, protected frontend routes, and logout.
- Property listing, search, property details, and owner property creation with image upload.
- Tenant booking request with move-in date and duration.
- Owner dashboard to approve/reject requests.
- Razorpay checkout for the one-month rental advance **only after owner approval**.
- Backend Razorpay signature verification before marking a booking paid.

## 1. MySQL setup

1. Start MySQL Server.
2. Open MySQL Workbench or the MySQL command line.
3. Run `backend/data.sql` (it creates the `rentnest` database and all required tables).

## 2. Backend setup (Windows PowerShell)

```powershell
cd RentNest_Project\backend
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `.env` and set your MySQL password and Razorpay **test** Key ID/Key Secret. For email OTP, configure `MAIL_USERNAME` with your Gmail address and `MAIL_PASSWORD` with a Google **App Password** (not your normal Gmail password). Enable 2-Step Verification on the Google account, create an App Password in Google Account security settings, and paste the 16-character value without spaces. Keep all credentials only in backend `.env`; never put secrets in React code or commit `.env` to GitHub.

```powershell
python app.py
```

Flask runs at `http://localhost:5000`. Test `http://localhost:5000/` in your browser; it should return the API status JSON.

## 3. Frontend setup (open a second terminal)

```powershell
cd RentNest_Project\frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## 4. Test the complete flow

1. Register one account as **Property owner** and another as **Tenant**. Enter an email address, click **Send email OTP**, check the inbox (and Spam folder), enter the six-digit code within five minutes, click **Verify OTP**, then complete registration. Use two different email addresses.
2. Login as the owner and add a rental property.
3. Logout, then login as the tenant and browse properties.
4. Open a property, select a future move-in date and rental duration, and send the booking request.
5. Logout and login as the owner. Open Owner dashboard and approve the request.
6. Logout and login as the tenant. Open My bookings and select **Pay rental advance**.
7. Complete Razorpay test checkout. The backend verifies the payment signature and changes payment status to `paid`.

## Important notes

- The payment amount in this demo is **one month of rent as an advance**. Change the business rule in `backend/app.py` if your project requires a different booking deposit.
- Razorpay test credentials are required for checkout. Without them, browsing, authentication, property listing and booking approval still work, but payment creation returns a clear configuration error.
- The owner role is used instead of the old e-commerce `admin` role. `/admin/login` is retained as a compatibility route for the ecom037-style pattern.
- The frontend intentionally uses the Flask session cookie as the source of truth. `localStorage` is not used as authentication, so clearing or tampering with browser storage cannot bypass backend authorization.
- Flask debug mode and non-secure cookies are for localhost development only. Use HTTPS, secure cookies, a strong secret key, and production server settings before deployment.
- Email OTP is sent through Gmail SMTP. OTPs expire after five minutes, resend is limited to once per minute per session, and verification allows at most five incorrect attempts. Email sending requires valid SMTP/App Password configuration in `.env`.

## API routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | API health check |
| POST | `/otp/send` | Send registration OTP to email |
| POST | `/otp/verify` | Verify registration OTP |
| POST | `/user/create` | Register verified tenant or owner |
| POST | `/user/login` | Tenant login |
| POST | `/admin/login` | Owner login |
| GET | `/auth/me` | Read current session |
| POST | `/user/logout` | Clear session |
| GET | `/properties` | Browse/search available properties |
| GET | `/properties/<id>` | Property details |
| POST | `/admin/additem` | Owner creates property (multipart form) |
| GET | `/owner/properties` | Owner's listings |
| PUT/DELETE | `/admin/update/<id>`, `/admin/delete/<id>` | Update/delete owner's property |
| POST | `/bookings` | Tenant requests a booking |
| GET | `/user/bookings` | Tenant's bookings |
| GET | `/owner/bookings` | Owner's booking requests |
| PUT | `/owner/bookings/<id>/approve` | Approve booking |
| PUT | `/owner/bookings/<id>/reject` | Reject booking |
| POST | `/payment` | Create Razorpay order for approved booking |
| POST | `/payment/verify` | Verify Razorpay signature and mark paid |

## Project structure

```text
RentNest_Project/
├── backend/
│   ├── app.py
│   ├── mail_service.py
│   ├── otp_utils.py
│   ├── data.sql
│   ├── requirements.txt
│   ├── .env.example
│   ├── static/uploads/
│   └── (created at runtime) flask_session/
└── frontend/
    ├── index.html
    ├── package.json
    └── src/
        ├── App.jsx
        ├── api.js
        ├── main.jsx
        └── style.css
```
