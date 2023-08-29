This section is to explain the code developed in Typescript, node.js, and react. 

First of all, the code has been modified to add the "Journey of Event" button at /src/components/events/event-private-profile.tsx 
as shown in the figure below:

![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/b63f86d6-f4b2-4490-8cbd-a1e372baf7bb)

We added a few lines of code to add the button at /src/components/events/event-private-profile.tsx shown in the figure below:

![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/727716fa-d545-4502-921d-5a4278ea5558)
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/12767393-e0fa-4090-92ea-003a7888f243)

## components/journey
In this folder, we develop our coding for the event's journey, which performs the hierarchical view of an event at /src/components/journey/event-privat-profile.tsx

In this part of coding, we have created several components to get the tree view. Details of the components with code has been describe below:

### ExpandableMainEvent

 
This part is responsible for rendering and managing the display of event details, along with a hierarchy of child events. Let's break down the code step by step:

The component is accepting a single prop named event, which is expected to be of type EventPrivateInfo.

Inside the component function, two pieces of state are defined using the useState hook:

**expandedEventDetails**: Tracks whether the detailed information about the event is expanded or collapsed.

**expandedEvent**: Tracks whether the hierarchy of child events is expanded or collapsed.

Two event handler functions are defined:

**handleEventDetailsToggle**: Toggles the value of expandedEventDetails when the event details toggle is clicked.

**handleEventToggle**: Toggles the value of expandedEvent when the event toggle is clicked.

The component renders a main container that holds the event-related content. Inside this container, there are multiple nested elements:

A row container for the expand/collapse icons and event name.
The first icon, <CaretDownOutlined /> or <CaretRightOutlined />, toggles the visibility of child events based on the expandedEvent state.
The second icon, <MinusOutlined /> or <PlusOutlined />, toggles the visibility of detailed event information based on the expandedEventDetails state.
The event name, event type, start date, and event length are displayed.
Within the main container, an if condition checks whether expandedEventDetails is true. If it is, detailed event information is displayed.

The ExpandableMember, ExpandablePartner, ExpandableGrant, and ExpandableProduct components are conditionally rendered, displaying information about involved members, partners, grants, and products if they exist for the event.

```
 {event.event_member_involved &&
              event.event_member_involved.length > 0 && (
                <ExpandableMember eventId={event.id} />
              )}
            <ExpandablePartner eventId={event.id} />
            <ExpandableGrant eventId={event.id} />
            {event.event_product_resulted &&
              event.event_product_resulted.length > 0 && (
                <ExpandableProduct eventId={event.id} />
              )}
```
Overall, the ExpandableMainEvent component encapsulates the display and interaction logic for event details and their hierarchical child events, allowing users to expand or collapse different sections to gain insights into event-related information.

### ExpandableNextMainEvent
Let's break down the code for the ExpandableNextMainEvent component step by step:

**Component Props:**

The component ExpandableNextMainEvent is designed to accept a single prop named eventId, which is expected to be of type number or null.

**Local State Management:**

expandedNextEvents: This state variable tracks whether the hierarchy of child events for the current event is expanded or collapsed.
expandedNextEventDetails: This state variable tracks whether the detailed information about the current event is expanded or collapsed.
eventData: This state variable holds the fetched event data. It starts with an initial value of null.

**Event Handlers:**

handleNextEventToggle: This function toggles the value of expandedNextEvents when the user clicks on the expand/collapse icon for child events.
handleNextEventDetailToggle: This function toggles the value of expandedNextEventDetails when the user clicks on the expand/collapse icon for event details.

**UseEffect for Fetching Event Data:**

A useEffect hook is used to fetch the event data using the fetchEventId function. It triggers whenever the eventId changes.
If eventId is not null, the event data is fetched, and the eventData state is updated with the fetched data.
If there's an error during the fetch, it's logged to the console.

**Conditional Rendering of Loading State:**

If eventData is null, meaning the data is still being fetched, the component returns null, indicating that nothing should be rendered yet.

**Conditional Rendering of Event Details:**

If expandedNextEventDetails is true, detailed event information is displayed.
Similar to the previous component, the ExpandableMember, ExpandablePartner, ExpandableGrant, and ExpandableProduct components are conditionally rendered.

**Recursive Rendering for Nested Events:**

If expandedNextEvents is true, a recursive rendering loop iterates over the nested child events of the current event.
For each child event, an ExpandableNextMainEvent component is rendered, allowing for the hierarchical display of nested events.
The style with marginLeft is used to differentiate nested levels of events visually.
```
      {expandedNextEvents &&
          eventData.event_next_event_event_next_event_event_idToevent.map(
            (nextEvent) => (
              <div key={nextEvent.next_event_id} style={{ marginLeft: "70px" }}>
                <ExpandableNextMainEvent eventId={nextEvent.next_event_id} />
              </div>
            )
          )}
```
### ExpandableMember

