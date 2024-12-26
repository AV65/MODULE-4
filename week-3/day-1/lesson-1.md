
# Project: Flower Delivery Website [Milestone 2] (Backend API)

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

- **[Flower Delivery Website - Mobile, Tablet & Desktop Version (Responsive)](https://www.figma.com/community/file/1259217583079978202)**


## Milestone 2:

- Use the same folder structure in Milestone 1 to create a Model, Schema, Route and Controller for Users (`userModel.js, userRoutes.js and userController.js`). To ensure proper authentication, you will need to use the `Validator`, `bcrypt` and `JWT` packages.

- The userSchema should look similar to this:

```javascript
const userSchema = new Schema({
    name: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true,
        unique: true
    },
    password: {
        type: String,
        required: true
    },
    cartData: {
        type: Object,
        default: {}
    }
}, {minimize: false})
```
The `cartData` is important to ensure that each user has a seperate cart for saving their items.

- If you would like to include Google OAuth, the Schema file should be as follows:

``` javascript
const userSchema = new Schema({
    name: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true,
        unique: true
    },
    password: {
        type: String,
        required: function() {
            return !this.googleId; // Password is required only if googleId is not present
        }
    },
    googleId: {
        type: String, // Stores the unique Google account ID for OAuth users
        default: null
    },
    cartData: {
        type: Object,
        default: {}
    }
}, { minimize: false });
```

- You are advised to use `static methods` for signup and login. If you need a refresher, return to the [MERN Auth Tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9g8OhpOZxNdhXggFz2lOuCT).

- Use `POSTMAN` to test the `Sign up and Login` actions. Remember to also check your databaase on Atlas accordingly.

- Troubleshoot if any error is encountered.


## SUBMIT YOUR PROJECT:

### After completing Milestone , do the following:

- **Create a Loom video**: Once completed, record a video of at least 4 minutes using Loom, with your face visible as you share your screen. Provide a detailed explanation of each component used in your code and how they interconnect. Note that the code will not be reviewed if the video does not meet the minimum requirements.

- **Deploy the project**: Deploy your project on Render.com and ensure it is accessible via POSTMAN. If you need help deploying the backend folder of your application, watch this [VIDEO by GreatStack](https://www.youtube.com/watch?v=cVEOhgPziO8). NOTE: To avoid deployment errors, `.env` and the `node_modules` should not be pushed to GitHub. This can be done by including them in the `.gitignore` file.

- **Add a professional README**: Update the README file for the project, including the link to your Loom recording and the render deployment.

- **Submit your work**: Create a Pull Request with professional title and description. Submit the project using this [LINK](https://elevatehercohort.com.ng/submission/).

- **Await code review**: Once submitted, await feedback on your code and make adjustments where necessary.

- **Merge approved code**: After receiving approval, merge your changes into the development branch.

*Remember, you have a MAXIMUM of 3 code reviews per project*

### NOTE: In Module 4, you are only required to complete *Milestone 1* and *Milestone 2* of the Flower Delivery Website project. The *Milestone 3* and *Milestone 4* will be completed in Module 5 of the curriculum.


## You're on your way to creating a stunning E-Commerce website! 🚀 Keep coding and exploring! 💻










## Milestone 1:

- Create a [MongoDB](mongodb.com) account.

- Create an Express App and connect it to the MongoDB Atlas database inside a `server.js` file. You are expected to use an Environment Variable `(.env file)` to store sensitive informations like `PORT_NUMBER`, `MONGODB_URI` etc. The `.env` file and the `node_modules` folder should be included in the `.gitingore` file so they are not pushed to GitHub. Remember, you need to add the `CORS` and `express.json()` Middlewares.

- Create a `models` folder and add a file named `flowerModel.js`. Next, add the flower `Schema` and `Model` inside the `flowerModel.js`. HINT: Each flower should have a name, description, price and category.

- Create a `routes` folder and add a `flowerRoutes.js` file. Use the Express Router (`const router = express.Router()`) to create flower routes inside the `flowerRoutes.js` file. To make you code clean and modular, remember to use Controller Functions.

- Create  a `controllers` folder and add a `flowerControllers.js` file. Next, add the contoller functions for the various routes created in the `flowerRoutes.js` file.

- Within the controller functions, add the necessary logic to `GET`, `POST` and `DELETE` flowers. NOTE: You will need to integrate a node.js package called `Multer` as a Middleware to the `POST` action to save the flower pictures to the backend. You will also need a Middleware to access the images from frontend later.

- Use `POSTMAN` to test the `API endpoints`. Remember to also check your databaase on Atlas accordingly.

- Troubleshoot if any error is encountered.