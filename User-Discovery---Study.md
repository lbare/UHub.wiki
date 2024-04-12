This section highlights the steps taken for user discovery such as creating personas, use-cases, and creating an Instagram page (a manual implementation of our solution) to determine if there is an interest / demand for the apps concept.

## Personas

### Devesh
First-year UVic Student looking to discover what is on offer on campus and finding things to eat with his dietary restrictions.

![image (1)](https://github.com/lbare/UHub/assets/76759158/ff9a867d-a44a-4120-9bb9-9703225c17e0)

Below is our initial version of the persona:
![image-3](https://github.com/lbare/UHub/assets/76759158/e0534509-7e07-4586-abb1-9d08e19a516c)

### Katy
Fourth-year student looking to share her recommendations with others and contribute to the campus community.

![image](https://github.com/lbare/UHub/assets/76759158/53859189-7258-460e-8d19-bcf2e736fdbb)

## Use-Cases

- Devesh opens UHub and looks at the map of UVic
- He is able to see the hours for each kiosk at COVE 
- He is able to check what the menu is for lunch today 
- He is also able to find out what vegetarian options are available, and what the daily soups being served at COVE are.

### UC-1-1: Template

<table>
  <tr>
    <td><b>Description:</b></td>
  </tr>
  <tr>
    <td><b>Pre-conditions:</b></td>
  </tr>
  <tr>
    <td>
      <b>Main Flow:</b>
      <ol>
        <li>item</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Exception:</b>
      <ol>
        <li>item</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Post-conditions:</b>
      <ol>
        <li>item</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Alternative Flow(s):</b>
      <ol>
        <li>item</li>
      </ol>
    </td>
  </tr>
</table>

### UC-1-1: Secure Login Process

<table>
  <tr>
    <td><b>Description:</b> Users securely log in to the UHub app.</td>
  </tr>
  <tr>
    <td><b>Pre-conditions:</b> The user must have a valid active UVic email.</td>
  </tr>
  <tr>
    <td>
      <b>Main Flow:</b>
      <ol>
        <li>The User opens the UHub app on their device.</li>
        <li>The user clicks on the UHub icon on the bottom right corner, and then on the profile icon.</li>
        <li>The user enters their uvic email in the login interface.</li>
        <li>The server sends an email containing the one-time password (OTP).</li>
        <li>The user enters that OTP in the app. </li>
        <li>Upon successful authentication, the user gains access to their account.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Exception:</b>
      <ol>
        <li>If the given email is not a UVic email, the app prompts the user to re-enter a uvic email.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Post-conditions:</b>
      <ol>
        <li>The user is securely logged in to the UHub app and can access more features like favourite or submitting pictures. </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Alternative Flow(s):</b> N/A
    </td>
  </tr>
</table>

### UC-1-2: Discover Daily Menus

<table>
  <tr>
    <td><b>Description:</b> Users can find the daily menu at various campus vendors, helping them decide where to eat based on current offerings.</td>
  </tr>
  <tr>
    <td><b>Pre-conditions:</b> N/A</td>
  </tr>
  <tr>
    <td>
      <b>Main Flow:</b>
      <ol>
        <li>The user opens the app and navigates to the campus map.</li>
        <li>The user selects a specific vendor from the campus map.</li>
        <li>The app displays the current day's menu for the selected vendors.</li>
        <li>The user browses through the menu items and scrolls through the different sections to check item prices and dietary tags.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Exception:</b>
      <ol>
        <li>If a vendor is missing the menu, a message is displayed that the menu is not currently available.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Post-conditions:</b>
      <ol>
        <li>The user is informed about the daily offerings at selected campus eateries.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Alternative Flow(s):</b>
      <ol>
        <li>If the user does not like any item from the selected vendor, they can browse through the different vendors in the menu using arrows or return to the map.</li>
      </ol>
    </td>
  </tr>
</table>

### UC-1-3: Allergy-Friendly Food Search

<table>
  <tr>
    <td><b>Description:</b> Users utilize this use case to search for food options on campus that meet their dietary restrictions or food allergies.</td>
  </tr>
  <tr>
    <td><b>Pre-conditions:</b> N/A</td>
  </tr>
  <tr>
    <td>
      <b>Main Flow:</b>
      <ol>
        <li>The user navigates to the "Search Bar" within the app.</li>
        <li>The user searches for the item they want (e.g. Burger, Burritos)</li>
        <li>The user selects their specific dietary restrictions or food allergies from the available filters (e.g., gluten-free, dairy-free, vegan).</li>
        <li>The app filters the food options available on campus based on the user's selected preferences.</li>
        <li>The user browses through the filtered list of allergy-friendly food options and can see the price and location of each item.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Exception:</b>
      <ol>
        <li>If there are no allergy-friendly options available, the app shows the list of items as empty. </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Post-conditions:</b>
      <ol>
        <li>The user discovers allergy-friendly food options on campus that align with their dietary restrictions​</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Alternative Flow(s):</b>
      <ol>
        <li>If the user cannot find suitable options, they can adjust their search criteria or explore other items on the platform.</li>
      </ol>
    </td>
  </tr>
</table>

### UC-1-4: Vendor Menu Update – e.g Daily soup

<table>
  <tr>
    <td><b>Description:</b> Allows users to upload pictures of daily soup offerings to inform other students about the current menu options.</td>
  </tr>
  <tr>
    <td>
      <b>Pre-conditions:</b>
      <ol>
        <li>The user is logged into their account. </li>
        <li>The daily soup menu item is blank (not yet available).</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Main Flow:</b>
      <ol>
        <li>User opens the app and navigates to the "Daily Soup" vendor on the map.</li>
        <li>User selects the camera icon to upload a new soup menu picture.</li>
        <li>User takes or selects a photo of the soup menu from their device.</li>
        <li>The app uploads the photo, updates the daily menu and clicks send.</li>
        <li>The photo is deciphered in the backend, and the item names are checked against a pre-existing list to make sure it is a genuine menu. </li>
        <li>Other users can now view the updated soup menu in real-time.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Exception:</b>
      <ol>
        <li>If there is no server connection, the app will save the action and attempt to upload once connectivity is restored.</li>
        <li>If the menu item names do not match a pre-existing list, then the menu is not updated. </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Post-conditions:</b>
      <ol>
        <li>The soup menu is updated, and all app users can see today's offerings.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Alternative Flow(s):</b>
      <br/>Instead of navigating to the vendor to select the camera icon, 
      <ol>
        <li>User can click on the Uhub icon on the bottom right corner of the screen and then the camera icon</li>
        <li>From the drop-down menu, user can select which vendor’s menu they want to update.</li>
      </ol>
      If the picture they clicked is unclear,
      <ol>
        <li>User can click the refresh button instead of the submit button to click a new photo and submit that.</li>
      </ol>
    </td>
  </tr>
</table>

## Instagram Account
[@uviccovemenu](https://www.instagram.com/uviccovemenu/)

Taking advice from some feedback we received, we decided to test the value proposition of our idea by proposing the value manually through an Instagram account we created.

To determine the interest students in residence have for getting daily information on The Cove's rotating lunch, dinner, and soup menu, we started posting daily pictures of the Cove menu to Instagram. Team members went to The Cove daily near the start of lunchtime to gather pictures of the daily menu. To reach out to students, we followed many UVic students in the hope they would discover the account. Immediately, we received positive feedback through comments expressing their appreciation for us having shared the daily menu. From the students we've followed, we've had a conversion rate of about 40% of people that followed and showed interest in the account. This confirms to us that there is definitely a need for students to get easily accessible information on The Cove menu. We plan to further make use of this Instagram account in the future to collect further feedback from students, expose them to our app idea, and encourage user contributions.

![image](https://github.com/lbare/UHub/assets/76759158/ea560972-b5c4-47d4-a8ef-e0cc9189c9a2)

## Talking to Potential Users
Leading up to Milestone 2, we went to talk to students at Mystic Market during lunch hours. We were able to talk to 9 students chosen at random. We asked them about what are some common problems they face on campus both in general and related to food. We then talked a bit about the concept of having a platform that would centralize this hard to find information without trying to sell them on our specific solution. Generally, the feedback we got was enthusiastic towards our idea. We also realized that a lot of students bring up different needs. For our app we cannot implement all these different things but there were many valuable ideas brought up, some of which we have decided to implement.

Below is a brief summary of our findings:
- Students want to see the menu on campus but also would like to know what's good on the menu.
- Being able to cycle through vendor menus should be fast and convenient (implemented in Milestone 2)
- Locations of microwaves, restrooms (do they have feminine products in them?) printer stations, water fountain spots
- Indicators that show how crowded a building or study area is.