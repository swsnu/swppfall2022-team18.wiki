# oOo (recOmmend yOur Outfit)
Requirements and Specification Document

10/14/2022, version 1.0

##  Document Revision History
- **Rev. 1.0** 2022-10-14 - initial version

## Project Abstract
Recommend Your Outfit(oOo) is a service that analyzes what clothes you have and recommend possible outfits & fashion you can create. Unlike other online fashion services we focus not on clothes itself but on ourselves who actually wear the cloth, and try to help them get to know about current fashion trends and styles more easily.

Our service tries to help people follow fashion trends more easily and get to know about what would fit best. We provide services based on your style and what clothes you have, and recommend the best clothes that match your style or you want to wear. We see this as a great chance for people who are new to fashion, especially men in their early 20-30s.

To implement this into our actual service, we have several key features our service provides. We provide a closet feature where users can take photos and upload their clothes to our service. Based on the clothes, we recommend the best fit according to outfits from online shopping malls and snaps. We’re also going to provide purchase links to actually buy that clothes in your recommendation.

## Customer

Our service’s target customer is Korean men in their 20-30s, especially who are beginners to fashion, and having trouble following rapidly changing fashion trends.

Men’s grooming has become a huge global trend and getting more and more demand. Resources that help men’s grooming are still just in the beginning. Youtube stylists for men are getting more and more popular among young men in their early 20s, which shows their growing interests in their fashion styles - please find below for the specific market landscape and growing trend of market size of the online fashion industry.

## Competitive Landscape
The fashion industry - especially online fashion markets - is growing rapidly. About 50 trillion won has been transacted in online shopping for fashion in 2021, showing 9.2% growth from 2020 according to Statistics Korea. This also makes up 25.8% of the total online shopping transaction amount in 2021.
<img width="631" alt="Screen Shot 2022-10-15 at 2 32 57 AM" src="https://user-images.githubusercontent.com/47125722/195907348-28444737-a560-47d6-879f-27aab1207ab8.png">

Below(Figure 2) is the landscape of the fashion-tech industry in Korea, where we can see most of the services are B2C, and online commerce platforms contain the most well-known services such as ‘Musinsa’, ‘Zigzag’, and ‘Ably’. The market size of these online commerce platforms reached 22.8 trillion won in 2021 which is over 30% of the market size of the fashion industry that contains both online and offline, according to the research NH Investments (Figure 3).
<img width="1022" alt="Screen Shot 2022-10-15 at 2 33 18 AM" src="https://user-images.githubusercontent.com/47125722/195907358-cffffdaf-65a9-4802-b2a9-60e49545d4a1.png">
<img width="441" alt="Screen Shot 2022-10-15 at 2 33 31 AM" src="https://user-images.githubusercontent.com/47125722/195907371-23f1a0b1-63d6-4253-9447-bc2824f5e20a.png">

We analyzed that one of the key success factors of these fashion commerce platforms is that these platforms provide various examples of trending outfits that customers can refer to when they purchase their clothes. We also analyzed that this phenomenon means people are getting more and more interested in how to dress up well, rather than just purchasing random clothes they need.
Taking these into consideration, we thought changing the focus from the clothing itself to ourselves who dress up would make a new value. Below are the differences between our service to other existing fashion platforms.

1) Our service recommends various styles based on clothing we already have in our closet. Many online platforms provide outfit examples people can refer to, but still, people don’t know well which style fits them best. This also helps people organize clothes they already have in their closets.

2) Our service saves time to find items or styles that match the clothing they have. There is an overload of information that makes people spend more time searching for a new fashion trend as well as thinking of what to wear. By recommending outfits according to the cloth user selects, we can shorten this unnecessary time thinking of what to wear.

3) Our service creates new fashion market segmentation - none of the above fashion industry landscapes matches our service. By having a feature that links users to online commerce platforms (where the market transaction size is largest among fashion segments) to buy new clothes they don’t have, our service can penetrate the value chain of the fashion industry.

## User Stories

