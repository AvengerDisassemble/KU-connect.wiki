# Backend (NodeJS)
1. The coding style shall follow the [JavaScript Standard Style](https://standardjs.com/rules).

# Frontend (React)

## 1. File Structure

```
src/
├─ assets/         # Static assets (images, fonts, etc.)
├─ components/     # Reusable UI components
├─ pages/          # Top-level components for each route
├─ hooks/          # Custom React hooks for shared logic
├─ styles/         # Global styles and Tailwind configuration
├─ utils/          # Helper functions and utility classes
├─ services/       # API calls and external service integrations (e.g., api.js)
├─ App.jsx         # Main application component
└─ main.jsx        # Entry point of the application

```

## 2. Naming Conventions
- **Components:** Use PascalCase and the .jsx file extension (e.g., Header.jsx, NoteCard.jsx).
- **Files & Helpers:** Use camelCase for all other files (e.g., formatDate.js, api.js).
- **Constants:** Use UPPER_CASE with underscores (e.g., API_BASE_URL).
- **Variables, Functions:** Use descriptive camelCase (e.g., userName, formatDate).
- **Booleans:** Prefix with is, has, or can (e.g., isUserLoggedIn).

## 3. Component Structure
- Use **functional components** (not class).
- Keep components small and focused.
- Order: imports → hooks/state → handlers → JSX return.

```jsx
import React, { useState } from "react";

function NoteCard({ title, content, onDelete }) {
const handleClick = () => onDelete();

return (
  <div className="note">
    <h1>{title}</h1>
    <p>{content}</p>
    <button onClick={handleClick}>Delete</button>
  </div>
);
}

export default NoteCard;
```

## 4. Styling
- Use **Tailwind CSS.**
- Class names should be readable and grouped logically.
- Use conditional classes with template strings.

```jsx
<button className={isActive ? "bg-blue-500" : "bg-gray-300"}>
  Click
</button>
```

## 5.Prop Types and Default Props

Use PropTypes for type-checking is optional but highly recommended.

```
import PropTypes from 'prop-types';

const MyComponent = ({ name, age }) => { /* ... */ };

MyComponent.propTypes = {
  // `name` is required
  name: PropTypes.string.isRequired,
  // `age` is optional
  age: PropTypes.number,
};
```

## 6. State & Hooks
- Use useState, useEffect, and other React hooks.
- Consider custom hooks for repeated logic.

## 7. Imports
Group imports in the following order:
1. React.
2. External libraries.
3. Local Files: Components, hooks, or utils from within the project.  

Consider configuring absolute imports (e.g., with a jsconfig.json file) to avoid long relative paths.


## 8. Event Handlers
- **Naming:** Use descriptive names prefixed with a verb (e.g., handleClick, handleSubmit, handleInputChange).
- **Placement:** Define handler functions above the JSX return statement. This separates logic from presentation.
