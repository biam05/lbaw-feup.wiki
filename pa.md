# PA: Product and Presentation

This project intends to build a Collaborative news website, where anyone can read, publish news and share them with friends while avoiding the spread of fake news.

In this context, we decided to create our project, a Collaborative News website where freelance journalists can earn a reputation with their hard work and help keep the community informed about local and world news.


## A9: Product

This artifact is the result of the implementation of what was designed in the earlier stages, using PHP, Laravel framework, and PostgreSQL.

XEKKIT intends to be an information system with a web interface for a collaborative news management platform. Nowadays, people must search trusted news sources, minimizing the spread of fake news. In this context, we decided to create our project, a Collaborative News website where freelance journalists can earn a reputation with their hard work and help keep the community informed about local and world news.

Furthermore, each user can follow another and receive the news the latter publishes in a dedicated area.


### 1. Installation 

Final Product: https://git.fe.up.pt/lbaw/lbaw2021/lbaw2114/-/tags/PA  
Docker command: `docker run -it -p 8000:80 -e DB_DATABASE="lbaw2114" -e DB_USERNAME="lbaw2114" -e DB_PASSWORD="LO895248" lbaw2114/lbaw2114`

### 2. Usage

Link: http://lbaw2114.lbaw-prod.fe.up.pt  

#### 2.1. Administration Credentials

Administration URL: http://lbaw2114.lbaw-prod.fe.up.pt/notifications/ (select tab "Moderator")

| Username | Password |
| -------- | -------- |
| admin    | test1234 |

#### 2.2. User Credentials

| Type          | Username  | Password |
| ------------- | --------- | -------- |
| normal user   | iodomg    | test1234 |
| partner user  | sphonixh  | test1234 |
| banned user   | cboordb   | test1234 |
| deleted user  | fscading6 | test1234 |

### 3. Application Help
 - Buttons have a descriptive tag when hovered or on the button itself to help the user identify the button's function.  
![upvote_hover](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2114/-/raw/master/img/upvote_hover.png)

 - Error and success messages are shown after user actions to provide visual feedback.
![success_message](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2114/-/raw/master/img/success_message.png)

 - Error messages are very descriptive and the user can immediately identify why the error occurred.
![login_error](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2114/-/raw/master/img/login_error.png)

### 4. Input Validation

Input validation is performed to ensure only properly formed data is entering the workflow in an information system, preventing malformed data from persisting in the database and triggering malfunction of various downstream components. For this, we divided the validations into client-side and server-side, each one in its context. We assume that any JavaScript input validation performed on the client can be bypassed by an attacker who disables JavaScript or uses a web proxy. We then make sure that any input validation performed on the client is also performed on the server.

#### Client-side validation: 

