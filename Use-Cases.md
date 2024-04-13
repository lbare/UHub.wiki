
## Use-Cases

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

### UC-1-5: Building-Based Menu Filtering

<table>
  <tr>
    <td><b>Description:</b> Users can filter menu items available by selecting specific buildings on campus.</td>
  </tr>
  <tr>
    <td><b>Pre-conditions:</b> N/A</td>
  </tr>
  <tr>
    <td>
      <b>Main Flow:</b>
      <ol>
        <li>User navigates to the "Search Bar" within the app.</li>
        <li>User searches for the item they want (e.g Burger, Burritos)</li>
        <li>User selects the building filter to display a list of buildings.</li>
        <li>User chooses a building from the list to view the available food items in that specific location.</li>
        <li>The app filters and displays the searched menu items available in the selected building.</li>
        <li>User browses through the filtered list of food options and can see the price and vendor of each item.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Exception:</b>
      <ol>
        <li>If there are no suitable options available, the app shows the list of items as empty.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Post-conditions:</b>
      <ol>
        <li>The user discovers the food options available in a specific building on campus.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Alternative Flow(s):</b>
      <ol>
        <li>If the user cannot find suitable options, they can adjust their search criteria or explore other buildings on the platform.</li>
        <li>The user can also use the arrows to browse through the different vendors in a particular building, without needing to go back to the map or search bar.</li>
      </ol>
    </td>
  </tr>
</table>

### UC-1-6: Liking a Menu Item

<table>
  <tr>
    <td><b>Description:</b> Users can like menu items by clicking a heart icon, which updates the number of likes displayed for each item, encouraging community feedback and interaction.</td>
  </tr>
  <tr>
    <td><b>Pre-conditions:</b> The user is logged into the app.</td>
  </tr>
  <tr>
    <td>
      <b>Main Flow:</b>
      <ol>
        <li>User navigates to the vendor from the campus map.</li>
        <li>User browses the menu items and finds one they like.</li>
        <li>User clicks the heart icon next to the menu item to like it.</li>
        <li>The app increments the like count for that item and updates the display in real-time.</li>
        <li>User sees the updated number of likes as a confirmation of their interaction.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Exception:</b> N/A
    </td>
  </tr>
  <tr>
    <td>
      <b>Post-conditions:</b>
      <ol>
        <li>The liked menu item shows an increased like count, reflecting the user's preference and potentially influencing other users' choices.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Alternative Flow(s):</b>
      <ol>
        <li>If the user tries to like an item without being logged in, the app takes them to the log in page.</li>
      </ol>
    </td>
  </tr>
</table>

### UC-1-7: Submitting Feedback via Google Form

<table>
  <tr>
    <td><b>Description:</b> Enables users to provide feedback on the app by filling out a Google Form, allowing developers to gather insights and improve the user experience.</td>
  </tr>
  <tr>
    <td><b>Pre-conditions:</b> N/A</td>
  </tr>
  <tr>
    <td>
      <b>Main Flow:</b>
      <ol>
        <li>User clicks on the UHub icon located at the bottom right corner of the screen.</li>
        <li>The user then clicks the "i" icon that appears in the corner of the screen.</li>
        <li>An additional menu appears with the option "Send Feedback." The user selects this option.</li>
        <li>The app directs the user to a Google Form in their web browser or in-app browser.</li>
        <li>The user fills out the feedback form, answering the provided questions about their app experience.</li>
        <li>After completing the form, the user clicks the "Submit" button.</li>
        <li>The feedback is sent to the developers for review and potential action.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Exception:</b>
      <ol>
        <li>If there is an issue with loading the Google Form due to connectivity problems, the Google Form is not loaded until connectivity is restored. The user can return back to the app and continue using it.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Post-conditions:</b>
      <ol>
        <li>The developers receive the user's feedback, which may inform future updates and enhancements to the app.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Alternative Flow(s):</b> N/A
    </td>
  </tr>
</table>

### UC-1-8: Filtering Menu Items by time

<table>
  <tr>
    <td><b>Description:</b> Users can filter the menu items displayed by their current availability using the "Open Now" filter to quickly find food options that are accessible at the moment.</td>
  </tr>
  <tr>
    <td><b>Pre-conditions:</b> N/A</td>
  </tr>
  <tr>
    <td>
      <b>Main Flow:</b>
      <ol>
        <li>User opens the app and navigates to the search bar at the top of the screen.</li>
        <li>The user types in the search bar to find a specific food item or category (e.g., "coffee," "sandwich").</li>
        <li>A list of relevant food items appears based on the search query.</li>
        <li>The user selects the "Open Now" filter from the available filter options.</li>
        <li>The app filters the list to show only those menu items that are available at the current time.</li>
        <li>The user browses through the list of currently open menu items.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Exception:</b>
      <ol>
        <li>If no items are open at the time of the search, the list is shown as empty with a message indicating no items are available.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Post-conditions:</b>
      <ol>
        <li>The user is able to view and select from a list of food items that are available for immediate purchase.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>
      <b>Alternative Flow(s):</b> N/A
    </td>
  </tr>
</table>