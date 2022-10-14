# oOo (recOmmend yOur Outfit)
Requirements and Specification Document

10/14/2022, version 1.0

##  Document Revision History
- **Rev. 1.0** 2022-10-14 - initial version

## Project Abstract

## Customer

Our service’s target customer is Korean men in their 20-30s, especially who are beginners to fashion, and having trouble following rapidly changing fashion trends.

Men’s grooming has become a huge global trend and getting more and more demand. Resources that help men’s grooming are still just in the beginning. Youtube stylists for men are getting more and more popular among young men in their early 20s, which shows their growing interests in their fashion styles - please find below for the specific market landscape and growing trend of market size of the online fashion industry.

## Competitive Landscape

## User Stories

### **User Story #1**
- Feature 
  - Provides information on closets, today’s outfit, popular outfit on the ‘Home page’
precondition
- Preconditions
  - asdf
- Triggers
  - None
- Scenario
  - asdf
- Exceptions
  - None
- Acceptance tests
  - asdf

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