# TJCountAI Android

A lightweight Android WebView wrapper for the hosted TJCountAI app.

## Hosted app
https://01a27409-70a7-a061-8be0-af204ab939c0.share.connect.posit.cloud

## Build APK
Push this project to the `main` branch. GitHub Actions builds a debug APK and
uploads it as the `TJCountAI-APK` artifact.

## Features
- Opens the public TJCountAI web app.
- JavaScript and DOM storage enabled for the Shiny application.
- Supports image file selection from Android through the WebView file chooser, including camera capture saved through AndroidX FileProvider.
- Includes TJCountAI launcher icon resources.

## Notes
The app requires an internet connection. AI detection runs on the hosted service.
