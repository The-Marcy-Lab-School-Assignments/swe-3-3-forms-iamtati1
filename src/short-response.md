# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: Accessibility

What is accessibility and why does it matter? Name at least two ways that labels make our form inputs more accessible?

When we use labels we are allowing extra access for disabled individulas who may need to speak into the device. We are essentially saving a value or label to match with a certain thing for universl understanding.

## Question 2: The `name` vs `id` Attribute

`for`, `name` and `id` are attributes we put on form labels and inputs, but they serve different purposes. Explain what each attribute is used for.

The for attribute on a <label> links the label to a specific input, so users and assistive technologies know which field the label describes. The name attribute on an <input> specifies the key used to send the input’s data when the form is submitted. The id attribute uniquely identifies an input in the page, allowing the label’s for attribute (or CSS/JavaScript) to reference that exact input.

## Question 3: Input Types

Why do we use specific input types like `type="email"` or `type="number"` instead of just using `type="text"` for everything? What advantages do they provide?

We use specific input types like `type="email"` or `type="number"` instead of `type="text"` to improve both usability and accessibility. These input types provide built-in validation, helping users enter the correct type of information and reducing errors. They also trigger specific keyboards on mobile devices and allow technologies to better interpret the field, making forms easier to navigate for all users.

## Question 4: Form Submission

Form data is typically sent to a server (a computer that receives the data and does something with it). Provide an example of a real web application that uses a form and, to the best of your ability, explain what the application does with that form data.

A real example of a web application that uses a form is an online job application portal. When a user submits their information, such as name, email, resume, and experience, the server receives this data and stores it in a ***database***. The application can then **process** the data, such as filtering candidates based on **qualifications**, and allows recruiters to review and manage applicants through the ***front-end interface***.