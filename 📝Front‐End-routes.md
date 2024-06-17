# Front-End Routes Overview

## Landing Page
A beautifully designed **Landing Page** where users can log in to their accounts.
```javascript
path: "login",
element: <LoginFormPage />,

Signup Page
A fully designed Signup Page where new users can register for an account.
path: "signup",
element: <SignupFormPage />,

Server View Layout
The ServerViewLayout route is the core of the application. All components are rendered within the ServerViewLayout component.
path: "/",
element: <ServerViewLayout />,

404 Page
Any other entered path that is not part of the application will display a whimsical message.
path: "*",
element: <h1>{"The page you're looking for is not in this castle."}</h1>
   