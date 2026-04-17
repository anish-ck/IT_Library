# Student Library App

A production-style Expo React Native application for student library operations, backed by Supabase for data and Firebase Authentication for sign-in.

## Overview

This project provides a mobile-first library experience where students can:

- Browse and search catalog books
- View complete book details
- Borrow and return books
- Submit and update ratings/reviews
- Manage a profile tied to a university registration number

The app is designed for a controlled student workflow using registration number based authentication.

## Key Features

- Secure sign-in and account creation flow
   - Registration number + password login
   - Registration number is mapped to institutional email format (`<regNo>@klu.ac.in`)
- Student catalog browsing
   - Search by title, author, and accession number
   - Structured card and detail view UI
- Borrow management
   - Borrow books with dates
   - Track active borrows in My Books
   - Return workflow support
- Review system
   - Star-based rating input
   - Add/update review comments per user/book

## Tech Stack

- Expo SDK 54
- React Native + TypeScript
- React Navigation (native stack + bottom tabs)
- Zustand (lightweight app state)
- Firebase Authentication (email/password)
- Supabase (PostgreSQL + REST)

## Project Structure

```text
student-library-app/
   src/
      components/     # Reusable UI building blocks
      screens/        # App screens (auth + tabs)
      navigation/     # Stack/tab navigator configuration
      services/       # Supabase data operations
      store/          # Local state stores
      lib/            # Environment + client initializers
      theme/          # Theme tokens and style constants
      types/          # Shared TypeScript models
   supabase/
      schema.sql      # Database schema and policies reference
```

## Prerequisites

- Node.js 20 or newer
- npm
- Expo runtime (Expo Go or emulator/device)
- Supabase project with schema applied
- Firebase project with Email/Password sign-in enabled

## Environment Configuration

Create a `.env` file in `student-library-app/` and add:

```env
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

EXPO_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_firebase_project_id
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
EXPO_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id
```

## Getting Started

From the `student-library-app/` directory:

```bash
npm install
npm run typecheck
npm run start
```

Open the app using:

- Expo Go (QR scan)
- Android emulator
- iOS simulator (macOS)

## Database Notes

Primary tables used by the app:

- `books`
- `users`
- `reviews`
- `borrow_records`

CSV source data and SQL batch utilities are available in the workspace root:

- `tabula-lib_books.csv`
- `sql_batches/`
- `generate_book_sql_batches.ps1`

## Authentication Flow

- User enters registration number (10 or 11 digits) and password.
- App converts registration number to institutional email format.
- Firebase signs in with email/password.
- Profile record is synced to Supabase `users` table.

## Scripts

- `npm run start` - start Expo development server
- `npm run android` - run on Android
- `npm run ios` - run on iOS
- `npm run web` - run web build
- `npm run typecheck` - run TypeScript type checks

## Build and Quality Recommendations

- Keep Supabase policies strict for production environments.
- Validate user-input registration numbers at screen and service layers.
- Add test coverage for auth mapping and borrow/review write flows.
- Use EAS builds for release deployment.

## License

This project is intended for academic/internal use unless otherwise specified by the repository owner.
