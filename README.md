# Auction House – Semester Project 2

Auction House is a responsive online auction platform built as part of the Noroff Front-End Development Semester Project 2.

The application allows visitors to browse auction listings and registered users to create listings, place bids, manage their profiles, and keep track of their available credits.

**Live Demo:** https://auctionhouse-sem2.netlify.app/

## Features

### Public Features
- Browse active auction listings.
- Search listings by title and description.
- Filter listings by category.
- View individual listing details.
- View bid history.

### Registered User Features
- Register and log in.
- Log out securely.
- View profile information and available credits.
- Update profile avatar.
- Create auction listings.
- Place bids on other users' listings.
- View and manage personal listings.

## Improvements Made

The project was refined to improve security, form handling, and code consistency.

### Improved API Key Handling
API key handling was improved across authentication-related functionality. The application retrieves and stores the API key consistently rather than relying on hardcoded values.

### Improved Listing Form Validation
Listing form validation was improved to check required fields, future auction end dates, and valid image URLs. Submission handling was also improved to prevent repeated submissions while a request is processing.

### Code Formatting
Prettier was used to format project files consistently, improving readability and maintainability.

## Technologies

- HTML5
- Tailwind CSS
- JavaScript (ES modules)
- Noroff Auction API
- localStorage
- Netlify
- Prettier

## Getting Started

### Prerequisites
- Node.js and npm.
- A modern web browser.
- Visual Studio Code (recommended).
- Live Server extension or another local static server.

### Installation

Clone the repository:

```bash
git clone https://github.com/JulieSunde/SemesterProject2-Auction.git
```

Navigate to the project directory:

```bash
cd SemesterProject2-Auction
```

Open the project in Visual Studio Code and start the application using Live Server by opening `index.html` and selecting **Open with Live Server**.

The application uses JavaScript ES modules and should be opened through a local server rather than directly as a file.

## API

This project uses the [Noroff Auction API](https://docs.noroff.dev/docs/v2/auction-house/listings) for authentication, user profiles, listings, and bidding.

## Project Links

- **GitHub repository:** https://github.com/JulieSunde/SemesterProject2-Auction
- **Live application:** https://auctionhouse-sem2.netlify.app/

## Design 

- **Figma prototype:** [View design](https://www.figma.com/site/C4aj2dSz2AMAYixTzuZ69Q/Untitled?node-id=3-53&t=eDMpXH66XB1oP8eJ-1)

## User Stories

- Visitors can browse auction listings without registering.
- Visitors can search for listings.
- Users with a valid Noroff student email can register.
- Registered users can log in and log out.
- Registered users can view their profile and credits.
- Registered users can update their avatar.
- Registered users can create auction listings.
- Registered users can place bids on other users' listings.
- Users can view bid history for auction listings.

## Author

Created as part of the Noroff Front-End Development Semester Project 2.

## License

This project was created for educational purposes.
