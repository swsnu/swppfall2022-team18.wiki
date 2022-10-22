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

#### Component


### Backend Design
|API|GET|POST|PUT|DELETE|
|------|------|------|------|------|
|closet/|Get clothes list user uploaded||||
|closet/add||Add new cloth|||
|closet/:id|Get cloth image and detail user clicked|||Delete cloth user chose|
|closet/:id/delete||||Delete cloth user chose?|
||||||