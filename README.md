# oddball-code-challenge-repo-1755114405573

# Coding Challenge

## Problem Description
You are tasked with building a small form management application for a federal agency's website. The application should allow users to create, validate, and submit forms. The forms should follow a predefined schema and must be accessible in compliance with Section 508 standards. 

### Features:
1. **Dynamic Form Generation**: Users can create forms based on a JSON schema provided in the application.
2. **Data Validation**: Implement validation rules that ensure the data entered into the forms meets specific criteria.
3. **Form Submission**: A secure API endpoint should be developed to handle form submissions.

## Requirements
- Build the frontend using React and ensure the UI is compliant with the VA Design System.
- Implement the backend using Ruby on Rails.
- Use RESTful APIs for communication between the frontend and backend.
- Ensure all forms are accessible and follow WCAG guidelines.

## Technical Specifications
- **Frontend**: 
  - React (Use functional components and hooks)
  - CSS Modules or styled-components for styling
  - JSON Schema Form library for dynamic form generation (e.g., `react-jsonschema-form`)

- **Backend**:
  - Ruby on Rails (Use Rails 6 or later)
  - Implement a RESTful API for form submission
  - Use PostgreSQL as the database

- **Testing**:
  - Ensure that your code is well-tested (unit tests for backend and frontend)
  - Use tools like Jest for React and RSpec for Rails

## Evaluation Criteria
- **Functionality**: Does the application meet the specified requirements?
- **Code Quality**: Is the code well-organized and maintainable?
- **Testing**: Are there sufficient tests for both frontend and backend?
- **Accessibility**: Does the application adhere to accessibility standards?
- **Performance**: Is the application optimized for speed?

## Submission Instructions
1. Fork this repository to your own GitHub account.
2. Implement the required features and fix the existing bugs in the provided starter code.
3. Ensure your code is well-documented and includes a README with instructions on how to run the application.
4. Once completed, submit a Pull Request to this repository with a description of your changes.

## Starter Code
In this repository, you will find the following starter files that contain some bugs you will need to fix:

### `frontend/src/App.js`
```javascript
import React from 'react';
import FormComponent from './FormComponent';

function App() {
    return (
        <div className="App">
            <h1>Form Management Application</h1>
            <FormComponent />
        </div>
    );
}

export default App;
```

### `frontend/src/FormComponent.js`
```javascript
import React, { useState } from 'react';
import { Form, Field } from 'react-jsonschema-form';

const schema = {
    title: "A registration form",
    type: "object",
    properties: {
        name: { type: "string", title: "Name", default: "A name" },
        age: { type: "integer", title: "Age", default: 18 },
        email: { type: "string", format: "email" }
    }
};

const FormComponent = () => {
    const [formData, setFormData] = useState({});

    const onSubmit = ({ formData }) => {
        fetch('/api/forms', {
            method: 'POST',
            body: JSON.stringify(formData),
            headers: {
                'Content-Type': 'application/json'
            }
        }).then(response => response.json())
          .then(data => console.log('Success:', data))
          .catch((error) => console.error('Error:', error));
    };

    return (
        <Form schema={schema} onSubmit={onSubmit} formData={formData}>
            <div>
                <button type="submit">Submit</button>
            </div>
        </Form>
    );
};

export default FormComponent;
```

### `backend/app/controllers/forms_controller.rb`
```ruby
class FormsController < ApplicationController
    def create
        form_data = params.require(:form_data).permit(:name, :age, :email)
        # Save form_data to database
        render json: { message: 'Form submitted successfully!' }, status: :created
    rescue ActiveRecord::RecordInvalid => e
        render json: { error: e.message }, status: :unprocessable_entity
    end
end
```

### `backend/config/routes.rb`
```ruby
Rails.application.routes.draw do
  resources :forms, only: [:create]
end
```

### Notes
- There are intentional bugs in the starter files. Make sure to identify and resolve them during your implementation.
- Make sure to test your application thoroughly.
- Good luck!