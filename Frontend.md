# Overview
The frontend system offers an intuitive user interface, allowing users to navigate and explore events and their connections seamlessly. Users can easily access event details, view related child events, and expand event hierarchies for a comprehensive understanding. The system's user-friendly design ensures efficient interaction, making event exploration and tracking a straightforward and engaging experience.

## Exploring Events: A Step-by-Step Guide
Users can navigate to the Events tab to initiate the exploration process. Here, an array of events awaits, as depicted in the illustrative figure below:
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/7b3189e3-853b-4be7-b2f8-6c931e37a4c4)

Upon spotting an event of interest, users can effortlessly click on it to gain a preliminary understanding. In the example below, Event 1 has been selected, leading to a dedicated page that presents a concise summary of the chosen event:
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/90e4fd8c-6792-40a7-9390-c216d67efe7a)


## Journey of Event Page

Under the summarized table mentioned above, a placed button labeled "Journey of Event" beckons. Clicking this button unveils a hierarchical view specific to the chosen event, complete with pertinent details. The visualization below illustrates this feature:
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/4326c017-8436-4ddc-b801-759dccf745e7)

## Expandable Options
In our development, we have categorized into two parts:
1. Event Summary Expansion(
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/34d862f5-eb49-4cd8-8862-c3526d5329a5)
) ;
2. Next Event Exploration(
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/83960d42-c438-48da-a900-fda8c848e4e3)
)


### Summary of an event
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/0056db91-b20e-4d19-ba8d-e1353c021f9d)

In the event summary (![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/34d862f5-eb49-4cd8-8862-c3526d5329a5)), it displays the **title of the event**, **type of event**, **start date** and **number of next event/s**. Once a user expands, the user can see a detailed view of the **member involved**, **grant**, **partner involved**, and any **product** has resulted such as a book papeetc on. 

### Child Event/s
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/fda63e8f-5446-44a8-a170-bab43941fa14)

Once the user clicks on the (
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/83960d42-c438-48da-a900-fda8c848e4e3)
), it will display the event's child event, if any.

## Reporting
Once the "Generate Button" is clicked, it will generate all events and details of the event as an expandable view, as in the figure below:
![image](https://github.com/moshi016/life-research-members-portal/assets/134621073/cd5cdc3c-3f44-4bc0-a868-768804870d88)
  


## Pages
The journey of the Event folder was created at /src/pages/joe, followed by previous development. Following is the code in this folder:
```
import { useRouter } from "next/router";
import type { NextPage } from "next/types";
import { useContext, useEffect } from "react";
import { ActiveAccountCtx } from "../../../services/context/active-account-ctx";
import CardSkeleton from "../../../components/loading/card-skeleton";
import PageRoutes from "../../../routing/page-routes";

const PrivatejoePage: NextPage = () => {
  const router = useRouter();
  const { localAccount, loading } = useContext(ActiveAccountCtx);
  const { id: idString } = router.query;

  useEffect(() => {
    if (!(typeof idString === "string")) {
      return;
    }
    if (loading) return;

    const id = parseInt(idString);

    if (localAccount?.is_admin) {
      router.replace(PageRoutes.privateEventProfile(id));
      return;
    } else {
      router.replace(PageRoutes.publicEventProfile(id));
    }
  }, [localAccount, loading, idString, router]);

  return <CardSkeleton />;
};

export default PrivatejoePage;
```
For reporting, a report folder has been created at src/pages/report as followed:
```
import { useRouter } from "next/router";
import type { NextPage } from "next/types";
import { useContext, useEffect } from "react";

import { ActiveAccountCtx } from "../../../services/context/active-account-ctx";
import CardSkeleton from "../../../components/loading/card-skeleton";
import PageRoutes from "../../../routing/page-routes";

const ReportPage: NextPage = () => {
  const router = useRouter();
  const { localAccount, loading } = useContext(ActiveAccountCtx);
  const { id: idString } = router.query;

  useEffect(() => {
    if (!(typeof idString === "string")) {
      return;
    }
    if (loading) return;

    const id = parseInt(idString);

    if (localAccount?.is_admin) {
      router.replace(PageRoutes.privateEventProfile(id));
      return;
    } else {
      router.replace(PageRoutes.publicEventProfile(id));
    }
  }, [localAccount, loading, idString, router]);

  return <CardSkeleton />;
};

export default ReportPage;

```

## Routing
To route these page above, it has been added to our routing page at src/routing/page-routes.ts as  **joe: (id: number) => "/joe/" + id + "/private"** and 
**report:(id: number) => "/report/" + id + "/private"**








