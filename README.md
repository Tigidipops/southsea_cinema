# Southsea Cinema

Southsea Cinema is a Flutter app for browsing films and saving cinema ticket bookings. It supports Android only.

## What the app does

- Shows films with screening details and lets you choose between one and five tickets.
- Adds tickets to a basket, where you can remove items and see the subtotal, service charge and total.
- Saves bookings and shows your past bookings.
- Lets you save your address, email address, patron number, newsletter preference and light or dark appearance.

## Screenshots

### Film list
Currently the Film list includes three movies: Deadpool, Resident Evil, and Interstellar.

![Film list](assets/images/film_list.jpeg)

### Basket
The Basket displays your current order and previous orders.

![Basket](assets/images/cinema_basket.jpeg)

### Settings
The Settings menu allows you to change your details in the system or swap the UI mode from dark to light and back.

![Settings](assets/images/cinema_settings.jpeg)

## Install and run

You need Flutter and Android Studio with an Android emulator configured.

From the project folder, install the dependencies:

```bash
flutter pub get
```

List the available Android emulators, start one, then run the app:

```bash
flutter emulators
flutter emulators --launch <emulator_id>
flutter run
```

## Run the tests

```bash
flutter test
```