ExpandableMember handles the rendering of members involved in an event, with an option to expand or collapse the list of members. Here's a concise explanation:

**Component Props:**

The component ExpandableMember takes a single prop eventId of type number, representing the unique identifier of the event.

**Local State Management:**

eventMember: Holds an array of event member data or null if not yet fetched.
expanded: Tracks whether the list of event members is expanded or collapsed.

**Fetching Event Member Data:**

The useEffect hook fetches event member data using the fetchEventId function.
Upon successful fetch, the event members are stored in the eventMember state.
If there's an error during the fetch, it's logged to the console.

**Conditional Rendering of Event Members:**

An expand/collapse icon, <MinusOutlined /> or <PlusOutlined />, is displayed next to the text "Member Involved."
The list of event members is rendered, displaying up to two members if not expanded, or all members if expanded.
Each member's name is linked to their profile page and separated by commas.
If there are no members involved, a message is displayed accordingly.

**View More / View Less Toggle:**

If the total count of event members is more than two, a "View more..." or "View less..." link is shown, allowing users to toggle between displaying all members or a limited number.

In summary, the ExpandableMember component handles the display of event members and provides an interactive way for users to expand or collapse the list of members, ensuring a user-friendly and informative experience.

### ExpandablePartner
ExpandablePartner is designed to manage the display of event partners' information with the option to expand or collapse the partner list. Here are the key points of the code:

**Component Props:**

The ExpandablePartner component accepts a single prop named eventId, which should be a number representing the unique identifier of the event.

**Local State Management:**

eventPartner: This state variable holds an array of event partner data or null if data hasn't been fetched yet.
expanded: This state variable tracks whether the partner list is expanded or collapsed.
Event Handler:

handleToggle: This function is triggered when the user clicks on the container. It toggles the value of expanded, controlling whether the full partner list is displayed or a shortened version.

**Fetching Event Partner Data:**

