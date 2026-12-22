# Dental Desh API

REST API backend for Dental Desh, built with Express 5, TypeScript and MongoDB. It handles user accounts with email OTP verification, role-based access, profile management, site content, FAQs, contact messages and push notifications.

## Features

- **Authentication:** registration with email OTP, login, JWT access and refresh tokens, password change and reset
- **Roles:** `user`, `admin` and `superAdmin`
- **User management:** profile editing with image upload, plus user listing, blocking and deletion for admins
- **Content:** About, Privacy Policy, Terms and FAQ
- **Contact form:** delivered by email, with a notification to admins
- **Notifications:** saved to the database and pushed through Firebase Cloud Messaging
- **Stripe webhook:** signature verification is in place; payment event handling is not implemented yet

## Tech stack

| Area | Technology |
| --- | --- |
| Runtime and language | Node.js, TypeScript |
| Framework | Express 5 |
| Database | MongoDB with Mongoose |
| Validation | Zod |
| Authentication | JSON Web Tokens, bcrypt |
| Image uploads | Multer, Cloudinary |
| Email | Nodemailer (Gmail) |
| Push notifications | Firebase Admin SDK |
| Payments | Stripe |

## Getting started

### Prerequisites

- Node.js 20.19 or later
- Yarn 1.x
- A MongoDB database
- A Firebase project with a service account key
- Cloudinary and Stripe accounts
- A Gmail account with an app password

### Installation

```bash
git clone https://github.com/Rayhan108/dental-desh.git
cd dental-desh
yarn install
```

### Configuration

1. Create a `.env` file in the project root:

   ```env
   # Server
   NODE_ENV=development
   PORT=5000
   DATABASE_URL=mongodb://localhost:27017/dental-desh
   SERVER_URL=http://localhost:5000
   FRONTEND_URL=http://localhost:3000

   # Authentication
   BCRYPT_SALT_ROUNDS=12
   JWT_ACCESS_SECRET=
   JWT_REFRESH_SECRET=
   JWT_ACCESS_EXPIRES_IN=1d
   JWT_REFRESH_EXPIRES_IN=365d

   # Email (APP_PASSWARD is the spelling the code expects)
   SMTP_USER=
   APP_PASSWARD=
   SMTP_FROM=
   CONTACT_RECEIVER_EMAIL=

   # Cloudinary
   CLOUDINARY_CLOUD_NAME=
   CLOUDINARY_API_KEYS=
   CLOUDINARY_SECRET_KEYS=

   # Stripe
   STRIPE_SECRET_KEY=
   WEBHOOK_SECRET_KEY=
   ```

   `CONTACT_RECEIVER_EMAIL` is optional; contact messages go to `SMTP_USER` when it is not set.

2. Save your Firebase service account key as `firebase-admin-config.json` in the project root. The server does not start without it.

Both files are ignored by Git. Never commit them.

### Run the server

```bash
yarn dev
```

With the example configuration, the API is available at `http://localhost:5000/api/v1`.

## Scripts

| Command | Description |
| --- | --- |
| `yarn dev` | Start the development server with automatic restart |
| `yarn build` | Compile TypeScript to `dist/` |
| `yarn start` | Run the compiled server |
| `npx tsc --noEmit` | Type-check without producing output |

## Project structure

```text
src/
├── server.ts          # Database connection and server startup
├── app.ts             # Express app, CORS and global middleware
└── app/
    ├── builder/       # Search, filter and pagination for list endpoints
    ├── config/        # Environment variables
    ├── errors/        # AppError and error formatters
    ├── interface/     # Shared types
    ├── middleware/    # Authentication, validation, uploads, error handling
    ├── modules/       # Feature modules (routes, controller, services, model)
    ├── routes/        # Mounts each module under /api/v1
    ├── utils/         # Email, notifications and other helpers
    └── webhook/       # Stripe webhook
```

## API reference

All paths are relative to `/api/v1`. Protected endpoints require an `Authorization: Bearer <accessToken>` header. "Admin" means `admin` or `superAdmin`.

