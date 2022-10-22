# oOo (recOmmend yOur Outfit)
Design and Planning Document

10/21/2022, version 1.0

##  Document Revision History
- **Rev. 1.0** 2022-10-21 - initial version

## System Architecture


## Design Details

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
  * ‘Add’ button is enabled only when both the cloth image and label is set.
  * By clicking ‘Add’ button, pop-up window is closed and closet page is refreshed, and user can see the photo of the cloth he/she uploaded

**3. Cloth Detail Pop-up Page (`/closet/:id`)**
  * User can see cloth image and detail, get style recommendation and delete the cloth
  * Cloth image and detail is displayed
  * By clicking the ‘Delete’ button, user can delete the cloth he/she chose
  * By clicking the ‘Recommended Styles’ button, the user is moved to ‘Outfit Page (`/outfit`)’. Label information is sent so that the filter in ‘Outfit Page’ can be automatically set.

**4. Outfit Page (`/outfit`)**
- Display all the outfits sorted by popularity
- By clicking the image of outfit in list
  - move to 6. Outfit Detail page
- By clicking 'Filter' button
  - move to 5. Outfit Filter Setting Pop-up Page
  
**5. Outfit Filter Setting Pop-up Page(`/outfit/filter`)**
- Display all the checklist of filter
  - 'Including My clothes', 'Configurable by my Closet' button
  - Clothes type list, Clothes Color list
- If user check some of the filters and click 'Confirm' button
  - pop-up window is closed, filter applied
- By clicking 'Cancel' button -> pop-up window is closed

**6. Outfit Detail Page (`/outfit/:id`)**
- Display detail information of selected outfit and the list of clothes that are included in outfit
- By clicking image of clothes
  - Move to 7. Outfit Clothes Pop-up Page

**7. Outfit clothes Pop-up Page (`/outfit/:id/cloth/:id`)**
- Display detail information of selected clothes
- By clicking 'Close 'button'-> pop-up window is closed.
- If user have clothes with same label, display user's clothes
- Is user don't have clothes with same label, display 'Purchase Link' Button
- By clicking 'Purchase Link' button
  - move to Shopping mall page outside

### Frontend Design
#### Container
* Closet
  * `Title`
    * Text data that shows user entered closet page
  * `Image`
    * Cloth images that user added
  * `Label`
    * Cloth labels
  * `clickAddClothPopupHandler()`
    * This method will be called when the user clicks the 'Add’ button
    * Add Cloth Pop-up Page (/closet/add) will pop up
  * `clickShowClothDetailHandler()`
    * This method will be called when the user clicks the photo of the cloth
    * Cloth Detail Pop-up Page (/closet/:id) will pop up
* Add Cloth
  * `Image`
    * User can add cloth image
  * `Label`
    * If ML model can classify cloth label with reasonable accuracy, automatically labeled / else, user can input cloth labels
  * `clickAddClothHandler()`
    * This method will be called when the user clicks the ‘Add’ button
    * Add Cloth Pop-up Page (/closet/add) will be closed and Closet Page will be refreshed
* Cloth Detail
  * `Image`
    * Cloth images that user added
  * `Label`
    * Cloth labels
  * `Detail`
    * ??
  * `clickDeleteClothHandler()`
    * This method will be called when the user clicks the ‘Delete’ button
    * Cloth Detail Pop-up Page (/closet/:id) will be closed and Closet Page will be refreshed
  * `clickMoveToRecommendedStyleHandler()`
    * This method will be called when the user clicks the ‘Recommended Style’ button
    * Cloth Detail Pop-up Page (/closet/:id) will be closed and the user will be moved to Outfit Page

- OutfitList
  - `Title`
    - Text data that shows user entered outfit page
  - `Image`
    - Outfit images
  - `Label`
    - Labels of clothes in outfit
  - `clickFilerHandler()`
    - This method will be called when the user clicks the `Filter` button
    - Outfit Filter Setting Pop-up Page (`/outfit/filter`) will pop up
  - `clickOutfitDetailHandler()`
    - This method will be called when the user clicks the image of the outfit
    - Move to Outfit Detail Page (`outfit/:id`)

- OutfitFilter
  - `clickFilterCancelHandler()`
    - This method will be called when the user clicks the `Cancel` button
    - Outfit Filter Setting Pop-up Page will be closed
  - `clickFilterConfirmHandler()`
    - This method will be called when the user clicks the `Confirm` button
    - Outfit Filter Setting Pop-up Page will be closed and Outfit Page (`/outfit`) will be refreshed with set filter
    

- Outfit Detail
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
    - Move to Outfit Cloth Detail Page (`outfit/:id/cloth/:id`) 
    
- Outfit Cloth Detail
  - `Image`
    - Image of selected clothes in outfit
  - `userImage`
    - Image of clothes with same label that user has
  - `Label`
    - Label of selected clothes in outfit
  - `clickPurchaseHandler()`
    - This method will be called when the user clicks `Purchase Link` button
    - Move to external shopping mall site


#### Component


### Backend Design
|API|GET|POST|PUT|DELETE|
|------|------|------|------|------|
|closet/|Get clothes list user uploaded||||
|closet/add||Add new cloth|||
|closet/:id|Get cloth image and detail user clicked|||Delete cloth user chose|
|closet/:id/delete||||Delete cloth user chose?|
||||||