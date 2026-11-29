# Test Cases - AutomationExercise - Real E-Commerce Testing

# Manual Testing Project 5 - AutomationExercise
Site: https://automationexercise.com
Tester: Sam Chamas
Date: Nov 29, 2026
Browser: Chrome / Mobile

## Test 1: Homepage Loads
- **Steps:** 1. Go to automationexercise.com 2. Check logo, slider/carousel, images 3. Scroll to bottom
- **Expected:** Logo loads, slider works, all images load, layout is consistent, no broken images
- **Actual:** Logo loads, slider/carousel works, all images load, no broken images. BUT product cards in Featured Items have inconsistent heights - middle card image shorter, buttons misaligned. See Bug 1.
- **Result:** FAIL - Bug 1
- **Screenshot:** ![Test 1 - Image Not Proportional](project5-Test1-Image-Not-Proportional.png)

## Test 2: Top Navigation
- **Steps:** 1. Click each link: Home, Products, Cart, Signup/Login, Test Cases, API Testing, Video Tutorials, Contact Us
- **Expected:** Each link goes to correct page, no 404, no blank page
- **Actual:** All 8 links work, correct pages, no 404, no blank page
- **Result:** PASS
- **Screenshot:** ![Test 2 - Navigation Pass](project5-test2-account-created.png)

## Test 3: Signup With New Account
- **Steps:** 1. Click Signup/Login 2. Signup with Name: Sam Test / Email: samtest12345@gmail.com 3. Fill full form, Password: Test12345 4. Click Create Account 5. Click Continue 6. Click Home / Products / Cart 7. Click Signup/Login then Home
- **Expected:** "ACCOUNT CREATED!" shows, user stays logged in as Sam Test on all pages with Logout + Delete Account
- **Actual:** Account created, "ACCOUNT CREATED!" shows, logged in as Sam Test on Home/Products/Cart with Logout + Delete. BUT clicking Signup/Login while logged in silently logs user out with no warning. See Bug 2.
- **Result:** PASS with Bug - Bug 2
- **Screenshot:** ![Test 3 - Account Created](project5-test2-account-created.png)
- **Screenshot:** ![Test 3a - Account Created](project5-test3a-shows-not-logged-in.png)

## Test 4: Login With Wrong Password / Non-existent Email
- **Steps:** 1. Click Signup/Login 2. Login with samtest12345@gmail.com / WrongPassword123 3. Try with doesnotexist99999@gmail.com / any password
- **Expected:** Error "Your email or password is incorrect!" and stays on login page, does not log in
- **Actual:** Error "Your email or password is incorrect!" shown in red, stays on login page, same error for both cases. Does not log in.
- **Result:** PASS
- **Screenshot:** ![Test 4 - Login Error](test4-wrong-password.png)
