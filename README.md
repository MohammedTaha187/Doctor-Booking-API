# Doctor Booking API

A REST API for clinic appointment booking, built on Laravel 13. Patients search doctors by specialty and availability, book a slot, pay, and leave a review. Doctors publish their working hours. Admins manage both.

## Architecture

- **Service and repository layers**, so controllers stay thin and business rules live in one place.
- **Role-based access control** with `spatie/laravel-permission`: patient, doctor, admin.
- **Slot management** that rejects overlapping bookings and keeps booking and payment consistent.
- **Payment webhooks** with transaction records, so a booking is only confirmed when the provider confirms the charge.
- **JWT authentication** for the API, with roles assigned at registration.

## Database

Fourteen migrations define the schema. The core tables are `doctors`, `specialties`, `time_slots`, `appointments`, `payments` and `reviews`, plus `locales` and `translations` for localized content and `settings` for runtime configuration.

```mermaid
erDiagram
    User ||--o{ Appointment : "books as patient"
    User ||--o| Doctor : "has profile"
    Doctor ||--o{ TimeSlot : defines
    Doctor ||--o{ Appointment : receives
    Doctor }|--|| Specialty : "belongs to"
    Appointment ||--|| Payment : "is paid by"
    Appointment ||--o{ Review : "is reviewed in"
    Appointment }|--|| TimeSlot : uses
```

## Running it

Requires Docker.

```bash
git clone https://github.com/MohammedTaha187/Doctor-Booking-API.git
cd Doctor-Booking-API
cp .env.example .env
./vendor/bin/sail up -d
./vendor/bin/sail composer install
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan jwt:secret
./vendor/bin/sail artisan migrate --seed
```

## API documentation

- Generate the Scribe docs with `./vendor/bin/sail artisan scribe:generate`, then open `/api/documentation`.
- `Doctor-Booking-Api.postman_collection.json` in the repository root includes the Admin, Doctor and Patient flows with variables already wired up.

## Testing

```bash
./vendor/bin/sail test
```

## Author

Mohammed Taha, backend developer, Cairo.
