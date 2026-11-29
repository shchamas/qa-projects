# Bug Reports

## Bug 1: Product Cards Have Inconsistent Heights / Images Not Proportional - LOW
- **Page:** Homepage - Featured Items section
- **Steps:**
1. Go to https://automationexercise.com
2. Scroll to Featured Items
3. Compare 3 product cards side-by-side
- **Expected:** All product images same size, all cards same height, buttons aligned
- **Actual:**  Middle card (Premium Polo T-Shirts) image is shorter, card is shorter, buttons are misaligned. Images have different aspect ratios / cropping.
- **Screenshot:** ![Test 1 - Image Not Proportional](project5-Test1-Image-Not-Proportional.png)
- **Proof:** Screenshot attached
- **Severity:** Low - Doesn't block buying, but UI inconsistency

## Bug 2: REVISED - Clicking "Signup / Login" While Logged In Logs User Out Without Warning - MEDIUM
- **Page:** All pages after Signup
- **Steps:**
1. Login as Sam Test
2. Verify header shows "Logged in as Sam Test" 3
3. Click "Signup / Login" in header
4. Click Home / Products
- **Expected:** Either:
  A) Header still shows "Logged in as Sam Test" and user stays logged in, OR
  B) Site blocks access to login page and shows "You are already logged in" OR
  C) At least warns "You will be logged out"
- **Actual:** User is silently logged out. Header reverts to "Signup / Login" with no warning, no confirmation, no Logout click. User loses session.
- **Screenshot:** ![Test 2 - Account Creation](project5-test2-account-created.png)
- **Screenshot:** ![Test 3 - Show Not Logged In](project5-test3-shows-not-logged-in.png)
- **Screenshot:** ![Test 3a - Show Not Logged In](project5-test3a-shows-not-logged-in.png)
- **Proof:** Screenshot before (logged in) vs after (logged out)
- **Severity:** User is silently logged out. Header reverts to "Signup / Login" with no warning, no confirmation, no Logout click. User loses session.
