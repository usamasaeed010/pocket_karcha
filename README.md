<img src="assets/images/app_icon.png" width="112" alt="Pocket Karcha app icon">

# Pocket Karcha

A personal expense tracker built for Pakistan, in Urdu and English. Record what you gave and what you got, keep a running balance with each person, and attach the receipt when you need proof later.

Flutter, Riverpod, Firebase and Supabase. Runs on Android and iOS.

## What it does

- **Transactions**: You Gave and You Got entries with a category, date, note, linked person and receipt photo. The labels can switch to Credit and Debit, Cash In and Cash Out, or Income and Expense.
- **Dashboard**: balance, income and spending for the day, week or month.
- **History**: search, sort and date grouping, on the same period filter as the dashboard.
- **People**: a running balance per person, added from phone contacts. This list stays on the device.
- **Calculators**: EMI, flat-rate and reducing-balance loans, SIP, fixed deposit, markup, break-even and profit margin.
- **Localisation**: the full interface in Urdu or English, PKR by default, and phone numbers that start at +92.

## How it is built

```
lib/
  core/       theme, routes, strings, formatters, image compression
  data/       models and repositories for auth, categories and expenses
  services/   Firebase, Firestore, Supabase Storage and preferences
  providers/  Riverpod providers between the interface and the repositories
  features/   one folder per area: auth, home, history, people, expenses, calculators, settings
  shared/     reusable widgets
```

- Transactions stream from Firestore, so a new entry shows up on every screen that watches it.
- [`firestore.rules`](firestore.rules) limits each user to their own profile and expenses, and denies everything else.
- Receipts and avatars are compressed on the device before they are uploaded.

## Run it

You need Flutter with Dart 3.11.5 or newer, plus your own Firebase and Supabase projects.

```bash
git clone https://github.com/usamasaeed010/pocket_karcha.git
cd pocket_karcha
flutter pub get
flutterfire configure
flutter run
```

1. In Firebase, turn on Email/Password sign-in, create a Firestore database and deploy `firestore.rules`.
2. In Supabase, create a `pocket-karcha` storage bucket, then set the project URL and publishable key in `lib/core/constants/supabase_config.dart`.

Built by [Usama Saeed](https://github.com/usamasaeed010).