The useEffect hook fetches event partner data using the fetchEventId function (assuming it's available and retrieves data based on eventId).
After fetching, the partner data is stored in the eventPartner state.
If there's an error during the fetch, an error message is logged to the console.
Logging Partner Data:

The code logs the eventPartner data to the console. This could help during development and debugging.

**Conditional Rendering of Event Partners:**

An expand/collapse icon, <MinusOutlined /> or <PlusOutlined />, is displayed next to the text "Event Partner."
The list of event partners is rendered, showing all partners if expanded, or a limited number (up to two) if collapsed.
Each partner's name is linked to their profile page and separated by commas.

**View More / View Less Toggle:**

If the total count of event partners is more than two, a "View more..." or "View less..." link is shown. Users can toggle between displaying all partners or a limited number.

In summary, the ExpandablePartner component manages the presentation of event partners' information, giving users the ability to expand or collapse the partner list. This approach makes it easy for users to access a summarized version of the partner list or explore more details when needed.

### ExpandableGrant
ExpandableGrant is responsible for displaying information about grants related to an event. The component offers the ability to expand or collapse the list of grants along with their details. Here's the main point of the code:

**Component Props:**

The ExpandableGrant component takes a single prop named eventId, which is expected to be a number representing the unique identifier of the event.

**Local State Management:**

eventGrant: Holds an array of grant-related data or null if data hasn't been fetched yet.
eventStatus: Holds an array of grant status data or null.
expanded: Tracks whether the grant list is expanded or collapsed.

**Event Handler:**

handleToggle: Toggles the value of expanded when the user clicks on the container. This controls whether the full grant list is displayed or a limited version.

Fetching Event Grant Data:

The first useEffect hook fetches grant-related data using the fetchEventId function based on the provided eventId.
The fetched grant data is stored in the eventGrant state.
If there's an error during the fetch, an error message is logged to the console.

**Conditional Rendering of Event Grants:**

An expand/collapse icon, <MinusOutlined /> or <PlusOutlined />, is displayed next to the text "Grant."
The list of event grants is rendered, showing all grants if expanded or a limited number (up to two) if collapsed.
Grant details are displayed, including grant status, amount, and title, with appropriate formatting and links.

### ExpandableProduct

ExpandableProduct that handles the display of products related to an event. It provides the option to expand or collapse the list of products along with their details. Here's the main point of the code:

**Component Props:**
The ExpandableProduct component takes a single prop named eventId, which is expected to be a number representing the unique identifier of the event.

**Local State Management:**

product: Holds an array of product-related data or null if data hasn't been fetched yet.
expanded: Tracks whether the product list is expanded or collapsed.
productType: Holds an array of product type data or null.

**Event Handler:**

handleToggle: Toggles the value of expanded when the user clicks on the container. This controls whether the full product list is displayed or a limited version.

**Fetching Event Product Data:**

The first useEffect hook fetches product-related data using the fetchEventId function based on the provided eventId.
The fetched product data is stored in the product state.
If there's an error during the fetch, an error message is logged to the console.

Fetching Product Type Data:

The second useEffect hook fetches product type data based on the data retrieved in the previous step.
If product is not empty and contains at least one product, it fetches the type of the first product (assuming there's a .product.product_type_id field in the data).
The fetched product type data is stored in the productType state.
If there's an error during the fetch, an error message is logged to the console.


**Conditional Rendering of Event Products:**

An expand/collapse icon, <MinusOutlined /> or <PlusOutlined />, is displayed next to the text "Product."
The list of event products is rendered, showing the product type and title of the first product, with a link to its profile if available.
If there's more than one product, a "View more..." link is displayed when collapsed, allowing users to expand the list.

In summary, the ExpandableProduct component effectively handles the presentation of products related to an event. It allows users to either get a concise overview or delve into the details of the products based on their preferences, thereby enhancing the user experience.

## components/report
In this part it will generate simple report without any expandable option of an desired event. It will expand all the events and it's details once the generate button is clicked. 


## API Call
We have make a few API calls as follows:

### fetchEventTypeById
``` async function fetchEventTypeById(eventTypeId: number)```

fetchEventTypeById that fetches event type data from an API endpoint based on the given eventTypeId. Here's a concise description of what the code does:

**Function Purpose:**

This function is used to fetch and retrieve the name of an event type using its unique identifier (eventTypeId).

**Function Execution:**

The function initiates an HTTP request to the API endpoint /api/all-event-types (you should adjust this endpoint according to your API).
If the response from the API is not successful (HTTP status code other than 200), it throws an error indicating the failure to fetch event type data.

**Data Processing:**

If the API call is successful, the response data is parsed as JSON (eventTypeData).
The function searches for an event type in the eventTypeData array that matches the provided eventTypeId.
If the event type is not found, it throws an error indicating that the event type was not found for the given eventTypeId.

**Data Return:**

If an event type matching the eventTypeId is found, the function returns the name of the event type, based on the language preference (en for English and fr for French). The appropriate name is extracted from the found event type object.

### fetchEventId
```async function fetchEventId(eventId: number) ```

fetchEventId that fetches event data from an API endpoint based on the given eventId. Here's a brief description of its functionality:

**Function Purpose:**

This function is used to fetch event data using a provided event identifier (eventId).

**Function Execution:**

The function initiates an HTTP request to the API endpoint /api/all-events/ (adjust the endpoint to match your API configuration).
If the API response is not successful (HTTP status code other than 200), it throws an error indicating the failure to fetch event data.

**Data Processing:**

Upon a successful API response, the response data is parsed as JSON (eventData).
The function searches through the eventData array to find an event object that matches the provided eventId.

**Data Return:**

If an event with the matching eventId is found, the function returns the complete event object.

### fetchGrantStatus
```async function fetchGrantStatus(eventId: number)```
fetchGrantStatus that fetches grant status data from an API endpoint based on the given eventId. Here's a concise explanation of its functionality:

**Function Purpose:**

This function is used to fetch and retrieve the name of a grant status using the provided eventId.

**Function Execution:**

The function initiates an HTTP request to the API endpoint /api/all-statuses (adjust the endpoint to match your API configuration).
If the response from the API is not successful (HTTP status code other than 200), it throws an error indicating the failure to fetch grant status data.

**Data Processing:**

Upon a successful API response, the response data is parsed as JSON (eventTypeData).
The function searches for a grant status in the eventTypeData array that matches the provided eventId.

**Data Return:**

If a grant status with the matching eventId is found, the function returns the name of the grant status based on the language preference (en for English and fr for French). The appropriate name is extracted from the found grant status object.

### fetchProductType
```async function fetchProductType(productTypeId: number)```
fetchProductType that fetches product type data from an API endpoint based on the given productTypeId. Here's a brief explanation of its functionality:

**Function Purpose:**

This function is used to fetch and retrieve the name of a product type using the provided productTypeId.

**Function Execution:**

The function initiates an HTTP request to the API endpoint /api/all-product-types (adjust the endpoint to match your API configuration).
If the response from the API is not successful (HTTP status code other than 200), it throws an error indicating the failure to fetch product type data.

**Data Processing:**

Upon a successful API response, the response data is parsed as JSON (productType).
The function searches for a product type in the productType array that matches the provided productTypeId.

**Data Return:**

If a product type with the matching productTypeId is found, the function returns the name of the product type, based on the language preference (en for English and fr for French). The appropriate name is extracted from the found product type object.


