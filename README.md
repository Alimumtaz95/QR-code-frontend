# QR Code Frontend Project

This is a small frontend project that builds a responsive QR code card layout using HTML and CSS.

## Project Description

The page displays a centered card with a QR code image, a heading, and supporting text. The design is intended to match a Frontend Mentor-style card layout with a light blue background and a white central card.

## What is included

- `index.html` — the main page containing the HTML structure and embedded CSS styles.
- `images/` — a folder containing the QR code image and favicon.

## Features implemented

- Centered card layout using CSS Flexbox
- Responsive card width with `max-width` and percentage-based sizing
- Light blue page background matching the design
- Rounded card corners and clean visual styling
- Responsive QR code image with `max-width: 100%` and `height: auto`
- Centered text alignment for title and paragraph

## Current status

- The main layout is complete and centered on the screen.
- The card and text styling are close to the intended design.
- The QR code image is responsive and scales correctly inside the container.

## Notes

- The current project uses inline CSS inside `index.html`.
- The image path should use a relative path like `images/image-qr-code.png` when opening the page locally.

## How to use

1. Open `index.html` in a browser.
2. If the image does not appear, verify that the `images/` folder contains `image-qr-code.png`.

## Suggestions for improvement

- Add more detailed card styling, such as padding, box shadow, and a blue image wrapper.
- Move CSS to a separate file for better maintainability.
- Add more responsive breakpoints for smaller screen sizes.