### Authentication

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/auth/register` | Public | Create an account and email an OTP (multipart) |
| POST | `/auth/regOtpVerify` | Public | Verify the registration OTP and receive tokens |
| POST | `/auth/resendOtp` | Public | Send a new registration OTP |
| POST | `/auth/login` | Public | Log in |
| POST | `/auth/admin/login` | Public | Log in to the admin panel |
| POST | `/auth/refresh-token` | Public | Get a new access token |
| POST | `/auth/changePassword` | Any signed-in user | Change password |
| POST | `/auth/forgotPass` | Public | Email a password reset OTP |
| POST | `/auth/verifyOtp` | Public | Verify the password reset OTP |
| POST | `/auth/resetPass` | Public | Set a new password |

OTPs expire after one minute.

### Users

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/user/my-profile` | Any signed-in user | Get your own profile |
| GET | `/user/profile` | Admin | Get your own admin profile |
| PATCH | `/user/edit-profile` | Any signed-in user | Update your profile (multipart) |
| DELETE | `/user/delete-profile` | Any signed-in user | Delete your account |
| GET | `/user/single/:id` | Public | Get a user by ID |
| GET | `/user/all` | Admin | List users |
| PATCH | `/user/block-user/:id` | Admin | Set `status` to `blocked` or `in-progress` |
| DELETE | `/user/delete-user/:id` | Admin | Delete a user |

### Content

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/about/retrive` | Public | Get the About text |
| POST | `/about/create-or-update` | Admin | Save the About text (`aboutUs`) |
| GET | `/privacy/retrive` | Public | Get the privacy policy |
| POST | `/privacy/create-or-update` | Admin | Save the privacy policy (`privacyPolicy`) |
| GET | `/terms/retrive` | Public | Get the terms |
| POST | `/terms/create-or-update` | Admin | Save the terms (`termsCondition`) |

### FAQ and contact

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/faq/allFaq` | Public | List FAQs |
| GET | `/faq/single-faq/:id` | Public | Get one FAQ |
| POST | `/faq/create-faq` | Admin | Create an FAQ (`Ques`, `Answere`) |
| PATCH | `/faq/update-faq/:id` | Public | Update an FAQ |
| DELETE | `/faq/delete-faq/:id` | Public | Delete an FAQ |
| POST | `/contact/send-message` | Public | Send a message (`subject`, `email`, `message`) |

### Stripe webhook

Stripe events are received at `POST /webhook/stripe`, outside the `/api/v1` prefix.

### Multipart requests

`/auth/register` and `/user/edit-profile` accept `multipart/form-data` with two fields:

- `image`: an optional image file, up to 5 MB
- `body`: the remaining data as a JSON string

```bash
curl -X POST http://localhost:5000/api/v1/auth/register \
  -F 'image=@avatar.png' \
  -F 'body={"fullName":"Jane Doe","email":"jane@example.com","password":"Example@123","contact":"0123456789","location":"Dhaka","dob":"1995-01-01","fcmToken":"device-token"}'
```

### List parameters

`/user/all` and `/faq/allFaq` accept `search`, `page` (default 1) and `limit` (default 10). Any other parameter filters by the field of that name.

### Response format

Success:

```json
{
  "success": true,
  "message": "Profile retrive successfully!",
  "statusCode": 200,
  "data": {}
}
```

Errors also include `err` and `stack` fields; `stack` is only filled in when `NODE_ENV` is `development`.

```json
{
  "success": false,
  "message": "This user is not found!",
  "errorSources": [{ "path": "", "message": "This user is not found!" }]
}
```

## Deployment

`vercel.json` configures the project for Vercel, with `src/server.ts` as the entry point. Set the environment variables in the Vercel project settings and make sure `firebase-admin-config.json` is available to the deployment, since it is not in the repository.

Add your frontend's URL to the CORS `origin` list in `src/app.ts` before deploying.

## License

MIT
