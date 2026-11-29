# Bug Reports

## Bug 1: Product Cards Have Inconsistent Heights / Images Not Proportional - LOW
- **Page:** Homepage - Featured Items section
- **Steps:**
1. Go to https://automationexercise.com
2. Scroll to Featured Items
3. Compare 3 product cards side-by-side
- **Expected:** All product images same size, all cards same height, buttons aligned
- **Actual:**  Middle card (Premium Polo T-Shirts) image is shorter, card is shorter, buttons are misaligned. Images have different aspect ratios / cropping.
- **Screenshot/Proof:** ![Test 1 - Image Not Proportional](project5-Test1-Image-Not-Proportional.png)
- **Proof:** Screenshot attached
- **Severity:** Low - Doesn't block buying, but UI inconsistency

## Bug 2: Login Session Not Persistent + Logout / Delete Missing - HIGH
- **Page:** All pages after Signup
- **Steps:**
1. Create new account as Sam Test
2. Click Continue
3. Homepage shows "Logged in as Sam Test" but NO Logout / Delete Account
4. Click Products / Cart / Home
- **Expected:** Header always shows "Logged in as Sam Test" + Logout + Delete Account on every page. Session stays active until Logout.
- **Actual:**   After navigating to Products, Cart, or Home, header reverts to "Signup / Login". User appears logged out. No Logout option even when logged in.
- **Screenshot** ![Test 2 - Account Creation](project5-test2-account-created.png)
- **Screenshot** ![Test 3 - Show Not Logged In](project5-test3-shows-not-logged-in.png)
- **Proof:** Screenshot of Products page showing Signup/Login instead of Logged in as Sam Test
- **Severity:** HIGH - User can't stay logged in, can't logout, can't delete account, checkout will fail / confuse user
