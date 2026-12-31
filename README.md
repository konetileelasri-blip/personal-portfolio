# personal-portfolio
Personal Portfolio Website

About the Project

This is my Personal Portfolio Website developed to showcase my profile, technical skills, projects, and contact information.

The website includes a contact form that uses Node.js and Express for backend processing and MySQL for storing contact messages.

Technologies Used

- HTML5
- CSS3
- JavaScript
- Node.js
- Express.js
- MySQL

Features

- Home section
- About Me section
- Technical Skills section
- Projects section
- Contact form
- Backend integration using Express.js
- MySQL database connectivity
- Store contact messages in the database

Project Structure

my-portfolio/
│
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── server.js
├── package.json
├── package-lock.json
└── README.md

Installation and Setup

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Open the Project Folder

cd my-portfolio

3. Install Dependencies

npm install

4. Configure MySQL

Create a database:

CREATE DATABASE portfolio_db;

Create the contacts table:

USE portfolio_db;

CREATE TABLE contacts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    message TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

Configure your local MySQL connection details in "server.js". Do not upload your database password to GitHub.

5. Run the Project

node server.js

Open your browser:

http://localhost:3000

Learning Outcomes

- Learned how to build a portfolio website.
- Practiced frontend development.
- Learned Node.js and Express.js basics.
- Connected a MySQL database with a backend.
- Practiced handling contact form submissions.

Author

Leelasri

Project Status

Developed as a personal portfolio project for learning and showcasing web development skills.
