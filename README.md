# Event Planner

A simple event management web application built using HTML, CSS, and vanilla JavaScript. Users can add events, organize them by category, view event details, and manage event cards dynamically through DOM manipulation.

## Features

- **Add Events:** Create events using a form with a title, date, category, and description.
- **Event Categories:** Choose between Conference, Workshop, Meetup, Webinar, and Social.
- **Dynamic Event Cards:** Events are displayed as dynamically created cards.
- **Delete Events:** Remove individual events using the delete button.
- **Clear All Events:** Remove all displayed events at once.
- **Sample Events:** Add a sample event card with predefined information.

## Technologies Used

- HTML5
- CSS3
- JavaScript

## Project Structure

```text
webdev2-assignment1/
│
├── index.html
├── style.css
└── script.js
```

## Getting Started

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Svn8efx/webdev2-assignment1.git
   ```

2. Open the project folder.

3. Open `index.html` in your browser.

No installation or additional dependencies are required.

## How to Use

1. Enter an event title.
2. Select the event date.
3. Choose an event category.
4. Enter a description.
5. Click **Add Event** to create the event card.
6. Use the `x` button on a card to delete that event.
7. Click **Clear All Events** to remove all cards.
8. Click **Add sample Events** to insert a sample card.

## Concepts Practiced

- HTML forms and input elements
- Form submission events
- Preventing default form behavior
- DOM element creation using `document.createElement()`
- Modifying elements using `innerHTML`
- CSS classes and styling
- Event listeners
- Removing DOM elements
- Keyboard events
- JavaScript arrow functions
- Template literals

## Purpose

This project was created as part of Web Development coursework to practice JavaScript DOM manipulation, event handling, and dynamic content creation.
