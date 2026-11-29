# Christina's Calender Widget

A custom pastel-themed desktop calender widget built with **Electron**, **HTML**, and **CSS**, styled with **Pixelify Sana** Google font.

## Preview
![Final Calendar Widget Preview](assets/preview.png)
![Final Calendar Widget Preview](assets/preview-on-mac.png)

## Visual 
- **Title**: A rounded capsule header displaying the widget title ('Christina's calendar).
- **Inner Card Container**: Holds the date and month with rounded corners, border styling, and a custom background
- **Date and Month Display**: Used 'Pixelify Sans' with white filling, pastel purple stroke, and spacing/line-height tuned so large numbers and full month names fit cleanly without overlapping.

## Design Process & Fixes
- **Title**: Expanded width beyond the initial fixed width and prevented line wrapping so the title doesn't break onto two lines.
- **Preventing text overflow & overlap**: Adjusted font sizes, letter spacing, and vertical spacing between my day and month.
- **Rounded inner container**: Added rounded corners and border colors to frame the inner date area cleanly

## Project Structure
- 'index.html' - Loads 'Pixelify Sans' from Google Fonts, links 'styles.css', and structures the title, day, and month elements.
- 'styles.css' - Controls layout, spacing, rounded corners, borders, and pixel font
- 'assets/' - Stores image assets; Background graphics and screenshots
