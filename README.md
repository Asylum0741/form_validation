# User Registration & Sign-In System

A complete user registration and authentication system built with HTML, CSS, and JavaScript. Features comprehensive form validation, password strength checking, and localStorage data persistence.

## Features

### Registration Form
- **User Information**: First name, last name, email, date of birth
- **Password Security**: Strong password validation with real-time strength indicator
- **Form Validation**: Real-time validation with error messages
- **Data Storage**: All registration data saved to browser's localStorage
- **Terms Agreement**: Required terms and conditions checkbox

### Sign-In Form
- **User Authentication**: Email and password validation against registered users
- **Success Alerts**: Welcome message after successful sign-in
- **Error Handling**: Clear error messages for invalid credentials
- **Navigation**: Easy links between registration and sign-in pages

### Technical Features
- **Responsive Design**: Works on all device sizes
- **Password Toggle**: Show/hide password functionality with SVG icons
- **Local Storage**: Persistent data storage without backend
- **Validation**: Comprehensive client-side validation
- **User Experience**: Clean, modern interface with smooth interactions

## Files Structure

```
registration-form/
├── index.html          # Registration form
├── signin.html         # Sign-in form
├── style.css          # Styling for both forms
├── script.js          # Registration form logic
├── signin.js          # Sign-in form logic
└── README.md          # This documentation
```

## How to Use

### Registration
1. Open `index.html` in your browser
2. Fill in all required fields:
   - First name (minimum 2 characters, letters only)
   - Last name (minimum 2 characters, letters only)
   - Valid email address
   - Strong password (8+ characters, uppercase, lowercase, number, special character)
   - Date of birth
3. Agree to terms and conditions
4. Click "Register Now"
5. Data will be saved to localStorage

### Sign-In
1. Open `signin.html` in your browser
2. Enter your registered email and password
3. Click "Sign In"
4. You'll see a welcome message if credentials are correct

### View Stored Data
- On the registration page, click "Show Stored Data" to see all registered users
- Click "Clear All Data" to remove all registration data

## Browser Compatibility
- Chrome (recommended)
- Firefox
- Safari
- Edge

## Security Note
This is a demonstration project. In production:
- Never store passwords in plain text
- Implement proper backend authentication
- Use HTTPS for data transmission
- Add additional security measures

## Local Storage Structure
Registration data is stored as JSON array in localStorage under key `registrationData`:
```json
[
  {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "password": "hashed_password",
    "dob": "1990-01-15",
    "registrationDate": "2024-01-15T10:30:00.000Z"
  }
]
```

## Testing
- Test all form validations by entering invalid data
- Verify password strength indicator updates in real-time
- Register multiple users and test sign-in functionality
- Check data persistence after page refresh
- Test responsive design on different screen sizes
