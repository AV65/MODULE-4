# Lesson 2 - OTP Verification and Forgot Password Implementation (OPTIONAL LESSON)

## Learning Objectives

- Understand what OTP (One-Time Password) is and how it is used for verification.
- Learn how to implement OTP for user verification and password reset in a Node.js application.
- Set up NodeMailer for sending OTP emails.
- Implement "Forgot Password" functionality using OTP for secure password recovery.

---

## What is OTP?

**OTP (One-Time Password)** is a security feature that generates a unique, time-sensitive password for a single session or transaction. OTPs are widely used for verification purposes in applications, such as login, registration, and password recovery, to ensure that the person performing the action is the legitimate user.

OTPs add an extra layer of security compared to traditional static passwords, making it harder for attackers to gain unauthorized access.

---

## Key Features of OTP

- **One-Time Use**: OTPs are valid for a limited time or a single use only.
- **Time-Sensitive**: OTPs usually expire after a short time (e.g., 5-10 minutes).
- **Enhanced Security**: OTPs are generated randomly, ensuring that they cannot be reused or guessed.
- **Multi-Channel Delivery**: OTPs can be delivered via email, SMS, or mobile apps.

---

## Setting Up OTP for Verification and Forgot Password

### Step 1: Install Dependencies

In your project directory, run the following command to install the necessary modules:

```bash
npm install nodemailer crypto express-session otp-generator bcryptjs
```

- **nodemailer**: To send emails with OTP.
- **crypto**: For secure random token generation.
- **otp-generator**: For generating OTPs.
- **express-session**: For managing sessions in your Express app.
- **bcryptjs**: To hash passwords securely.

---

### Step 2: Configure NodeMailer

Create a `nodemailerConfig.js` file to set up the email service and transport.

#### Code Example: `nodemailerConfig.js`

```javascript
const nodemailer = require('nodemailer');

// Create a reusable transporter object using SMTP transport
const transporter = nodemailer.createTransport({
  service: 'gmail',  // You can also use other services like SendGrid, SMTP, etc.
  auth: {
    user: 'your-email@gmail.com',  // Replace with your email address
    pass: 'your-email-password'    // Replace with your email password
  }
});

module.exports = transporter;
```

#### Explanation:
- **`nodemailer.createTransport()`**: Configures the SMTP transporter for sending emails.
- **`service`**: Choose the email service (Gmail in this case).
- **`auth`**: Authentication credentials for your email.

---

### Step 3: Implement OTP for User Verification

We will now create an endpoint to generate and send an OTP to the user's email for verification.

#### Code Example: `server.js`

```javascript
const express = require('express');
const crypto = require('crypto');
const otpGenerator = require('otp-generator');
const nodemailer = require('./nodemailerConfig');  // Import NodeMailer configuration
const User = require('./models/User');  // Assuming you have a User model

const app = express();

// Middleware to parse JSON
app.use(express.json());

// OTP Verification route
app.post('/send-otp', async (req, res) => {
  try {
    const { email } = req.body;
    
    // Find the user by email
    const user = await User.findOne({ email });
    
    if (!user) {
      return res.status(404).json({ message: 'User not found' });
    }

    // Generate a random OTP
    const otp = otpGenerator.generate(6, { upperCase: false, specialChars: false });  // 6-digit OTP
    
    // Store OTP in the user document (set expiry time, e.g., 5 minutes)
    user.otp = otp;
    user.otpExpires = Date.now() + 300000; // OTP expires in 5 minutes

    // Save the OTP to the user document
    await user.save();

    // Send OTP via email
    const mailOptions = {
      from: 'your-email@gmail.com',
      to: user.email,
      subject: 'Your OTP Verification Code',
      text: `Your OTP verification code is: ${otp}. It will expire in 5 minutes.`
    };

    // Send the OTP email
    await nodemailer.sendMail(mailOptions);

    res.status(200).json({ message: 'OTP has been sent to your email' });
    
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Start the server
app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

#### Explanation:
1. **Generate OTP**: We use the `otp-generator` library to generate a random 6-digit OTP.
2. **Store OTP**: The OTP and its expiration time are saved in the database.
3. **Send OTP via Email**: The OTP is sent to the user's email using NodeMailer.

---

### Step 4: Implement Forgot Password Using OTP

Next, let's implement the "Forgot Password" feature where users can reset their password after verifying the OTP.

#### Code Example: `server.js`

```javascript
app.post('/forgot-password', async (req, res) => {
  try {
    const { email, otp, newPassword } = req.body;
    
    // Find the user by email
    const user = await User.findOne({ email });
    
    if (!user) {
      return res.status(404).json({ message: 'User not found' });
    }

    // Check if OTP is correct and not expired
    if (user.otp !== otp || Date.now() > user.otpExpires) {
      return res.status(400).json({ message: 'Invalid or expired OTP' });
    }

    // Hash the new password
    user.password = await bcrypt.hash(newPassword, 10);
    user.otp = undefined;  // Clear OTP after successful reset
    user.otpExpires = undefined;  // Clear OTP expiration

    // Save the new password
    await user.save();

    res.status(200).json({ message: 'Password has been successfully reset' });
    
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

#### Explanation:
1. **Verify OTP**: The OTP entered by the user is compared with the stored OTP and its expiration time is checked.
2. **Reset Password**: If the OTP is valid, the new password is hashed and saved in the database, and the OTP is cleared.

---

### Step 5: Create Routes for OTP Verification and Password Reset

Now we need to handle the requests to verify the OTP and reset the password.

#### Code Example: `server.js`

```javascript
// Route for OTP verification
app.post('/verify-otp', async (req, res) => {
  try {
    const { email, otp } = req.body;

    // Find the user by email
    const user = await User.findOne({ email });

    if (!user) {
      return res.status(404).json({ message: 'User not found' });
    }

    // Check if OTP is valid and not expired
    if (user.otp !== otp || Date.now() > user.otpExpires) {
      return res.status(400).json({ message: 'Invalid or expired OTP' });
    }

    res.status(200).json({ message: 'OTP verified successfully' });
    
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Start the server
app.listen(3000, () => {
  console.log('Server is running on port 3000');
});
```

---

## Running the Application

1. Ensure your **User** model has fields for `otp` and `otpExpires`.
2. Start the server:
   ```bash
   node server.js
   ```
3. To test the OTP feature:
   - Send a POST request to `/send-otp` with the user's email.
   - The user will receive an OTP to their email.
   - To reset the password, send a POST request to `/forgot-password` with the email, OTP, and new password.

---

## Summary

- **OTP** provides secure user verification for password recovery and other sensitive actions.
- **NodeMailer** is used to send the OTP to the user's email.
- **Password Reset** is performed after the OTP is verified.

---

### Video Tutorial 📹

Watch this playlist to learn more:

- [Simple Node Authentication Backend](https://www.youtube.com/playlist?list=PLk8gdrb2DmCiR_TF0Dc0c11E6yDvVOM68)