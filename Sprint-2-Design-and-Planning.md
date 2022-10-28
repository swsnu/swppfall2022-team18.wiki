# oOo (recOmmend yOur Outfit)
Design and Planning Document

10/21/2022, version 1.0

## Document Revision History
- **Rev. 1.0** 2022-10-21 - initial version
- **Rev. 1.1** 2022-10-26 - add ERD, fix frontend design, backend design

## System Architecture


## Design Details
### Model

![erd 1028](https://user-images.githubusercontent.com/84242692/198563345-f27229dd-fbd7-465d-839c-6ad839772c2b.png)


 * User
   * UserID PK varchar
   * Name varchar
   * PW varchar
   * Email NULL varchar

 * Closet
   * UserID PK int FK >- User.UserID
   * ClothID int FK >- UserCloth.ClothID 

 * Calendar
   * UserID PK int FK >- User.UserID
   * ClothID PK int FK >- UserCloth.ClothID 
   * WearDate date

 * Outfit
   * OutfitID PK int
   * OutfitInfo varchar
   * Rank int
   * PurchaseLink varchar
   * ImageLink varchar
   * TopID NULL int FK >- SampleCloth.ClothID
   * BottomID NULL int FK >- SampleCloth.ClothID
   * OuterID NULL int FK >- SampleCloth.ClothID
   * Others NULL int FK >- SampleCloth.ClothID

 * UserCloth
   * ClothID PK int
   * Name varchar(200)
   * ImageLink varchar
   * LabelClass int FK >- ClassLabel.ClassID
   * LabelType int FK >- TypeLabel.TypeID
   * LabelColor int FK >- ColorLabel.ColorID
   * LabelPattern NULL int FK >- PatternLabel.PatternID

 * SampleCloth
   * ClothID PK int
   * Name varchar(200)
   * ImageLink varchar
   * LabelClass int FK >- ClassLabel.ClassID
   * LabelType int FK >- TypeLabel.TypeID
   * LabelColor int FK >- ColorLabel.ColorID
   * LabelPattern NULL int FK >- PatternLabel.PatternID

 * TypeLabel
   * TypeID PK int
   * Name varchar

 * ClassLabel
   * ClassID PK int
   * Name varchar

 * ColorLabel
   * ColorID PK int
   * Name varchar

 * PatternLabel
   * PatternID PK int
   * Name varchar

### Views
**1. Closet Page (`/closet`)**
* Display all the clothes and labels user uploaded
* By clicking the ‘Add’ button, a new window that users can upload their new clothes pops up.
  * Move to **2. Add Cloth Pop-up Page (`/closet/add`)**
* By clicking the cloth image, a new window that shows the details of the cloth pops up.
  * Move to **Cloth Detail Pop-up Page (`/closet/:id`)**

**2. Add Cloth Pop-up Page (`/closet/add`)**
* User can add new cloth and label into ‘Closet’ page
* By clicking ‘Upload’ button, user can upload a cloth image and see the preview image
  * Label of the image is set either by ML model that classifies the cloth type and color, or user can hard input the label on their own
  * When both the cloth image and label is set -> ‘Add’ button is enabled
* By clicking ‘Add’ button, pop-up window is closed and closet page is refreshed, and user can see the photo of the cloth he/she uploaded
* By clicking 'Cancel' button -> pop-up window closed

**3. Cloth Detail Pop-up Page (`/closet/:id`)**
* User can see cloth image and detail, get style recommendation and delete the cloth
* Cloth image and detail is displayed
* Calender is displayed and user can record when they wear the cloth
* By clicking the ‘Delete’ button, user can delete the cloth he/she chose
* By clicking the ‘Recommended Styles’ button, the user is moved to ‘Outfit Page (`/outfit`)’. Label information is sent so that the filter in ‘Outfit Page’ can be automatically set.
* By clicking 'Cancel' button -> pop-up window closed

**4. Outfit Page (`/outfit`)**
- Display all the outfits sorted by popularity
- By clicking the image of outfit in list
  - move to 6. Outfit Detail page
- By clicking 'Add Label Filter' button
  - move to 5. Outfit Filter Setting Pop-up Page
- By clicking 'Including My clothes' button
  - 'Including My Clothes' filter set and page refreshed.
- By clicking 'Configurable by my Closet' button
  - 'Configurable by my Closet' filter set and page refreshed.
- By clicking 'Delete All filter' button
  - All set filter removes
  
**5. Outfit Filter Setting Pop-up Page(`/outfit/filter`)**
- Display categories of filter button
  - 'Clothes type' button, Clothes Color button, Clothes pattern button, Clothes class button
- By clicking one of the category of filter button
  - Display list of labels of that category
- By clicking one of the label
  - page refresh and display chosen label
- If user choose labels and click 'Confirm' button
  - pop-up window is closed, filter applied
- By clicking 'Cancel' button -> pop-up window is closed

**6. Outfit Detail Page (`/outfit/:id`)**
- Display detail information of selected outfit and the list of clothes that are included in outfit
- By clicking image of clothes
  - Move to 7. Outfit Clothes Pop-up Page
- By clicking 'Purchase Link' button
  - move to Shopping mall page outside

**7. Outfit clothes Pop-up Page (`/outfit/:id/cloth/:id`)**
- Display detail information of selected clothes
- By clicking 'Close 'button'-> pop-up window is closed.
- If user have clothes with same label, display user's clothes
- Is user don't have clothes with same label, display 'Purchase Link' Button
- By clicking 'Purchase Link' button
  - move to Shopping mall page outside

**8. Login Page (`/login`)**
  * User can log in and access `Sign Up` Page (`/signup`).
  * By clicking `Sign Up` button, user can access `Sign Up` Page (`/signup`).
  * When the user enters the name and password and presses `Sign In` button, the user is moved to `Home` page (`/home`).
  * When the user enters the name and password and presses `Sign In` button, the user is moved to `Home` page (`/home`).
  * If there is no user whose name and password match, the letter "name or password does not match" appears under the password input area.

**9. SignUp Page (`/signup`)**
  * If the user enters name, password, and password confirmation and presses `Sign Up` button, you can sign up.
  * If the name already exists, the letter "The name already exists" appears under the PW confirmation area, and the user cannot sign up.
  * If the PW input and PW confirmation input are not the same, the letter 'Password does not match' appears at the bottom of the PW confirmation area and cannot sign up.
  * If the subscription is successful, the user is moved to `Login` page (`/login`) with a pop-up stating that the subscription was successful.

**10. Home Page (`/home`)**
  * There is a closet preview window, and the user can see three photos of clothes the user have registered in the closet.
  * The user can access `Closet` page (`/closet`) by pressing `More` button in the closet preview window.
  * In today's coordination window, the user can see a picture of coordination and coordination information.
  * Press `Wear` button in today's coordination window, the data of date is recorded.
  * The user can see photos of popular coordinators and information on coordinators in the Popular Coordinators window.
  * Tap the popular coordinator picture to go to `Outfit Detail` Page (`/outfit/:id`).
  * Press `More` button in the Popular Coordinator window to go to `Outfit` Page (`/outfit`).
  * Press `My information` button to go to `Setting` page (`/setting`).
  * Press `Logout` button to go to `Login` page (`/login`) and logout.

**11. Setting Page (`/setting`)**
  * The user can modify his/her name, email, and password.
  * When modifying a password, the password and password confirmation input values must be the same.
  * The user can withdraw through `Withdrawal` button.
  * The modified information is saved through `Save` button and moved to `Home` page (`/home`).

### Frontend Design


![frontend design](https://user-images.githubusercontent.com/84242692/198183209-c22337c3-c2d7-4d1e-8cd5-99875ae47829.png)


#### Container
* Closet
  * `Title`
    * Text data that shows user entered closet page
  * `ClosetItem`
  * `clickAddClothPopupHandler()`
    * This method will be called when the user clicks the 'Add’ button
    * Add Cloth Pop-up Page (`/closet/add`) will pop up

* Add Cloth
  * `Image`
    * User can add cloth image
  * `Label`
    * If ML model can classify cloth label with reasonable accuracy, automatically labeled / else, user can input cloth labels
  * `clickAddClothHandler()`
    * This method will be called when the user clicks the ‘Add’ button
    * Add Cloth Pop-up Page (`/closet/add`) will be closed and Closet Page will be refreshed
  * `clickAddClothCancelHandler()`
    * This method will be called when the user clicks the `Cancel` button
    * Add Cloth Pop-up Page will be closed

* Cloth Detail
  * `Image`
    * Cloth images that user added
  * `Label`
    * Cloth labels
  * `clickDeleteClothHandler()`
    * This method will be called when the user clicks the ‘Delete’ button
    * Cloth Detail Pop-up Page (`/closet/:id`) will be closed and Closet Page will be refreshed
  * `clickMoveToRecommendedStyleHandler()`
    * This method will be called when the user clicks the ‘Recommended Style’ button
    * Cloth Detail Pop-up Page (`/closet/:id`) will be closed and the user will be moved to Outfit Page
  * `clickClothDetailCancelHandler()`
    * This method will be called when the user clicks the `Cancel` button
    * Cloth Detail Pop-up Page will be closed

- OutfitList
  - `Title`
    - Text data that shows user entered outfit page
  - `Outfit Preview`
    - Component `OutfitPreview`
  - `clickAddFilterHandler()`
    - This method will be called when the user clicks the `Add Label Filter` button
    - Outfit Filter Setting Pop-up Page (`/outfit/filter`) will pop up
    
  - `clickDeleteFilterHandler()`
    - This method will be called when the user clicks the `Delete all Filter` button
    - Call api to get pure list of outfits and page refreshed
    
  - `clickShowUserHaveHandler()`
    - This method will be called when the user clicks the `Including My clothes` button
    - Call api to get filtered list of outfits and page refreshed
    
  - `clickShowUserCanWearHandler()`
    - This method will be called when the user clicks the `Configurable by my Closet` button
    - Call api to get filtered list of outfits and page refreshed   

- OutfitDetail
  - `Image`
    - Image of selected outfit
  - `Label`
    - Labels of clothes in outfit
  - `Description`
    - Description of outfit
  - `clothImage`
    - Image of clothes in outfit
  - `clickOutfitClothDetailHander()`
    - This method will be called when the user clicks the image of the clothes
    - Outfit Cloth Detail Page (`outfit/:id/cloth/:id`) will pop up
  - `clickOutfitPurchaseHandler()`
    - This method will be called when the user clicks `Purchase Link` button
    - Move to external shopping mall site
  * `clickOutfitDetailCancelHandler()`
    * This method will be called when the user clicks the `Cancel` button
    * Cloth Detail Pop-up Page will be closed

- OutfitClothDetail
  - `Image`
    - Image of selected clothes in outfit
  - `userImage`
    - Image of clothes with same label that user has
  - `Label`
    - Label of selected clothes in outfit
  - `clickPurchaseHandler()`
    - This method will be called when the user clicks `Purchase Link` button
    - Move to external shopping mall site
  * `clickOutfitClothDetailCancelHandler()`
    * This method will be called when the user clicks the `Cancel` button
    * Cloth Detail Pop-up Page will be closed

* Login
  * `Name Input`
    - User enters his/her Name.
  * `PW Input`
    - User enters his/her Password.
  * `LoginErrorMessage`
    - "Name or password does not match".
  * `clickLoginBtnHandler()`
    - This method will be called when the user clicks the `Sign In` button.
    - Check through `loginChecker()` if login is possible when there are an input name and password.
    - If Login is impossible, display `LoginErrorMessage`.
    - If Login is possible, send Login request and navigate to `Home` page (`/home`).
  * `loginChecker()`
    - Send a request to check if there is a matching user name.
    - If the response is true, check whether it is the same as the password of the response.
    - Returns true if the name and password match, and false in all other cases.

* Sign Up
  * `Name Input`
    - User enters his/her Name.
  * `PW Input`
    - User enters his/her Password.
  * `PW Input confirmation`
    - User enters his/her Password.
  * `existsSameIDError`
    - "The Name already exists"
  * `notMatchPWError`
    - "Password does not match"
  * `clickSignUpBtnHandler()`
    - This method will be called when the user clicks the `Sign Up` button
    - Check whether a user with the same name exists through `existsSameIDChecker()`.
    - If the same name already exists, display `existsSameIDError`
    - Check that `PW Input` and `PW Input confirmation` are the same, if not the same, display `notMatchPWError`.
    - If all conditions are passed, send a signup request.
    - If successful, show pop-up and navigate to `Login` page (`/login`).
  * `existsSameIDChecker()`
    - Send a request to check if there is a matching user name.
    - Returns true if the user doesn't exist.

* Setting
  * `name Area`
    - User can see his/her name.
  * `Email Input`
    - User enters his/her email.
  * `PW Input`
    - User enters his/her Password.
  * `PW Input confirmation`
    - User enters his/her Password.
  * `notMatchPWError`
    - "Password does not match"
  * `clickWithdrawBtnHandler()`
    - This method will be called when the user clicks the `Withdrawal` button.
    - Send a withdrawal request, if successful, display pop-up.
  * `clickEditBtnHandler()`
    - This method will be called when the user clicks the `Save` button.
    - Check that `PW Input` and `PW Input confirmation` are the same, if not the same, display `notMatchPWError`.
    - If `PW Input` and `PW Input confirmation` are the same, send a edit user information request.

* Home
  * `Closet Div`
    * `ClosetItem`
      - component of clothes in closet
  * `Today's Outfit`
    * `OutfitPreview`
      - component of Outfits
  * `Outfits`
    * `OutfitPreview`
      - component of Outfits
  * `clickClosetMoreBtnHandler()`
    - This method will be called when the user clicks the `More` button in the closet preview window.
    - navigate to `Closet` page (`/closet`).
  * `clickOutfitMoreBtnHandler()`
    - This method will be called when the user clicks the `More` button in the outfit preview window.
    - navigate to `Outfit` page (`/outfit`).
  * `clickOutfitImgBtnHandler()`
    - This method will be called when the user clicks the Outfit Image.
    - navigate to `Outfit Detail` Page (`/outfit/:id`).
  * `clickLogoutBtnHandler()`
    - This method will be called when the user clicks the `Logout` button.
    - navigate to `Login` Page (`/login`).
  * `clickSettingBtnHandler()`
    - This method will be called when the user clicks the `My Setting` button.
    - navigate to `Setting` Page (`/setting`).
  * `clickWearHandler()`
    - This method will be called when the user clicks the 'Wear' button.
    - Post data on when user wore the cloth


#### Component
* Header
  - `Text`
    - Text of our survice name 'oOo'
  * `clickHeaderHandler()`
    * This method will be called when the user clicks the text of Header
    * Move to Home Page ('/Home')
  * `clickInfoHandler()`
    * This method will be called when the user clicks the '내 정보' button
    * Move to Setting Page ('/Setting')
  * `clickLogOutHandler()`
    * This method will be called when the user clicks the '로그아웃' button
    * Move to first page ('Signin/up')

* ClosetItem
  - `Image`
    - Image of Outfit
  - `Label`
    - Labels of Outfit
  * `clickClothDetailPopupHandler()`
    * This method will be called when the user clicks the photo of the cloth
    * Cloth Detail Pop-up Page (`/closet/:id`) will pop up

- OutfitPreview
  - `Image`
    - Image of Outfit
  - `Label`
    - Labels of Outfit
  - `clickOutfitDetailHandler()`
    - This method will be called when the user clicks the image of the outfit
    - Move to Outfit Detail Page (`outfit/:id`)

- OutfitFilter
  - `Chosen label`
    - Selected filter labels
  - `clickClassCategoryHandler()`
    - This method will be called when the user clicks the `Clothes Class` button
    - Show list of Clothes class button
  - `clickClassLabelHandler()`
    - This method will be called when the user clicks one of the `Class label` button
    - Page refreshed and display updated `Chosen label`

  - `clickTypeCategoryHandler()`
    - This method will be called when the user clicks the `Clothes Type` button
    - Show list of Clothes type button
  - `clickTypeLabelHandler()`
    - This method will be called when the user clicks one of the `Type label` button
    - Page refreshed and display updated `Chosen label`

  - `clickColorCategoryHandler()`
    - This method will be called when the user clicks the `Clothes Color` button
    - Show list of Clothes color button
  - `clickColorLabelHandler()`
    - This method will be called when the user clicks one of the `Color label` button
    - Page refreshed and display updated `Chosen label`

  - `clickPatternCategoryHandler()`
    - This method will be called when the user clicks the `Clothes Pattern` button
    - Show list of Clothes pattern button
  - `clickPatternLabelHandler()`
    - This method will be called when the user clicks one of the `Pattern label` button
    - Page refreshed and display updated `Chosen label`
    
  - `clickFilterCancelHandler()`
    - This method will be called when the user clicks the `Cancel` button
    - Outfit Filter Setting Pop-up Page will be closed
    
  - `clickFilterConfirmHandler()`
    - This method will be called when the user clicks the `Confirm` button
    - Outfit Filter Setting Pop-up Page will be closed
    - Call api to get filtered list of outfits
    - Outfit Page (`/outfit`) will be refreshed to show filtered list of outfits


#### Frontend Relation
![FrontendRelation_2](https://user-images.githubusercontent.com/50572383/198072382-c0d8ec8e-2a6f-41c9-8f09-1c343d94083c.png)
![FrontendRelation_3](https://user-images.githubusercontent.com/50572383/198284639-b9111963-fe79-454d-9597-a768de871d9f.png)



### Backend Design

#### Closet

| API | GET | POST | PUT | DELETE |
|------|------|------|------|------|
|closet/|Get clothes list user uploaded|X|X|X|
|closet/add|X|Add new cloth|X|X|
|closet/:id|Get cloth image and detail user clicked|Post data on when user wore the cloth|Edit cloth user chose|Delete cloth user chose|



#### Outfit
| API | GET | POST | PUT | DELETE |
|------|------|------|------|------|
|outfit/|get outfit list|X|X|X|
|outfit/recommend|get list of outfits that are configurable by user's closet|X|X|X|
|outfit/havecloth|get list of outfits that user have one of the clothes in outfit|X|X|X|
|outfit/class/:string|get list of outfits that have :string class label|X|X|X|
|outfit/color/:string|get list of outfits that have :string color label|X|X|X|
|outfit/type/:string|get list of outfits that have :string type label|X|X|X|
|outfit/pattern/:string|get list of outfits that have :string pattern label|X|X|X|
|outfit/multiplefiltered|get list of outfits that filtered by multiple filters|X|X|X|
|outfit/:id|get outfit image and detail user clicked|X|X|X|
|outfit/:id/cloth/:id|get data of clothes in outfit user clicked|X|X|X|
|outfit/:id/cloth/:id/userhave|get list of user clothes that have same label with selected clothes|X|X|X|

#### User
| API | GET | POST | PUT | DELETE |
|------|------|------|------|------|
|user/|get user list|X|X|X|
|user/:id|get user info (id, name, password, email)|create user|edit user info|delete user|
|user/login/|X|login user|X|X|
|user/logout/|X|logout user|X|X|


## Implementation Plan
Our service provides users to upload their clothes in the online closet and to get recommendation of the outfit based on the cloth user chose. Thus `Closet page` and `Outfit page` are key features of our service to achieve our service's goal. As these pages have to handle many functions user can do inside, our team planned to separated these pages into several components in a software development aspect, and treat as key features to implement.

Other frontend pages, e.g. `Home page`, displays previews of `Closet page` and `Outfit page`, so our team planned to implement these two pages   prior to other pages, and then move on to implementing `Home page`, `Sign Up page` and `Settings page`. But before implementing the two pages, we'll implement `Log In page` and related backend software to set up a skeleton code for our convenience(Sprint2, please see the below table for the details).

After that we'll move on to `Closet page` and `Outfit page`. Although these pages have relations to each other as user should first visit `Closet page` -> choose a cloth he/she want to take on -> and then move on to `Outfit page` to get an outfit recommendation, we do not think there would be any components or formats that could be used for both pages, so we planned to implement the two pages and their backends at the same time (Sprint 3-1, please see the below table for the details).

As a last phase we'll implement `Home page`, `Sign Up page` and `Settings page`(Sprint 3-2, please see the below table for the details). After all of these work are finished, we'll implement testing codes for the front & backend to ensure the program works properly.

All members are going to implement both frontend and backend - details for the implementation schedule are planned as below.

### Frontend
| Sprint | Page | Description | Expected Duration | Assignee | Possible Risks |
| :--: | -- | -- | :--: | :--: | -- |
|2|Log In|Log-in page for a user|2 days|Jaeyoung| |
|3-1|Closet|Displays user clothes|3 days|Pyojin, Jaeyoung| |
|3-1|Outfit|Displays popular outfits and outfit recommendation|4 days|Junyoung, Pyojin|Error while handling filters|
|3-2|Sign up|Sign-up page for a user|1 day|Junkyoung| |
|3-2|Settings|Settings page for a user|1 day|Junkyoung| |
|3-2|Home|Displays previews of `Closet page` and `Outfit page`|3 days|Junkyoung, Junyoung| |

### Backend
| Sprint | Page | Description | Expected Duration | Assignee | Possible Risks |
| :--: | -- | -- | :--: | :--: | -- |
|2|Log In|Handle user log-in|2 days|Jaeyoung| |
|3|Closet|Handle closet-related functions & data|7 days|Pyojin, Jaeyoung| |
|3|Outfit|Handle outfit-related functions & data|7 days|Junyoung, Pyojin|Error while handling filters|


## Testing plan
### Unit testing
A purpose of a unit testing is to determine if the unit works as intended and to detect bug early so that we can find and fix it which would be hard to be fixed later testing stages. We're going to test every components of both front & backend.

For framework, we're going to use Jest/Enzyme and Mock/Spy for components that has external dependency. We're going to use Django's TestCase class for the backend.

### Functional testing
A purpose of a functional testing is to verify that each feature works as intended, and it involves comparing each function to the relevant requirements of the function to determine whether it shows the output as user expected.

We're going to test if APIs are returning appropriate response or functions as it is intended to. Again, Jest/Enzyme will be used for testing the frontend code and Django's TestCase will be used for the backend code.

### Acceptance & Integration Test
A purpose of an acceptance test is to verify appropriate changes are made as intended after certain event - Jest and Enzyme will be used. Travis will be used for an integration test.