# Gardenflow email confirmation page

This folder contains a standalone, dependency-free landing page for the email
confirmation flow. It contains no application source code, Supabase keys, or
other secrets, so only this page needs to be copied to a separate public
repository.

## Publish with GitHub Pages

1. Create a **public** GitHub repository named `gardenflow-confirmation`.
2. Copy `index.html` to the root of that repository.
3. In the repository, open **Settings → Pages** and publish from the `main`
   branch and `/ (root)`.
4. Wait until `https://zysek11.github.io/gardenflow-confirmation/` is publicly
   reachable before changing the app or Supabase redirect settings.

The public repository contains only this static page. Do not copy the Flutter
application, its configuration files, or any keys into it.

## Connect Supabase after the page is live

In **each** Supabase project (dev and prod):

1. Set **Authentication → URL Configuration → Site URL** to
   `https://zysek11.github.io/gardenflow-confirmation/`.
2. Add that same exact URL under **Redirect URLs / Additional Redirect URLs**.
3. Keep `com.gardenflow.lab://auth-callback` in the allow-list for app versions
   that still redirect directly to the mobile app.
4. Keep the confirmation email template's link as `{{ .ConfirmationURL }}`.

Then update `AppConfig.emailConfirmationRedirectUri` in the Flutter app to
`https://zysek11.github.io/gardenflow-confirmation/`.

The landing page reports confirmation on desktop and gives mobile users an
app link carrying the one-time PKCE code. The app exchanges that code using the
PKCE verifier already stored on the device that initiated registration. If a
user confirms on a different device, the email is confirmed on the account but
the app session cannot be transferred; they can open the app and sign in.
