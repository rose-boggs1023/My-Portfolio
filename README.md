# Web-Dev-Project-3

## Accessibility Improvements

- Fixed navigation links to ensure every link has accessible text.
- Updated text and background colors to match the new emerald and ivory color palette.
- Added labels to all contact form fields.
- Added instructions using `aria-describedby` to help users understand the form requirements.
- Grouped contact form fields using a `fieldset` and `legend`.
- Added required-field and email format validation.
- Added accessible error messages using `aria-live="polite"`.
- Used `aria-invalid` to identify fields with errors.
- Added keyboard focus indicators for navigation links, form fields, and project links.
- Added descriptive alternative text to the profile image.

## Gestalt Design Principles

- **Proximity:** Related content is grouped together in sections and Bento cards to help visitors understand which information belongs together.
- **Similarity:** Consistent colors, fonts, spacing, navigation styles, and card designs across all three pages create a unified visual experience.

## Color Palette

- **Primary:** `#123D30` (Emerald Green)
- **Secondary:** `#B99B62` (Muted Gold)
- **Background:** `#F7F1E7` (Warm Ivory)
- **Text:** `#2F342D` (Dark Green-Gray)
- **White:** `#FFFFFF`
- **Rose:** `#D9A9B2` (Dusty Rose)
- **Lavender:** `#B8A6D9`
- **Sage:** `#A5AD8A`

## Design Improvements

- Created a Bento Grid layout for the homepage.
- Added cards for the introduction, about section, projects, skills, interests, and contact information.
- Added a circular profile image with a decorative border.
- Updated the header with a professional subtitle.
- Styled navigation links as rounded tabs.
- Added hover effects and active-page highlighting to navigation.
- Added responsive navigation spacing for mobile screens.
- Updated the footer to match the emerald-and-gold theme.
- Added consistent heading styles and decorative gold underlines.
- Improved page spacing, card borders, rounded corners, and shadows.
- Added subtle hover animations to cards and navigation links.
- Applied consistent styling across the portfolio pages.

## Projects Page Improvements

- Organized four web development projects into individual project cards.
- Added descriptions explaining the purpose of each project.
- Added View Project links to open each project.
- Used CSS Grid to display two project cards per row on larger screens.
- Added a single-column layout for mobile devices.
- Styled project cards with rounded corners, emerald headings, and subtle shadows.
- Added hover animations to project cards and links.
- Added visible keyboard focus indicators to project links.

## Milestone 3: JavaScript Functionality

### DOM Manipulation
- Added a Show More / Show Less button using JavaScript.
- Used `querySelector()` to select page elements.
- Used `addEventListener()` to respond to button clicks.
- Used the `hidden` property to show and hide additional content.
- Content appears and disappears without reloading the page.

### Form Validation
- Added JavaScript validation for the contact form.
- Prevented form submission when required fields are empty or the email address is invalid.
- Displayed accessible error messages directly on the page.
- Used `aria-invalid` to identify fields with errors.
- Automatically cleared error messages when fields are corrected.
- Moved keyboard focus to the first invalid field.
- Tested validation with empty and correctly completed fields.

### API Fetch
- Connected to the free Open-Meteo weather API.
- Displayed current weather information for St. Louis, Missouri.
- Updated the API coordinates to latitude `38.6270` and longitude `-90.1994`.
- Retrieved temperature, humidity, wind speed, and update time.
- Added error handling to display a message if weather data cannot be loaded.

### Responsive Design
- Used CSS Grid for the homepage Bento layout.
- Added media queries to adjust the layout for smaller screens.
- Adjusted navigation spacing and font sizes for mobile devices.
- Made the Projects page responsive with two columns on larger screens and one column on mobile.
- Tested the website using browser mobile-device emulation.