Ex.: [Register form](http://lbaw2114.lbaw-prod.fe.up.pt/register)
- Required Fields
- Syntactic Validation
- Files mime type
- Others

#### Server-side validation: 

This validation is present in all forms on the website through the [laravel validator](https://laravel.com/docs/8.x/validation) to ensure HTML validation. In addition, it was also implemented in some routes by [laravel policies](https://laravel.com/docs/8.x/authorization).  

### 5. Check Accessibility and Usability

- [Checklist Acessibilidade](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2114/-/blob/master/docs/Checklist%20de%20Acessibilidade.pdf)

- [Checklist Usabilidade](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2114/-/blob/master/docs/Checklist%20de%20Usabilidade.pdf)



### 6. HTML & CSS Validation

- [CSS validation folder](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2114/-/tree/master/docs/css_validation)
- [HTML validation folder](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2114/-/tree/master/docs/html_validation)

### 7. Revisions to the Project

#### 7.1. User Stories
- Deleted a "Sign-Out" from the "User" table (was duplicated on "Authenticated User").
- Deleted a "Consult Contacts" from the "User" table.
- Added "View Specific Post" to the "User" table.

#### 7.2. Database
- Edited many triggers that were not performing correctly.
- Added more data to the population.
- Added no rows to the User table (`google_id`, `recover_pw_id`, ´last_recover_pw_time`)

#### 7.3. Routes
- Added `api/follow`.
- Edited `/faq/`: patch and delete are now `/faq/{id}`.
- Added routes related to Google Authentication (`auth/google`, `auth/google/callback`, `/register_google/` and `/register_google/`).
- Added routes related to Password Recovery (`/send-mail/{mail}`).

### 8. Implementation Details

#### 8.1. Libraries Used

- [Socialite](https://laravel.com/docs/8.x/socialite) - Used to login with Google authentication [here](http://lbaw2114.lbaw-prod.fe.up.pt/login).
- [Mailtrap](https://mailtrap.io/) - Used to recover password [here](http://lbaw2114.lbaw-prod.fe.up.pt/login).
- [Font awesome](https://fontawesome.com/) - Used in the icons throughout the website, for example, the upvote arrows.
  

#### 8.2 User Stories

### M01 - Authentication and Individual Profile

| US Identifier | Name| Priority | Team members| State | 
|------ |------|------|------| -----| 
| US11 | Sign-in | Mandatory | Ricardo Cardoso | 100% | 
| US12 | Register | Mandatory | Ricardo Cardoso | 100% | 
| US27 | Sign Out | Mandatory | Ricardo Cardoso | 100% | 
| US25 | Manage Profile | Mandatory | Ricardo Cardoso | 90% | 
| US29 | Delete Profile | Mandatory | Ricardo Cardoso | 100% | 
| US13 | Sign-in using Google OAuth API | Optional | Ricardo Cardoso | 95% |
| US14 | Register using Google OAuth API | Optional | Ricardo Cardoso | 95% |


### M02 - Create/Edit Content
| US Identifier | Name| Priority | Team members| State |
|------ |------|------|------| -----|
| US22 | Create News | Mandatory | Guilherme Calassi | 100% |
| US31 | Edit News | Mandatory | Guilherme Calassi | 100% |
| US32 | Remove News | Mandatory | Guilherme Calassi | 100% |
| US33 | Remove comment | Mandatory | Guilherme Calassi | 100% |
| US23 | Create/Publish Comment | Mandatory | Guilherme Calassi | 100% |
| US41 | Remove Post from other User | Mandatory | Guilherme Calassi | 100% |
| US42 | Remove Comment from another User | Mandatory | Guilherme Calassi | 100% |
| US34 | Edit comment | Important | Guilherme Calassi | 100% |

### M03 - See Users/Content
| US Identifier | Name| Priority | Team members| State |
|------ |------|------|------| -----|
| US07 | View Specific Post | Mandatory | Beatriz Mendes | 100% |
| US01 | See News Feed | Mandatory | Beatriz Mendes | 100% |
| US24 | View Own Profile | Mandatory | Beatriz Mendes | 100% |
| US06 | View Profiles | Mandatory | Beatriz Mendes | 95% |
| US28 | Vote | Mandatory | Beatriz Mendes | 100% |
| US26 | Follow/Unfollow Other User | Mandatory | Beatriz Mendes | 100% |
| US02 | See "Hot" Topics | Important | Beatriz Mendes | 100% |
| US03 | See "Recent" Topics | Important | Beatriz Mendes | 100% |
| US21 | Personalized Feed | Important | Beatriz Mendes | 100% |

### M04 - Search Users/Content
| US Identifier | Name| Priority| Team members| State  |
|------ |------|------|------| -----|
| US04 | Search Using Keywords | Mandatory  | André Assunção | 90% |
| US05 | Filter News | Important  | André Assunção | 70% |
| US012 | Filter Users | Important | André Assunção | 70% |

### M05 - Notifications
| US Identifier | Name| Priority| Team members| State  |
|------ |------|------|------| -----|
| US211 | See Notifications | Mandatory | Ricardo Cardoso | 95% |
| US45 | View Reports | Important | Ricardo Cardoso | 95% |
| US47 | View Partner Requests | Important | Ricardo Cardoso | 100% |


### M06 - Create Requests
| US Identifier | Name| Priority| Team members| State  |
|------ |------|------|------| -----|
| US08 | Create Report | Mandatory | André Assunção | 100% |
| US210 | Request Partner label | Important | André Assunção | 100% |
| US51 | Stop Being a Partner | Important | André Assunção | 100% |
| US61 | Unban Appeal | Optional | André Assunção | 100% |


### M07 - Moderator Administration
| US Identifier | Name| Priority| Team members| State  |
|------ |------|------|------| -----|
| US43 |Ban User| Important | Guilherme Calassi | 100% |
| US44 |Verify Partner| Important | Guilherme Calassi | 100% |
| US46 |Act on Reports| Important | Guilherme Calassi | 100% |
| US48 |Act on Partner Requests| Important | Guilherme Calassi | 100% |
| US49 |Remove Partner| Optional | Guilherme Calassi | 100% |

### M08 - Static Pages
| US Identifier | Name| Priority| Team members| State  |
|------ |------|------|------| -----|
| US09 | Consult FAQ | Optional | Beatriz Mendes | 100% |
| US410 |Add FAQ| Optional | Beatriz Mendes | 100% |
| US011 | See About | Optional | Beatriz Mendes | 100% |



---


## A10: Presentation
 
This artifact includes the promotion, a presentation, and the demonstration of the product.

### 1. Product presentation

Xekkit is a website that aims to allow users to post news collaboratively. The platform has an adaptive design and a detailed navigation system. Besides text, title, and a picture, each news will have keywords (hashtags) that will allow the user to quickly find what he needs through the search bar and a comments section, where other users can share their opinion about the article. To achieve our goal of preventing the spread of fake news, we intend to implement a voting system. Higher votes mean more trustable content. This system will allow users to not only review the news they read but also find which ones are trusted by the community. Comments will also have a voting system. This system allows for each user to have a public reputation score, based on the news and comments they published. Users with very high reputations can request to be a partner. Partners are especially valued in the community and as such their news is considered more relevant and appears first on the homepage. Upvotes cast by partners are also more valuable than a normal upvote. To publish, comment and upvote, the user must be authenticated. Some users have access to moderator (admin) privileges, allowing them to remove news they find unsuitable for the website and ban users that disrespected community guidelines. Furthermore, each user can follow another and receive the news the latter publishes in a dedicated area.

Users will be distributed in three groups with different permissions: moderators (or admins), users, and guests. A moderator will have all the privileges of access and modification. A user can publish, comment and vote, follow, and be followed. A guest can only search and read the news.

URL to the product: http://lbaw2114.lbaw-prod.fe.up.pt  

### 2. Video presentation

Screenshot of the video: ![print](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2114/-/raw/master/img/printscreen_video.png)

[Link to the video](https://drive.google.com/file/d/1VsrisOyYDuPgGr3y6NL-2zIsJ2h_erO4/view?usp=sharing) 




## Revision history


----
GROUP2114, 08/06/2021
 
 - Beatriz Mendes, up201806551@fe.up.pt
 - Guilherme Calassi, up201800157@fe.up.pt
 - Luís André Assunção, up201806140@fe.up.pt (editor)
 - Ricardo Cardoso, up201604686@fe.up.pt