### **User Story #1 (sprint 2)**
- Feature 
  - Provides information on closets, today’s outfit, popular outfit on the ‘Home page’
- Preconditions
  - The user has to be a registered user and logged in
- Triggers
  - None
- Scenario
  - Home page displays user's closet preview tab, "today's outfit" tab, and "popular outfit" tab
- Exceptions
  - None
- Acceptance tests
  - When the user is on the ‘Home page’
  - Then the user can see the user's closet preview tab, "today's outfit" tab, and "popular outfit" tab

### **User Story #2 (sprint 2)**
- Feature 
  - Provides a list of the user's clothes on the 'Closet page'
- Preconditions
  - The user has to be a registered user and logged in
- Triggers
  - None
- Scenario
  - 'Closet page' displays the list of clothes that the user puts in
- Exceptions
  - None
- Acceptance tests
  - Given the user is on the 'Home page'
  - When the user clicks "더 보기" button in the closet preview tab
  - Then the user moves to the ‘Closet page’
  - And user can see the list of clothes that the user puts in

### **User Story #3 (sprint 2)**
- Feature 
  - Upload pictures of your clothes in the ‘Closet page’
- Preconditions
  - The user has to be a registered user and logged in
- Triggers
  -  click the "추가" button on the 'Closet page'
- Scenario
  - In the 'Closet page', the user clicks the "추가" button
  - some screen pop up, which displays space for the image which will be uploaded, space for labels(clothes type..etc), and the "추가하기" button 
  - The user puts the image, and labels and clicks on the "추가하기" button
- Exceptions
  - The image is not uploaded
  - Label is empty
- Acceptance tests
  - When the user clicks the "추가" button
  - Then the user can see the pop-up screen
  - Given the user has filled out all the fields to add their cloth
  - When the user clicks on the “추가하기” button
  - Then the user should be on the 'Closet page',  the screen be disappeared, and the cloth which the user added is displayed



## For Future Iterations
- User should be able to record the worn clothes, and our recommended system should consider this user’s wearing record.
- When a user adds new clothes to the user’s closet, the labels of the clothes should be recommended by the ML image classifier.
- In the Home page, user can see more recommended ‘Today’s outfit’.

## User Interface Requirements

### Overview
![PageArchitecture](https://user-images.githubusercontent.com/84242692/195880762-a3849a56-4a25-4008-8899-5c4097a7184a.png)

### SignIn
![SignInPage](https://user-images.githubusercontent.com/84242692/195880806-053255b1-8107-4f83-9dff-96403d7bd993.png)
* This page appears when users first visit the web. Through this page, users can sign up and log in.

### SignUp
![SignUpPage](https://user-images.githubusercontent.com/84242692/195880834-3f95bb09-b8fa-4105-9069-28d3162d346a.png)
* Through this page, users can sign up for membership.

### Home
![HomePage](https://user-images.githubusercontent.com/84242692/195880876-d237954a-0bf0-4bf9-895c-de123a401788.png)
* Users can briefly see their own closet, recommended coordination, and popular coordination, and access `Outfit Page`, `OutfitDetail Page`,  `Closet Page`.

### Closet
![ClosetPage](https://user-images.githubusercontent.com/84242692/195890625-ba66ff46-6cd9-4820-a51b-0cc612055ca9.png)
* Users can register/delete their own clothes and view registered clothes information. Also, users can receive recommendations for coordination based on the selected clothes.

### OutfitDetail
![OutfitDetailPage](https://user-images.githubusercontent.com/84242692/195880921-2bf33f99-d06f-4a94-883b-31b005cd87fa.png)
* Users can access this page through coordination photos and view coordination and clothing details.

### Outfit
![OutfitPage](https://user-images.githubusercontent.com/84242692/195880933-7b657cb7-b50a-44f6-a3a2-3331c6410f03.png)
* Users can see a coordinate that fits the filter they choose among the coordination data.

### Setting
![SettingPage](https://user-images.githubusercontent.com/84242692/195894100-811f5f74-4456-4e03-a5c3-ae702ebe364d.png)
* Users can modify their information.