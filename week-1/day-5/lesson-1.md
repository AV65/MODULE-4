# Project: Flower Delivery Website [Milestone 1] (Backend API)

## Sneak Peek: Build a Flower Delivery Website

<div style="text-align:center;">
    <img src="/assets/ecommerce.png" alt="Recipe Website" style="width:60%;">
</div>

## Learning Objectives

- Learn how to create an Express App using Node.
- Learn how to create API end points.
- Learn how to use POSTMAN to test API end points.
- Implement JWT for user authentication.
- Implement Google OAuth **(Optional project requirement)**
- Create a Pull Request following best practices.

## Description

This project provides an opportunity to build a full-stack flower ordering website with a responsive design, integrating a backend API and a React-based frontend.  

Students will create the backend API using Node.js, Express, Stripe, Multer, JWT, and Passport.js to handle user authentication, image uploads, and secure API endpoints. The API will power the flower ordering functionality, including user registration, login, product management, and order processing.  

The frontend will be developed in React, with a focus on creating a visually appealing and user-friendly interface that adapts seamlessly to desktop, tablet, and mobile devices. A Figma design template with layouts for all three views will be provided to guide the development of the responsive web design.  

By completing this project, students will demonstrate their ability to:
- Build a secure and scalable backend API.
- Integrate a backend API with a React frontend.
- Use JWT and Passport.js for user authentication.
- Handle image uploads with Multer.
- Integrate an online payment platform
- Implement responsive web design across different screen sizes.  

This project equips students with practical full-stack development skills and showcases their ability to build professional-grade web applications.  

## Figma Design Template

We have provided a Figma design template for your Flower Delivery website. Please follow this design precisely to ensure consistency and accuracy. 

- **[Flower Delivery Website - Mobile, Tablet & Desktop Version (Responsive)](https://www.figma.com/design/paD4D5kqvB8PuaJkIIVCob/eCommerce---Flower-Delivery-website-%7C-UI-%26-UX-%7C-Ui-kit-%7C-Template-(Community)?node-id=171-526&p=f&t=uyDve9AGs9VcMUhh-0)**


## Milestone 1:

- Create a [MongoDB](mongodb.com) account.

- Create an Express App and connect it to the MongoDB Atlas database inside a `server.js` file. You are expected to use an Environment Variable `(.env file)` to store sensitive informations like `PORT_NUMBER`, `MONGODB_URI` etc. The `.env` file and the `node_modules` folder should be included in the `.gitingore` file so they are not pushed to GitHub. Remember, you need to add the `CORS` and `express.json()` Middlewares.

- Create a `models` folder and add a file named `flowerModel.js`. Next, add the flower `Schema` and `Model` inside the `flowerModel.js`. HINT: Each flower should have a name, description, price and category.

- Create a `routes` folder and add a `flowerRoutes.js` file. Use the Express Router (`const router = express.Router()`) to create flower routes inside the `flowerRoutes.js` file. To make you code clean and modular, remember to use `Controller Functions`.

- Create  a `controllers` folder and add a `flowerControllers.js` file. Next, add the contoller functions for the various routes created in the `flowerRoutes.js` file.

- Within the controller functions, add the necessary logic to `GET`, `POST` and `DELETE` flowers. NOTE: You will need to integrate a node.js package called `Multer` as a Middleware to the `POST` action to save the flower pictures to the backend. You will also need a Middleware to access the images from frontend later.

- Use `POSTMAN` to test the `API endpoints`. Remember to also check your databaase on Atlas accordingly.

- Troubleshoot if any error is encountered.


## SUBMIT YOUR PROJECT:

### After completing Milestone 1, do the following:

- **Create a Loom video**: Once completed, record a video of at least 4 minutes using Loom, with your face visible as you share your screen. Provide a detailed explanation of each component used in your code and how they interconnect. Note that the code will not be reviewed if the video does not meet the minimum requirements.

- **Deploy the project**: Deploy your project on Render.com and ensure it is accessible via POSTMAN. If you need help deploying the backend folder of your application, watch this [VIDEO by GreatStack](https://www.youtube.com/watch?v=cVEOhgPziO8). NOTE: To avoid deployment errors, `.env` and the `node_modules` should not be pushed to GitHub. This can be done by including them in the `.gitignore` file.

- **Add a professional README**: Update the README file for the project, including the link to your Loom recording and the render deployment. You should also add the links to the various endpoints. E.g `xyz.onrender.com/api/` For `GET` endpoint.

- **Submit your work**: Create a Pull Request with professional title and description. Submit the project using this [LINK](https://elevatehercohort.com.ng/submission/).

- **Await code review**: Once submitted, await feedback on your code and make adjustments where necessary.

- **Merge approved code**: After receiving approval, merge your changes into the development branch.

*Remember, you have a MAXIMUM of 3 code reviews per project*

### NOTE: In Module 4, you are only required to complete *Milestone 1* and *Milestone 2* of the Flower Delivery Website project. The *Milestone 3* and *Milestone 4* will be completed in Module 5 of the curriculum.


## You're on your way to creating a stunning E-Commerce website! 🚀 Keep coding and exploring! 💻