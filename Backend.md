This section is to explain the code developed in Typescript, node.js, and react. 

First of all, the code has been modified to add the "Journey of Event" button at /src/components/events/event-private-profile.tsx as shown in the figure below:
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/b63f86d6-f4b2-4490-8cbd-a1e372baf7bb)

Therefore, we added a few lines to the button at /src/components/events/event-private-profile.tsx shown in the figure below:
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/727716fa-d545-4502-921d-5a4278ea5558)
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/12767393-e0fa-4090-92ea-003a7888f243)

## components/journey
In this folder, we develop our coding for the event's journey, which performs the hierarchical view of an event at /src/components/journey/event-privat-profile.tsx

In this part of coding, we have created several components to get the tree view. Details of the components with code has been describe below:

###ExpandableMainEvent

 
This part is responsible for rendering and managing the display of event details, along with a hierarchy of child events. Let's break down the code step by step:

The component is accepting a single prop named event, which is expected to be of type EventPrivateInfo.

Inside the component function, two pieces of state are defined using the useState hook:
**expandedEventDetails**: Tracks whether the detailed information about the event is expanded or collapsed.
**expandedEvent**: Tracks whether the hierarchy of child events is expanded or collapsed.

Two event handler functions are defined:
**handleEventDetailsToggle**: Toggles the value of expandedEventDetails when the event details toggle is clicked.
**handleEventToggle**: Toggles the value of expandedEvent when the event toggle is clicked.

The component renders a main container <div> that holds the event-related content. Inside this container, there are multiple nested elements:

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

###ExpandableNextMainEvent
Let's break down the code for the ExpandableNextMainEvent component step by step:
Component Props:
The component ExpandableNextMainEvent is designed to accept a single prop named eventId, which is expected to be of type number or null.
Local State Management:
expandedNextEvents: This state variable tracks whether the hierarchy of child events for the current event is expanded or collapsed.
expandedNextEventDetails: This state variable tracks whether the detailed information about the current event is expanded or collapsed.
eventData: This state variable holds the fetched event data. It starts with an initial value of null.

Event Handlers:

handleNextEventToggle: This function toggles the value of expandedNextEvents when the user clicks on the expand/collapse icon for child events.
handleNextEventDetailToggle: This function toggles the value of expandedNextEventDetails when the user clicks on the expand/collapse icon for event details.

UseEffect for Fetching Event Data:
A useEffect hook is used to fetch the event data using the fetchEventId function. It triggers whenever the eventId changes.
If eventId is not null, the event data is fetched, and the eventData state is updated with the fetched data.
If there's an error during the fetch, it's logged to the console.

Conditional Rendering of Loading State:
If eventData is null, meaning the data is still being fetched, the component returns null, indicating that nothing should be rendered yet.

Conditional Rendering of Event Details:
If expandedNextEventDetails is true, detailed event information is displayed.
Similar to the previous component, the ExpandableMember, ExpandablePartner, ExpandableGrant, and ExpandableProduct components are conditionally rendered.

Recursive Rendering for Nested Events:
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



